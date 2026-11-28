### 안녕하세요, iOS 개발자 유영하입니다 👋

> 실시간으로 바뀌는 금융 화면을 13년째 만들고 있습니다. 부딪힌 문제는 **가져다 쓸 수 있는 코드**로 남기고, 새 기술은 **매일 쓰는 도구**로 만들어 익힙니다.

#### 🛠 만든 것

| 저장소 | 한 줄 |
|---|---|
| [**swift-coalescing-stream**](https://github.com/YoungHaYou/swift-coalescing-stream) | 초당 수백 건의 실시간 데이터를 SwiftUI 로 그릴 때 쓰는 `AsyncSequence` 도구 — 묶어 보내기, 백오프·지터 재연결, 지난 값 버리기. Swift 6, 의존성 없음 |
| [**ios-agent-kit**](https://github.com/YoungHaYou/ios-agent-kit) | iOS 팀을 위한 Claude Code 플러그인 — 코드에서 화면 명세 뽑기, 독립 검수 에이전트, iOS·Android 동작 차이, Swift 6 동시성 리뷰 |
| [**tuist-layer-rules**](https://github.com/YoungHaYou/tuist-layer-rules) | 모듈 의존 규칙을 빌드가 지키게 하는 Tuist 템플릿 — 어기면 `error: 레이어 규칙 위반` |
| [**ios-tech-radar**](https://github.com/YoungHaYou/ios-tech-radar) | 새 iOS·Swift 기술을 "실무에서 언제 쓰나" 기준으로 정리하고 직접 써 보며 익히는 기록 — WWDC26, Swift 6.3·6.4 |
| [**tca-order-state-machine**](https://github.com/YoungHaYou/tca-order-state-machine) | 증권 주문 화면을 TCA 상태 기계로 — 연타·늦은 응답·전송 중 취소를 테스트로 고정 |

#### 💡 주로 하는 일

- 🔄 **실시간 화면** — 시세·호가처럼 화면보다 빠른 데이터, 끊기는 연결, 재연결 뒤 정합성
- 🧱 **구조** — Tuist 모듈화, Clean Architecture, 화면 성격에 맞춘 TCA / MVVM 선택
- 🔐 **금융 앱의 까다로운 곳** — 주문·이체 상태 전이, 인증·보안 SDK 경계, 예외 화면
- 🧬 **레거시 전환** — Objective-C · UIKit 앱을 멈추지 않고 SwiftUI 로
- 🤖 **AI 에이전트** — 역할을 나누고 검수를 붙인 자동화를 직접 만들어 매일 돌립니다
- 🎮 **3D** — Blender 를 코드로 다뤄 애니메이션을 만들고, Metal·Godot 로 게임을 만듭니다

#### 🧪 iOS 밖에서 만드는 것

새 기술은 실제로 돌아가는 결과물을 만들며 익힙니다. 지금도 진행 중이며, 코드는 비공개라 면접에서 시연할 수 있습니다.

| 프로젝트 | 무엇을 | 기술 |
|---|---|---|
| **🎃 트릭오어스펠** (iOS 베타 · [플레이 영상](https://www.youtube.com/shorts/Su0gOL3qONM)) | 몬스터 떼를 마법으로 쓸어 내는 3D 서바이버 게임. 게임 엔진 없이 **Metal 렌더러를 직접** 짜고, 캐릭터 모델도 파이썬 도구로 SDF → 메시로 구워 만듦. 웨이브 5개 + 보스, 오프라인 플레이 | Swift · Metal · SwiftUI · Firebase Crashlytics |
| **블로그 자동화** | 주제 조사 → 1차 출처 사실 확인 → 원고 → 독립 검수 → 이미지 → 발행 → SNS 홍보까지 에이전트 5개가 나눠 맡아 매일 운영. 검수 담당은 근거 없는 숫자가 있으면 발행을 멈춤 | Claude Code 에이전트·스킬 · Node.js · 브라우저 자동화 |
| **3D 애니메이션 영상** | 고양이 주인공 단편을 코드로 제작. 발 디딤을 미리 계산해 미끄러지지 않는 걷기, 관절별 연기, 프레임별 겹침 검사, 씬 단위 렌더 파이프라인, 로컬 음성 합성 | Blender Python(bpy) · MCP · Chatterbox TTS · ffmpeg |
| **3D 인디 게임** | 무기를 만들고 강화해 파는 상점 게임. 대장간 제작·강화·마법 부여, 손님 NPC, 경매·은행, 낮밤 순환, 스킬 시험장, 직접 짠 셰이더 7종 | Godot 4 · GDScript · GDShader |

#### 🏦 일해 온 도메인

증권 · 은행 · 생명보험 · 가상자산 · 커머스 · 미디어 · BLE 기기 · AR — iOS 13년, Android(Kotlin)·서버(Spring) 동시 개발 경험

#### 🧰 기술

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)
![TCA](https://img.shields.io/badge/TCA-6E56CF?style=flat-square)
![Tuist](https://img.shields.io/badge/Tuist-333333?style=flat-square)
![RxSwift](https://img.shields.io/badge/RxSwift-B7178C?style=flat-square&logo=reactivex&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-438EFF?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-355570?style=flat-square&logo=godotengine&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Metal](https://img.shields.io/badge/Metal-000000?style=flat-square&logo=apple&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
