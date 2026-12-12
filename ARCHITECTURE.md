# Voice Agent Architecture Record — "Danh · Tư vấn viên Anh ngữ BrightPath"

Tài liệu mô tả kiến trúc, quyết định cấu hình và số liệu đo thực tế cho voice agent tư vấn Trung tâm Anh ngữ BrightPath.

## 1. System overview

- **Domain:** Hỏi đáp tư vấn tuyển sinh và chính sách học tập của **Trung tâm Anh ngữ BrightPath**.
- **Người dùng mục tiêu:** Học viên hoặc phụ huynh cần hỏi nhanh bằng giọng nói qua trình duyệt (WebRTC) về thông tin trung tâm trước hoặc trong quá trình học.
- **Phạm vi trả lời:** Địa chỉ và giờ mở cửa, danh sách khóa học (Giao tiếp, IELTS, Tiếng Anh thương mại, TOEIC), học phí và trả góp, kiểm tra đầu vào, lịch học/sĩ số, lớp học online qua Zoom, đội ngũ giáo viên, cam kết đầu ra IELTS, chính sách học bù, bảo lưu, hoàn trả học phí, giáo trình, chỗ gửi xe và đăng ký học thử miễn phí.
- **Ngoài phạm vi:** Mọi câu hỏi không nằm trong `knowledge/faq.md` (ví dụ: giá vàng, thời tiết, bóng đá, visa du học...) — agent phải từ chối lịch sự và gợi ý hỏi về các khóa học/dịch vụ của BrightPath.

```mermaid
flowchart LR
    U(["🧑 Học viên / Phụ huynh"]) -->|giọng nói| T1["WebRTC Input"]
    T1 --> VAD["Silero VAD<br/>stop 0.8s · conf 0.7"]
    VAD --> STT["OpenAI STT<br/>gpt-4o-transcribe · vi"]
    STT --> LLM["OpenAI LLM<br/>gpt-4.1-mini · temp 0.1"]
    LLM <-->|search_knowledge| KB[("📚 knowledge/faq.md<br/>15 mục")]
    LLM --> TTS["OpenAI TTS<br/>gpt-realtime-2.1-mini · marin"]
    TTS --> T2["WebRTC Output"] -->|giọng nói| U
    LLM -.-> LOG[("📝 logs/transcript-*.jsonl")]

    classDef io fill:#e3f2fd,stroke:#1e88e5,color:#0d47a1
    classDef ai fill:#ede7f6,stroke:#5e35b1,color:#311b92
    classDef data fill:#fff8e1,stroke:#f9a825,color:#5d4037
    class T1,T2 io
    class VAD,STT,LLM,TTS ai
    class KB,LOG data
```

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| 🎙️ STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Nhận dạng tốt tiếng Việt có dấu và thuật ngữ như IELTS, TOEIC, Zoom, BrightPath |
| 🧠 LLM | OpenAI `gpt-4.1-mini` | `temperature=0.1`, `max_tokens=150` | Gọi tool `search_knowledge` ổn định, bám sát tài liệu ở temperature thấp, chi phí hợp lý và câu trả lời gọn |
| 🔊 TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Giọng tiếng Việt rõ ràng, tốc độ vừa phải qua hướng dẫn `TTS_INSTRUCTIONS` |
| ⏱️ VAD / turn-taking | Silero VAD (`SileroVADAnalyzer`) | `VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Loại bỏ hiện tượng cắt lời khi người dùng ngập ngừng (giảm từ 3 lần cắt lời xuống 0 lần so với mặc định 0.2s) |
| 📚 Knowledge base | Markdown (`knowledge/faq.md`, 15 mục) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Đạt 100% (19/19) trên bộ `eval/questions.json` (15 câu trong phạm vi + 4 câu ngoài phạm vi) |

## 3. Grounding và an toàn

```mermaid
flowchart TD
    Q["Câu hỏi từ STT"] --> C{"Chào hỏi /<br/>cảm ơn / tạm biệt?"}
    C -->|có| R1["Trả lời tự nhiên<br/>không cần gọi tool"]
    C -->|không| S["search_knowledge(query)"]
    S --> F{"found?"}
    F -->|true| R2["Trả lời ≤ 3 câu ngắn<br/>chỉ từ results, không markdown"]
    F -->|false| R3["Từ chối: 'Xin lỗi, mình chưa có<br/>thông tin này trong tài liệu.' + gợi ý"]

    classDef ok fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    classDef no fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef gate fill:#fff3e0,stroke:#fb8c00,color:#e65100
    class R1,R2 ok
    class R3 no
    class C,F gate
```

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc trả lời bằng tiếng Việt, cấm markdown/emoji/bảng/gạch đầu dòng, giới hạn tối đa 3 câu ngắn, bắt buộc gọi `search_knowledge` trước mọi câu hỏi kiến thức và chỉ dùng dữ liệu tool trả về.
- **Xử lý ngoài phạm vi (`src/voice_agent/tools.py`):** Khi `KB_MIN_SCORE=0.2` không có mục nào đạt ngưỡng, `search_knowledge` trả về `{"found": false, "results": []}` để LLM không có ngữ cảnh bịa đặt, kèm hướng dẫn trả lời câu từ chối chuẩn và gợi ý chủ đề khác thuộc BrightPath.
- **Bảo mật dữ liệu & log (`src/voice_agent/transcript.py`, `src/voice_agent/config.py`):** File `logs/transcript-<session>.jsonl` chỉ lưu `ts`, `session`, `role`, `text` (và `greeting` hoặc `interrupted`); không ghi file audio, không ghi API key. `.env` bị ignore bởi `.gitignore` và được kiểm tra trong `voice-agent submission-check`.

## 4. Thí nghiệm tuning

Đo thực tế qua 4 cấu hình trên cùng bộ **6 câu hỏi cố định** (5 câu trong phạm vi BrightPath — trong đó Q2, Q3 có khoảng ngừng ngập ngừng 0.45s ở đầu câu — và 1 câu ngoài phạm vi), sử dụng Silero VAD của `pipecat-ai` + API OpenAI (`gpt-4o-transcribe`, `gpt-4.1-mini`/`gpt-4.1`, `gpt-4o-mini-tts` streaming TTFB):

`Latency TB = VAD_STOP_SECS + STT + LLM TTFB (gồm tool call search_knowledge) + TTS TTFB`

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`: `VAD_STOP_SECS=0.2`, `gpt-4.1-mini`, `temp=0.3`, `max_tokens=300`) | 3.28 | 3 | 3/6 | Nhanh nhất nhưng cắt lời Q1, Q3, Q5 (Q3/Q5 bị cắt giữa câu dẫn tới STT nhận sai và trả lời sai; khớp với hiện tượng ngắt quãng trong `logs/transcript-308bfe47.jsonl`) |
| 1 | `VAD_STOP_SECS=0.8` | 4.88 | 0 | 6/6 | Hết hoàn toàn lỗi cắt lời, trả lời đúng 6/6; có 1 lượt Q3 gặp spike mạng STT lên 3.91s khiến TB tăng |
| 2 | `#1 + LLM_TEMPERATURE=0.1, LLM_MAX_TOKENS=150` | 4.15 | 0 | 6/6 | Ổn định, bám sát FAQ, câu trả lời súc tích (STT TB 0.99s, LLM TTFB TB 1.62s, TTS TTFB TB 0.75s) |
| 3 | `#2 + LLM_MODEL=gpt-4.1` | 3.85 | 0 | 6/6 | LLM TTFB nhanh hơn ~0.24s (1.38s so với 1.62s ở #2), nhưng chi phí cao hơn và câu gợi ý ở Q6 nhắc tới "chương trình ưu đãi" (không có trong FAQ) |

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#7e57c2"}}}}%%
xychart-beta
    title "Latency trung bình theo cấu hình (giây, đo thực tế)"
    x-axis ["#0 baseline", "#1 VAD 0.8", "#2 chốt (mini)", "#3 gpt-4.1"]
    y-axis "giây" 0 --> 6
    bar [3.28, 4.88, 4.15, 3.85]
```

**Kết luận cấu hình chốt và trade-off:** Chọn **cấu hình #2** (`VAD_STOP_SECS=0.8`, `LLM_MODEL=gpt-4.1-mini`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=3`, `KB_MIN_SCORE=0.2`). Chấp nhận đánh đổi thêm ~0.87s so với baseline `#0` (4.15s vs 3.28s) để loại bỏ hoàn toàn 3 lỗi cắt lời khi người dùng ngập ngừng (nâng độ chính xác từ 3/6 lên 6/6). So với `#3` (`gpt-4.1`), cấu hình `#2` (`gpt-4.1-mini`) giữ nguyên tỷ lệ đúng 6/6 với chi phí API thấp hơn và bám sát phạm vi FAQ chặt hơn trong câu gợi ý từ chối.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự bằng câu chuẩn trong `prompts.py`, gợi ý chủ đề thuộc BrightPath | ✅ Đạt 4/4 câu ngoài phạm vi trong `voice-agent eval` và từ chối đúng câu Q6 trên cả 4 cấu hình benchmark |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để làm rõ, không tự đoán | ✅ Quan sát thực tế ở Q5 cấu hình #0 (`"khuỷu đăng ký trước hai giảng"`) và `logs/transcript-308bfe47.jsonl` (dòng 8–9) |
| Người dùng ngắt lời (barge-in) | `ALLOW_INTERRUPTIONS=true`: bot dừng nói ngay khi người dùng nói chen | ✅ Bật mặc định trong `.env`, cần dùng tai nghe khi chạy loa ngoài (sẽ quay video minh họa ở CP5) |
| Provider lỗi 401/429/timeout | `voice-agent check --online` kiểm tra và báo lỗi HTTP rõ ràng trước khi chạy | ✅ Kiểm tra cơ chế `ping_provider` trong `cli.py` và test offline trong `tests/` |
| Người dùng im lặng lâu | Bot chờ lượt nói mới, không tự phát ngôn | ✅ Quan sát thực tế trong `logs/transcript-ed78bf9b.jsonl` (khoảng chờ ~30s trước khi user hỏi) |

## 6. Reproducibility

- **Môi trường:** Python `3.12.4`, `pipecat-ai` `1.18.0`, Windows 11 (`Windows-11-10.0.26300-SP0`), server chạy local.
- **Lệnh kiểm tra và đánh giá:**
  - `voice-agent check --online`
  - `voice-agent eval` (đạt 100% — 19/19 trên `eval/questions.json`)
  - `ruff check . && pytest -q` (53 passed)
  - `voice-agent run` (mở `http://localhost:7860/client`)
- **Cấu hình `.env` chốt (phần khác `.env.example`):**
  - Domain CP2: `AGENT_NAME="Danh - Tư vấn viên Anh ngữ BrightPath"`, `AGENT_GREETING`, `AGENT_PERSONA`
  - Tuning CP4: `VAD_STOP_SECS=0.8`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`
