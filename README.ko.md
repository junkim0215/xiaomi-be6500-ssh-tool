# xiaomi-be6500-ssh-tool

OpenWrt 설치를 위한 사전 작업으로, 순정 펌웨어 1.0.64가 설치된 Xiaomi BE6500 (RN02) 공유기에서 **임시 루트(root) SSH** 권한을 자동으로 활성화하는 PowerShell 도구입니다.

이 스크립트는 LAN 포트 `2222`번으로 공개키 인증 전용 Dropbear SSH 서버를 실행한 뒤 대화형 루트 SSH 셸에 바로 접속해 줍니다(또는 `-Diagnostics` 옵션 사용 시 공유기 진단 정보를 수집합니다).

English: [README.md](README.md)

> [!WARNING]
> - **본인 소유의 기기에만 사용하세요.** 타인 소유 기기에 무단으로 접근하는 행위는 불법입니다.
> - 이 스크립트는 **Web API 동작 결함**(`set_global_enable` / `X-Cmd`)을 이용합니다. Xiaomi가 추후 펌웨어 업데이트로 이를 패치하면 언제든 동작하지 않을 수 있습니다.
> - **순정 펌웨어 1.0.64 버전에서만 검증되었습니다.** 다른 펌웨어 버전, 다른 모델, 또는 공장 초기화 직후 상태는 검증되지 않았습니다.
> - **임시 접속 전용:** 공유기를 재부팅하면 `2222`번 포트가 다시 닫힙니다. 재부팅 후 다시 접속하려면 스크립트를 재실행하거나, 상단 참고 가이드에 따라 영구화(Persistence) 설정을 진행하세요.
> - **전체 백업 및 복구 수단**(Telnet, UART 또는 TFTP)을 확보하기 전에는 절대 플래시 쓰기 작업(OpenWrt 설치, `mtd write` 등)을 진행하지 마세요.
> - 기본 SSH 옵션은 **호스트 키 검증을 생략**합니다(`UserKnownHostsFile=NUL`, `StrictHostKeyChecking=no`). 이는 **유선 LAN 직결 환경에서의 단기 임시 사용**을 전제로 합니다. WAN, 공용 네트워크 또는 장기 사용 시에는 `-StrictHostKey` 옵션을 사용하세요.

---

## 요구 사항

| 항목 | 비고 |
| --- | --- |
| Windows 10/11 + PowerShell 5.1 | 일반 Windows PowerShell (ISE 제외) |
| Python 3 | PATH에 `python`, `py`, 또는 `python3` 등록 필요 |
| OpenSSH 클라이언트 | Windows 10/11에 기본 포함 |
| 네트워크 | 공유기와 유선 LAN으로 직접 연결 |
| 공유기 | Xiaomi BE6500 Standard Edition (RN02), 순정 펌웨어 1.0.64 |

사전 요구 사항 확인:

```powershell
ssh -V
python --version
```

---

## 사용 방법

### 1. 다운로드 또는 복제

```powershell
git clone https://github.com/junkim0215/xiaomi-be6500-ssh-tool
cd xiaomi-be6500-ssh-tool
```

또는 `rn02-ssh-unlock.ps1` 파일만 단독으로 다운로드하여 원하는 폴더에 두고 실행할 수 있습니다.

### 2. 실행

**권장 방법** — 실행 정책(Execution Policy) 영구 변경 불필요:

```powershell
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1
```

대안 (현재 PowerShell 세션에만 임시 허용):

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\rn02-ssh-unlock.ps1
```

> **PowerShell ISE**에서는 실행하지 마세요. `Read-Host` 입력이 정상 동작하지 않을 수 있습니다. 일반 PowerShell 창이나 Windows Terminal을 사용하세요.

### 3. 화면 안내에 따라 진행

1. 사용 조건에 동의하면 `yes`를 입력합니다.
2. 브라우저에서 공유기 관리자 페이지(`http://192.168.31.1` 또는 설정된 LAN IP)에 로그인합니다.
3. 브라우저 주소창에서 **`;stok=` 뒤부터 다음 `/` 앞까지의 문자열**을 복사합니다.
4. PowerShell의 `stok:` 프롬프트에 붙여넣습니다.

스크립트는 다음 작업을 자동으로 수행합니다:

- `%USERPROFILE%\rn02_key` 경로에 RSA 3072 키 쌍을 생성(또는 기존 키 재사용)합니다.
- `rn02-public\k.pub` 및 `rn02-public\bootstrap.sh` 파일을 생성합니다.
- `47802` 포트에 임시 HTTP 서버를 실행(또는 동일한 키를 제공하는 기존 서버 재사용)합니다.
- `sleep 20` 명령으로 원격 명령 실행 여부를 검증합니다(응답이 너무 빠르면 실행 실패로 간주).
- 공유기의 기존 `/tmp/b.sh`를 삭제한 뒤 `bootstrap.sh`를 다운로드하여 실행합니다.
- `2222`번 포트가 열릴 때까지 대기한 후 임시 HTTP 서버를 종료하고, 대화형 SSH 셸을 엽니다(`-Diagnostics` 사용 시 `%USERPROFILE%\rn02-diag.txt` 저장).

### 4. 이후 재접속 방법

공유기 전원을 끄거나 재부팅하지 않은 상태라면 언제든 아래 명령으로 다시 접속할 수 있습니다:

**기본 모드** (호스트 키 검증 생략):

```powershell
ssh -i "$env:USERPROFILE\rn02_key" -p 2222 `
  -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no `
  -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa `
  root@192.168.31.1
```

**엄격 모드** (`-StrictHostKey` 실행 시):

```powershell
ssh -i "$env:USERPROFILE\rn02_key" -p 2222 `
  -o UserKnownHostsFile="$env:USERPROFILE\rn02_known_hosts" `
  -o StrictHostKeyChecking=accept-new `
  -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa `
  root@192.168.31.1
```

> 공유기에 내장된 Dropbear 2017.75는 `ssh-rsa` 알고리즘만 지원하므로, OpenSSH 8.8 이상 버전에서 접속하려면 `PubkeyAcceptedAlgorithms=+ssh-rsa` 및 `HostkeyAlgorithms=+ssh-rsa` 옵션이 반드시 필요합니다.

---

## 옵션

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `-RouterIP` | `192.168.31.1` | 공유기 LAN IP 주소 |
| `-PcIP` | 자동 감지 | PC의 LAN IP 주소 |
| `-KeyPath` | `$env:USERPROFILE\rn02_key` | RSA 개인키 경로 (없으면 자동 생성) |
| `-HttpPort` | `47802` | 부트스트랩 파일 전송용 임시 HTTP 서버 포트 |
| `-StrictHostKey` | 꺼짐 | `%USERPROFILE%\rn02_known_hosts` 파일과 `StrictHostKeyChecking=accept-new` 사용 |
| `-Force` | 꺼짐 | 사용 조건 동의 및 기존 서버 종료 확인 프롬프트 건너뛰기 |
| `-Diagnostics` | 꺼짐 | 비대화형 모드: 공유기 진단 정보를 `rn02-diag.txt`로 저장 후 종료 |

사용 예시:

```powershell
# 대화형 루트 SSH 셸 열기 (기본값)
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1

# OpenWrt 설치 계획용 진단 정보만 수집하고 종료
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -Diagnostics

# 호스트 키 검증 활성화
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -StrictHostKey

# 기본값이 아닌 공유기 IP 및 HTTP 포트 지정
powershell -ExecutionPolicy Bypass -File .\rn02-ssh-unlock.ps1 -RouterIP 192.168.1.1 -HttpPort 50000
```

---

## 생성되는 파일

| 경로 | 용도 |
| --- | --- |
| `%USERPROFILE%\rn02_key` | RSA 개인키 (로컬에만 보관하고 절대 외부에 공유하지 마세요) |
| `%USERPROFILE%\rn02_key.pub` | 공개키 |
| `%USERPROFILE%\rn02-public\k.pub` | 부트스트랩 과정에서 공유기로 전달되는 공개키 사본 |
| `%USERPROFILE%\rn02-public\bootstrap.sh` | 공유기 내부에서 실행되는 멱등성(idempotent) 셸 스크립트 |
| `%USERPROFILE%\rn02-run-YYYYMMDD-HHMMSS.log` | 실행 전체 로그 (종료 시 `stok`은 마스킹되지만 외부 공유 전 반드시 내용 확인) |
| `%USERPROFILE%\rn02-diag.txt` | `-Diagnostics` 옵션 실행 시 수집되는 공유기 진단 결과 |

**위 파일들은 Git 저장소에 커밋되지 않습니다.** `.gitignore`에 의해 `rn02_key*`, `rn02-diag.txt`, `rn02-run-*.log`, `rn02-public/` 항목이 모두 차단됩니다.

---

## 문제 해결 (Troubleshooting)

### `Set-ExecutionPolicy : ... PositionalParameterNotFound`

`Set-ExecutionPolicy` 명령 뒤에 스크립트 파일 이름을 한 줄에 이어서 입력했을 때 발생합니다. 두 줄로 나누어 실행하거나 권장 방식인 `-File` 옵션을 사용하세요:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
.\rn02-ssh-unlock.ps1
```

### `HTTP server start failed` (HTTP 서버 시작 실패)

- Windows 방화벽에서 Python의 **개인(Private) 네트워크** 통신이 허용되어 있는지 확인하세요.
- `47802` 포트가 이미 사용 중이라면 `-HttpPort 50000`처럼 다른 포트를 지정하세요.
- 동일한 `k.pub`을 제공하는 기존 HTTP 서버가 이미 실행 중이면 스크립트가 자동으로 재사용합니다.

### `Command did NOT execute (too fast)` (명령이 실행되지 않음)

`sleep 20` 검증 요청이 15초 미만으로 너무 빨리 응답한 경우입니다. 주요 원인은 다음과 같습니다:

- `stok` 세션이 만료됨 → 공유기 웹 관리자 페이지에서 로그아웃 후 다시 로그인하여 새 `stok`을 복사하세요.
- 펌웨어 버전이 `1.0.64`와 달라 API 동작 방식이 변경됨.
- 브라우저 세션 캐시 문제 → 시크릿(프라이빗) 창에서 로그인해 보세요.

### `/k.pub GET not seen` 또는 `2222`번 포트가 열리지 않음

`bootstrap.sh` 전달 또는 실행 단계까지는 진행되었으나 `2222`번 포트 오픈에 실패한 경우입니다:

- Windows 방화벽이 공유기에서 PC(`47802` 포트)로 들어오는 인바운드 연결을 차단했을 수 있습니다.
- 자동 감지된 `PcIP`가 실제 유선 LAN 어댑터가 아닌 가상 어댑터(VPN, Hyper-V 등)를 잡았을 수 있습니다 → `-PcIP <유선LAN_IP>` 옵션으로 직접 지정하세요.

### 호스트 키 변경 경고 (Host key changed)

Dropbear는 기본적으로 `-R` 옵션으로 실행되므로 새로 시작될 때마다 호스트 키를 다시 생성합니다. `-StrictHostKey` 옵션을 사용한 상태에서 재부팅 후 호스트 키 불일치 경고가 뜨면 기존 항목을 삭제하세요:

```powershell
ssh-keygen -R "[192.168.31.1]:2222" -f "$env:USERPROFILE\rn02_known_hosts"
```

여러 세션에 걸쳐 동일한 호스트 키를 유지하려면 공유기의 `/data/rn02ssh` 경로에 키를 백업해 두세요:

```sh
mkdir -p /data/rn02ssh
cp /etc/dropbear/dropbear_rsa_host_key /data/rn02ssh/dropbear_rsa_host_key
```

이후 Dropbear 실행 시 `-R` 대신 `-r /data/rn02ssh/dropbear_rsa_host_key` 옵션을 사용하면 됩니다.

### `Python 3 not found` (Python 3를 찾을 수 없음)

```powershell
winget install Python.Python.3
```

설치 후 `PATH` 환경 변수가 반영되도록 PowerShell 창을 닫았다가 다시 여세요.

---

## OpenWrt 설치 계획을 위한 진단 항목

`-Diagnostics` 옵션으로 실행하면 다음 정보가 담긴 `rn02-diag.txt` 파일이 저장됩니다:

- `id`, `uname -a`
- 기기 모델명 (`/proc/xiaoqiang/model` 또는 `nvram get model`)
- `/proc/mtd` (파티션 이름 및 크기)
- `/proc/cmdline`
- `/sys/class/mtd/mtd*/name`을 통한 파티션별 이름 매핑
- `df -h`
- `/etc/openwrt_release` (순정 펌웨어 상태에서는 `none`으로 출력됨)

**OpenWrt를 설치하기 전에** 반드시 [OpenWrt Table of Hardware](https://openwrt.org/toh/start)에서 BE6500 (RN02) 지원 여부를 확인하세요. `/proc/mtd`의 파티션 구조에 따라 OpenWrt 이미지를 기록할 위치와 방식이 결정됩니다. 검증된 백업과 복구 수단 없이는 절대 플래시에 쓰기 작업을 하지 마세요.

---

## 크레딧 (Credits)

이 스크립트는 아래 가이드의 **Section 5 (Temporary root SSH)** 과정을 자동화한 도구입니다:

- **Soraray/BE6500-SSH-Tutorial**
  https://github.com/Soraray/BE6500-SSH-Tutorial
  "Xiaomi BE6500 (RN02) SSH Unlock and Persistence Guide"
  (2026-11-19; 실기기 검증 2026-10-08 / 2026-10-09)

원본 README의 저작권은 원작자에게 있습니다. 이 저장소는 원본 문서를 복제하지 않으며 링크로만 참조합니다.

이 README와 스크립트는 DeepSeek과 Gemini의 도움을 받아 작성되었습니다.

---

## 라이선스 (License)

MIT — [`LICENSE`](LICENSE) 파일을 참조하세요.

MIT 라이선스는 **이 저장소에 포함된 자동화 코드에만 적용**되며, 위에 링크된 원본 튜토리얼 문서에는 적용되지 않습니다.
