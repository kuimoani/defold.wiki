# Features
Defold는 통합 솔루션으로서 게임을 개발하는데 필요한 모든 것을 제공합니다.

## Animation
* 스프라이트, GUI노드, 파티클을 위한 플립북 애니메이션(Flipbook animation)
* 블렌딩을 완벽하게 지원하는 스파인 본 애니메이션(Spine bone animation)
* 키프레임 이벤트
* 키프레임에서의 인버스 키네마틱스(Inverse kinematics) 와 동적 스크립팅
* 스프라이트와 GUI 프로퍼티 모두에서 애니메이션 처리 가능
* 모든 프로퍼티 애니메이션을 위해 사전 정의(Predefined)되었거나 커스텀(custom)한 이징 함수(easing functions)

##  Cross-platform
* 동일한 코드와 컨텐츠에서 원 클릭으로 6개 타겟 플랫폼 개발 (iOS, Android, HTML5, OS X, Windows, Linux)
* Mac OS X (10.7 Lion 이상), Windows 7 이상, Linux (Ubuntu LTS 및 인증된 Debian 7)에서 실행 가능한 에디터와 도구들

## Version control
* 팀을 통해 변경사항일 동기화 하고 쉽게 액세스 할 수 있는 Git 관리 프로젝트
* 모든 데이터는 쉽게 병합할 수 있도록 텍스트 기반 파일로 제공

## Optimization
* 작은 엔진 오버헤드 (현재 약 5Mb 정도이지만 더 줄이는 것이 목표임)
* 빠른 빌드시간. HTML5를 비롯한 모든 빌드 타겟을 수 초만에 완료 가능
* 정적 컨텐츠 종속성(Static content dependencies)은 자동 리소스 관리를 제공함. 사용된 에셋만 게임 빌드에 포함됨
* 아틀라스(atlas)에 스프라이트 패킹(packing)
* 플랫폼 마다 구성 가능한 텍스쳐 압축
* 렌더링 파이프라인의 동적 배치(batch)
* 비동기(또는 동기) 에셋 데이터 로딩

## Graphics
* 저레벨 접근이 가능한 완전한 스크립팅 렌더링 파이프라인
* 커스텀 메터리얼과 쉐이더
* emitter와 modifier 동작을 미리보기 할 수 있는 파티클 이펙트 에디터
* 파티클 수명(lifespan)에 대한 파티클 파라메터를 제어하는 커브(Curve) 에디터
* 2D 레벨의 지오메트리를 만들기 위한 타일 에디터
* GUI 에디터
* 텍스트, 이미지, Pie 노드를 사용하는 레이어 기반 GUI
* GUI 클리핑(clipping)/스텐실(stencil) 마스크(masks)
* slice-9 텍스쳐를 지원하는 GUI 이미지 노드
* 자동 GUI 레이아웃과 방향전환(orientation changes) 기능 지원
* 비트맵 및 디스턴스 필드 폰트(distance field font)
* 트루타입, 오픈타입, BMFont 지원

## Physics
* 2D 와 3D 물리(Box2D 및 Bullet) 완전 통합
* 정확한 충돌 감지
* 정적(Static), 동적(dynamic), 운동학(kinematic - 스크립팅 가능) 물리 오브젝트
* 강력한 트리거

## Audio
* Ogg 및 Wav 사운드 지원
* 믹서의 계층구조, 완벽한 스크립팅 지원

## Workflow
* 다른 프로그램에 종속되지 않는 통합 소프트웨어. iOS 배포용으로 Xcode 필요 없음
* 업데이트된 에셋 및 로직 핫 리로드(hot reload)
* 장치에서 무선으로 핫 리로딩, 디버깅, 비주얼 프로파일링
* 에셋과 로직을 조합하고 배치하는 씬 에디터(Scene editor)
* 모든 플랫폼에서 크래쉬 리포트 API 지원
* 에셋 자동 리펙토링
* 템플릿을 사용한 GUI 및 컬렉션을 사용한 게임 에셋의 프리펩(prefab) 구성
* 커스텀 워크플로우를 위한 독립 실행 빌드 파이프라인(Stand alone build pipeline)
* 테스트 자동화를 위한 헤드레스(headless) 엔진
* 프로젝트간 라이브러리 공유

## Debug & test
* 셋업 및 추적을 위해 커스텀 Lua 후킹(hooks)을 사용한 핫 리로드
* 라이브 화면상의 비주얼 프로파일러
* 비주얼 프레임 샘플링을 사용한 원격 웹 기반 프로파일러
* Zerobrane을 통한 Lua 디버깅
* 게임 장면을 위한 내장 비디오 캡쳐
* 네이티브 크래시 로그 API

## Scripting
* Lua 언어는 게임 로직을 안전하고 좋은 성능으로 나타내기 위한 완전하게 통합됨
* 엔진은 낮은 오버헤드와 훌륭한 성능을 위해 반응형(reactive-style) Lua 스크립팅을 지원함
* 게임 오브젝트간의 비동기 커뮤니케이션

## Extensions
* Google 및 Apple 푸쉬 알림 API
* Google 및 Apple 인-앱 결제 API
* Facebook API
* HTTP 및 Lua 소켓 네트워크 API
