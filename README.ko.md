# kotsubu-pearl — NVIDIA GPU용 비공식 PearlHash 채굴 프로그램 (Windows 및 Linux)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | **한국어** | [Tiếng Việt](README.vi.md)

> 이 문서는 README.md(영어)의 번역입니다. 내용이 서로 다를 경우 영어 원문을 기준으로 합니다.

**비공식입니다.** 취미로 만드는 프로젝트입니다. Pearl 프로젝트, NVIDIA, 그리고 어떤 채굴 풀과도 관련이 없으며,
그들의 승인을 받은 것도 아닙니다.

*blackwell_pearl_miner*(bpm, ISC 라이선스, 해당 프로젝트 기여자들 제작)를 바탕으로 kotsubu가 수정한 것입니다.
https://github.com/pushsoftnow/blackwell_pearl_miner

모든 셰어(share)는 풀로 보내기 전에 Pearl 공식 검증 프로그램(`zk-pow`)으로 확인합니다.

질문과 오류 제보는 GitHub에 있는 이 프로젝트의 Issues 페이지를 이용해 주세요: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## 이 패키지에 들어 있는 것

| 파일 | 설명 |
|---|---|
| `kotsubu-pearl.exe` | 채굴 프로그램 본체. 파일 하나로 되어 있으며, 그 옆에 다른 파일은 필요하지 않습니다. |
| `start-example.bat` | 시작 파일 예시. 복사본을 만들어 그 복사본에 풀과 지갑을 적어 넣은 뒤, 복사본을 더블클릭합니다. |
| `README.md` | 이 설명서의 영어 원문(`README.<language>.md`는 번역본). |
| `LICENSE` | 이 프로그램의 라이선스(ISC). |
| `THIRD_PARTY_NOTICES.md` | 이 프로그램이 사용하는 구성 요소(Pearl, CUTLASS, CUDA 런타임). |
| `THIRD_PARTY_LICENSES.txt` | 프로그램에 포함된 Rust 라이브러리의 라이선스 전문. |
| `SHA256SUMS.txt` | 이 패키지에 들어 있는 파일들의 SHA-256. |

이 표는 Windows 패키지의 내용입니다. Linux 패키지에는 표의 처음 두 파일 대신 다른 파일 세 개가 들어 있습니다. 아래의 "Linux"를 참고하세요.

## 요구 사항

* Windows 10 또는 11, 64비트
* NVIDIA GeForce RTX 50 시리즈 GPU(compute capability 12.0), 여유 GPU 메모리 2 GiB 이상
* 최근 버전의 NVIDIA 그래픽 드라이버(CUDA 12.8 이상을 지원하는 것). CUDA Toolkit은 **필요 없습니다**.

RTX 50 시리즈 카드 한 장에서만 테스트했습니다. 같은 시리즈의 다른 카드에서도 동작할 것으로 예상하지만,
테스트해 보지는 않았습니다.
마지막으로 테스트한 NVIDIA 드라이버는 621.47입니다.

이 버전은 RTX 50 시리즈 전용입니다. 그보다 오래된 카드(RTX 40 시리즈 및 그 이전)를 위한 코드는 들어 있지 않습니다.

Linux에 대해서는 아래의 "Linux"를 참고하세요.

## 시작하기 전에

* **내려받은 파일을 확인하세요.** PowerShell에서 `Get-FileHash .\kotsubu-pearl.exe`를 실행했을 때 표시되는 SHA-256이
  `SHA256SUMS.txt`의 값과 같아야 합니다(예전 명령 프롬프트에서는 `certutil -hashfile kotsubu-pearl.exe SHA256`).
  https://github.com/akabone-kotsubu/kotsubu-pearl/releases 에서만 내려받으세요.
* **백신 프로그램.** 채굴 프로그램은 누가 만들었든 백신 프로그램이 경고하는 경우가 많습니다. 백신을 끄지
  마세요. 경고가 뜨면 위의 해시 값을 확인한 뒤 직접 판단하세요.
* **Windows 경고.** `kotsubu-pearl.exe`에는 코드 서명이 없습니다. 내려받은 파일을 처음 실행할 때 Windows가
  "Windows protected your PC"(한국어로는 "Windows의 PC 보호")를 표시할 수 있습니다. 실행할지 결정하기 전에
  위의 해시 값을 확인하세요.
* **발열과 전력.** 채굴 중에는 GPU에 계속 최대 부하가 걸립니다. 온도와 소비 전력을 지켜보세요. GPU가 85 °C에 도달하면
  프로그램이 스스로 채굴을 멈추고 종료합니다(`--max-temp`). 프로그램은 GPU의 전력 제한도 클럭 속도도 바꾸지 않습니다.

## 빠른 시작

1. `kotsubu-pearl.exe`가 있는 폴더에서 PowerShell을 엽니다.

2. 내장 자체 테스트를 실행합니다. 인터넷 연결 없이 동작하고, 풀이나 지갑이 필요 없으며, 10초 정도 걸립니다.

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   마지막에 `self-test passed`가 나와야 합니다. 나오지 않으면 이 PC에서는 이 버전으로 채굴하지 마세요.

3. 채굴을 시작합니다. 풀 주소는 사용하는 풀의 공식 페이지에서 확인하세요.

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS`에는 풀에서 요구하는 값(Pearl 주소 또는 풀 계정 ID)을 넣습니다. `rig1`은 이 PC에 붙이는
   이름으로, 아무 이름이나 괜찮습니다.

   일부 풀은 `--worker`를 읽지 않고, 주소 뒤에 적은 이름을 읽습니다(`YOUR_ADDRESS/rig1` 형식). 직접 지정하지 않은
   이름이 풀의 페이지에 표시되면 `--wallet YOUR_ADDRESS/rig1`이라고 적으세요(`--worker`는 그대로 두어도 됩니다). 어떤
   형식을 쓰는지는 해당 풀의 페이지에 나와 있습니다.

   매번 명령을 입력하는 대신, `start-example.bat`를 복사해 텍스트 편집기로 복사본에 같은 값들을 적어 넣고
   그 복사본을 더블클릭해도 됩니다.

4. Ctrl+C로 멈춥니다. 프로그램은 진행 중인 단계를 마치고 풀의 마지막 응답을 기다립니다. Ctrl+C를 한 번 더
   누르면 즉시 종료됩니다.

## 옵션

| 옵션 | 의미 |
|---|---|
| `--pool URL` | 풀 주소: `HOST:PORT`, `stratum+tcp://HOST:PORT` 또는 `stratum+ssl://HOST:PORT`(TLS). 예비 풀마다 이 옵션을 다시 지정 |
| `--wallet`, `--worker` | 풀에 로그인할 때 쓰는 값 |
| `--password TEXT` | 풀 비밀번호(풀에서 요구하는 경우). 이 옵션이 없으면, 환경 변수 `POOL_PASSWORD`가 설정되어 있을 때는 그 값을, 설정되어 있지 않을 때는 `x`를 사용 |
| `--seconds N` | N초 동안 채굴한 뒤, 또는 처음 N초 동안 풀에서 작업을 하나도 보내오지 않았을 때 멈춤(기본값: 제한 없음) |
| `--device N` | GPU 번호(기본값 0) |
| `--list-devices` | GPU 목록과 `--device`에 쓸 번호를 표시하고 종료 |
| `--max-temp C` | GPU가 이 온도가 되면 채굴을 멈추고 종료(기본값 85 °C) |
| `--resume-temp C` | 이 옵션을 지정하면 프로그램은 `--max-temp`에 도달해도 종료하지 않고, GPU가 여기에 지정한 온도로 내려갈 때까지 기다렸다가 채굴을 다시 시작. 대기는 최소 1분 동안 이어지며, 채굴을 다시 시작한 뒤 곧 한도에 다시 도달할 때마다 더 길어짐. |
| `--max-rejects N` | 셰어가 N번 연속 거부되면 풀에 다시 로그인(기본값 10, 0이면 하지 않음) |
| `--watchdog-seconds N` | 채굴이 N초 동안 진행되지 않으면(예를 들어 GPU가 응답을 멈췄기 때문에) 종료 코드 4로 종료(기본값 300, 0이면 끔) |
| `--api-port PORT` | 상태를 JSON으로 `http://127.0.0.1:PORT/`에서 제공(기본값은 꺼짐, 이 PC에서만 접근 가능, 읽기 전용) |
| `--background` | 다른 프로그램이 GPU로 계산하는 동안 일시 중지. Windows에서는 이 옵션을 지정해 실행하는 동안 이 프로그램은 또한 자신의 GPU 작업 우선순위를 가장 낮게 설정하여, 다른 프로그램의 작업이 먼저 처리되게 함. Windows 설정은 아무것도 바꾸지 않으며, 이 프로그램이 종료되면 이 우선순위 설정도 함께 해제됨. |
| `--tune` | 프로그램에 함께 들어 있는 커널 변형들을 사용자의 GPU에서 한 번 측정하고, 그 뒤로는 가장 빠른 것을 사용 |
| `--log PATH` | JSON 줄 형식의 이벤트 로그(기본값 `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | GPU 대신 CPU로 채굴(실험적 기능, GPU보다 훨씬 느림, AVX2 필요) |
| `--json` | 일반 화면 표시 대신 이벤트를 JSON 줄 형식으로 출력(모니터링 도구용) |

`.\kotsubu-pearl.exe --help`를 실행하면 더 많은 옵션이 표시됩니다.

스크립트는 `kotsubu-pearl.exe`의 종료 코드로 채굴 실행이 어떻게 끝났는지 알 수 있습니다:

| 종료 코드 | 의미 |
|---|---|
| 0 | Ctrl+C를 한 번 눌렀음. 또는 `--seconds`의 시간이 지났고, 그때까지 풀이 셰어를 하나 이상 받아들였음 |
| 1 | 오류. 명령줄 옵션의 일부 오류에서도 프로그램이 이 코드로 끝남 |
| 2 | 명령줄 옵션의 그 밖의 오류(예: 존재하지 않는 옵션). 또는 `--seconds`의 시간이 지났고, 그때까지 풀이 셰어를 하나도 받아들이지 않았음 |
| 3 | GPU가 `--max-temp`의 한도에 도달했음. 또는 GPU의 전력 제한이 `--power-limit`으로 지정한 값과 달랐음 |
| 4 | `--watchdog-seconds`의 시간 동안 채굴이 진행되지 않았음 |
| 130 | Ctrl+C를 한 번 더 눌렀음 |

`stratum+ssl://`에서는 풀의 인증서를 공용 인증 기관과 호스트 이름에 대조해 확인합니다. 이 확인을 건너뛰는
옵션은 없습니다. 자체 서명 인증서를 쓰는 풀은 거부됩니다.

기본적으로 프로그램은 들어오는 연결을 받는 포트를 하나도 열지 않습니다. `--api-port PORT`를 지정하면 `http://127.0.0.1:PORT/`에서 상태(속도, 셰어, 풀, GPU
온도)를 JSON으로 제공합니다. 이 PC의 프로그램만 접근할 수 있고 읽기 전용이며(이를 통해서는 아무것도 멈추거나 바꿀 수 없음), 지갑 주소는 표시되지 않습니다(이벤트 로그에서와 같은 마스킹 표기로 대체됨). 모니터링 도구는 `--json` 출력이나
이벤트 로그를 읽어도 됩니다.

## GPU가 여러 개일 때

`kotsubu-pearl.exe` 프로세스 하나는 GPU 하나로 채굴합니다. GPU가 여러 개인 PC에서는 GPU마다 프로세스를 하나씩
실행하세요(`--device 0`, `--device 1` 등). `start-example.bat`를 쓸 때는 GPU마다 파일
복사본을 하나씩 만들고, 각 복사본의 `EXTRA` 줄에 이 옵션을 적으세요. 풀에서 따로 표시되도록 프로세스마다 다른 `--worker` 이름을 주세요. `--log` 파일도
프로세스마다 따로 지정하세요.
주소 뒤에 적은 이름을 읽는 풀("빠른 시작" 참고)에서는 프로세스마다 주소 뒤에 서로 다른 이름을 적으세요.

GPU가 여러 개인 PC에서는 테스트해 보지 않았습니다.

## Linux

Linux 패키지 `kotsubu-pearl-0.1.4-linux64.tar.gz`에는 같은 채굴 프로그램이 들어 있습니다. 이 설명서의 나머지 내용은
Linux 패키지에도 적용됩니다. 이 절에는 다른 점을 정리했습니다.

**WSL2에서만 확인했습니다.** Linux용 버전은 WSL2(Windows 안의 Ubuntu 24.04, Windows용 NVIDIA 드라이버 사용)에서 빌드하고
테스트했습니다. Linux로 직접 부팅하는 PC에서 실행해 본 적이 없고, 채굴용 OS에서 실행해 본 적도 없습니다.
실험적인 버전으로 여겨 주세요.

### Linux 패키지에 들어 있는 것

| 파일 | 설명 |
|---|---|
| `kotsubu-pearl` | 채굴 프로그램 본체. 파일 하나로 되어 있으며, 그 옆에 다른 파일은 필요하지 않습니다. |
| `start-example.sh` | 시작 파일 예시. 복사본을 만들어 그 복사본에 풀과 지갑을 적어 넣은 뒤, 복사본을 실행합니다. |
| `kotsubu-pearl.service.example` | 채굴 프로그램을 서비스로 실행하기 위한 systemd 사용자 유닛 예시. |

나머지 파일은 Windows 패키지와 같습니다.

### Linux에서의 요구 사항

* x86-64 프로세서에서 실행되는 64비트 Linux, glibc 2.34 이상(예: Ubuntu 22.04 이상)
* 위의 "요구 사항"에 나와 있는 GPU, 그리고 Linux용 NVIDIA 드라이버(CUDA 12.8 이상을 지원하는 것).
  CUDA Toolkit은 **필요 없습니다**.
* root 권한은 필요 없습니다. 프로그램은 root 권한을 요구하지 않습니다.

### 내려받은 파일을 확인하고 압축 풀기

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

첫 번째 명령에서는 릴리스 페이지에 표시된 SHA-256이 출력되어야 합니다. 마지막 명령에서는 모든 파일에 대해 `OK`가 출력되어야 합니다.
https://github.com/akabone-kotsubu/kotsubu-pearl/releases 에서만 내려받으세요.

### 시작

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

자체 테스트는 마지막에 `self-test passed`가 나와야 합니다. 나오지 않으면 이 PC에서는 이 버전으로 채굴하지 마세요.
Windows에서와 마찬가지로 Ctrl+C로 프로그램을 멈춥니다.

매번 명령을 입력하는 대신, `start-example.sh`를 복사해(예: `start.sh`로) 텍스트 편집기로 복사본에 같은 값들을 적어 넣고
`sh start.sh`로 실행해도 됩니다. 프로그램을 서비스로 실행하려면 `kotsubu-pearl.service.example`의
맨 앞에 있는 줄들을 참고하세요.

### 그 밖에 다른 점

* 이 설명서에 `kotsubu-pearl.exe`라고 적힌 파일은 Linux에서는 `kotsubu-pearl`입니다. `./kotsubu-pearl`로 실행하세요.
* GPU 커널 라이브러리는 메모리에서 불러옵니다. 프로그램은 임시 폴더에 라이브러리 파일을 기록하지 않습니다.
* `--tune`의 결과는 `~/.cache/kotsubu-pearl/tune.json`에 저장됩니다. `XDG_CACHE_HOME`이 설정되어 있으면 대신
  `$XDG_CACHE_HOME/kotsubu-pearl/tune.json`에 저장됩니다.
* 이벤트 로그는 현재 폴더의 `logs/kotsubu-pearl-<time>.jsonl`입니다.
* 백신 프로그램에 관한 안내와 Windows 경고에 관한 안내는 적용되지 않습니다.
* `--background`는 WSL(Windows 안의 Linux)에서는 사용할 수 없습니다. WSL에서는 NVIDIA 드라이버가 채굴 프로그램 자신의 작업과
  다른 프로그램의 작업을 구별하지 않으므로, 이 옵션을 쓴다면 채굴 프로그램이 자신의 작업 때문에 되풀이해서 일시 중지될 것입니다.
  WSL에서 `--background`를 지정하면 채굴 프로그램은 시작을 거부합니다. Windows PC에서 `--background`를 쓰려면 Windows 패키지를 사용하세요.
* Linux로 직접 부팅하는 PC에서는 이 버전을 `--background` 옵션과 함께 실행해 본 적이 없습니다.
* Linux용 버전에는 `--priority PATH`라는 옵션이 하나 더 있습니다. 이 옵션을 쓰면, 지정한 프로그램이 GPU로 계산하는 동안
  채굴 프로그램이 일시 중지됩니다. WSL에서는 이 옵션이 동작하지 않습니다. WSL에서는 NVIDIA 드라이버가 어느 프로그램이 GPU로
  계산하는지 알려 주지 않으므로, 채굴 프로그램은 지정한 프로그램을 위해 일시 중지되지 않거나, 잠깐 일시 중지되었다가 그 프로그램이
  아직 계산하고 있는데도 채굴을 재개합니다. WSL에서 `--priority`를 지정해 시작하면, 채굴 프로그램은 WSL에서는 `--priority`가
  동작하지 않는다는 안내 메시지를 출력합니다. Linux로 직접 부팅하는 PC에서는 이 버전을 `--priority` 옵션과 함께 실행해 본 적이 없습니다.
* 문제를 제보할 때는 Windows 버전 대신 사용 중인 Linux 배포판과 그 버전을 알려 주세요.

## 셰어 줄의 의미

| 화면 표시 | 의미 |
|---|---|
| `SHARE ACCEPTED` | 풀이 셰어를 받아들였습니다. |
| `SHARE STALE` | 셰어가 도착했을 때 풀은 이미 다음 작업으로 넘어가 있었습니다. 문제가 있는 것은 아닙니다. 어느 풀에서나 가끔 일어나는 일입니다. |
| `SHARE REJECTED` | 풀이 다른 이유로 셰어를 거부했습니다. 일어나서는 안 되는 일입니다. 계속 일어나면 멈추고 제보해 주세요. 10번 연속되면 프로그램이 스스로 풀에 다시 로그인합니다(`--max-rejects`). |

풀과의 연결이 끊어지면, 프로그램은 다시 연결될 때까지 몇 초마다 다시 시도합니다.

## 문제가 생겼을 때

| 증상 | 해결 방법 |
|---|---|
| `kotsubu-pearl.exe`를 더블클릭하면 창이 바로 닫힘 | 프로그램에는 옵션이 필요합니다. PowerShell에서 실행하거나 `start-example.bat`의 복사본으로 실행하세요. |
| Windows가 "Windows protected your PC"(한국어로는 "Windows의 PC 보호")를 표시함 | 이 파일은 코드 서명이 없고 Windows가 처음 보는 파일입니다. 먼저 SHA-256을 확인한 뒤 직접 판단하세요. |
| `kotsubu-pearl.exe` 또는 `%TEMP%\kotsubu-pearl\pearlkernels-*.dll`이 사라짐 | 백신 프로그램이 삭제한 것입니다. "시작하기 전에"를 참고하세요. |
| `this build has no kernels for ...` | GPU가 RTX 50 시리즈 카드가 아닙니다. 이 버전에서는 사용할 수 없습니다. |
| `invalid device ordinal` | `--device`에 지정한 번호의 GPU가 없습니다. 첫 번째 GPU는 0입니다. |
| 그 밖의 `CUDA ... failed` | NVIDIA 드라이버를 업데이트하고 PC를 다시 시작한 뒤 `--self-test`를 다시 실행하세요. |
| `TLS handshake ... invalid peer certificate` | 풀의 인증서가 확인을 통과하지 못했습니다. 호스트 이름을 확인하고, 포트가 풀의 TLS(SSL) 포트인지 확인하세요. |
| `pool did not authorize` | 풀이 로그인을 받아들이지 않았습니다. `--wallet`과 `--worker`를 풀의 공식 페이지와 비교해 보세요. |
| `mining stopped: GPU temperature ...` | GPU가 `--max-temp`의 한도에 도달했습니다. 다시 시작하기 전에 냉각을 개선하세요. 이 경우 kotsubu-pearl은 종료 코드 3으로 종료되므로, 직접 만든 자동 재시작 스크립트는 이 정지를 오류와 구별하여 멈춘 채로 둘 수 있습니다. `--resume-temp C`를 지정하면 여기서 종료하지 않고, GPU가 그 온도로 내려갈 때까지 기다렸다가 채굴을 다시 시작합니다. 냉각 문제가 생긴 뒤에 프로그램이 멈춘 채로 있기를 원하면 이 옵션을 지정하지 마세요. |
| `WATCHDOG: mining made no progress ...` | GPU가 응답하지 않아 프로그램이 종료 코드 4로 종료되었습니다. `start-example.bat`는 프로그램을 자동으로 다시 시작합니다(최대 5번). 계속 일어나면 NVIDIA 드라이버를 업데이트하고, GPU에 적용한 오버클럭이나 언더볼팅이 있으면 기본값으로 되돌리고, PC의 전원 공급 장치와 냉각을 확인하세요. |
| 셰어 대부분이 `SHARE STALE` | 인터넷 연결을 확인하거나 더 가까운 풀 서버를 선택하세요. |
| 창에 새 줄이 더 나오지 않음 | 창이 출력을 멈추고 있습니다. 창 안을 클릭해 글자가 선택된 상태가 되면 이렇게 됩니다. Esc 또는 Enter를 누르세요. 그동안에도 채굴은 계속되었고, 이벤트 로그에는 모든 줄이 남아 있습니다. |

문제를 제보할 때는 다음을 함께 보내 주세요: `diag:`로 시작하는 줄(오류가 난 뒤 프로그램이 출력합니다),
사용 중인 GPU의 이름, 사용 중인 Windows 버전, 실행한 명령(지갑 주소는 지운 상태로), 그리고 `logs\`에 있는 이벤트 로그.
문제 제보 안내서에는 위의 각 항목을 어디에서 찾을 수 있는지와 올려서는 안 되는 내용이 정리되어 있습니다:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## 개발자 수수료

이 버전은 전체 시간의 1%를 개발자를 위해 채굴합니다. 사용자를 위해 약 한 시간 채굴할 때마다 36초 동안 개발자를 위해 채굴합니다. 풀 채굴에서는 일정한
간격으로 짧은 시간 동안 같은 풀에 두 번째 로그인(워커 이름 `devfee`)을 열었다가 사용자의 로그인으로 돌아옵니다.
그동안에도 사용자의 연결은 유지됩니다. 전환은 매번 화면과 이벤트 로그(`fee_slice`)에 표시됩니다.
첫 전환은 시작 후 약 30분 뒤에 이루어집니다.
시간은 프로그램을 실행할 때마다 0부터 다시 셉니다. 첫 전환 전에 끝난 실행에는 전환이 한 번도 없습니다. 첫 전환 후 얼마 지나지 않아 끝난 실행에서는 개발자를 위한 채굴이 그 실행 시간의 최대 약 2%가 됩니다.
프로그램이 채굴하지 않는 시간은 세지 않습니다. 예를 들어 PC가 절전 모드에 있는 시간이나, `--resume-temp` 또는 `--background` 옵션으로 채굴이 일시 중지된 시간입니다. 개발자를 위해 채굴하는 도중에 이 두 옵션 중 하나로 채굴이 일시 중지되면, 개발자를 위한 채굴은 그 시점에 끝나며, 36초 중 남은 부분은 나중에 보충하지 않습니다.
수수료율은 이 버전에 고정되어 있으며, 변경하거나 끄는 옵션은 없습니다. `.\kotsubu-pearl.exe --fee-info`를 실행하면 이 버전의 수수료가 표시됩니다.
개발자의 주소는 화면에 표시되지 않습니다. 이벤트 로그에서는 사용자의 주소와 같은 방식으로 가려집니다.

## 프로그램이 PC에 기록하는 것

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — GPU 커널 라이브러리. 처음 실행할 때 `kotsubu-pearl.exe`에서 파일로 만들어지며,
  그 뒤에도 파일이 없거나 프로그램 안에 들어 있는 사본과 다르면 다시 만들어집니다.
  프로그램의 새 버전에서 라이브러리가 바뀌면 다른 이름의 새 파일이 만들어지고, 이전 파일은 그대로 남습니다. 이전 파일은 프로그램이 실행 중이 아닐 때 삭제해도 됩니다.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — `--tune`의 결과.
* 현재 폴더의 `logs\kotsubu-pearl-<time>.jsonl` — 이벤트 로그. 지갑 주소는 로그에 기록되지 않습니다. 그 자리에는
  `prl1...(63 characters)`처럼 모든 Pearl 주소의 맨 앞에 붙는 접두어와 해당 주소의 길이만 남습니다. 8자보다 짧은 로그인 이름(예: 짧은 풀 계정 이름)은 그대로 기록됩니다. 워커 이름과 풀 주소는 로그에 그대로 남으므로, 로그를 다른 사람에게
  보여 주기 전에 먼저 읽어 보세요. `--background`나 `--priority`를 지정해 실행하면, 이 프로그램을 일시 중지하게 만든 다른 프로그램의 이름도 로그에 남습니다(Linux에서는 폴더 경로도 포함됩니다).
* 이벤트 로그와 같은 폴더의 `accepted-pool-proof.json` — 풀이 마지막으로 받아들인 셰어. 프로그램이 이 파일을 쓰는 동안에는 같은 폴더에 임시 파일(`accepted-pool-proof.json.<number>.tmp`)이 잠시 생깁니다.

지정한 풀 한 곳 또는 여러 곳에만 연결합니다. 업데이트 확인 기능은 없으며, 사용 데이터도 보내지 않습니다.

## 확인 상태

확인한 것과 아직 확인하지 않은 것:

* 확인함: 자체 테스트, 그리고 풀 세 곳에서 한 채굴(RTX 50 시리즈 카드 한 장). 첫 번째 풀에서는 암호화되지 않은 TCP 연결과
  TLS 연결 모두(가장 긴 실행은 2시간), 두 번째 풀과 세 번째 풀에서는 암호화되지 않은 TCP 연결로 각각 15분.
* 이 프로그램에 내장된 테스트용 풀에서만 확인하고 실제 풀에서는 확인하지 않음: 연결이 끊어진 뒤 다시 연결하는 동작.
* `--background`는 Windows 11 PC 한 대에서만 확인했습니다. 이 프로그램에 내장된 테스트용 풀에서는 다른 프로그램이 GPU로 계산을 시작한 일이
  13번 있었고, 그때마다 이 프로그램은 채굴을 일시 중지했습니다. 첫 번째 풀에서는 같은 일이 6번 있었고, 그때마다 채굴을 일시 중지했으며,
  일시 중지가 끝난 뒤에는 매번 셰어가 다시 받아들여졌습니다.
* Windows용 버전 자체는 첫 번째 풀에서 TLS로, `--background`를 지정해 35분 동안 실행했습니다. 그 35분 동안 이 버전은 수수료용 로그인으로 넘어갔다가
  돌아오는 전환을 한 번 했습니다. 사용자의 로그인에서는 하나를 제외한 모든 셰어가 받아들여졌습니다. 그 하나는 도착했을 때 풀이 이미 다음 작업으로 넘어가 있었습니다(`SHARE STALE`). 수수료용 로그인에 머문 36초 동안에는 셰어가 하나도 발견되지 않았습니다. 그 밖의 실행은 이전의 여러 버전으로 한 것입니다.
* Linux용 버전: WSL2에서만 확인함(자체 테스트, 이 프로그램에 내장된 테스트용 풀, 그리고 첫 번째 풀에서 TLS로 35분 동안 한 실행).
  그 35분 동안 이 버전은 수수료용 로그인으로 넘어갔다가 돌아오는 전환을 한 번 했습니다. 사용자의 로그인에서는 모든 셰어가
  받아들여졌습니다. 수수료용 로그인에서는 셰어가 하나 발견되었고, 그 셰어는 받아들여졌습니다. Linux로 직접 부팅하는 PC에서는 이 버전을 실행해 본 적이 없습니다.
* 아직 확인하지 않음: 2시간을 넘는 연속 실행, 다른 풀, 다른 GPU, GPU가 여러 개인 경우,
  CUDA Toolkit도 Visual Studio도 한 번도 설치된 적이 없는 PC.

초기 버전으로 여겨 주세요.

## 라이선스

ISC입니다. `LICENSE`를 참고하세요. 제3자 구성 요소에는 각각의 라이선스가 적용됩니다.
`THIRD_PARTY_NOTICES.md`와 `THIRD_PARTY_LICENSES.txt`를 참고하세요.

이 소프트웨어는 있는 그대로 제공되며, 어떠한 보증도 없습니다. 사용에 따른 책임은 사용자에게 있습니다.
