# Ẩn tên toàn bộ icon trên Desktop (Windows)

Script PowerShell giúp xóa/ẩn dòng chữ tên bên dưới các biểu tượng (icon) trên Desktop Windows — bao gồm file/shortcut ở **Desktop cá nhân**, **Desktop công cộng (Public)** và biểu tượng hệ thống **This PC**.

## Cách sử dụng nhanh

Mở **PowerShell (Run as Administrator)** và chạy lệnh sau:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/rename-no-name-icon-desktop-untratime/main/code" | iex
````
# Khôi phục tên this pc (Windows)
## Cách sử dụng nhanh

Mở **PowerShell (Run as Administrator)** và chạy lệnh sau:

```powershell
Remove-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\CLSID\{20D04FE0-3AEA-1069-A2D8-08002B30309D}" -Recurse -Force
ie4uinit.exe -show
`
