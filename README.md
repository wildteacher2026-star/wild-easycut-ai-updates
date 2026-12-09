# WILD EasyCut AI 업데이트 파일

이 저장소는 WILD EasyCut AI 앱의 **[업데이트 확인]** 버튼이 새 버전을 받아 가는 곳입니다. 릴리스(Releases)에 업데이트 파일만 올립니다.

- `WILD-EasyCut-AI-<버전>-ko-win-x64-setup.exe` — Windows 설치 파일
- `WILD-EasyCut-AI-<버전>-ko-mac-arm64.zip` — Mac(Apple Silicon)용 앱
- `update-<플랫폼>-<칩>-share.json`과 `.sig` — 앱이 확인하는 서명된 정보(파일 이름, 크기, SHA-256, 이번 업데이트 내용)

이 저장소에는 앱의 소스 코드가 없고, 유료 자막 모션 스킬도 들어 있지 않습니다.

## 쓰는 방법

앱에서 **설정 → 앱 업데이트 → [업데이트 확인]** 을 누릅니다. 키나 로그인은 필요 없습니다. 앱은 서명이 만든 사람의 서명 키와 맞고, 내려받은 파일의 크기와 SHA-256이 서명된 정보와 같을 때만 설치합니다.

릴리스에서 파일을 직접 받아 설치해도 됩니다. Mac 앱은 Apple 개발자 ID로 서명하지 않은(ad hoc) 앱이라, 처음 열 때 macOS가 한 번 묻습니다.

## 함께 들어 있는 프로그램과 라이선스

- **FFmpeg / FFprobe** (영상·소리 처리). 앱이 별도 프로그램으로 실행하며, 앱 코드와 링크하지 않습니다.
  - Windows: [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)의 변경하지 않은 GPL 빌드(`autobuild-2026-10-31-12-59`, `ffmpeg-n9.0.2-39-g7adfbe40dc-win64-gpl-shared-9.0.zip`), GPL-3.0-or-later. 대응 소스: [FFmpeg 7adfbe40dc](https://github.com/FFmpeg/FFmpeg/commit/7adfbe40dc), 빌드 스크립트와 라이브러리 버전: [BtbN/FFmpeg-Builds autobuild-2026-10-31-12-59](https://github.com/BtbN/FFmpeg-Builds/tree/autobuild-2026-10-31-12-59). 설치한 앱의 `resources\media-tools\SOURCE.txt`와 `LICENSE.txt`에도 같은 안내가 있습니다.
  - Mac: FFmpeg와 x264의 변경하지 않은 소스로 빌드(GPL-2.0-or-later). 대응 소스 묶음과 라이선스가 앱 안 `Contents/Resources/media-tools/` (`sources/`, `licenses/`)에 들어 있습니다.
- **whisper.cpp** (말소리 인식 프로그램, MIT). Windows: [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) 릴리스 b5454의 변경하지 않은 프로그램. Mac: 고정된 소스에서 빌드. 앱 안 `speech-tools` 폴더에 라이선스가 있습니다.
- **말소리 인식 모델**은 설치 파일에 없습니다. 앱이 처음 쓸 때 Hugging Face의 [ggerganov/whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp)(MIT)에서 `ggml-large-v3-turbo-q5_0.bin`을 한 번 내려받아, 크기와 SHA-256을 확인한 뒤 씁니다.
- 글꼴과 그 밖의 구성 요소의 라이선스는 앱 안의 `THIRD_PARTY_NOTICES.md`와 `licenses` 폴더에 있습니다.

문의나 문제는 앱을 만든 사람에게 알려 주세요.
