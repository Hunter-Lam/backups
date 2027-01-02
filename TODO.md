reg ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize /v AppsUseLightTheme /t REG_DWORD /d 1 /f
reg ADD HKCU\Control Panel\Desktop /v Wallpaper /t REG_SZ /d C:\windows\web\wallpaper\windows\img0.jpg /f

reg ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize /v AppsUseLightTheme /t REG_DWORD /d 0 /f
reg ADD HKCU\Control Panel\Desktop /v Wallpaper /t REG_SZ /d C:\windows\web\wallpaper\windows\img1.jpg /f

cmd /c "reg ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize /v AppsUseLightTheme /t REG_DWORD /d 1 /f && reg ADD "HKCU\Control Panel\Desktop" /v Wallpaper /t REG_SZ /d C:\windows\web\wallpaper\windows\img0.jpg /f && RUNDLL32.EXE user32.dll,UpdatePerUserSystemParameters"
cmd /c "reg ADD HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize /v AppsUseLightTheme /t REG_DWORD /d 0 /f && reg ADD "HKCU\Control Panel\Desktop" /v Wallpaper /t REG_SZ /d C:\windows\web\wallpaper\windows\img1.jpg /f && RUNDLL32.EXE user32.dll,UpdatePerUserSystemParameters"
