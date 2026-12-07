# medikok_frontend

2024년 1학기 오픈소스 전문프로젝트에서 만든 노인 복약 지도 애플리케이션의 Android 앱 저장소입니다. 팀 프로젝트이며 2024년 3월 28일부터 6월 16일까지 작성했습니다.

## 기능

| 영역 | 내용 | 위치 |
|---|---|---|
| 약 검색 | 서버에서 받은 의약품 목록 표시, 증상 선택(감기, 소화, 설사, 발열, 통증, 염증 등)으로 좁히기 | `fragment/SearchFragment.java` |
| 약 상세 | 약 이름, 효능, 사진 표시 | `activity/DrugDetailActivity.java` |
| 복약 일정 | 복용 약과 시각 등록, 약 카드 목록 표시. 일정은 기기에 저장 | `fragment/AlarmFragment.java`, `util/CardsFromPreferences.java` |
| 일정 등록 | 카메라 촬영으로 약 사진 첨부, 권한 요청 | `util/AddSchedule.java`, `util/MediaScanner.java` |
| 화면 이동 | 아래쪽 메뉴로 검색과 일정 화면 전환 | `activity/NaviActivity.java` |

## 기술 구성

| 구분 | 사용 기술 |
|---|---|
| 언어 | Java |
| 대상 | Android, compileSdk 34, minSdk 24 |
| 화면 | Activity와 Fragment, Material 부품(Chip, CardView), ListView |
| 서버 통신 | HttpURLConnection, 응답 변환에 Gson |
| 사진 | Glide(표시), ExifInterface(회전 보정) |
| 저장 | SharedPreferences |
| 권한 | TedPermission |

## 폴더 구조

```
app/src/main/java/com/medikok/frontend/
├── activity/   # SplashActivity, MainActivity, NaviActivity, DrugDetailActivity
├── fragment/   # SearchFragment, AlarmFragment
├── model/      # DrugInfo(의약품 정보), AlarmInfo(복약 일정)
└── util/       # ServerConnector(서버 통신), AddSchedule, MakePillCard, CardsFromPreferences, MediaScanner
```

Java 파일 14개(약 2,560줄), 화면 배치 파일 11개로 구성되어 있습니다.

## 실행

1. Android Studio에서 저장소를 엽니다.
2. `util/ServerConnector.java`의 서버 주소를 실행 환경에 맞게 바꿉니다.
3. 기기 또는 에뮬레이터(Android 7.0 이상)에서 실행합니다.

약 검색은 서버가 실행 중이어야 동작합니다.

## 기여

저장소 커밋 118건은 팀원 4명이 작성했습니다. 이 가운데 김창현(Lunarian0928)의 커밋은 15건이며 담당한 부분은 아래와 같습니다.

- 앱과 서버의 연결(`ServerConnector`)과 연결 시험 기능
- 의약품 정보 모델(`DrugInfo`)
- 약 카드 화면 부품
- 화면 사이의 값 전달, 약 목록의 동적 생성, 아래쪽 메뉴 이동 수정
