# GameAudioManager 사용법

`GameAudioManager.Play(GameSound.PlayerShot, this)`처럼 실제 재생 사건에서 큐를 요청합니다. 반환된 `VoiceHandle`의 `Stop()`으로 반복음을 해제할 수 있습니다. 공용 효과음은 AudioSource 풀과 GameAudio 믹서를 사용합니다. CameraManager는 로컬 출력의 AudioListener를 선택합니다.

공간 효과음은 로컬 Player에서 음원까지의 XY 벡터를 출력 카메라의 Listener 평면으로 투영합니다. 전술 지도 패닝 중에도 거리 감쇠·거리 제한·풀 우선순위는 Player 위치를 따릅니다. Player 연결 전에는 Listener 위치를 사용합니다. 환경음에 별도 AudioSource를 쓰는 경우 GameAudio 믹서의 그룹을 지정하세요. 공용 풀의 상한은 별도 AudioSource에 적용되지 않습니다.

`GameAudioConfiguration.GameplayMusic`은 낮·밤·우주선 음악 설정을 읽습니다. 필드에서는 현재 Match의 확정 환경을 따르고 우주선에서는 전용 음악을 반복합니다. 개인 메뉴와 설정을 여닫아도 곡은 계속 재생됩니다.

[현재 사용할 수 있는 기능](implementation-status.md) · [CameraManager](camera-management.md)

## 음소거와 Pause 음악

설정은 전체·음악·효과음의 음량과 음소거를 즉시 반영합니다. 음소거를 풀면 이전 슬라이더 음량으로 돌아갑니다. `SettingsScreenPresenter`는 적용 시 `GameAudioSettings`에 두 값을 저장하고, 취소나 Escape로 닫으면 열기 전 값으로 복원합니다. `ScreenManager.IsMenuOpen`에는 Pause 위의 설정도 포함됩니다. 이 구간에 재생 중인 BGM은 감쇠와 저역 통과 필터를 적용하고, 계속하기에서 기존 재생 위치를 유지하며 복귀합니다.

원본 `Docs/02_architecture/01_core/game-audio-api.md` · 게임 main 기준 `eef7c748cbbe06295c42fc31b9e0b6718fe9defc`.
