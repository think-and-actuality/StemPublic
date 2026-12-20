# Stem Studio

영상 후반 작업 앱 **StemVideo** 와 오디오 플러그인 25종을 담은 Windows 설치본을 배포하는 곳입니다. 소스 코드는 없습니다.

**[최신 설치본 받기](https://github.com/think-and-actuality/StemPublic/releases/latest)** · [홈페이지](https://stem.dallago.me) · [설치 가이드](https://stem.dallago.me/guide) · [English](#english)

## 무엇을 받나

| 파일 | 내용 |
|---|---|
| `StemStudio_Setup_v<버전>.exe` | 전체 설치본입니다. StemVideo 와 플러그인이 모두 들어 있습니다. 어느 것을 받을지 모르겠으면 이 파일을 받으십시오. |
| `StemVideo_Setup_v<버전>.exe` | StemVideo 만 들어 있습니다. |
| `StemStudio_FFmpeg_Source_v<버전>.zip` | 설치본에 든 FFmpeg 의 소스입니다. 설치할 때는 필요 없습니다. |

## 들어 있는 제품

| 제품 | 하는 일 | 구성 |
|---|---|---|
| **StemVideo** | 컷 편집 · 믹스 · 자막 · 더빙 원고를 한 타임라인에서 하고, 내보내기 전에 음량과 빠진 파일을 점검합니다 | 독립 실행 앱 |
| **Stem Post** | 더빙 큐와 테이크 관리 · 스테레오와 서라운드 사이의 채널 변환 | StemADR · StemUpmix · StemDialog* |
| **Stem Voice** | 보컬 보정 · 음정 편집 · 목소리 변형 | StemVocal · StemTune · StemMorph |
| **Stem Separate** | 섞인 음원에서 보컬과 반주를 나눕니다(AI 모델 포함) | StemSeparate |
| **Stem Meters** | 음량 · 주파수 · 위상 · 서라운드 계측 | StemLoudness · StemSpectrum · StemSpectrogram · StemCorrelation · StemGoniometer · StemSurroundRadar · StemOMNI |
| **Stem Mix** | 믹스와 마스터링 | StemStrip · StemChannel · StemMaster · StemMultiBand · StemSaturator · StemExciter · StemBass · StemSpace · StemAlign |
| **StemLink** | 같은 네트워크의 PC · 프로그램 사이에서 소리를 주고받습니다 | StemLink Sender · StemLink Receiver |

\* StemDialog 의 화자 분리는 지금 판에서 동작하지 않습니다. 다음 판에서 고칠 예정입니다.

플러그인은 VST® 3 형식이며, 공용 VST3 폴더에 설치되어 DAW 가 찾습니다. 플러그인마다 DAW 없이 여는 단독 앱도 함께 설치됩니다.

<img src="assets/VST_Compatible_Logo_Steinberg.png" alt="VST Compatible" width="120">

## 설치

1. [최신 릴리스](https://github.com/think-and-actuality/StemPublic/releases/latest)에서 설치본을 받습니다.
2. StemVideo 와 DAW 를 닫고 실행합니다. 관리자 권한이 필요합니다.
3. 코드 서명 인증서가 아직 없어 Windows SmartScreen 경고가 뜹니다. **추가 정보 ▸ 실행** 을 누르십시오.

받은 파일이 원본인지는 릴리스 본문의 SHA-256 과 비교해 확인할 수 있습니다.

```powershell
Get-FileHash .\StemStudio_Setup_v0.14.2.exe
```

이미 쓰고 계시면 그 위에 그대로 설치하면 됩니다. 등록 정보와 설정은 유지됩니다.

## 필요한 환경

- Windows 10 또는 11, 64비트
- 디스크 여유 공간 약 1 GB(StemVideo 만 설치하면 약 200 MB)
- 플러그인을 쓰려면 VST 3 를 지원하는 64비트 DAW

## 요금과 라이선스

- 지금은 베타입니다. **2027년 1월 31일까지** 라이선스 키 없이 모든 기능을 무료로 쓸 수 있습니다.
- 그 뒤에도 StemVideo 에서 프로젝트를 열고 편집하고 저장하는 것은 무료입니다. 영상 · 오디오 · 자막 · 리포트를 내보내려면 라이선스가 필요합니다.
- [이용약관](https://stem.dallago.me/terms) · [개인정보처리방침](https://stem.dallago.me/privacy)

## 문의와 오류 신고

[문의 양식](https://stem.dallago.me/contact)이나 [stem@dallago.me](mailto:stem@dallago.me) 로 보내 주십시오. 프로그램이 꺼졌다면 쓰던 DAW 와 직전에 한 동작을 함께 적어 주십시오.

---

## English

This repository hosts the Windows installers for **StemVideo**, a video post-production app, and 25 audio plug-ins. It does not contain source code.

**[Download the latest release](https://github.com/think-and-actuality/StemPublic/releases/latest)** · [Website](https://stem.dallago.me/?lang=en) · [Install guide](https://stem.dallago.me/guide?lang=en)

Stem Studio is currently available as the Korean edition. An international edition is in preparation.

| File | Contents |
|---|---|
| `StemStudio_Setup_v<version>.exe` | Full installer: StemVideo and all plug-ins. Choose this one if you are not sure. |
| `StemVideo_Setup_v<version>.exe` | StemVideo only. |
| `StemStudio_FFmpeg_Source_v<version>.zip` | Source code for the bundled FFmpeg. Not needed for installation. |

| Product | What it does |
|---|---|
| **StemVideo** | Editing, mixing, subtitles and dubbing scripts on one timeline, with loudness and missing-file checks before export |
| **Stem Post** | ADR cue and take management, and channel conversion between stereo and surround. Speaker separation in StemDialog does not work in the current release. |
| **Stem Voice** | Vocal correction, note editing and voice transformation |
| **Stem Separate** | Separates vocals from accompaniment (AI model included) |
| **Stem Meters** | Loudness, spectrum, phase and surround metering |
| **Stem Mix** | Mixing and mastering tools |
| **StemLink** | Sends audio between programs and PCs on the same network |

**Installing:** close StemVideo and your DAW, then run the installer as administrator. The installer is not code-signed yet, so Windows SmartScreen shows a warning; choose **More info ▸ Run anyway**. SHA-256 hashes are listed in each release.

**Requirements:** 64-bit Windows 10 or 11, about 1 GB of free disk space, and a 64-bit DAW that supports VST 3 if you want to use the plug-ins.

**Licence:** this is a beta. All features are free, with no licence key, until **31 January 2027**. After that, opening, editing and saving projects in StemVideo stays free; exporting requires a licence.

**Support:** [stem@dallago.me](mailto:stem@dallago.me)

---

© 2026 IDEA. 배포 · 운영: 생각과현실 주식회사(Think and Actuality Co., Ltd.)

VST is a registered trademark of Steinberg Media Technologies GmbH.
