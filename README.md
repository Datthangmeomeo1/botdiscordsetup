CÁCH BUILD (chạy trong thư mục D:\Devx, có sẵn bot.py, launcher.py, app.ico, app2.ico):

1. Build launcher thành exe (bot.py phải nằm cùng thư mục):
   python -m PyInstaller --noconsole --onefile --icon=app.ico --add-data "app.ico;." --add-data "app2.ico;." --add-data "bot.py;." --name DevxBot launcher.py

2. Mở Inno Setup Compiler, mở DevxBot.iss, bấm Compile.
   Bộ cài nằm ở Output\DevxBot_Setup.exe. Chỉ gửi file này cho người khác.

LƯU Ý:
- Không đưa bot.py gốc (đã có token) cho người khác. Trước khi build, xóa mọi token/key trong bot.py (đã làm sẵn).
- Mỗi người tự tạo bot Discord và token riêng.
- Shortcut Start Menu/Desktop mở bot ở chế độ ngầm (--background), chỉ hiện ở khay hệ thống.
- Có tuỳ chọn "Tự chạy ngầm khi mở Windows" trong bước cài (mặc định tắt).
- Lần đầu mở, launcher sẽ hỏi token và lưu vào %APPDATA%\DevxBot\config.json.
