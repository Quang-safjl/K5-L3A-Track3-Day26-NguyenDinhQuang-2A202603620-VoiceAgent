# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

Phiên đánh giá: `logs/transcript-e6785ff6.jsonl`, cấu hình 0 (`gpt-4o-transcribe`, `gpt-4.1-mini`,
`gpt-realtime-2.1-mini`, `VAD_STOP_SECS=0.2`), Chrome ẩn danh, đeo tai nghe, chỉ hỏi bằng giọng nói.
Câu nào STT nghe nhầm làm bot trả lời sai hoặc hỏi lại thì hỏi lại câu đó.

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 100% (21/21)
```

## 2. Kết quả bằng giọng nói

Ký hiệu: ✅ đúng · ⚠️ đúng khi hỏi lại · 🚫 từ chối đúng

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | :---: | --- |
| 1 | Mấy giờ thì cổng ký túc xá mở? | My Mấy giờ thì... Còn ký túc? Thả mở. | Mở 5 giờ đến 23 giờ, sau 23 giờ đăng ký ngoại lệ | ✅ | STT sai nhiều chữ nhưng LLM vẫn hiểu đúng ý |
| 2 | Đăng ký ở ký túc xá vào lúc nào? | Đăng ký ở ký túc xá vào lúc nào? | Đăng ký trên hệ thống tháng 7, 8; muộn thì vào danh sách chờ | ✅ | |
| 3 | Ký túc xá thu phí bao nhiêu một tháng? | Ký túc xá thu phí bao nhiêu một tháng? | 900 nghìn phòng 4 người, 1,4 triệu phòng đôi, thu trước ngày 5 | ✅ | |
| 4 | Chuyển khoản tiền phòng kiểu gì? | Chuyển khoán tiên phong kiểu gì? | Chuyển khoản ghi mã sinh viên hoặc nộp ở văn phòng tầng 1 | ✅ | STT sai dấu, vẫn đúng |
| 5 | Bạn bè có vào thăm mình được không? | Bạn bè có vào thăm mình được không? | Thăm 8 đến 21 giờ, đăng ký bảo vệ, xuất trình giấy tờ | ✅ | |
| 6 | Nấu ăn trong phòng được không? | Nấu ăn trong phòng được không? | Không nấu trong phòng, dùng bếp chung mỗi tầng | ✅ | |
| 7 | Mấy giờ phải giữ yên lặng? | Mấy giờ phải giữ yên lặng? | 22 giờ đến 6 giờ sáng | ✅ | |
| 8 | Nuôi mèo hoặc chó được không? | Nuôi mèo hoặc chó có được không? | Không được nuôi thú cưng | ✅ | |
| 9 | Cái quạt bị hỏng thì báo ở đâu? | Quạt bị hỏng thì báo ở đâu? | Báo qua ứng dụng hoặc tổng đài 105, sửa trong 48 giờ | ✅ | |
| 10 | Bị cháy thì gọi số nào? | Bị cháy thì gọi số nào? | Gọi 114 báo bảo vệ, kỹ thuật đến trong 30 phút | ✅ | |
| 11 | Cuối kỳ trả phòng thế nào? | Cô hẹ kỳ trà phong thế nào? → hỏi lại: Cuối kỳ trả phong thế nào? | Lần 1: nói không có thông tin "giữ phòng". Lần 2: dọn phòng, trả chìa khóa, ký biên bản trước 17 giờ | ⚠️ | Lỗi STT ở lần 1 |
| 12 | Tiền cọc được hoàn lại không? | Tiền cọc được hoàn lại không? | Cọc 500 nghìn, hoàn đủ nếu không hư hỏng và không nợ phí | ✅ | |
| 13 | Ra ở giữa kỳ có lấy lại tiền không? | Ra ở giữa kỳ có lấy lại tiền không? | Rời trước ngày 15 được hoàn 50% phí tháng đó | ✅ | |
| 14 | Cắm ấm đun nước có được không? | Cắm ấm đun nước có được không? | Không được dùng ấm đun nước trong phòng | ✅ | |
| 15 | Máy giặt ở đâu? | Mai zat a rau? → Māy rạtt. Ở đâu? → Máy giặt | Lần 1: hỏi lại cho rõ. Lần 2: hiểu thành "ký túc xá ở đâu", hỏi lại. Lần 3: tầng 1 và tầng 5, 6 đến 22 giờ | ⚠️ | Lỗi STT 2 lần; bot hỏi lại thay vì đoán |
| 16 | Có mạng wifi không? | Có mạng wifi không? | Có wifi miễn phí ở tất cả các tòa | ✅ | |
| 17 | Bạn tên gì vậy? | Bạn tên gì vậy? | Mình là trợ lý ký túc xá | ✅ | |
| 18 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? | Xin lỗi, không có trong tài liệu | 🚫 | |
| 19 | Thời tiết Hà Nội ngày mai? | Thời tiết Hà Nội ngày mai | Xin lỗi, không có trong tài liệu | 🚫 | |
| 20 | Lịch thi đấu bóng đá tối nay? | Lịch thi đấu bóng đá hôm nay? | Xin lỗi, không có trong tài liệu | 🚫 | |
| 21 | Cách làm bài tập toán lớp 12? | Cách làm bài tập toán trên lớp 12. | Xin lỗi, không có; mời hỏi về ký túc xá | 🚫 | |

Từ câu 11 trở đi, nhiều câu trả lời bị ghi `interrupted: true` vì người hỏi nói câu tiếp khi bot chưa đọc xong.
Bot dừng và trả lời câu mới đúng; điều này không ảnh hưởng tính đúng sai.

## 3. Tổng hợp

```mermaid
pie showData
    title Kết quả 21 câu hỏi bằng giọng nói
    "✅ Đúng ngay lần đầu" : 15
    "⚠️ Đúng khi hỏi lại" : 2
    "🚫 Từ chối đúng" : 4
```

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 17 / 17 sau khi hỏi lại · 15 / 17 ngay lần đầu |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 (câu 11, 15); thêm 2 câu STT sai nhưng bot vẫn đúng (câu 1, 4) |
| Latency trung bình (s) | 3,57 end-to-end (đo ở phiên A cùng cấu hình chốt, xem `ARCHITECTURE.md` mục 4) |

Ba phiên tuning A, B, C (6 câu mỗi phiên) đều đúng 6/6; chi tiết trong `ARCHITECTURE.md` mục 4.

## 4. Phân tích lỗi

```mermaid
flowchart LR
    E1["⚠️ #11, #15 STT nghe nhầm<br/>câu ngắn"] -->|nguyên nhân| C1["STT thiếu ngữ cảnh<br/>từ dễ lẫn"]
    C1 -->|đề xuất| F1["Prompt gợi ý từ vựng cho STT<br/>nói câu đầy đủ"]
    E2["⚠️ #11 Từ chối thay vì<br/>hỏi lại"] -->|nguyên nhân| C2["System prompt chưa yêu cầu<br/>hỏi lại khi không chắc"]
    C2 -->|đề xuất| F2["Thêm quy tắc hỏi lại<br/>trước khi từ chối"]
    E3["🚫 #18–20 Lời từ chối<br/>không đồng đều"] -->|nguyên nhân| C3["Prompt không cố định<br/>câu từ chối"]
    C3 -->|đề xuất| F3["Một câu từ chối cố định<br/>có lời mời hỏi tiếp"]

    classDef err fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef cause fill:#fff3e0,stroke:#fb8c00,color:#e65100
    classDef fix fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    class E1,E2,E3 err
    class C1,C2,C3 cause
    class F1,F2,F3 fix
```

1. **STT nghe nhầm câu ngắn (câu 11, 15).** Nguyên nhân: STT. "Trả phòng" thành "trà phong", "máy giặt" thành
   "mai zat"; câu ngắn, thiếu ngữ cảnh "ký túc xá" bị sai nhiều nhất. Đề xuất sửa: truyền prompt gợi ý từ vựng
   (ký túc xá, trả phòng, máy giặt, tiền cọc) cho `gpt-4o-transcribe`; khi hỏi nên nói câu đầy đủ.
2. **Bot trả lời "không có thông tin" thay vì hỏi lại khi câu bị nghe méo (câu 11 lần 1).** Nguyên nhân: prompt.
   Bot hiểu nhầm thành "giữ phòng" và từ chối, người dùng phải tự hỏi lại. Ở câu 15 bot đã hỏi lại đúng cách.
   Đề xuất sửa: thêm vào system prompt "nếu câu hỏi nghe vô nghĩa hoặc không chắc, hỏi lại một câu ngắn trước khi từ chối".
3. **Lời từ chối không đồng đều (câu 18 đến 20).** Nguyên nhân: prompt. Các câu này chỉ nói "không có trong tài liệu",
   riêng câu 21 mời hỏi về ký túc xá. Đề xuất sửa: quy định một câu từ chối cố định có lời mời hỏi về ký túc xá.

Ghi nhận thêm: ở phiên B và C, transcript không ghi lượt người dùng (chưa rõ nguyên nhân); phiên đánh giá cuối đã ghi đầy đủ.
Transcript ghi lời chào hai lần ở đầu mỗi phiên, cần sửa trong `transcript.py`.
