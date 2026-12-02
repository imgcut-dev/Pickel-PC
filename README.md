# 꼬순내 마켓 고객센터

반려견 용품 쇼핑몰 **꼬순내 마켓**을 위한 테스트용 고객센터 웹 애플리케이션입니다. 상품·재고 정보 조회, 주문/배송 문의, FAQ 응답과 Claude 기반 AI 상담을 제공합니다. 관리자 화면에서는 상품과 주문 데이터, FAQ, 상담 내역 및 챗봇 설정을 관리할 수 있습니다.

> **테스트 프로젝트입니다.** 화면과 데이터는 가상 쇼핑몰을 위한 데모이며 실제 상품 판매, 결제 또는 실제 주문 처리를 제공하지 않습니다. 운영 데이터나 실제 고객 정보를 입력하지 마세요.

## 주요 기능

- **고객 상담:** AI 상담 도우미 보리와 대화하고, FAQ·상품·재고 관련 문의에 답변
- **주문/배송 조회:** 샘플 주문번호와 휴대폰 번호 뒤 4자리로 데모 주문 상태 확인
- **상품 둘러보기:** 카테고리·검색·가격순/할인율순 정렬 및 상품 상세 정보
- **관리자 화면:** 대시보드, 상담 내역·질문 분석, 챗봇 설정, FAQ, 상품·재고·주문·배송 관리
- **상담 피드백:** 고객 평가를 확인하고 AI 응답 지침에 반영
- **Firebase 연동:** Firebase Authentication과 Cloud Firestore 사용
- **로컬 AI 프록시:** Node.js 서버가 브라우저 대신 Anthropic API를 호출해 API 키를 서버 환경변수로 관리

## 기술 스택

- HTML, CSS, JavaScript (별도 프런트엔드 빌드 과정 없음)
- Node.js 18 이상 (로컬 서버)
- Firebase Hosting, Firebase Authentication, Cloud Firestore
- Anthropic Claude API (AI 상담)

## 로컬 실행

### 준비 사항

- Node.js 18 이상
- AI 상담을 사용하려면 Anthropic API 키
- Firebase 프로젝트 접근 권한 및 설정 (Firestore 데이터/인증 기능 사용 시)

### 시작하기

```bash
git clone https://github.com/imgcut-dev/Test-shop-customer-center.git
cd Test-shop-customer-center
cp .env.example .env
```

`.env` 파일에 API 키를 입력합니다.

```dotenv
ANTHROPIC_API_KEY=발급받은_Anthropic_API_키
PORT=3000
MODEL_QUICK=claude-haiku-5-5
MODEL_DEFAULT=claude-sonnet-5-5
MODEL_COMPLEX=claude-opus-5-5
```

서버를 실행합니다.

```bash
npm start
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 엽니다. 관리자 화면은 [http://localhost:3000/#admin](http://localhost:3000/#admin)입니다. 서버는 기본적으로 `127.0.0.1`에 바인딩됩니다. 포트를 바꾸려면 `.env`의 `PORT` 값을 수정하세요.

`.env`는 저장소에 커밋하지 마세요. API 키 없이도 사이트를 열 수 있지만, 로컬 프록시를 통한 AI 상담은 사용할 수 없습니다. API 키 없이 정적 호스팅 환경에서 AI 기능을 쓰려면 앱의 AI 연결 설정을 별도로 확인하세요.

## Firebase 설정 및 배포

저장소의 `.firebaserc`와 `firebase.json`은 다음 Firebase Hosting 대상이 설정되어 있음을 나타냅니다.

- `app`: `public/`의 고객센터 앱
- `qa`: `qa/`의 QA 보고서

Firebase CLI를 설치하고 대상 프로젝트에 로그인한 뒤 배포할 수 있습니다.

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting:app
```

QA 보고서를 배포하려면 다음 명령을 사용합니다.

```bash
firebase deploy --only hosting:qa
```

다른 Firebase 프로젝트를 사용하는 경우 `.firebaserc`, 프런트엔드의 Firebase 초기화 설정, Firestore 보안 규칙을 함께 점검하고 해당 프로젝트에 배포하세요. Firebase Authentication에서 Google 로그인을 활성화하고, Firestore 데이터와 `firestore.rules`를 프로젝트에 맞게 설정해야 합니다. 로컬 Node 서버의 `.env` 키는 Firebase Hosting에 자동으로 배포되지 않으므로, 배포 환경에서 AI 상담을 사용하려면 안전한 서버 측 API 프록시를 별도로 구성해야 합니다.

## 관리자 계정

관리자 화면은 이메일 인증된 Google 계정으로 로그인합니다. 기본 소유자 이메일은 프런트엔드 `public/index.html`의 `OWNERS`와 `firestore.rules`의 소유자 목록에 설정되어 있습니다. 소유자 이메일을 변경할 때는 두 위치를 동일하게 수정하고 Firestore 규칙을 다시 배포하세요. 추가 관리자는 관리자 화면에서 등록할 수 있습니다.

## 저장소 구조

```text
.
├── public/
│   ├── index.html       # 고객 채팅 및 관리자 화면
│   ├── shop.html        # 상품 목록
│   ├── product.html     # 상품 상세
│   └── ing.js           # 상품 성분 표시 보조 코드
├── qa/
│   ├── test-report.html # QA 보고서
│   ├── test-report.pdf  # QA 보고서 PDF
│   └── ...              # QA 데이터와 보고서 생성 리소스
├── server.js            # 정적 파일 서버 및 Anthropic API 프록시
├── firebase.json        # Firebase Hosting 및 Firestore 설정
├── firestore.rules      # Firestore 보안 규칙
├── .env.example         # 로컬 환경변수 예시
└── package.json
```

## 보안 및 개인정보 유의사항

현재 설정은 데모 목적으로 작성되어 있습니다. 공개 배포나 실제 개인정보 처리 전에 반드시 보안 검토를 진행하세요.

- 현재 `firestore.rules`는 상품·재고·주문·배송·FAQ·설정 컬렉션 읽기를 허용하고, `chats` 문서의 읽기/쓰기 또한 넓게 허용합니다. 실제 데이터에 적용하지 말고 사용자 인증·문서 소유권·최소 권한에 맞게 규칙을 강화하세요.
- 관리자 이메일 및 보안 규칙을 실제 서비스에 맞게 조정하고, Firebase 프로젝트의 API 키 제한과 인증 도메인 설정을 확인하세요.
- AI 키를 브라우저에 입력하거나 앱의 **모든 방문자와 공유** 기능을 사용하면 키가 노출되거나 오용될 수 있습니다. 운영 환경에서는 키를 공개 클라이언트나 공개 접근 가능한 Firestore 문서에 저장하지 말고, 인증·사용량 제한이 있는 서버 측 비밀 저장소를 사용하세요.
- 실제 주문·연락처·상담 기록 등 개인정보는 이 데모에 입력하지 마세요.

## 라이선스

저장소에 별도의 라이선스 파일이 포함되어 있지 않습니다. 사용 및 재배포 조건은 저장소 소유자에게 확인하세요.
