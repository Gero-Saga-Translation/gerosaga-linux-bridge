# Xử lý sự cố

## Bridge không tìm thấy Proton prefix

Mở Steam, chọn **STEINS;GATE → Properties → Compatibility**, chọn Proton, mở game một lần rồi thoát hẳn. Chạy **Kiểm tra cài đặt** trong bridge để xem thư mục Steam, game và prefix được phát hiện. Trên Steam Deck, chạy bridge trong Desktop Mode.

## Game vẫn hiện tiếng Anh

Thoát game, chạy **Cấu hình Proton cho bản vá đã cài** trong bridge, rồi mở lại từ Steam. Bridge giữ nguyên giá trị `winmm` nếu prefix đã có thiết lập khác cho `Game.exe`. Nếu bridge không xác minh được cấu hình Proton, bạn có thể dùng `WINEDLLOVERRIDES="winmm=n,b" %command%` trong Steam Launch Options. Nếu đã có `WINEDLLOVERRIDES`, kiểm tra giá trị hiện tại và giữ các mục của DLL khác, cách nhau bằng dấu `;`.

Có thể thêm `PROTON_LOG=1` trước `%command%` để xem `~/steam-412830.log`. Tìm `GATE\WINMM.dll` được nạp dạng `native`, sau đó là `1_LanguageBarrier.asi` và `2_g2_Reloaded.Mod.Loader.Bootstrapper.asi`. Kiểm tra `languagebarrier/log.txt` và log mới trong `reloaded2/Logs` để xác nhận game đã đọc bản Việt hóa.

## Launcher trắng một lúc rồi mới hiện nội dung

Nếu bạn dùng launcher cũ gặp lỗi này dưới Proton, thêm `--software-rendering` sau `%command%` trong Steam Launch Options. Cờ này áp dụng cho giao diện launcher. Khi báo lỗi, ghi rõ phiên bản bộ cài và Proton đang dùng.

## Menu game tự cuộn dù bạn không bấm nút

Mở **Cài đặt → Tay cầm** trong Gero Saga Launcher. Nếu chơi bằng bàn phím, tắt tùy chọn dùng tay cầm, lưu rồi mở lại game. Nếu dùng tay cầm, chọn đúng thiết bị trong danh sách. Một số bàn phím xuất hiện trong danh sách dưới tên có chữ `System Control`. [Hướng dẫn của CoZ](https://sonome.dareno.me/projects/sghd.html#phantom-inputs-make-the-game-impossible-to-control-menu-selections-automatically-go-up)

## Bộ cài hoặc trình gỡ mở rồi đóng

Chạy **Kiểm tra cài đặt** và mở log mới nhất trong thư mục hiển thị để xem lỗi từ Protontricks. Nếu wizard đã hiện, kiểm tra kết quả trong wizard. Thông báo bridge tìm thấy tệp bản vá xác nhận các tệp có mặt trên đĩa. Việc game nạp bản Việt hóa được kiểm tra khi bấm **Play** trong Steam.
