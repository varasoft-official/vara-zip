# VARA ZIP

**광고 없는 무료 윈도우 압축 프로그램.** ZIP, 7Z, RAR, ALZ, EGG, TAR, ISO 같은 압축 파일을 풀고, ZIP과 7Z로 압축합니다. 배너도, 팝업도, 끼워 넣는 설치도 없습니다.

VARA ZIP은 주식회사 바라소프트가 만든 윈도우용 압축 프로그램입니다. 지금은 **시험판**이며 무료로 쓸 수 있습니다.

> 이 저장소에는 설치 파일만 있습니다. 소스 코드는 공개하지 않습니다.

| 항목 | 내용 |
| :--- | :--- |
| 최신 버전 | 0.2.68 시험판 (2027-01-02) |
| 가격 | 무료 (시험판), 광고 없음 |
| 운영체제 | 64비트 윈도우 10, 11 |
| 설치 파일 크기 | 4.0MB |
| 홈페이지 | https://zip.vara.co.kr |
| 만든 곳 | 주식회사 바라소프트 (https://vara.co.kr) |

---

## 목차

- [내려받기](#내려받기)
- [주요 기능](#주요-기능)
- [지원 형식](#지원-형식)
- [시스템 요구 사항](#시스템-요구-사항)
- [설치와 제거](#설치와-제거)
- [설치할 때 파란 경고 화면(SmartScreen)이 나올 때](#설치할-때-파란-경고-화면smartscreen이-나올-때)
- [사용법](#사용법)
- [자주 묻는 질문](#자주-묻는-질문)
- [버전 기록](#버전-기록)
- [사용 조건](#사용-조건)
- [문의](#문의)

---

## 내려받기

**[최신 릴리스 내려받기](https://github.com/varasoft-official/vara-zip/releases/latest)**

릴리스 화면 아래 「Assets」에서 둘 중 하나를 받습니다.

| 파일 | 설명 | 이런 분께 |
| :--- | :--- | :--- |
| `VARAZIP-<버전>-setup.exe` | **설치판.** 설치할 때 압축 파일 연결(두 번 클릭으로 열기)과 탐색기 우클릭 메뉴를 함께 등록합니다. 시작 메뉴에 바로 가기를 만들고, 바탕 화면 바로 가기는 고를 수 있습니다. | 대부분의 사용자 |
| `VARAZIP-<버전>-portable.zip` | **무설치판.** 압축을 풀고 `VARAZIP.exe`를 바로 실행합니다. 설치 과정이 없으므로 파일 연결과 우클릭 메뉴 등록 과정도 거치지 않습니다. 명령줄 도구 `vz.exe`, 사용설명서, 라이선스 문서가 함께 들어 있습니다. | 설치 없이 잠깐 쓰거나 이동식 저장장치에 넣어 다닐 분 |

같은 파일은 홈페이지 https://zip.vara.co.kr 에서도 받을 수 있습니다. 각 릴리스 본문에 파일마다 SHA-256 값을 적어 두었으니, 받은 파일이 바뀌지 않았는지 확인할 수 있습니다.

```powershell
# PowerShell 에서 받은 파일의 SHA-256 값 보기
Get-FileHash .\VARAZIP-0.2.68-setup.exe -Algorithm SHA256
```

---

## 주요 기능

### 풀기
- ZIP, 7Z, RAR, ALZ, EGG, TAR 계열, CAB, ISO, WIM, MSI, DEB, RPM, 가상 디스크 등을 풉니다 (자세한 목록은 [지원 형식](#지원-형식)).
- 압축 파일을 두 번 클릭하면 풀지 않고 안의 파일을 먼저 볼 수 있습니다.
- 탐색기에서 오른쪽 클릭으로 창을 열지 않고 바로 풉니다.
  - **알아서 풀기**: 안에 여러 개가 들어 있을 때만 새 폴더를 만들어 풉니다.
  - **여기에 풀기**: 지금 폴더에 그대로 풉니다.
- 필요한 파일만 창에서 끌어다 탐색기에 놓아 꺼낼 수 있습니다.
- 나눠서 압축한 파일과 자동 풀림(EXE) 파일도 풉니다.

### 압축
- ZIP, 7Z, TAR 계열(TAR, TAR.GZ, TAR.XZ, TAR.ZST, TAR.BZ2), GZ, XZ, ZST, BZ2로 압축합니다.
- VARA ZIP 전용 형식(.vara)으로 더 작게 압축할 수 있습니다. 같은 내용의 파일은 한 번만 담고, 암호를 걸면 파일 이름까지 숨깁니다. VARA ZIP에서만 열리므로 다른 사람에게 보낼 파일은 ZIP이나 7Z로 만드세요.
- 파일이나 폴더를 오른쪽 클릭해 **[‘이름.zip’으로 압축]**을 고르면 바로 만들어집니다.
- **[압축하기...]**에서 형식, 압축 수준, 암호, 나눌 크기를 정할 수 있습니다.
- 파일을 VARA ZIP 창에 끌어다 놓아도 압축할 수 있습니다.
- ZIP은 파일을 나눠 여러 CPU 코어에서 동시에 압축합니다. 큰 파일 하나도 1MB 단위로 나눠 처리합니다. 만들어진 파일은 표준 ZIP이라 다른 프로그램에서도 열립니다.

### 암호
- ZIP과 7Z에 AES-256 암호를 걸 수 있습니다. ZIP은 AES-256이 기본입니다.
- 윈도우 탐색기로 열어야 하는 상대에게는 ZipCrypto를 고를 수 있지만 안전하지 않습니다.
- 암호는 어디에도 저장하지 않습니다. 잊어버리면 되찾을 수 없습니다.

### ZIP 안의 파일 고치기
- ZIP을 연 상태에서 파일을 추가하고, 삭제하고, 이름을 바꿀 수 있습니다.
- 안의 파일을 두 번 클릭해 고친 뒤 저장하고 돌아오면, 압축 파일에도 저장할지 묻습니다.

### 한글 파일 이름
- ZIP 안의 파일 이름이 어떤 문자 방식으로 적혔는지 스스로 알아보고 한국어, 일본어, 중국어, UTF-8 가운데 맞는 것을 고릅니다.
- 틀렸을 때는 **[보기 > 파일 이름 언어]**에서 직접 고를 수 있습니다: 한국어 (949), 유니코드 (UTF-8), 일본어 (932), 중국어 간체 (936), 중국어 번체 (950), 서유럽 (1252), 키릴 (866), 그리고 「자동」.
- 맥에서 만든 압축 파일처럼 한글이 자음과 모음으로 나뉘어(「ㅎㅏㄴㄱㅡㄹ」) 저장된 이름은 「한글」로 합쳐서 보여 주고 풉니다.

### 손상된 ZIP 복구
- **[풀기 > 손상된 ZIP 복구]**는 손상된 ZIP에서 읽을 수 있는 파일만 모아 새 ZIP을 만듭니다.

### 명령줄 도구 `vz.exe`
- 설치 폴더(무설치판은 묶음 안)의 `vz.exe`로 압축, 풀기, 목록 보기, 검사, ZIP 안 삭제·이름 변경, 손상된 ZIP 복구를 할 수 있습니다.
- 사용법은 `vz help`에 나옵니다.

```text
vz a 결과.zip 폴더              압축 (ZIP 이 이미 있으면 그 안에 추가)
vz a -fmt:7z -p 결과.7z 폴더     7Z 로 압축하고 암호 걸기 (-p 만 쓰면 암호를 물어봄)
vz x -o:풀위치 받은파일.7z       풀기
vz l 받은파일.rar               목록 보기
vz t 받은파일.zip               검사
vz fix 손상.zip 결과.zip         손상된 ZIP 복구
vz x -cp:949 옛파일.zip          파일 이름을 한국어(CP949)로 읽어 풀기
```

### 광고 없음
- 프로그램 안에도 설치 과정에도 광고가 없고, 다른 프로그램을 함께 설치하지 않습니다.

### 아직 없는 기능
- RAR은 풀기만 됩니다. UnRAR 라이선스가 RAR을 만드는 데 쓰는 것을 금지하기 때문입니다.
- 자동 풀림(EXE) 파일 만들기와 암호 관리자는 없습니다.
- 맥과 리눅스 버전은 없습니다.

---

## 지원 형식

자주 쓰는 형식은 대부분 풉니다. 아래 표가 지금 버전(0.2.68) 기준의 전체 범위입니다.

### 풀 수 있는 형식

| 형식 | 풀기 |
| :--- | :--- |
| ZIP | 지원 |
| 7Z | 지원 |
| RAR | 지원 (풀기만) |
| TAR, GZ, BZ2, Z | 지원 |
| XZ, LZMA | 지원 |
| ZST | 지원 |
| LZ4, BR | 지원 |
| CAB | 지원 |
| ISO | 지원 |
| DEB | 지원 |
| ALZ | 지원 |
| 나눠서 압축한 파일, 자동 풀림(EXE) | 지원 |
| EGG | 지원 |
| LZH | 지원 (lh2, lh3 등 아주 오래된 일부 방식 제외) |
| ARJ, ACE | 지원 |
| UUE | 지원 |
| WIM, ESD, SWM | 지원 (암호화된 윈도우 업데이트용 ESD 제외) |
| MSI, NSIS 설치 파일 | 지원 |
| RPM, CPIO | 지원 |
| DMG | 지원 |
| VHD, VHDX, VMDK, QCOW2, VDI | 지원 |
| 디스크 이미지 (NTFS, FAT, exFAT, ext, HFS+, APFS) | 지원 |
| VARA (전용 형식) | 지원 |

- 풀지 못하는 것: 암호화된 윈도우 업데이트용 ESD, 아주 오래된 일부 LZH 방식(lh2, lh3 등), 옛 ZIP 압축 방식 일부, PKWARE 강력 암호화(Strong Encryption)로 잠긴 ZIP.

### 압축할 수 있는 형식

| 형식 | 압축 | 암호 |
| :--- | :--- | :--- |
| ZIP | 지원 | AES-256 (기본), ZipCrypto |
| 7Z | 지원 | AES-256 |
| TAR, TAR.GZ, TAR.XZ, TAR.ZST, TAR.BZ2 | 지원 | 없음 |
| GZ, XZ, ZST, BZ2 | 지원 | 없음 |
| VARA (전용 형식, VARA ZIP에서만 열림) | 지원 | AES-256-GCM (파일 이름까지 숨김) |
| RAR | 안 됨 (풀기만) | |

---

## 시스템 요구 사항

| 항목 | 내용 |
| :--- | :--- |
| 운영체제 | 64비트 윈도우 10, 윈도우 11 (32비트 윈도우와 윈도우 10보다 오래된 윈도우에서는 설치 파일이 설치를 멈춥니다) |
| 권한 | 관리자 권한 없이 사용자별로 설치됩니다 |
| 설치 위치 | `%LOCALAPPDATA%\Programs\VARA ZIP` |
| 맥, 리눅스 | 아직 없습니다 |

ARM 윈도우에서는 탐색기 우클릭 메뉴가 동작하지 않습니다. 시험판이므로 중요한 파일은 원본을 남겨 두고 쓰세요.

---

## 설치와 제거

### 설치
1. [최신 릴리스](https://github.com/varasoft-official/vara-zip/releases/latest)에서 `VARAZIP-<버전>-setup.exe`를 받습니다.
2. 받은 파일을 실행합니다. 파란 경고 화면이 나오면 [아래 안내](#설치할-때-파란-경고-화면smartscreen이-나올-때)대로 넘어갑니다.
3. 설치를 마치면 압축 파일 연결과 탐색기 우클릭 메뉴가 등록됩니다.
4. **처음 한 번**: 설치한 뒤 압축 파일을 처음 두 번 클릭하면 윈도우가 어떤 앱으로 열지 묻습니다. **[VARA ZIP]**을 고르고 **[항상]**을 누르면 다음부터 바로 열립니다. 형식(ZIP, 7Z 등)마다 한 번씩 묻습니다.
   - 묻지 않고 다른 프로그램이 열리면 VARA ZIP의 **[설정]**에서 윈도우 기본 앱 설정을 열어 바꾸세요.

새 버전으로 바꿀 때는 새 설치 파일을 그대로 실행하면 같은 자리에 덮어 설치됩니다.

### 무설치판
1. `VARAZIP-<버전>-portable.zip`을 받아 원하는 폴더에 풉니다.
2. `VARAZIP.exe`를 실행합니다.

### 제거
- 윈도우 **[설정 > 앱]**의 앱 목록에서 **VARA ZIP**을 골라 제거합니다. 또는 설치 폴더의 `제거.exe`를 실행합니다.
- 제거하면 파일 연결과 우클릭 메뉴 등록을 함께 지웁니다. VARA ZIP의 설정에서 켠 「윈도우 11 우클릭 메뉴를 예전 방식으로」도 제거할 때 함께 되돌립니다.
- 무설치판은 푼 폴더를 지우면 됩니다.

---

## 설치할 때 파란 경고 화면(SmartScreen)이 나올 때

아직 코드 서명(만든 곳을 윈도우에 증명하는 인증서)을 하지 않아서, 윈도우가 처음 보는 프로그램으로 보고 실행을 한 번 막습니다. 아래 순서로 누르면 설치됩니다.

1. ‘Windows의 PC 보호’ 화면이 뜨면 글 아래의 **추가 정보** (More info)를 누릅니다.
2. 앱 이름이 `VARAZIP-<버전>-setup.exe`인지 보고 **실행** (Run anyway)을 누릅니다. 서명이 없어서 게시자는 ‘알 수 없는 게시자’로 나옵니다.

받은 파일이 바뀌지 않았는지는 각 릴리스에 적힌 SHA-256 값으로 확인할 수 있습니다. 실제 화면은 홈페이지의 [설치 경고 안내](https://zip.vara.co.kr/#install)에서 볼 수 있습니다.

---

## 사용법

### 압축 풀기
- **두 번 클릭**: 압축 파일을 두 번 클릭하면 안의 파일이 보입니다. **[풀기]**를 누르면 풉니다.
- **오른쪽 클릭**: 탐색기에서 압축 파일을 오른쪽 클릭해 **[알아서 풀기]** 또는 **[여기에 풀기]**를 고르면 창을 열지 않고 바로 풉니다.
- **끌어 내기**: 필요한 파일만 VARA ZIP 창에서 끌어다 탐색기에 놓습니다.

### 압축하기
- **오른쪽 클릭**: 파일이나 폴더를 오른쪽 클릭해 **[‘이름.zip’으로 압축]**을 고르면 바로 만들어집니다.
- **자세히 정하기**: **[압축하기...]**에서 형식, 압축 수준, 암호, 나눌 크기를 정합니다.
- **끌어 넣기**: 파일을 VARA ZIP 창에 끌어다 놓습니다.

### 윈도우 11에서 우클릭 메뉴가 안 보일 때
윈도우 11은 오른쪽 클릭 메뉴를 줄여서 보여 주기 때문에 **[추가 옵션 표시]**를 눌러야 VARA ZIP 메뉴가 나옵니다. 바로 나오게 하려면 다음과 같이 합니다.

1. VARA ZIP의 **[설정]**을 엽니다. 「탐색기 우클릭 메뉴」 아래에 설정이 있습니다.
2. **「윈도우 11 우클릭 메뉴를 예전 방식으로」**를 켭니다. 「우클릭 메뉴에 VARA ZIP 넣기」도 켜져 있어야 합니다.
3. 윈도우에서 로그아웃했다가 다시 로그인합니다.

이 설정은 VARA ZIP 메뉴만이 아니라 윈도우 11의 오른쪽 클릭 메뉴 전체를 예전 모양으로 바꿉니다. 지금 로그인한 사용자에게만 적용되고, 설정을 끄면 원래 메뉴로 돌아갑니다.

### 한글 파일 이름이 깨질 때
1. VARA ZIP으로 압축 파일을 엽니다. 다른 프로그램이 열리면 VARA ZIP을 실행하고 **[열기]**로 파일을 고르세요.
2. 대부분은 스스로 알아봐서 그대로 풀면 됩니다.
3. 깨져 보이면 **[보기 > 파일 이름 언어]**에서 압축 파일을 만든 쪽의 언어를 고릅니다.
4. 이름이 바르게 보이면 **[풀기]**를 누릅니다.

명령줄에서는 `vz.exe`에 `-cp:949`처럼 코드페이지 번호를 줍니다 (949 한국어, 932 일본어, 936 중국어, 65001 UTF-8).

### 손상된 ZIP
**[풀기 > 손상된 ZIP 복구]**를 고르면 읽을 수 있는 파일만 모아 새 ZIP을 만듭니다.

더 많은 사용법은 홈페이지 [사용법](https://zip.vara.co.kr/guides/)에 있습니다.

---

## 자주 묻는 질문

<details>
<summary><b>모든 압축 파일을 풀 수 있나요?</b></summary>

자주 쓰는 형식은 대부분 풀 수 있습니다. ZIP, 7Z, RAR, ALZ, EGG부터 ISO, WIM, MSI, 가상 디스크까지 위 [지원 형식](#지원-형식) 표에 적은 형식을 지원합니다. 다만 암호화된 윈도우 업데이트용 ESD와 아주 오래된 일부 LZH 방식(lh2, lh3 등)은 풀지 못합니다.
</details>

<details>
<summary><b>RAR로 압축할 수도 있나요?</b></summary>

RAR은 풀기만 됩니다. UnRAR 라이선스가 RAR을 만드는 데 쓰는 것을 금지하기 때문입니다.
</details>

<details>
<summary><b>ZIP은 어떻게 압축하나요?</b></summary>

파일을 나눠 여러 CPU 코어에서 동시에 압축합니다. 큰 파일 하나도 1MB 단위로 나눠 처리합니다. 만들어진 파일은 표준 ZIP이라 다른 프로그램에서도 열립니다.
</details>

<details>
<summary><b>설치할 때 경고가 나오면 어떻게 하나요?</b></summary>

아직 코드 서명을 하지 않아 윈도우가 ‘Windows의 PC 보호’ 화면을 띄울 수 있습니다. 공식 경로(이 저장소의 릴리스 또는 https://zip.vara.co.kr)에서 받은 파일이라면 [추가 정보]를 누른 뒤 [실행]을 누르세요. 릴리스에 적힌 SHA-256 값으로 파일이 바뀌지 않았는지 확인할 수 있습니다. 자세한 순서는 [위 안내](#설치할-때-파란-경고-화면smartscreen이-나올-때)를 보세요.
</details>

<details>
<summary><b>어떤 컴퓨터에서 쓸 수 있나요?</b></summary>

64비트 윈도우 10과 11용이며 관리자 권한 없이 설치됩니다. 시험판이라 중요한 파일은 원본을 남겨 두고 쓰세요. 맥과 리눅스 버전은 아직 없습니다.
</details>

<details>
<summary><b>무료인가요? 회사에서 써도 되나요?</b></summary>

네. 집에서도 회사에서도 무료로 쓸 수 있습니다. 프로그램 안에 광고가 없고, 다른 프로그램을 함께 설치하지도 않습니다. 지금은 시험판이라 중요한 파일은 원본을 남겨 두고 쓰세요.
</details>

<details>
<summary><b>압축을 풀었더니 한글 파일 이름이 깨져요</b></summary>

대부분은 VARA ZIP이 스스로 알아봅니다. 그래도 깨져 보이면 [보기 > 파일 이름 언어]에서 압축 파일을 만든 쪽의 언어를 고르세요. 위 [한글 파일 이름이 깨질 때](#한글-파일-이름이-깨질-때)에 자세히 적었습니다.
</details>

<details>
<summary><b>ALZ 파일도 풀 수 있나요?</b></summary>

네, ALZ와 EGG 둘 다 풀 수 있습니다.
</details>

<details>
<summary><b>ZIP에 암호를 걸 수 있나요?</b></summary>

[압축하기...]에서 암호를 정하면 됩니다. ZIP은 AES-256이 기본입니다. 윈도우 탐색기로 열어야 하는 상대에게는 ZipCrypto를 고를 수 있지만 안전하지 않습니다. 암호는 어디에도 저장하지 않으므로 잊어버리면 되찾을 수 없습니다.
</details>

<details>
<summary><b>윈도우 11에서 우클릭 메뉴에 안 보여요</b></summary>

윈도우 11에서는 오른쪽 클릭 뒤 [추가 옵션 표시]를 눌러야 나옵니다. 바로 나오게 하는 방법은 위 [윈도우 11에서 우클릭 메뉴가 안 보일 때](#윈도우-11에서-우클릭-메뉴가-안-보일-때)에 있습니다.
</details>

<details>
<summary><b>소스 코드를 볼 수 있나요?</b></summary>

이 저장소에는 설치 파일만 있습니다. 소스 코드는 공개하지 않습니다. 프로그램에 들어 있는 오픈소스 구성요소와 그 라이선스는 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 적었습니다.
</details>

---

## 버전 기록

| 버전 | 날짜 | 주요 내용 |
| :--- | :--- | :--- |
| [0.2.68](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.68) | 2027-01-02 | ZIP 고치기에서 파일을 잃던 경우 막음 |
| [0.2.67](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.67) | 2027-01-02 | 드문 꼴의 XZ·TAR 고치기 결함 고침 |
| [0.2.66](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.66) | 2027-01-02 | TAR 계열 검사 빠르게 |
| [0.2.65](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.65) | 2027-01-02 | XZ 풀기 빠르게, 메모리 절반 |
| [0.2.64](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.64) | 2027-01-02 | TAR 계열도 안의 내용 고치기 |
| [0.2.63](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.63) | 2027-01-02 | ZIP 수준 8이 7보다 커지던 것 고침 |
| [0.2.62](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.62) | 2027-01-02 | 암호 걸린 7Z·VARA도 다시 압축 없이 고침 |
| [0.2.61](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.61) | 2027-01-02 | 파일 많은 VARA 열기 두 배 빠름 |
| [0.2.60](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.60) | 2027-01-02 | VARA에서 지우기도 다시 압축 없이 |
| [0.2.59](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.59) | 2027-01-02 | 7Z 안 고치기가 훨씬 빠름 |
| [0.2.58](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.58) | 2027-01-02 | VARA에 더하기·이름 바꾸기가 다시 압축 없이 |
| [0.2.57](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.57) | 2027-01-02 | 명령줄 목록 보기 두 배 빠름 |
| [0.2.56](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.56) | 2027-01-02 | 해시 명령이 폴더를 받음, 나란히 셈 |
| [0.2.55](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.55) | 2027-01-02 | 깨진 TAR.BZ2·ZST 손상 안내 |
| [0.2.54](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.54) | 2027-01-02 | 풀 위치 안내 고침 |
| [0.2.53](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.53) | 2027-01-02 | VARA 압축 취소가 바로 멈춤 |
| [0.2.52](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.52) | 2027-01-02 | 명령줄 안내 문구 고침 |
| [0.2.51](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.51) | 2027-01-02 | 복구 메뉴 안내, 정보 창 형식 목록 고침 |
| [0.2.50](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.50) | 2027-01-02 | 압축 창 이름·확장자 처리 고침 |
| [0.2.49](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.49) | 2027-01-02 | 없는 파일·빈 찾기 결과 안내 |
| [0.2.48](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.48) | 2027-01-02 | 풀기 끝 알림, 압축률·경로 표시 고침 |
| [0.2.47](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.47) | 2027-01-02 | 창에서 7Z·VARA 안 고치기 |
| [0.2.46](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.46) | 2027-01-01 | 해시 보기(vz h), 목록 합계 |
| [0.2.45](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.45) | 2027-01-01 | 7Z·VARA 안 고치기 3~6배 빠르게 |
| [0.2.44](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.44) | 2027-01-01 | 표준 출력으로 풀기(-so) |
| [0.2.43](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.43) | 2027-01-01 | 명령줄에서 7Z·VARA 안 고치기 |
| [0.2.42](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.42) | 2027-01-01 | ZIP 수정 시각을 원본과 똑같이 |
| [0.2.41](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.41) | 2027-01-01 | 일부 NSIS 설치 파일 풀기 고침 |
| [0.2.40](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.40) | 2027-01-01 | 7Z의 Deflate64·바이트 교환 필터 풀기 |
| [0.2.39](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.39) | 2027-01-01 | 형식 이름 바로잡기(복합 문서, AR) |
| [0.2.38](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.38) | 2027-01-01 | CHM(윈도우 도움말) 열기 |
| [0.2.37](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.37) | 2027-01-01 | TAR 희소 파일 |
| [0.2.36](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.36) | 2027-01-01 | 덮어쓰기 물음의 취소·다시 묻기 |
| [0.2.35](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.35) | 2027-01-01 | 명령줄 덮어쓰기 물음 |
| [0.2.34](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.34) | 2027-01-01 | 명령 창 진행률 줄 |
| [0.2.33](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.33) | 2027-01-01 | 명령 창 글자 설정 되돌리기, 목록 파일 |
| [0.2.32](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.32) | 2027-01-01 | 권한 없는 폴더 안내, 빈 폴더 정리 |
| [0.2.31](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.31) | 2027-01-01 | 풀 위치 끝 빈칸, 겹친 이름 번호 |
| [0.2.30](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.30) | 2027-01-01 | 나뉜 CAB, AR 긴 이름 |
| [0.2.29](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.29) | 2027-01-01 | 풀 때 빼기 옵션, 빈 폴더 정리 |
| [0.2.28](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.28) | 2027-01-01 | 1초 아래 시각 보존 |
| [0.2.27](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.27) | 2027-01-01 | 멈출 때 임시 파일 정리 |
| [0.2.26](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.26) | 2027-01-01 | ZIP의 2038년 이후 날짜, 같은 곳에 다시 풀기 |
| [0.2.25](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.25) | 2027-01-01 | 빠진 분할 조각 이름 알림, UTF-8 이름 보존 |
| [0.2.24](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.24) | 2027-01-01 | -로 시작하는 파일 이름, ZIP 목록 손상 알림 |
| [0.2.23](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.23) | 2027-01-01 | 숨김 폴더 속성, 여러 압축 파일 한 번에 |
| [0.2.22](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.22) | 2027-01-01 | 분할 압축 다시 만들기, 명령줄 안내 |
| [0.2.21](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.21) | 2027-01-01 | 읽기 전용 ZIP 보호, 빠진 RAR 조각 이름 |
| [0.2.20](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.20) | 2026-12-31 | 같은 이름의 파일·폴더 풀기, 명령줄 확장자 처리 |
| [0.2.19](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.19) | 2026-12-31 | 러시아어·서유럽 옛 파일 이름 |
| [0.2.18](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.18) | 2026-12-31 | 건너뛴 링크 알림, 명령줄 * 조건·고른 파일만 검사 |
| [0.2.17](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.17) | 2026-12-31 | 같은 파일 중복 저장, 한글 설명 깨짐, 명령줄 이름 바꾸기·암호·목록 |
| [0.2.16](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.16) | 2026-12-31 | 있는 압축 파일을 말없이 덮어쓰지 않음, 분할 조각 누락 안내 |
| [0.2.15](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.15) | 2026-12-31 | 잘린 ZIP 마지막 파일 살리기, 깨진 TAR.ZST에서 멀쩡한 파일 풀기 |
| [0.2.14](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.14) | 2026-12-31 | 보조 모니터의 작은 아이콘·크게 열리던 창 고침, 분할 압축 이름으로 열기 |
| [0.2.13](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.13) | 2026-12-31 | 이어 붙인 XZ·덧붙은 GZ·BZ2 끝까지 풀기, 여러 모니터 화면 바로잡음 |
| [0.2.12](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.12) | 2026-12-31 | 끝이 잘린 ZIP 검사 경고, 오류 안내 우리말로, 체크 상자 새로 그림 |
| [0.2.11](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.11) | 2026-12-31 | ZST 풀기 2배 이상 빠르게, 파일 하나 .bz2 만들기, 화면 표시 문제 다섯 가지 수정 |
| [0.2.10](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.10) | 2026-12-31 | 화면에서 찾은 문제 네 가지 수정, 목록 상자 새로 그림, tar.bz2 2.5% 작게 |
| [0.2.9](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.9) | 2026-12-30 | XZ 만들기 진행 표시가 100%에서 멈춰 보이던 것과 .xz 크기가 0 B로 나오던 것을 고침 |
| [0.2.8](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.8) | 2026-12-30 | tar.xz·.xz 만들기를 자체 압축 엔진으로(212MB 묶음 보통 11.2초 → 3.6초, 최대 62.9초 → 4.9초) |
| [0.2.7](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.7) | 2026-12-30 | BZ2·tar.bz2 풀기를 여러 코어로 나눠 풂(1GB 글 .bz2 검사 18.7초 → 2.1초), XZ 풀기는 코어를 끝까지 씀(1GB 글 tar.xz 0.64초 → 0.54초) |
| [0.2.6](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.6) | 2026-12-30 | 큰 파일이 든 7Z 풀기가 빨라짐(340MB 동영상 7Z 검사 0.59초 → 0.44초, 1GB 글 7Z 1.18초 → 1.07초), .vara 는 CPU 에 맞는 경로를 골라 씀 |
| [0.2.5](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.5) | 2026-12-29 | 작은 파일이 많은 solid RAR 풀기가 빨라짐(28,497개 검사 0.94초 → 0.69초), 스레드 하나일 때 RAR 풀기 25~40% 빨라짐, 드문 조건의 RAR 오판 가능성 수정 |
| [0.2.4](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.4) | 2026-12-29 | RAR 풀기가 한 번 더 빨라짐(파일 28,497개 검사 2.4초 → 0.23초, 1GB 글 파일 1.1초 → 0.88초). 만드는 파일은 그대로 |
| [0.2.3](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.3) | 2026-12-29 | RAR 풀기가 빨라짐(1GB 글 파일 검사 1.8초 → 1.1초). 만드는 파일은 0.2.2 와 같음 |
| [0.2.2](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.2) | 2026-12-29 | 전용 형식 .vara 와 7Z 압축·풀기가 여러 CPU 코어를 더 고르게 써서 빨라짐, ZIP·7Z 「최대」는 더 작게. 0.2.2 로 만든 .vara 는 0.2.1 에서도 열림 |
| [0.2.1](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.1) | 2026-12-24 | 전용 형식 .vara 를 더 작게: 블록마다 두 가지 압축 방식 가운데 더 작은 쪽을 고르고, 내용이 달라지는 자리에서 블록을 나눔. 0.2.1 로 만든 .vara 는 0.2.1 이상에서 열림 |
| [0.2.0](https://github.com/varasoft-official/vara-zip/releases/tag/v0.2.0) | 2026-12-23 | 풀 수 있는 형식 추가(ARJ, ACE, WIM, MSI, NSIS, RPM, CPIO, DMG, 가상 디스크 등), 7Z 압축·풀기 엔진을 직접 만들어 교체, ZIP 「최대」와 RAR 풀기 속도 개선, 전용 형식 .vara 추가 |
| [0.1.2](https://github.com/varasoft-official/vara-zip/releases/tag/v0.1.2) | 2026-12-22 | 7Z 압축·풀기에서 여러 CPU 코어를 더 고르게 쓰도록 개선, 이미 압축된 파일(동영상 등) 판별 보완, 처음 열 때 기본 앱 고르기 안내. zip.vara.co.kr 에 처음 공개한 버전 |
| 0.1.1 | 2026-12-22 | 공개 전 내부 버전(배포 안 함). 옛 한글(CP949) 이름이 든 CAB 의 파일 이름이 깨지던 문제 수정 |
| 0.1.0 | 2026-12-22 | 공개 전 내부 버전(배포 안 함). 첫 시험판. 화면, 탐색기 우클릭 메뉴, 파일 연결, 끌어 넣기·끌어 내기, 명령줄 도구 `vz.exe` |

각 버전의 자세한 내용과 파일별 SHA-256 값은 [릴리스 목록](https://github.com/varasoft-official/vara-zip/releases)에 있습니다.

---

## 사용 조건

VARA ZIP은 무료로 쓸 수 있으나 저작권은 주식회사 바라소프트에 있으며, 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.

프로그램에 들어 있는 오픈소스 구성요소의 목록과 라이선스 원문은 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다.

---

## 문의

- 이메일: support@vara.co.kr
- 홈페이지: https://zip.vara.co.kr
- 회사: https://vara.co.kr (주식회사 바라소프트)

잘못된 내용이나 풀리지 않는 압축 파일이 있으면 support@vara.co.kr 로 알려 주세요.
