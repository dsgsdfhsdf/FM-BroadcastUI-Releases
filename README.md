# BroadcastUI (FM27)

Football Manager 27의 경기 화면을 중계방송 스타일로 바꾸는 비공식 UI 모드입니다.

- 스코어보드, 라인업 쇼케이스, 포메이션 화면, 순위표
- 골 / 교체 / 오프사이드 팝업, 승부차기 화면
- 경기 중요도에 따라 다르게 나오는 경기 전 음악 (음악 파일은 직접 넣어야 합니다)

## 다운로드

[최신 버전 받기](https://github.com/dsgsdfhsdf/FM-BroadcastUI-Releases/releases/latest)

| 파일 | 대상 |
|---|---|
| `BroadcastUI-Setup.exe` | BroadcastUI만 쓰는 경우 |
| `BroadcastUI-FMJH-Setup.exe` | FMJH의 **경기 전 방송(FM27 Pre-match Broadcast)** 과 함께 쓰는 경우 |

둘 중 하나만 설치하면 됩니다.

## 필요한 것

- Steam판 Football Manager 27
- BepInEx 6 (IL2CPP)
- FMJH 연동판: **경기 전 방송 0.12.5 이상 원본을 [FMJH](https://mods.jhstudiogames.com)에서 먼저 설치**해 주세요.

## 설치

1. FM을 종료합니다.
2. 설치기를 실행합니다. 게임 폴더는 자동으로 찾습니다.
3. "설치 완료"가 나오면 FM을 실행합니다.

FM이 업데이트되거나 Steam에서 파일 무결성 검사를 하면 화면이 원래대로 돌아갑니다. 설치기를 다시 실행하면 됩니다.

## 업데이트

설치기를 실행할 때마다 새 버전을 확인합니다. 새 버전이 있으면 스스로 받아서 바뀐 뒤 설치까지 이어갑니다.

## 음악 넣기

`Football Manager 27\BepInEx\config\BroadcastUI.Bgm` 폴더에 음악 파일을 넣으면 무작위로 재생됩니다.

- `normal`: 일반 리그 경기, 친선경기 등
- `heavy`: 더비, 토너먼트, 플레이오프, 결승 등

## 제거

1. `Football Manager 27\BepInEx\plugins\BroadcastUI` 폴더를 지웁니다.
2. Steam에서 Football Manager 27의 "게임 파일 무결성 확인"을 실행합니다.

## 원작자 표기

FMJH 연동판은 **FMJH**가 만든 경기 전 방송(FM27 Pre-match Broadcast)과 연동됩니다. 원작자의 동의를 받아 배포하며, FMJH의 플러그인, 음악, 이미지, 음성은 이 설치기에 들어 있지 않습니다.

- 원작: FMJH, https://mods.jhstudiogames.com

이 모드는 비공식 팬 제작물이며 Sports Interactive, SEGA와 관련이 없습니다.
