# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

Unity **6000.4.0f1** (Unity 6.4) / URP 17.4 기반 3D 게임 프로젝트.

- **네임스페이스 루트**: `ProjectS`
- **언어**: C# / 주석·문서·커밋 메시지는 한국어
- **현재 상태**: 초기 스캐폴딩 단계 — 폴더 구조와 URP·InputSystem 설정만 존재하고 게임플레이 C# 스크립트는 아직 없음. 아래 아키텍처는 `Assets/_Project/Scripts` 하위 폴더가 나타내는 **의도된 구조**다.

## 작업 원칙 (IMPORTANT)

1. **코딩 전 사고** — 가정은 명시적으로 밝히고 불확실하면 묻는다. 해석이 여러 가지면 조용히 선택하지 말고 제시한다. 더 단순한 방법이 있으면 먼저 말하고, 필요하면 반론한다. 모호하면 멈추고 무엇이 불명확한지 이름 붙여 질문한다.
2. **단순함 우선** — 요청된 것만 구현한다. 투기적 기능·단일 사용 코드의 추상화·요청되지 않은 "유연성"/"설정 가능성" 추가 금지.
3. **최소 변경** — 반드시 필요한 것만 수정한다. 인접 코드·주석·포맷을 임의로 "개선"하지 않는다. 기존 스타일을 유지한다. 관련 없는 데드코드는 삭제하지 말고 언급만 한다. 단, 내 변경으로 생긴 미사용 import/변수/함수는 직접 제거한다.
4. **목표 기반 실행** — 다단계 작업은 사전에 검증 기준을 포함한 계획을 제시한다: `1. [단계] → 검증: [확인 방법]`.

## 코딩 규칙 (IMPORTANT)

- 들여쓰기: **탭**
- 변수명/함수명: **camelCase**
- 비공개 필드: `_` 접두사 (예: `_ownerPool`, `_isReleased`)
- 인스펙터 노출: `public` 대신 `[SerializeField]` 사용
- 조건문: 단일 라인이어도 `{}` 항상 붙이기
- 람다식: 꼭 필요한 경우 외 사용 금지 — 콜백은 메서드 그룹으로 연결
- `foreach` 금지 — 인덱스 `for` 사용
- Deprecated 된 API 사용 금지
- 비동기: 시간 기반 단순 대기는 코루틴, 외부 I/O·Addressables 등 실제 비동기 작업은 **UniTask**
  - ※ UniTask는 아직 미설치 상태(`Assets/ThirdParty` 비어 있음, `Packages/manifest.json`에 없음). 실제 비동기 작업 착수 전 설치 필요.

## 코드 아키텍처

모든 프로젝트 자산은 `Assets/_Project` 아래에 있다. 스크립트는 계층별로 분리되어 있다:

- **`Scripts/Boot`** — 앱 진입점/부팅 시퀀스.
- **`Scripts/Core`** — 도메인 독립 기반 시스템. 하위:
  - `Account` — 계정/인증
  - `Audio` — 사운드 재생·관리
  - `Event` — 전역 이벤트 버스
  - `GameState` — 게임 상태(FSM) 관리
  - `Network` — 서버 통신
  - `Resource` — 리소스/에셋 로딩 (Addressables 계열)
  - `TableData` — 런타임 테이블 데이터 로더
- **`Scripts/Contents`** — 실제 게임플레이/콘텐츠 로직.
- **`Scripts/UI`** — 화면별 UI (`Title`, `Loading`, `Lobby`, `Battle`).
- **`Scripts/Utils`** — 공용 유틸리티.
- **`Scripts/Dev`** — 개발/디버그 전용 도구.

데이터·에셋 배치:
- **`Data/ScriptableObjects`**, **`Data/TableData`** — 게임 데이터. `Core/TableData`가 이를 로드하는 관계.
- **`Prefabs`** (`System`/`UI`/`Unit`/`Environment`), **`Art`**, **`Audio`**, **`UI/Atlas`·`UI/Font`**.

렌더링 설정은 `Assets/_Project/Settings`에 PC/Mobile 각각의 URP Asset·Renderer가 분리되어 있다 (`PC_RPAsset`/`PC_Renderer`, `Mobile_RPAsset`/`Mobile_Renderer`). 플랫폼별 품질 분기 시 이 자산들을 참조.

입력은 Input System 기반이며 `Assets/InputSystem_Actions.inputactions`가 프로젝트 기본 액션으로 등록되어 있다 (`ProjectSettings/EditorBuildSettings.asset` 참조).

## 빌드 / 테스트

- 빌드·실행·씬 편집은 Unity Editor(6000.4.0f1)에서 수행한다. CLI 빌드 스크립트나 자동화 파이프라인은 아직 없음.
- 시작 씬: `Assets/_Project/Scenes/SampleScene.unity` (빌드 세팅에 등록된 유일한 씬).
- 테스트: `com.unity.test-framework` 1.6.0이 설치돼 있으나 테스트 어셈블리(asmdef)·테스트 코드는 아직 없음. 테스트 추가 시 Unity Test Runner(Edit/Play Mode) 규약을 따른다.
- 어셈블리 분리(asmdef)는 현재 없음 — 스크립트는 기본 `Assembly-CSharp`에 컴파일된다.
