# BroadcastUI (FM27)

Football Manager 27의 경기 화면을 중계방송 스타일로 바꾸는 비공식 UI 모드입니다.

- 스코어보드, 라인업 쇼케이스, 포메이션 화면, 순위표
- 골 / 교체 / 옐로·레드카드 / 부상 / VAR / 오프사이드 팝업, 승부차기 화면
- 경기 중요도에 따라 다르게 나오는 경기 전 음악 (8곡 포함)

[인게임 영상](https://youtu.be/-l9FwK-OK1M) (경기 프리뷰, 주목할 선수, 중계진 소개 화면과 해설은 FMJH의 해설패치입니다)

## 다운로드

[최신 버전 받기](https://github.com/dsgsdfhsdf/FM-BroadcastUI-Releases/releases/latest)

파일은 `BroadcastUI-Setup.exe` 하나입니다. 실행해서 두 가지를 고르면 됩니다.

| 선택 | 내용 |
|---|---|
| BroadcastUI만 / FMJH 해설패치와 함께 | FMJH의 **경기 전 방송(FM27 Pre-match Broadcast)** 을 함께 쓰는지 고릅니다. |
| 모든 대회 / 바닐라 UI 대회만 | 전용 중계 화면이 있는 대회까지 바꿀지, FM 기본 화면이 나오는 대회만 바꿀지 고릅니다. |

나중에 바꾸고 싶으면 다시 실행해서 고르면 됩니다.

## 필요한 것

- Football Manager 27 (Windows). Steam판은 실제 게임에서 확인했습니다. 에픽게임즈판과 게임패스판은 설치기가 게임을 찾아 설치하지만, 실제 게임에서는 아직 확인하지 못했습니다.
- BepInEx 6 (IL2CPP)
- FMJH 해설패치와 함께 쓰는 경우: **경기 전 방송 0.12.5 이상 원본을 [FMJH](https://mods.jhstudiogames.com)에서 먼저 설치**해 주세요.

## 설치

1. FM을 종료합니다.
2. `BroadcastUI-Setup.exe`를 실행합니다. 게임 폴더는 자동으로 찾습니다.
3. 두 가지를 고르고 설치를 누릅니다.

FM이 업데이트되거나 게임 파일 검사(무결성 확인)를 하면 화면이 원래대로 돌아갈 수 있습니다. 다시 실행해서 설치하면 됩니다.

## 업데이트

실행할 때마다 새 버전을 확인합니다. 새 버전이 있으면 업데이트 버튼이 나오고, 누르면 받아서 설치까지 이어갑니다.

## 경기 전 음악

BroadcastUI용으로 만든 8곡이 들어 있어서 설치하면 바로 나옵니다. 경기마다 한 곡이 무작위로 재생됩니다. `Football Manager 27\BepInEx\config\BroadcastUI.Bgm` 폴더에 원하는 곡(mp3, wav, wma)을 더 넣거나, 듣기 싫은 곡을 지우면 됩니다.

- `normal` (5곡): 일반 리그 경기, 친선경기 등
- `heavy` (3곡): 더비, 결승, 국내 컵대회, 유럽대항전 토너먼트, 리그 플레이오프, 국가대표 대회 본선

## 음량 조절과 음악 끄기

FM을 한 번 실행하면 `Football Manager 27\BepInEx\config\local.fm27.broadcastui.bgm.cfg` 파일이 생깁니다. 고친 뒤 FM을 다시 켜 주세요.

- 전체 음량: `Volume = 60` (0부터 100까지)
- 음악 끄기: `Enabled = false`
- 곡마다 다른 음량: `BroadcastUI.Bgm` 폴더의 `volumes.txt`에 한 줄에 하나씩 `곡 파일 이름 = 70`처럼 적습니다. 다음 경기부터 적용됩니다.

경기 전 방송과 함께 쓰면 BroadcastUI의 곡이 그 라인업 배경음악 대신 나옵니다. BroadcastUI 음악만 끄면 경기 전 방송의 배경음악이 나오므로, 둘 다 끄려면 `local.fm27.prematchbroadcast.cfg`에서도 `Music = false`로 바꿔 주세요.

## 해설 연동

- BroadcastUI만: 선수 소개가 정해진 시간에 맞춰 넘어갑니다.
- FMJH의 경기 전 방송과 함께: 경기 프리뷰와 주목할 선수 화면이 이어지고, 라인업은 BroadcastUI 화면으로 나옵니다.
- FMJH의 해설 플러그인까지: 우리 팀은 해설이 그 줄의 선수를 다 부를 때까지 화면이 기다립니다. 해설 음성은 FMJH의 안내에 따라 따로 준비해야 합니다.

## 제거

`BroadcastUI-Setup.exe`를 실행하고 왼쪽 아래의 "BroadcastUI 제거"를 누릅니다. 게임 파일은 원래대로 돌아가고, 직접 넣은 음악은 남습니다.

## 원작자 표기

FMJH 해설패치 연동은 **FMJH**가 만든 경기 전 방송(FM27 Pre-match Broadcast)과 함께 동작합니다. 원작자의 동의를 받아 배포하며, FMJH의 플러그인, 음악, 이미지, 음성은 이 설치기에 들어 있지 않습니다.

- 원작: FMJH, https://mods.jhstudiogames.com

이 모드는 비공식 팬 제작물이며 Sports Interactive, SEGA와 관련이 없습니다.
