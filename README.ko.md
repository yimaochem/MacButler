<div align="center">

![MacButler 배너](docs/images/banner.png)

# Mac管家 · MacButler

**Hackintosh 및 정품 Mac(Intel / Apple Silicon)을 위한 macOS 시스템 관리·하드웨어 제어 도구**

시스템 모니터링 · 성능 및 팬 · AlienFX 조명 · 드라이버 업데이트 · 휴대폰 연결

![version](https://img.shields.io/badge/version-2.3.386-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ 최신 버전 2.3.386 다운로드**](https://github.com/yimaochem/MacButler/releases/download/v2.3.386/MacButler-2.3.386.dmg) · [업데이트 노트](https://github.com/yimaochem/MacButler/releases/tag/v2.3.386) · [변경 로그](CHANGELOG.md) · [QQ 그룹에서 다운로드](https://qm.qq.com/q/ruk08zQTZg)

</div>

---

Mac管家(MacButler)는 Hackintosh와 정품 Mac(Intel / Apple Silicon)을 위한 macOS 시스템 관리 및 하드웨어 제어 도구입니다. **실시간 모니터링, 성능 모드와 팬 제어, 조명 제어, 드라이버 업데이트, 원클릭 진단, EFI 백업, 휴대폰 연결**을 하나의 네이티브 SwiftUI 앱에 담았습니다. 총 14개 페이지이며 사이드바 항목은 자유롭게 표시/숨김할 수 있습니다.

팬, 센서, 키보드 백라이트, 배터리, GPU 텔레메트리는 가능한 한 실제 하드웨어 채널에서 직접 읽습니다. Alienware 실기 튜닝에서 출발해 현재 **24개 기종 프로필**(Alienware, Lenovo Legion, Dell, HONOR, ASUS TUF, 정품 Mac, 데스크톱)을 지원합니다. 읽을 수 없는 항목은 "사용 불가 / 해당 없음"과 이유를 표시하며 가짜 값으로 채우지 않습니다. 다른 기종 사용자는 "원클릭 진단"으로 진단 패키지를 보내 지원 범위 확장에 참여할 수 있습니다.

> **설치 팁**: 첫 실행 시 Gatekeeper에 의해 차단되면 `Mac管家.app`을 마우스 오른쪽 버튼으로 클릭 → "열기"를 선택하세요. 빌드는 개발자 자체 서명이며 공증되지 않았습니다.

## 인터페이스 미리보기

| 시스템 개요 | 성능 모드 | 조명 제어 |
|:---:|:---:|:---:|
| ![시스템 개요](docs/images/overview.png) | ![성능 모드](docs/images/performance.png) | ![조명 제어](docs/images/lighting.png) |
| 한 화면에서 전체 상태 확인 | 5단계 냉각 + 스마트 자동 전환 | AlienFX 영역 조명과 마우스 설정 |

> 스크린샷은 Mac管家 2.3.364 실기 화면(블랙·블루 테마, 1180×812)에서 캡처했으며 후보정하지 않았습니다.

## 주요 기능

- **모니터링**: 시스템 개요(기종, CPU / GPU, 팬, 배터리, 디스크, 샘플링 상태), 실시간 모니터링(15분 온도 곡선, 네트워크 속도, 프로세스 순위), 원클릭 진단(읽기 전용 점검 및 사용 불가 사유 표시).
- **조정**: 성능 모드(5단계 냉각, 스마트 자동 전환, 수동 / 최대 팬), 조명 제어(AlienFX 본체 / 키보드 / 마우스 영역 조명, 밝기, 마우스 버튼과 DPI), 제어판(메뉴 막대 아이콘, 표시 항목, 순서, 실시간 미리보기), 네트워크 복구(Cloudflare 속도 측정, 진단, 항목별 되돌리기 가능한 복구).
- **유지 관리**: 정리(시스템 / 브라우저 / 개발 도구 캐시와 로그, 파일 캐시 해제), 앱 관리(크기순 보기, 위치 확인, 제거, 업데이트 확인), 드라이버 업데이트(NullMoth / WhateverXe, AMD 드라이버, NootedRed / NootRX 상태), 백업 센터(OC-ESP EFI 읽기 전용 백업, 폴더 / APFS 컨테이너 디스크 이미지 생성).
- **시스템**: 휴대폰 연결(유선 / 무선 미러링과 제어, PC 모드, 스크린샷, 클립보드), 고급 기능(디스플레이, 부팅, 성능, 입력 수정 항목과 상태·복구 안내), 설정(로그인 시 실행, 샘플링 간격, 알림 임계값, 사이드바 편집, 진단 패키지 내보내기).

## 지원 범위

| 플랫폼 / 기종 | 지원 범위 | 설명 |
|---|---|---|
| **Intel Hackintosh** | 공통 기능 | CPU / 메모리 / 디스크 / 배터리 / 부하 / 네트워크 모니터링과 휴대폰 연결. 검증된 Alienware는 전용 기능 추가 지원. |
| **정품 Intel Mac** | 공통 기능 + 정품 SMC 팬 | 공통 기능에 더해 정품 SMC 기종은 5단계 및 팬별 수동 제어(`FS!` / `F*Tg`)를 지원합니다. 진단 패키지로 재검증을 환영합니다. |
| **Apple Silicon** | 공통 기능 | 공통 모니터링과 휴대폰 연결 지원. CPU 주파수는 표시하지 않습니다. |
| **Alienware 시리즈** | 공통 + 전용 기능 | AlienFX 조명, EC 팬 곡선, 외장 GPU 전용 텔레메트리, 드라이버 업데이트 지원. 기준 기종은 Alienware m15 R6. |
| **기타 기종** | 단계적 적응 | 팬 채널을 자동 감지(AppleSMC / NCT6686D / NCT6791D / ThinkPad EC / Dell SMM / Dell-Alienware EC / Lenovo Legion EC / Honor EC / ASUS WMI). 미인식 기종은 안전한 읽기 전용으로 유지됩니다. |

> **데이터 기준**: GPU 사용률 / VRAM / 인코딩·디코딩은 해당 드라이버 채널과 IOAccelerator 통계에 의존합니다. 사용할 수 없으면 "사용 불가 / 읽기 없음"과 이유를 표시하며 가짜 수치를 보여주지 않습니다.

## 버전 2.3.386 업데이트

- **고정 속도 및 사용자 곡선 수정**: 빠른 버튼을 조용 / 냉각 / 균형 / 성능 / 최고 속도 5단으로 맞추고 이 Mac 범위에 맞게 제한했습니다. 고정 속도·사용자 곡선을 눌러도 편집 화면만 열리고 적용을 눌러야 기록합니다. 곡선은 노드 드래그, 빈 곳 클릭으로 추가, 좌표 배지와 노드 수 표시를 지원합니다.
- **팬별 수동 제어 및 읽기 검증**: 실제 2채널 PWM EC 기종에 팬별 수동 카드를 추가했습니다. 기록 후 각 채널을 읽어 비교하며 미러링·거부 시 실패로 처리하고 펌웨어에 제어를 반환합니다. NCT 다채널은 기존 팬별 카드를 유지합니다.
- **전 기종 적응 점검**: Dell / Alienware EC, NCT6686D/6687D/6791D, Uniwill, MSI, Legion, ASUS, HONOR, ThinkPad, Dell SMM, 표준 AppleSMC(흰색 Mac / T5810), 읽기 전용 EC를 확인했습니다. 비 PWM 백엔드에는 팬별 PWM 카드를 표시하지 않으며 Uniwill 하한을 25%로 맞췄습니다.

## 설치 및 첫 실행

1. [Releases](https://github.com/yimaochem/MacButler/releases)에서 최신 `MacButler-<버전>.dmg`를 다운로드하고 같은 페이지의 `SHA256.txt`로 검증할 수 있습니다.
2. DMG를 열고 `Mac管家.app`을 "응용 프로그램" 폴더로 드래그합니다.
3. 첫 실행 시 Gatekeeper가 차단하면 App을 마우스 오른쪽 버튼으로 클릭 → "열기" → 다시 "열기". 개발자 자체 서명이며 공증되지 않았습니다.
4. 팬 수동 제어, 네트워크 전환, 드라이버 업데이트, 백업 마운트 등은 처음 사용할 때 관리자 권한을 요청합니다. 마우스 버튼 매핑에는 "손쉬운 사용" 권한이 필요합니다.

자세한 사용법은 [`docs/操作说明书.md`](docs/操作说明书.md)(중국어) / [English](docs/操作说明书.en.md)를 참고하세요.

## 권한 및 개인정보

- **로컬 우선**: 모니터링 값, 설정, 로그, 캐시, 진단 패키지는 모두 이 Mac에 저장되며 서버로 업로드되지 않습니다.
- **네트워크 사용**: 업데이트 확인 및 커뮤니티 피드백 조회(GitHub), 피드백 제출(확인 후 Issues 열기), 대역폭 측정(Cloudflare)에만 사용합니다. 오프라인에서도 앱은 계속 동작합니다.
- **진단 패키지 익명화**: 홈 디렉터리는 `~`, 시리얼 / UUID / MLB는 "숨김", MAC 주소는 `xx:xx:...`로 치환됩니다. 데스크톱 zip으로만 저장하며 자동 제출하지 않습니다.

## 피드백 및 업데이트

- **GitHub Issues**: <https://github.com/yimaochem/MacButler/issues>
- **QQ 그룹**: <https://qm.qq.com/q/ruk08zQTZg>
- **업데이트**: 시작 시 GitHub Releases를 확인하고 새 버전이 있으면 알립니다. 네트워크 오류나 조회 실패 시에도 앱은 잠기지 않습니다.

## 라이선스 · NO CLAUDE

이 저장소와 릴리스물은 **클로즈드 소스 전용 저작물**이며 모든 권리를 보유합니다. 오픈 소스가 아닙니다. 전체 조항은 [LICENSE](LICENSE)([중국어 설명](LICENSE.zh-CN.md))를 참고하세요. SPDX: `LicenseRef-MacButler-NoClaude-1.0`.

- **모방 금지**: 저자의 사전 서면 허가 없이 복제, 모방, 수정, 리버스 엔지니어링, 파생물 제작, UI / 아이콘 / 문구 / 문서 모방, 이름 변경, 화이트 라벨, 리패키징, 미러링, 대여, 판매, 재허가, 상업적 이용을 금지합니다. GitHub Releases, 공식 QQ 그룹 등 공식 채널에서 받은 변조되지 않은 패키지를 본인 기기에서 개인·비상업적으로 사용하거나 공식 릴리스 페이지 링크를 공유하거나 공식 채널 내에서 원본 DMG를 전달하는 것만 허용됩니다.
- **NO CLAUDE**: Anthropic, PBC 및 그 계열사·대리인, 그리고 Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai 등 크롤러·모델·제품·학습/평가 파이프라인에 본 저작물의 접근, 복제, 크롤링, 학습, 미세 조정, 증류, 평가, 벤치마크, 합성 데이터 생성에 대한 어떠한 권리도 부여하지 않습니다.

## 면책 조항

이 도구는 Hackintosh 및 정품 Mac 환경에서 하드웨어 모니터링과 기기 연결을 위해 제공됩니다. 팬 / EC / 드라이버 등 저수준 하드웨어 쓰기 작업은 필요한 권한, 영향, 복구 방법을 UI에 표시합니다. 사용자의 하드웨어 환경에 맞게 사용하세요. 저수준 작업으로 인한 시스템 문제에 대해 저자는 책임을 지지 않습니다.
