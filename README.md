# Capture

**구매 전에 카메라로 모자를 가상 착용해 보는 Flutter 캡스톤 프로젝트입니다.**

상품 사진만으로 착용했을 때의 모습을 판단하기 어렵다는 문제에서 출발했습니다. 브랜드, 스타일, 용도, 테마를 기준으로 상품을 찾고, 카메라 화면에서 모자 효과를 바꿔가며 비교할 수 있습니다. 관심 상품은 찜 목록에 담고, 구매를 원하면 외부 상품 페이지로 이동합니다.

**Flutter, Dart, DeepAR, Provider, Kakao SDK**

## 주요 화면

| 홈 | 상품 검색 | AR 가상 착용 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/home.png" width="200" alt="추천 모자와 상품 탐색 메뉴가 표시된 홈 화면"> | <img src="docs/screenshots/search.png" width="200" alt="검색창과 추천 상품이 표시된 검색 화면"> | <img src="docs/screenshots/ar-try-on.png" width="200" alt="카메라 화면에 분홍색 모자 효과를 적용한 AR 착용 화면"> |

## 사용 흐름

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A["카카오 로그인"] --> B["상품 탐색 또는 검색"]
    B --> C["상품 상세"]
    C --> D["카메라로 AR 착용"]
    C --> E["찜 목록에 저장"]
    C --> F["외부 구매 페이지 열기"]
    E -->|"다시 보기"| C
    classDef browse fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:2px
    classDef ar fill:#dcfce7,color:#14532d,stroke:#15803d,stroke-width:2px
    classDef followup fill:#f3e8ff,color:#581c87,stroke:#7e22ce,stroke-width:2px
    class A,B,C browse
    class D ar
    class E,F followup
```

| 기능 | 구현 내용 |
| --- | --- |
| 상품 탐색 | 전체 상품, 인기 상품, 저가 상품 목록과 브랜드, 스타일, 용도, 테마별 화면을 제공 |
| 검색 | 검색어로 상품 API를 호출하고 결과 목록에서 상세 화면으로 이동 |
| AR 가상 착용 | 카메라 화면에서 선택한 상품의 DeepAR 효과 적용 |
| 찜 | 사용자 ID로 찜 목록을 조회하고 상품 추가 또는 삭제 |
| 구매 링크 | 상품 상세에 있는 구매 URL을 외부 앱에서 열기 |

## 주요 구현

### 상품 선택과 AR 효과 연결

서버에서 받은 상품 데이터를 `Product` 모델로 변환합니다. AR 화면에서 다른 상품을 선택하면 공통 DeepAR 컨트롤러에 해당 상품의 효과를 전달해 카메라 화면의 착용 모습을 갱신합니다. 상품 상세 화면에서도 카메라 착용에 진입할 수 있습니다. [상품 모델](lib/models/product.dart) | [AR 화면](lib/screens/AR/ar_screen.dart) | [상품 상세](lib/screens/Product/product_screen.dart)

### 여러 화면에서 찜 상태 공유

`LikeProvider`를 앱 진입점에서 등록합니다. 서버에서 찜 목록을 불러오거나 상품을 추가 및 삭제한 뒤 `notifyListeners()`로 상태 변경을 전달합니다. 상품을 탐색하다 찜 목록으로 이동해도 같은 사용자 상태를 참조합니다. [앱 진입점](lib/main.dart) | [찜 상태 관리](lib/database/like_provider.dart) | [찜 목록 화면](lib/screens/Like/like_screen.dart)

### 상품 탐색과 구매 연결

`CategoryApi`에서 전체 상품, 평점, 용도, 검색어 등으로 요청을 구분합니다. 상세 화면에는 상품 정보를 표시하고 구매 버튼을 누르면 상품 URL을 외부 앱으로 엽니다. [상품 API](lib/database/category_api.dart) | [검색 화면](lib/screens/Search/search_screen.dart) | [상품 상세](lib/screens/Product/product_screen.dart)

## 기술 스택과 사용처

| 기술 | 사용한 곳 | 대표 코드 |
| --- | --- | --- |
| Flutter, Dart | 홈, 카테고리, 검색, 상세, 찜 화면과 하단 탭 구현 | [메인 화면](lib/screens/Main/main_screen.dart) |
| DeepAR, `deepar_flutter` | AR 카메라 미리보기와 상품 선택에 따른 효과 전환 | [컨트롤러](lib/constants/ar_controller.dart), [AR 화면](lib/screens/AR/ar_screen.dart) |
| `camera` | 얼굴 화면에서 전면 카메라 탐색과 미리보기 초기화 | [얼굴 화면](lib/screens/Face/face_screen.dart) |
| Provider, ChangeNotifier | 사용자별 찜 목록을 공유하고 변경을 화면에 전달 | [LikeProvider](lib/database/like_provider.dart) |
| `http`, Dart JSON | 상품 조회, 검색, 로그인 정보 전송, 찜 요청과 응답 파싱 | [상품 API](lib/database/category_api.dart), [찜 상태](lib/database/like_provider.dart) |
| Kakao Flutter SDK | 카카오 로그인과 사용자 정보 조회 | [카카오 로그인](lib/functions/kakao_login.dart) |
| `url_launcher` | 상품 구매 URL을 외부 앱에서 열기 | [상품 상세](lib/screens/Product/product_screen.dart) |
| `cached_network_image` | 상품 상세의 원격 이미지 로딩과 캐싱 | [상품 상세](lib/screens/Product/product_screen.dart) |
| `flutter_screenutil`, `smooth_page_indicator` | 화면 크기에 따른 레이아웃과 홈 배너 페이지 표시 | [홈 화면](lib/screens/Home/home_screen.dart) |
| Gradle, Android AAR | Android 빌드 설정과 네이티브 DeepAR 라이브러리 구성 | [Android 빌드 설정](android/app/build.gradle) |

## 코드 구조

| 경로 | 역할 |
| --- | --- |
| [lib/screens](lib/screens) | 홈, 카테고리, 검색, 상품 상세, AR, 찜, 마이페이지 |
| [lib/widgets](lib/widgets) | 상품 카드, 검색 앱 바, 하단 내비게이션 |
| [lib/database](lib/database) | 상품과 찜 API, 찜 상태 관리 |
| [lib/models](lib/models) | 상품 데이터 모델 |
| [assets](assets) | 배너, 아이콘, 글꼴, DeepAR 효과 파일 |

## 실행 환경

[pubspec.yaml](pubspec.yaml)에 선언된 Dart 범위는 `>=2.19.6 <3.0.0`이며, [Android 설정](android/app/build.gradle)의 최소 버전은 API 23입니다. 호환되는 Flutter SDK에서 다음 명령으로 의존성을 확인하고 실행합니다.

```sh
flutter pub get
flutter run
```

상품 조회와 찜에는 백엔드 연결이 필요합니다. 로그인에는 카카오 앱 설정이, 가상 착용에는 DeepAR 라이선스와 카메라 권한이 필요합니다. 카메라와 AR 효과는 Android 실기기에서 확인하는 것을 권장합니다.
