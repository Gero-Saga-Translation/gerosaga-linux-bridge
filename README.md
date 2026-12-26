# Gero Saga Linux Bridge

Bộ Bash script hỗ trợ cài và gỡ bản Việt hóa của nhóm **Gero Saga** cho **STEINS;GATE HD** (Steam App ID `412830`) trên Steam Deck và Linux desktop dùng Steam cài native.

## Cài đặt ban đầu (Setup)
1. Trên Steam Deck, chuyển sang **Desktop Mode**.
2. [Tải bản Việt hóa](#) và [release mới nhất của repo này](https://github.com/Gero-Saga-Translation/gerosaga-linux-bridge/releases).
3. Giải nén cả hai file vừa tải được trên.

## Cài bản Việt hóa

1. Cài **Protontricks** từ Discover. Trên Linux desktop, cài Protontricks từ trình quản lý gói hoặc Flathub. Giao diện bridge cần **Zenity** (mặc định đi kèm nếu đã cài Steam).
2. Trong Steam, cài bản tiếng Anh của **STEINS;GATE**, chọn Proton trong **Properties → Compatibility**, mở game một lần rồi thoát.
3. Giải nén bộ cài Gero Saga. Bảo đảm thư mục có chứa tệp `SGHD_VietPatch_Installer.exe` và 3 tệp dll.
4. Mở terminal tại thư mục Bridge và chạy `./gerosaga-linux-bridge`. Nếu trình quản lý tệp không giữ quyền thực thi, chạy `bash gerosaga-linux-bridge`.
5. Chọn **Cài bản Việt hóa** rồi chọn thư mục bộ cài đã giải nén. Kiểm tra đúng thư mục game trong màn hình cài đặt.
6. Khi bridge báo Proton đã được cấu hình, mở Steam và bấm **Play**.
Optional: Bridge đặt `winmm` riêng cho `Game.exe` trong prefix để game tự nạp bản vá. Với bản vá đã cài, dùng **Cấu hình Proton cho bản vá đã cài** để áp dụng bước này mà không phải cài lại.

## Gỡ bản Việt hóa

Thoát game, mở bridge và chọn **Gỡ bản Việt hóa**. Hoàn tất quá trình gỡ cài đặt của `UninstallGero.exe`. Bridge mở trình gỡ từ bản sao tạm và chờ màn hình đóng, rồi dọn giá trị `winmm` do chính nó thêm sau khi xác nhận các tệp bản vá đã được gỡ.

## Dùng terminal (CLI Mode)

```bash
./gerosaga-linux-bridge install '/đường dẫn/thư mục bộ cài'
./gerosaga-linux-bridge configure
./gerosaga-linux-bridge doctor
./gerosaga-linux-bridge uninstall
```

Bridge dùng Steam manifest để tìm game, kể cả khi Steam library nằm trên ổ khác. Với prefix mới, bridge điền đường dẫn vào thiết lập `LAST_GAME_PATH` mà bộ cài hiện tại đọc. Nếu bộ cài đã có `settings.json`, bridge để bộ cài dùng đường dẫn đã lưu và hiển thị đường dẫn Steam đã phát hiện để bạn đối chiếu. Với Protontricks Flatpak, quyền truy cập bộ cài, Steam library và prefix được cấp cho lần chạy đó.

Đặt `STEAM_DIR` nếu Steam nằm ở đường dẫn tùy chỉnh. Nếu bạn dùng `STEAM_COMPAT_DATA_PATH` riêng cho game trong Steam, truyền cùng giá trị khi chạy bridge. Log từng lần mở bộ cài hoặc trình gỡ nằm ở `~/.local/state/gerosaga-linux-bridge/` hoặc trong `$XDG_STATE_HOME` nếu có cấu hình.

Gero Saga Linux Bridge được phát triển dựa trên [Polyversal của Committee of Zero](https://github.com/CommitteeOfZero/polyversal-coz-linux-patcher)

[Xử lý sự cố](docs/troubleshooting.md)
