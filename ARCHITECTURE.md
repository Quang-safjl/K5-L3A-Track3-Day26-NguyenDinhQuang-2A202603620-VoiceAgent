# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

```mermaid
flowchart LR
    U(["🧑 Sinh viên"]) -->|giọng nói| T1["WebRTC"]
    T1 --> VAD["Silero VAD<br/>stop 0.2s · conf 0.7"]
    VAD --> STT["OpenAI STT<br/>gpt-4o-transcribe · vi"]
    STT --> LLM["OpenAI LLM<br/>gpt-4.1-mini · temp 0.3"]
    LLM <-->|search_knowledge| KB[("📚 faq.md<br/>17 mục")]
    LLM --> TTS["OpenAI TTS<br/>gpt-realtime-2.1-mini · marin"]
    TTS --> T2["WebRTC"] -->|giọng nói| U
    LLM -.-> LOG[("📝 transcript JSONL")]

    classDef io fill:#e3f2fd,stroke:#1e88e5,color:#0d47a1
    classDef ai fill:#ede7f6,stroke:#5e35b1,color:#311b92
    classDef data fill:#fff8e1,stroke:#f9a825,color:#5d4037
    class T1,T2 io
    class VAD,STT,LLM,TTS ai
    class KB,LOG data
```

**Domain:** trợ lý giọng nói hỏi đáp nội quy ký túc xá sinh viên.
**Người dùng:** sinh viên đang ở hoặc sắp vào ký túc xá, hỏi nhanh bằng giọng nói trên laptop hoặc điện thoại.
**Phạm vi:** giờ mở cửa, đăng ký, phí và cách đóng tiền, tiền cọc và hoàn phí, khách thăm, nấu ăn,
giờ yên tĩnh, thú cưng, điện, giặt ủi, wifi, báo hỏng và sự cố khẩn cấp, trả phòng.
**Ngoài phạm vi:** mọi chủ đề khác (giá vàng, thời tiết, thể thao, bài tập) → từ chối ngay và mời hỏi về ký túc xá.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| 🎙️ STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Nghe đúng cả 6 câu tiếng Việt khi dùng tai nghe; log ghi đủ `Transcription` và STT TTFB (cấu hình B với `gpt-4o-mini-transcribe` không có các mốc này) |
| 🧠 LLM | OpenAI `gpt-4.1-mini` | `temperature=0.3`, `max_tokens=300` | `gpt-4o-mini` (cấu hình C) không nhanh hơn đáng kể; `gpt-4.1-nano` đã bị OpenAI ngừng (lỗi 404) |
| 🔊 TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0`, có `TTS_INSTRUCTIONS` giọng ấm | TTS TTFB 0,36 đến 0,80 s, giọng tiếng Việt tự nhiên |
| ⏱️ VAD / turn-taking | Silero VAD + Smart Turn v3 (local) | `stop_secs=0.2`, `confidence=0.7`, `ALLOW_INTERRUPTIONS=true` | Không bị cắt lời lần nào trong các phiên đo; cho phép ngắt lời bot |
| 📚 Knowledge base | `knowledge/faq.md`, 17 mục tự viết từ nội quy ký túc xá giả định | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Eval offline 100% (21/21); câu đúng có điểm thấp nhất 0,28 nên không nâng ngưỡng quá 0,25 |

## 3. Grounding và an toàn

```mermaid
flowchart TD
    Q["Câu hỏi đã nhận dạng"] --> C{"Ngoài phạm vi<br/>rõ ràng?"}
    C -->|có| R3["Từ chối ngay<br/>mời hỏi về ký túc xá"]
    C -->|không| S["search_knowledge(query)"]
    S --> F{"found?"}
    F -->|true| R2["Trả lời ≤ 3 câu<br/>chỉ từ results"]
    F -->|false| R4["'Xin lỗi, mình chưa có<br/>thông tin này' + gợi ý"]

    classDef ok fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    classDef no fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef gate fill:#fff3e0,stroke:#fb8c00,color:#e65100
    class R2 ok
    class R3,R4 no
    class C,F gate
```

- System prompt (`src/voice_agent/prompts.py`) bắt buộc gọi `search_knowledge` trước mọi câu hỏi kiến thức,
  chỉ dùng thông tin tool trả về, tối đa 3 câu ngắn, không markdown hay emoji vì câu trả lời được đọc thành tiếng.
- Khi tool trả `found=false`, bot nói "Xin lỗi, mình chưa có thông tin này trong tài liệu." rồi gợi ý hỏi chủ đề khác.
- `AGENT_PERSONA` bổ sung: chỉ trả lời về ký túc xá dựa trên tài liệu, không nói "đợi một chút" hay "để mình kiểm tra",
  tài liệu không có thì từ chối ngay. Thêm dòng này sau khi ở phiên đầu bot nói "đợi một chút, mình sẽ kiểm tra giá vàng"
  rồi mới từ chối.
- Thêm mục "Trợ lý này là ai và giúp được gì?" vào KB, vì ở phiên đầu bot không biết tự giới thiệu.
- Câu ngoài phạm vi thường được LLM từ chối thẳng mà không gọi tool (giá vàng, thời tiết): vẫn đúng hành vi mong muốn.
- Log và transcript chỉ ghi text từng lượt; không ghi audio, không ghi API key. `.env` không được commit.

## 4. Thí nghiệm tuning

Mỗi cấu hình hỏi cùng 6 câu bằng giọng nói, dùng tai nghe: mở cửa, phí một tháng, bị cháy gọi số nào,
nuôi mèo, giá vàng (ngoài phạm vi), bạn tên gì. Số liệu đọc từ log Pipecat (`enable_metrics=True`).

Hai cách đo:

- **Latency end-to-end** = từ mốc `End of Turn result` (người dùng nói xong) đến `Bot started speaking`.
  Chỉ đo được ở cấu hình 0, vì log của cấu hình 1 và 2 không có mốc phía người dùng (xem ghi chú dưới bảng).
- **Latency sau STT** = từ lúc LLM bắt đầu xử lý (thời điểm log TTFB của LLM trừ đi giá trị TTFB) đến
  `Bot started speaking`, gồm LLM lượt 1, tool, LLM lượt 2 và TTS. Đo được ở cả ba cấu hình nên dùng để so sánh.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`, chỉ đổi tên, persona, KB) | 3,57 end-to-end · 2,70 sau STT | 0 | 6/6 | STT TTFB 0,96 đến 1,72 s; LLM chạy 2 lượt khi gọi tool |
| 1 | `STT_MODEL=gpt-4o-mini-transcribe` | 2,53 sau STT | 0 | 6/6 | Trả lời đúng hết nhưng log không có STT TTFB và transcript không ghi câu hỏi, nên không đo được end-to-end |
| 2 | `LLM_MODEL=gpt-4o-mini` (STT trả về như 0) | 2,63 sau STT | 0 | 6/6 | Không nhanh hơn baseline; câu trả lời dài hơn một chút |
| 3 | `LLM_MODEL=gpt-4.1-nano` | không đo được | — | 0/6 | Model đã bị OpenAI ngừng: mọi lượt gọi LLM lỗi 404, bot im lặng |

Latency sau STT theo từng câu (giây):

| Câu | #0 gpt-4.1-mini | #1 STT mini | #2 gpt-4o-mini | Gọi tool? |
| --- | ---: | ---: | ---: | --- |
| Mở cửa lúc mấy giờ | 3,75 | 3,79 | 3,54 | có |
| Phí một tháng | 3,13 | 2,82 | 3,58 | có |
| Bị cháy gọi số nào | 2,80 | 2,56 | 2,93 | có |
| Nuôi mèo | 2,80 | 2,36 | 2,55 | có |
| Giá vàng | 1,34 | 2,00 | 1,35 | không |
| Bạn tên gì | 2,38 | 1,65 | 1,84 | không |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#7e57c2"}}}}%%
xychart-beta
    title "Latency sau STT trung bình theo cấu hình (s)"
    x-axis ["#0 baseline (chốt)", "#1 STT mini", "#2 gpt-4o-mini"]
    y-axis "giây" 0 --> 3
    bar [2.70, 2.53, 2.63]
```

Latency end-to-end của baseline theo câu: 4,85 · 4,13 · 3,49 · 3,84 · 2,27 · 2,85 s.

Ghi chú đo lường: từ lúc bắt đầu cấu hình 1, log không còn dòng `User started speaking`, `End of Turn`,
`Transcription` và transcript không ghi lượt `user`, kể cả khi đã trả STT về như baseline ở cấu hình 2.
Chưa xác định được nguyên nhân; không phải do model STT.

**Kết luận và trade-off:** ba cấu hình chênh nhau dưới 0,2 s, nhỏ hơn mức dao động giữa các câu, nên đổi model
STT hay LLM nhỏ hơn không cải thiện rõ. Khâu làm chậm thật là việc LLM chạy hai lượt khi gọi tool: câu có tool
mất 2,4 đến 3,8 s sau STT, câu không gọi tool 1,3 đến 2,4 s. Cộng STT khoảng 1 s nữa thì baseline mất khoảng 3,6 s,
còn xa mục tiêu dưới 1 s. Chốt **cấu hình 0** vì là cấu hình duy nhất đo được trọn vẹn và chất lượng tương đương.
Hướng cải thiện tiếp: STT streaming, LLM trả lời trực tiếp từ ngữ cảnh KB nhỏ thay vì gọi tool, hoặc dùng
speech-to-speech realtime.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| ❓ Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý hỏi về ký túc xá | ✅ Giá vàng, thời tiết bị từ chối ở mọi cấu hình; eval offline 4/4 câu ngoài phạm vi trả về không tìm thấy |
| 🔇 STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | ✅ Phiên đầu STT nghe "Mai tena dehi", bot hỏi lại cho rõ |
| ✋ Người dùng ngắt lời | Bot dừng nói ngay, nghe và trả lời câu mới (`ALLOW_INTERRUPTIONS=true`) | ✅ Kiểm tra trong video demo |
| 🔑 Provider lỗi 401/429/timeout | Báo lỗi rõ thay vì im lặng | ⚠️ Một phần: model `gpt-4.1-nano` trả 404, log ghi ERROR nhưng bot im lặng với người dùng. Cách phòng: chạy `voice-agent check --online` và một lệnh gọi thử model trước khi demo |
| 💤 Người dùng im lặng lâu | Bot chờ, không tự nói | ✅ Giữa các câu hỏi bot không tự lên tiếng |
| 🔉 Tiếng ồn, tiếng loa lọt vào mic | Không coi là câu hỏi | ⚠️ Một phần: phiên đầu không đeo tai nghe, STT nhận nhiều câu tiếng nước ngoài từ tiếng ồn; dùng tai nghe thì hết |

## 6. Reproducibility

- Windows, PowerShell, Python 3.13.2, `pipecat-ai` 1.18.0, server chạy local, client Chrome ẩn danh tại
  `http://localhost:7860/client/`, có tai nghe.
- Cài đặt: `python -m venv .venv`, `.\.venv\Scripts\Activate.ps1`, `pip install -e ".[dev]"`, sao chép `.env.example` thành `.env` và điền key.
- Kiểm tra: `voice-agent check --online`, `voice-agent eval` (100%, 21/21).
- Chạy và ghi log để đo latency:
  `$env:PYTHONUTF8="1"; $env:PYTHONIOENCODING="utf-8"; voice-agent run 2>&1 | Tee-Object -FilePath logs\run-A.log`
- Cấu hình chốt: `.env.example` với `LLM_MODEL=gpt-4.1-mini`, `STT_MODEL=gpt-4o-transcribe`, `VAD_STOP_SECS=0.2`,
  cùng `AGENT_NAME`, `AGENT_PERSONA`, `AGENT_GREETING`, `TTS_INSTRUCTIONS` cho ký túc xá.
