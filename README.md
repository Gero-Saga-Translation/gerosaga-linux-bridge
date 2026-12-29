# Gero Saga Linux Bridge

Bộ Bash script hỗ trợ cài và gỡ bản Việt hóa của nhóm **Gero Saga** cho **STEINS;GATE HD** (Steam App ID `412830`) trên Steam Deck và Linux desktop dùng Steam cài native.

## Cài đặt ban đầu (Setup)
1. **[OPTIONAL - Nếu trên Steam Deck]** Chuyển sang [Desktop Mode](https://www.youtube.com/watch?v=FAf2s99-iik).
2. [Tải bản Việt hóa](https://gerosaga.com/post/hoan-thanh-steinsgate-viet-hoa-5#muc-huong-dan-tai-ve) và [release mới nhất của repo này](https://github.com/Gero-Saga-Translation/gerosaga-linux-bridge/releases).
<a name="buoc-3"></a>
3. Giải nén cả hai file vừa tải được trên, file Việt hoá sẽ có password.
4. Tải và cài đặt bản tiếng Anh của **Steins;Gate** trên Steam, chuột phải vào game, chọn Properties, ở tab Compatibility chọn phiên bản Proton mới nhất.
5. Mở game một lần rồi thoát. Chỉ cần launcher hiện ra và bấm `Quit game` là được

## Cài bản Việt hóa

1. Bảo đảm bản đã có **Protontricks**, nếu chưa thì cài **Protontricks** từ Discover. Trên Linux desktop, cài Protontricks từ trình quản lý gói hoặc Flathub.
2. **[OPTIONAL - Nếu dùng giao diện GUI của Bridge]** bảo đảm bạn đã có **Zenity** (thường mặc định đã có nếu đã cài Steam).
3. Chuột phải (L2) vào file `gerosaga-linux-bridge` tại thư mục Bridge và chọn *Run In Konsole*. Hoặc mở terminal tại thư mục Bridge và chạy `./gerosaga-linux-bridge`. Nếu trình quản lý tệp không giữ quyền thực thi, chạy `bash gerosaga-linux-bridge`.
4. Chọn **Cài bản Việt hóa** rồi chọn thư mục bộ cài đã giải nén ở [bước 3 ở Cài đặt ban đầu](#buoc-3).
5. Làm theo các bước trong bộ cài.
- Nếu đường dẫn game không được điền tự động trong bộ cài, điền `Z:/home/<USERNAME>/.steam/root/steamapps/common/STEINS;GATE` nếu game được cài vào ổ internal.
- Nếu game được cài vào thẻ SD card, đường dẫn sẽ là `Z:/run/media/<USERNAME>/<so-ngau-nhien>/steamapps/common/STEINS;GATE`. Bạn sẽ phải vào thư mục để tìm xem `<so-ngau-nhien>` chính xác là số mấy.
6. Khi bridge báo Proton đã được cấu hình, mở Steam và bấm **Play**.

## Gỡ bản Việt hóa

Thoát game, mở Bridge và chọn **Gỡ bản Việt hóa**. Hoàn tất quá trình gỡ cài đặt của `UninstallGero.exe`. Bridge mở trình gỡ từ bản sao tạm và chờ màn hình đóng, rồi dọn giá trị `winmm` do chính nó thêm sau khi xác nhận các tệp bản vá đã được gỡ.

## Dùng terminal (CLI Mode)

```bash
./gerosaga-linux-bridge install '/đường dẫn/thư mục bộ cài'
./gerosaga-linux-bridge configure
./gerosaga-linux-bridge doctor
./gerosaga-linux-bridge uninstall
```

Bridge đặt `winmm` riêng cho `Game.exe` trong prefix để game tự nạp bản vá. Nếu bạn lỡ chỉnh sửa gì liên quan đến prefix của game sau khi cài, có thể dùng **Cấu hình Proton cho bản vá đã cài** để áp dụng lại bước này mà không phải cài lại từ đầu bản vá.

Bridge dùng Steam manifest để tìm game, kể cả khi Steam library nằm trên ổ khác. Với prefix mới, Bridge điền đường dẫn vào thiết lập `LAST_GAME_PATH` mà bộ cài hiện tại đọc. Nếu bộ cài đã có `settings.json`, Bridge để bộ cài dùng đường dẫn đã lưu và hiển thị đường dẫn Steam đã phát hiện để bạn đối chiếu. Với Protontricks Flatpak, quyền truy cập bộ cài, Steam library và prefix được cấp cho lần chạy đó.

Đặt `STEAM_DIR` nếu Steam nằm ở đường dẫn tùy chỉnh. Nếu bạn dùng `STEAM_COMPAT_DATA_PATH` riêng cho game trong Steam, truyền cùng giá trị khi chạy Bridge. Log từng lần mở bộ cài hoặc trình gỡ nằm ở `~/.local/state/gerosaga-linux-bridge/` hoặc trong `$XDG_STATE_HOME` nếu có cấu hình.

Gero Saga Linux Bridge được phát triển dựa trên [Polyversal của Committee of Zero](https://github.com/CommitteeOfZero/polyversal-coz-linux-patcher)

[Xử lý sự cố](docs/troubleshooting.md)
