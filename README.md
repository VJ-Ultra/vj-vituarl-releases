<p align="center"><img src="https://vj-vituarl-home.phanhuy121096.workers.dev/logo.png" alt="VJ-Vituarl" width="128"></p>

# VJ-Vituarl – Tải về

Phần mềm Windows điều khiển âm thanh và màn hình trình chiếu cho sự kiện.

**[⬇ Tải bản mới nhất](https://github.com/VJ-Ultra/vj-vituarl-releases/releases/latest)** – chọn file `VJ-Vituarl-Setup-<phiên bản>.exe` trong mục *Assets*.

- Yêu cầu: Windows 10/11 64-bit.
- Bản miễn phí dùng không giới hạn thời gian. Mua Pro / Studio: xem trang chủ.
- Kích hoạt license: trong app chọn *Trợ giúp › Giấy phép…*, gửi **mã máy** cho bên bán, rồi dán khoá nhận được.
- Cập nhật: tải bản mới và cài đè lên bản cũ. Kịch bản, cài đặt và license được giữ nguyên.
- Kiểm tra file tải về: so mã SHA-256 của file với mã ghi trong ghi chú phát hành hoặc `latest.json`.

Repo này chỉ chứa file cài đặt và `latest.json`, không có mã nguồn.

## `latest.json`

Thông tin bản mới nhất, do script phát hành (`installer/publish.ps1` trong repo mã nguồn) cập nhật:

```json
{
  "version": "0.1.0",
  "release_date": "2026-12-01",
  "url": "https://github.com/VJ-Ultra/vj-vituarl-releases/releases/download/v0.1.0/VJ-Vituarl-Setup-0.1.0.exe",
  "sha256": "…",
  "notes": "…"
}
```

Khi chưa có bản phát hành nào, `version` là `null`.
