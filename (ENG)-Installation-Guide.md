> [!CAUTION]
> This translation was translated using AI and may contain inaccurate words.

### Automatic Installation Using Powershell  
> [!NOTE]  
> It is likely to work only on Windows 10 and Powershell 5.0 or higher  
>  
> Windows 7/8 users should follow the **manual installation method** below

First, press the Windows key (or Start button), type **powershell**, then right-click **Windows PowerShell** (not x86, not ISE) as shown in the picture and select __Run as administrator__

![image](https://github.com/user-attachments/assets/d09c690d-c125-455d-8287-0a4318418c11)

If Powershell is open, enter the following command and press Enter

`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/ButterackingClient/ButterackingClient/refs/heads/main/download_client.ps1" -OutFile "download_client.ps1"; Set-ExecutionPolicy Bypass -Scope LocalMachine; ./download_client.ps1`

![image](https://github.com/user-attachments/assets/a88cb4c1-71ed-43b5-b823-71b41026ad54)

If it runs successfully, check whether Butteracking Client (or a similarly named folder) exists in the `%appdata%\.minecraft\versions` path. Then launch the official Minecraft launcher and play.