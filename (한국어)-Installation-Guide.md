# 설치 가이드 - 한국어
해당 가이드에서는 Powershell로 설치하는 자동설치와 직접 경로에 추가하는 수동설치 방법에 대해 다룹니다

### Powershell을 사용한 자동설치
> [!NOTE]
> Windows 10과 Powershell 5.0 이상에서만 작동할 가능성이 높습니다
>
> Windows 7/8 사용자는 아래에 있는 **수동 설치 방법**을 따르세요

우선 Windows 키(또는 시작버튼)을 눌러 **powershell**을 입력하고 사진과 동일한 Powershell(x86, ISE 아님)을 __관리자 권한으로__ 여세요

![image](https://github.com/user-attachments/assets/d09c690d-c125-455d-8287-0a4318418c11)

Powershell이 열렸다면 다음 명령어를 입력후 엔터를 누르세요

`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/ButterackingClient/ButterackingClient/refs/heads/main/download_client.ps1" -OutFile "download_client.ps1"; Set-ExecutionPolicy Bypass -Scope LocalMachine; ./download_client.ps1`

![image](https://github.com/user-attachments/assets/a88cb4c1-71ed-43b5-b823-71b41026ad54)

정상적으로 실행되었다면 `%appdata%\.minecraft\versions` 경로에 Butteracking Client(또는 유사한 이름)이 있는지 확인후 순정 마인크래프트 런처를 실행후 플레이하세요