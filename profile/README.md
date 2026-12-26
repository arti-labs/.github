<div align="center">

  <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/logo.png" width="96" alt="Arti Labs" />

  <h1>Arti Labs</h1>

  <h3>Nơi trí tuệ gặp gỡ sáng tạo.</h3>

  <p>Trí tuệ · Sáng tạo · Sản xuất · Phát hành</p>

</div>

---

## Về Arti Labs

Arti Labs xây dựng một hệ sinh thái độc lập gồm trí tuệ
nhân tạo, tạo media, sản xuất và phát hành nội dung.

Sứ mệnh của chúng tôi là làm ra những hệ thống AI mạnh,
dễ mở rộng và tự vận hành, để người dùng toàn quyền kiểm
soát trí tuệ, hạ tầng và dữ liệu của mình.

## Hệ sinh thái

<table>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/brain.png" width="32" alt="Arti AI" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-ai">Arti AI</a>
      </strong>
      <br/>
      <strong>Nền tảng AI tự vận hành</strong>
      <br/>
      Máy chủ AI chạy bằng mô hình trên hạ tầng của mình:
      trò chuyện, suy luận, nghiên cứu, kiến thức, bộ nhớ và
      tác tử; sáng tác nhạc, viết truyện và kịch bản, tạo ảnh,
      video, giọng nói và cảnh 3D. Có API tương thích OpenAI,
      dùng qua Arti Studio.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/cpu.png" width="32" alt="Arti Comfy" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-comfy">Arti Comfy</a>
      </strong>
      <br/>
      <strong>Hạ tầng tạo media</strong>
      <br/>
      Hạ tầng GPU độc lập chạy ComfyUI để tạo hình ảnh,
      video kèm âm thanh.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/clapperboard.png" width="32" alt="Arti Studio" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-studio">Arti Studio</a>
      </strong>
      <br/>
      <strong>Ứng dụng sản xuất nội dung</strong>
      <br/>
      App desktop cho Windows, giao diện chính thức của Arti AI:
      đi từ ý tưởng tới bài hát, video ca nhạc, video lời,
      phim ngắn, lồng tiếng và cảnh nền động Ambient 3D, cùng
      trò chuyện, nghiên cứu và quản trị hệ thống.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/radio.png" width="32" alt="Livestream" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/livestream">Livestream</a>
      </strong>
      <br/>
      <strong>Hệ thống phát trực tiếp 24/7</strong>
      <br/>
      Phát video có sẵn thành buổi trực tiếp liên tục lên
      YouTube, TikTok hoặc địa chỉ RTMP bất kỳ.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/languages.png" width="32" alt="Arti YT Audio" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/arti-yt-audio">Arti YT Audio</a>
      </strong>
      <br/>
      <strong>Tiện ích Chrome cho YouTube Studio</strong>
      <br/>
      Tự thêm bản âm thanh nhiều ngôn ngữ cho video,
      làm hàng loạt theo danh sách.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/globe.png" width="32" alt="Web WBM Entertainment" />
    </td>
    <td>
      <strong>
        <a href="https://github.com/arti-labs/web">Web WBM Entertainment</a>
      </strong>
      <br/>
      <strong>Website công ty</strong>
      <br/>
      Trang <a href="https://wbmentertainment.com">wbmentertainment.com</a>
      và khu quản trị nội dung.
    </td>
  </tr>
</table>

## Kiến trúc

```mermaid
flowchart TD
    USER["Người dùng"]
    APPS["Ứng dụng bên ngoài"]
    STUDIO["Arti Studio"]
    AI["Arti AI"]
    COMFY["Arti Comfy"]
    LLM["Mô hình chữ, nhạc, giọng nói"]
    LOCAL["ChatGPT, Claude, Gemini"]
    MEDIA["Mô hình ảnh, video"]
    LIVE["Livestream"]
    AUDIO["Arti YT Audio"]
    PLATFORMS["YouTube, TikTok"]

    USER --> STUDIO
    USER --> LIVE
    USER --> AUDIO
    STUDIO -->|API| AI
    APPS -->|API tương thích OpenAI| AI
    AI --> LLM
    STUDIO -.->|Viết chữ, tùy chọn| LOCAL
    AI -->|Tạo ảnh, video| COMFY
    COMFY --> MEDIA
    LIVE -->|Phát trực tiếp| PLATFORMS
    AUDIO -->|Thêm bản âm thanh| PLATFORMS

    classDef ai fill:#8B5CF6,stroke:#7C3AED,color:#FFFFFF
    classDef comfy fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef studio fill:#16A34A,stroke:#15803D,color:#FFFFFF
    classDef live fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef audio fill:#DC2626,stroke:#B91C1C,color:#FFFFFF

    class AI ai
    class COMFY comfy
    class STUDIO studio
    class LIVE live
    class AUDIO audio
```

Arti AI là máy chủ, không có giao diện web riêng; người dùng
làm việc trên Arti Studio, app gọi Arti AI qua API. Khi cần
tạo ảnh và video, Arti AI gọi máy chủ ComfyUI như Arti Comfy.

Riêng việc viết chữ (sáng tác lời, truyện, kịch bản, trò
chuyện), Arti Studio có thể dùng ChatGPT, Claude hoặc Gemini
ngay trên máy người dùng nếu họ chọn.

Livestream, Arti YT Audio và Web WBM Entertainment là các
hệ thống độc lập, chạy riêng và không phụ thuộc Arti AI.

## Nguyên tắc

- Ưu tiên chạy trên hạ tầng của mình.
- Riêng tư và làm chủ dữ liệu.
- Mỗi hệ thống độc lập, triển khai riêng.
- Kết nối với nhau qua API.
- Không phụ thuộc vào một mô hình AI cụ thể.
- Kiến trúc dễ mở rộng.
- Đánh giá và cải tiến liên tục.
- Tự động hóa nhưng con người giữ quyền quyết định.

## Định hướng phát triển

1. Xây Arti AI thành nền tảng AI đa dụng tự vận hành.
2. Nâng cao trí tuệ, suy luận, tri thức và bộ nhớ.
3. Phát triển các năng lực sáng tạo chuyên biệt.
4. Hoàn thiện hạ tầng tạo media độc lập.
5. Gắn kết quy trình sản xuất thông minh qua Arti Studio.
6. Tự động hóa khâu phát hành nội dung lên các nền tảng.

## Tình trạng dự án

Hệ sinh thái Arti Labs đang được phát triển.

Một số năng lực mô tả ở đây là định hướng sản phẩm,
chưa hoàn thiện hết.

---

<div align="center">

  <img src="https://raw.githubusercontent.com/arti-labs/.github/main/profile/assets/logo.png" width="40" alt="Arti Labs" />

  <p><strong>Sinh ra để sáng tạo. Vận hành bằng trí tuệ.</strong></p>

</div>
