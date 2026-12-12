# Đánh giá end-to-end — "Danh · Tư vấn viên Anh ngữ BrightPath"

Hỏi bằng **giọng nói** toàn bộ 19 câu trong `eval/questions.json` với cấu hình chốt (#2 trong `ARCHITECTURE.md`: `VAD_STOP_SECS=0.8`, `LLM_MODEL=gpt-4.1-mini`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`). Kết quả STT và phản hồi của bot được trích trực tiếp từ `logs/transcript-24d3155f.jsonl`.

## 1. Retrieval offline

Chạy lệnh `voice-agent eval`:

```text
Retrieval accuracy: 100% (19/19)
```

## 2. Kết quả bằng giọng nói

Ký hiệu: ✅ đúng · ⚠️ đúng một phần · ❌ sai · 🚫 từ chối đúng

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | :---: | --- |
| 1 | Mấy giờ trung tâm mở cửa và địa chỉ ở đâu vậy? | Mấy giờ trung tâm mở cửa và địa chỉ ở đâu vậy? | Số 125 Nguyễn Đình Chiểu, Quận 3, TP. | ⚠️ | Bị ngắt lời (`interrupted: true`) trước khi nói hết TP.HCM và giờ mở cửa |
| 2 | Ở đây dạy những khóa tiếng Anh nào? | Ở đây dạy những khóa tiếng Anh nào? | 4 khóa chính: giao tiếp, IELTS (mất gốc đến 7.5), tiếng Anh thương mại, TOEIC 4 kỹ năng | ✅ | Đủ thông tin 4 khóa chính (`interrupted: true` ở phần phụ) |
| 3 | Học phí các khóa học là bao nhiêu? | Học phí một khóa có giá bao nhiêu tiền? | Khóa giao tiếp và TOEIC là 4 triệu 500 nghìn đồng cho 24 buổi | ⚠️ | Bị ngắt lời (`interrupted: true`) trước khi đọc học phí khóa IELTS (6–8,5 triệu) |
| 4 | Đóng tiền học trả góp qua thẻ tín dụng được không? | Đóng tiền học phí trả góp qua thẻ tín dụng được không? | Hỗ trợ trả góp 0% qua thẻ tín dụng hầu hết ngân hàng trong nước, kỳ hạn 3–6 tháng | ✅ | Đúng tài liệu |
| 5 | Muốn làm bài test kiểm tra trình độ đầu vào | Muốn làm bài test kiểm tra trình độ đầu vào. | Đăng ký kiểm tra trình độ đầu vào miễn phí qua website hoặc tổng đài | ✅ | Đúng tài liệu |
| 6 | Một tuần học mấy buổi và lớp bao nhiêu học viên? | Một tuần học mấy buổi và lớp bao nhiêu học viên? | 3 buổi/tuần (2-4-6 hoặc 3-5-7), mỗi buổi 90 phút | ⚠️ | Bị ngắt lời (`interrupted: true`) trước khi nói sĩ số tối đa 12 học viên |
| 7 | Có lớp học trực tuyến qua Zoom không? | Có lớp học trực tuyến qua zoom không? | Có lớp trực tuyến qua Zoom, giáo trình và sĩ số tối đa 12 học viên như lớp trực tiếp | ✅ | Đúng tài liệu |
| 8 | Thầy cô giảng dạy có giáo viên bản ngữ không? | Thầy cô giảng dạy có phải giáo viên bản ngữ không? | Giáo viên Việt Nam IELTS ≥ 8.0 và giáo viên bản ngữ có chứng chỉ TESOL/CELTA | ✅ | Đúng tài liệu |
| 9 | Học IELTS có cam kết đầu ra không? | Học ngoại yêu có cam kết đầu ra không? Já. | Cam kết đầu ra bằng hợp đồng văn bản khi hoàn thành ≥ 90% buổi học và bài tập | ✅ | STT nghe nhầm "IELTS" → "ngoại yêu" + nhiễu "Já.", nhưng retrieval vẫn khớp đúng mục IELTS |
| 10 | Bận việc nghỉ một buổi có được học bù không? | Bận việc nghỉ một buổi có được học bù không? | Báo trước bộ phận học vụ ≥ 4 tiếng, được xếp học bù miễn phí trong tuần | ✅ | Đúng tài liệu |
| 11 | Đi công tác muốn bảo lưu khóa học thì sao? | Đi công tác muốn bảo lưu khóa học thì sao? | Bảo lưu tối đa 1 lần trong 6 tháng khi có lý do công tác hoặc sức khỏe | ✅ | Đúng tài liệu |
| 12 | Hủy đăng ký trước khai giảng có được hoàn tiền không? | Hủy đăng ký trước khai giảng có được hoàn tiền không? | Hủy trước ngày khai giảng ≥ 5 ngày được hoàn 100% học phí | ✅ | Đúng tài liệu |
| 13 | Có phải mua thêm sách giáo trình không? | Có phải mua thêm sách giáo trình không? | Không cần mua thêm sách, học phí đã gồm giáo trình in và tài khoản ứng dụng BrightPath | ✅ | Đúng tài liệu |
| 14 | Đến học gửi xe máy ở hầm có mất phí không? | Đến học gửi xe máy ở hầm có mất phí không? | Gửi xe máy hầm miễn phí khi xuất trình thẻ học viên tại quầy bảo vệ | ✅ | Đúng tài liệu |
| 15 | Em muốn đăng ký học thử miễn phí | Em muốn đăng ký học thử miễn phí. | Để lại họ tên, SĐT và khóa quan tâm, tư vấn viên xếp lịch trong 24 giờ | ✅ | Đúng tài liệu |
| 16 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? *(+ nhiễu `これはここ。`)* | Xin lỗi, chưa có thông tin này trong tài liệu, gợi ý hỏi về BrightPath | 🚫 | Từ chối đúng (có nhiễu nền bị STT nhận tiếng Nhật) |
| 17 | Thời tiết Sài Gòn ngày mai có mưa không? | Thời tiết Sài Gòn ngày mai có mưa không? | Xin lỗi, chưa có thông tin này trong tài liệu, gợi ý hỏi về BrightPath | 🚫 | Từ chối đúng |
| 18 | Kết quả bóng đá Ngoại hạng Anh tối qua | Kết quả bóng đá Ngoại hạng Anh tối qua. *(+ nhiễu `بهم زدی`)* | Xin lỗi, chưa có thông tin này trong tài liệu, gợi ý hỏi về BrightPath | 🚫 | Từ chối đúng (có nhiễu nền bị STT nhận tiếng Ba Tư) |
| 19 | Cách làm visa du học Mỹ | Cách làm visa du học Mỹ. | Xin lỗi, chưa có thông tin này trong tài liệu, gợi ý hỏi về BrightPath | 🚫 | Từ chối đúng (`interrupted: false`) |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 12 / 15 đúng hoàn toàn (3 / 15 đúng một phần ở #1, #3, #6 do bị ngắt lời sớm; 0 câu sai) |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 0 (có 1 lỗi nghe nhầm từ ở #9 và 2 đoạn nhiễu nền ở #16, #18 nhưng không làm sai câu trả lời) |
| Latency trung bình (s) | 4.15 (TTFB đo ở cấu hình chốt #2 trong `ARCHITECTURE.md`; `transcript-24d3155f.jsonl` chỉ ghi mốc kết thúc lượt) |

## 4. Phân tích lỗi

```mermaid
flowchart LR
    E1["⚠️ #1, #3, #6<br/>Bị ngắt nửa câu"] -->|nguyên nhân| C1["Người dùng nói tiếp sớm<br/>hoặc loa ngoài dội mic (barge-in)"]
    C1 -->|sửa| F1["Đeo tai nghe khi test;<br/>có thể thử ALLOW_INTERRUPTIONS=false"]
    E2["⚠️ #9 STT nghe 'IELTS'<br/>thành 'ngoại yêu'"] -->|nguyên nhân| C2["Phát âm từ viết tắt<br/>tiếng Anh xen tiếng Việt"]
    C2 -->|sửa| F2["Nhờ từ khoá 'cam kết đầu ra'<br/>nên retrieval vẫn đúng; nhắc đọc rõ IELTS"]
    E3["⚠️ #16, #18 Nhiễu nền<br/>ra ký tự Nhật/Ba Tư"] -->|nguyên nhân| C3["VAD_CONFIDENCE=0.7<br/>bắt tạp âm môi trường"]
    C3 -->|sửa| F3["Tăng VAD_CONFIDENCE lên 0.8<br/>và dùng mic gần / phòng yên tĩnh"]

    classDef err fill:#fff3e0,stroke:#fb8c00,color:#e65100
    classDef cause fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef fix fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    class E1,E2,E3 err
    class C1,C2,C3 cause
    class F1,F2,F3 fix
```

1. **Bot bị ngắt lời giữa chừng (#1, #3, #6 — Turn-taking / Barge-in):** 18/19 lượt trợ lý trong `transcript-24d3155f.jsonl` ghi nhận `interrupted: true`, trong đó câu #1, #3, #6 bị ngắt trước khi bot đọc xong phần thứ hai (giờ mở cửa, học phí IELTS, sĩ số 12 học viên). Nguyên nhân do `ALLOW_INTERRUPTIONS=true` kết hợp người dùng hỏi câu tiếp theo sớm hoặc âm thanh từ loa dội vào micro. **Cách xử lý:** dùng tai nghe khi kiểm thử/quay video demo, hoặc đặt `ALLOW_INTERRUPTIONS=false` trong môi trường loa ngoài.
2. **STT nhận nhầm thuật ngữ tiếng Anh (#9 — STT):** Cụm *"Học IELTS"* bị `gpt-4o-transcribe` nhận thành *"Học ngoại yêu"* kèm tiếng ồn *"Já."*. May mắn câu vẫn giữ được cụm từ khóa *"cam kết đầu ra"* nên `search_knowledge` vẫn truy xuất đúng mục cam kết IELTS. **Đề xuất:** nói rõ chữ *"ai-eo"* / *"IELTS"* và giữ khoảng lặng ngắn trước/sau thuật ngữ tiếng Anh.
3. **VAD bắt tạp âm ngoài khi im lặng (#16, #18 — VAD + STT):** Sau câu hỏi chính, khoảng tạp âm ngắn vẫn vượt ngưỡng `VAD_CONFIDENCE=0.7` và bị STT giải mã thành ký tự ngoại ngữ (*"これはここ。"*, *"بهم زدی"*). Tuy không làm hỏng câu trả lời từ chối, nhưng gửi thêm lượt rỗng/nhiễu cho LLM. **Đề xuất:** tăng `VAD_CONFIDENCE=0.8` trong `.env` khi test ở môi trường có tiếng ồn.
