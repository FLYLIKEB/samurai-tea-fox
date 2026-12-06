# CLAUDE.md — 무차우: 한 잔의 도 구현 가이드

**Godot 4.x + GDScript** 기반 2D 픽셀 로그라이크 게임 프로젝트.

## 기본 원칙

See [AGENTS.md](AGENTS.md) for authority hierarchy and scope rules. This file documents code patterns and local conventions.

## 코드 패턴

### 절차적 사운드 생성 (UI 효과음)

**Pattern**: WAV 자산 의존 대신 runtime에서 AudioStreamWAV PCM 생성.

작은 UI 효과음(예: 텍스트 reveal beep)은 자산 파이프라인 오버헤드를 피하기 위해 절차적으로 생성한다.

**구현 예**: `src/ui/dialogue_text_effect.gd::_generate_beep_stream()`
- 상수로 정의된 beep 특성: `BEEP_SAMPLE_RATE`, `BEEP_FREQ_START`, `BEEP_FREQ_END`, `BEEP_DURATION`
- 진폭(0.9), 어택/릴리즈 감쇠 설정
- 필요시 `voice_pitch` 파라미터로 런타임 톤 조정 가능 (캐릭터별 목소리)

**When to apply**: 짧고 단순한 UI 사운드는 절차 생성 고려. 복잡하거나 오래 재생되는 음악/음성은 WAV 자산 사용.

---

## 전체 화면 오버레이 입력 차단

**Pitfall**: `ColorRect` / `Label` 의 `mouse_filter` 기본값은 `STOP`. 투명(`modulate.a = 0.0`)해도 클릭을 삼킨다. 상시 마운트되는 `CanvasLayer` 안에 full-rect 로 배치하면, HUD 보다 트리에 나중에 추가된 경우 (같은 layer) 게임 전체 입력을 막는다.

**Rule**: 순수 시각 효과용 오버레이 Control 은 `mouse_filter = Control.MOUSE_FILTER_IGNORE` 를 명시한다.

**구현 예**: `src/ui/sleep_transition_presenter.gd` (fade rect + label 둘 다 IGNORE)

**검증**: headless 스크립트로 자식 노드의 `mouse_filter` 확인, 또는 라이브 실행 중 scene tree dump 로 sibling 순서/layer 확인.

---

## 생성된 픽셀아트 프레임 위 콘텐츠 배치

**Pitfall**: `assets/ui/generated/*.png` 프레임 텍스처는 자체 여백/테두리를 가진다. Label/Button을 프레임에 꽉 채우면 텍스트가 잘리거나 테두리를 침범한다.

**Pattern**: `src/ui/ui_content_bounds.gd::UiContentBounds` 공용 헬퍼 사용.
- `fit_label(label, wrap := false, bounded := false)` — 일반 라벨은 고유 폭을 유지하고, 고정 콘텐츠 영역만 `bounded = true`로 clip + ellipsis 적용
- `fit_button(button)` — clip_contents + clip_text + ellipsis
- `add_safe_content(parent, content, margins)` — `parent`(Button 또는 다른 Control) 안에 `mouse_filter = IGNORE` 인 `MarginContainer("SafeContent")`를 두어 프레임 여백만큼 콘텐츠를 안쪽으로 배치. `parent`가 Button이면 내부적으로 `fit_button` 적용
- `fit_close_button(button)` — 팝업 닫기(×) 버튼 표준화: 38x38 최소 크기, 폰트 22px, `normal`/`hover` 스타일박스와 폰트 색을 동일하게 고정해 hover 시 크기/색 튐 방지

**When to apply**: `game_hud.gd`, `detail_popup.gd` 등에서 생성된 프레임 텍스처 위에 라벨/버튼을 올릴 때 매번 새로 구현하지 말고 이 헬퍼를 재사용한다.

---

## 팝업 크기를 가용 뷰포트에 맞추기

**Pattern**: `src/ui/ui_popup_layout.gd::UiPopupLayout.fitted_size(preferred, available)` — 선호 크기와 가용 공간(보통 `viewport_size - margin`)을 받아, 화면이 좁을 때 `WIDE_WIDTH_RATIO`(0.82) 비율로 폭을 줄이고 높이는 가용 공간을 넘지 않게 clamp한 `Vector2`를 반환.

**When to apply**: 팝업/메뉴 패널 크기를 뷰포트 대비 계산할 때 직접 min/clamp 로직을 작성하지 말고 이 헬퍼를 재사용한다. `game_hud.gd`에 3곳(디테일 팝업, 액션 메뉴, 일반 메뉴) 적용 사례 있음.

---

## UI 텍스트 효과

**Class**: `DialogueTextEffect` (extends Label)

문자 단위 텍스트 공개 애니메이션 (동물의숲 대화 스타일).

**Public API**:
- `start_reveal(text: String, voice_pitch: float = 1.0)` — 텍스트 공개 시작
- `skip_to_end()` — 즉시 완성
- `is_revealing() -> bool` — 공개 중인지 확인

**Signals**:
- `text_reveal_started`
- `text_reveal_completed`

**Parameters**:
- `REVEAL_SPEED = 0.05` (문자당 50ms)
- `SOUND_INTERVAL = 0.08` (음성 재생 간격)
- `DEFAULT_VOICE_PITCH = 1.0`

**Integration**: `narrative_dialogue_presenter.gd`에서 사용. 대사 표시 시 `_voice_pitch_for_speaker(speaker_id)` 조회하여 캐릭터별 톤 지정.

---

## 테스트 및 검증

See [README.md](README.md) for test commands.

**Before completing a task**:
1. Run targeted unit/integration tests for changed modules
2. If scene/resource changes: `tools/asset_pipeline/check.sh`
3. If Godot changes needed: headless smoke check via `godot --headless --path . --script ...`
4. Report test results and verification method in Korean

---

## Memory & Authority

- **Project memory**: `~/.claude/projects/-Users-jwp-Developer-samurai-tea-fox/memory/`
- **Authority hierarchy**: See [AGENTS.md](AGENTS.md)
- **Related memories**: [[project_setup]], [[dialogue_text_reveal]]
