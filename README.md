# tony-libs Scoop bucket

tony-libs 도구를 Windows 에서 [Scoop](https://scoop.sh) 으로 설치하는 배포 저장소입니다.
macOS·Linux 는 [Homebrew tap](https://github.com/tony-libs/homebrew-tap) 을 씁니다.

## 설치

PowerShell 에서 실행합니다. Scoop 이 없으면 첫 두 줄로 먼저 설치합니다 (관리자 권한 불필요).

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser   # Scoop 이 없을 때만
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression          # Scoop 이 없을 때만

scoop bucket add tony-libs https://github.com/tony-libs/scoop-bucket   # 처음 한 번
scoop install <도구>
```

업데이트는 `scoop update; scoop update <도구>` 입니다. GitHub 로그인이나 Go 설치는 필요 없습니다.

## 도구

| 도구 | 설명 | 지원 환경 | 가이드 |
|---|---|---|---|
| `todoray` | Dooray 업무·위키·캘린더·드라이브·자원 예약을 셸에서 다루는 CLI (AI 도구용 JSON 출력) | Windows x64·ARM64 | [todoray.md](https://github.com/tony-libs/homebrew-tap/blob/main/docs/todoray.md) |

## 이 저장소의 규칙

- 도구마다 `bucket/<도구>.json` 을 둡니다. 실행 파일은 Homebrew tap 의 Release(`<도구>-vX.Y.Z`)에 있고 manifest 가 그 zip 을 가리킵니다.
- `bucket/` 은 각 도구의 배포 스크립트가 만듭니다. 직접 고치지 않습니다.
- 도구를 추가하면 위 표에 한 줄을 더합니다.
