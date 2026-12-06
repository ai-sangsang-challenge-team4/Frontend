<div align="center">

# Teacher Hub · 티처허브

<p><strong>학부모 문의와 교사 대응을 잇는 AI 소통 서비스</strong></p>

<p>
  <a href="docs/readme/teacherhub-presentation.pdf">
    <img src="docs/readme/teacherhub-cover.jpg" width="960" alt="티처허브 발표 표지. 교사 메시지함과 학부모 문의 작성 화면" />
  </a>
</p>

<p>
  🏆 <strong>2026 AI 상상챌린지 우수상</strong><br />
  참가자 1,041명 · 본선 72명(20팀) · 최종 3위
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-087EA4?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&amp;logo=vite&amp;logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/Playwright-2E7D32?style=flat-square" alt="Playwright" />
</p>

<p>
  <a href="https://www.teacherhub.co.kr"><strong>서비스 바로가기</strong></a> ·
  <a href="docs/readme/teacherhub-presentation.pdf">발표 자료 (PDF, 10쪽)</a>
</p>

<p>
  <a href="https://github.com/ai-sangsang-challenge-team4/Backend">Backend</a> ·
  <a href="https://github.com/ai-sangsang-challenge-team4/AI">AI</a> ·
  <a href="https://github.com/ai-sangsang-challenge-team4#04-team-teacher-hub">팀 소개</a>
</p>

</div>

<br />

## 01. 티처허브 소개

학부모 문의에 개인정보나 위협·모욕 표현이 섞여 있으면 교사가 내용을 파악하고 답변을 준비하는 데 부담이 커집니다.

현직 교사 4명과의 인터뷰와 10명 대상 설문·프로토타입 평가를 진행했습니다. 교사 피드백을 반영해 위험도가 높은 문의에는 핵심 요청을 담은 완충 요약을 먼저 보여 주고, 필요한 경우 교사가 원문을 열어볼 수 있게 했습니다.

<br />

## 02. 주요 기능

| 역할 | 주요 화면 | 기능 |
| --- | --- | --- |
| **학부모** | 새 문의 · 문의 내역 | 전송 전 주의 표현과 수정 제안 확인, 개인정보 마스킹 미리보기, 답변 확인과 추가 문의 |
| **교사** | 받은 메시지 · 대응 가이드 · 관리자 공유 | 위험 요소와 판단 근거 확인, 위험도별 AI 초안 또는 공식 템플릿 활용, 긴급 문의 공유 및 재검토 요청 |
| **관리자** | 공유받은 문의 · 긴급 재검토 | 공유 자료와 처리 이력 확인, 검토 진행·완료 기록, 긴급 위험도 하향 요청 승인 또는 거부 |

<br />

## 03. 주요 화면

| 학부모 · 문의 상세 | 교사 · 받은 메시지 |
| :---: | :---: |
| [![학부모가 대화 내역과 추가 문의 버튼을 확인하는 화면](docs/issue-91-density/screenshots/parent-detail-after.png)](docs/issue-91-density/screenshots/parent-detail-after.png) | [![교사가 문의 목록, 위험 안내, 처리 상태를 확인하는 화면](docs/issue-91-density/screenshots/teacher-list-after.png)](docs/issue-91-density/screenshots/teacher-list-after.png) |

관리자 화면과 위험 분석 흐름은 [발표 자료](docs/readme/teacherhub-presentation.pdf)에서 볼 수 있습니다.

<br />

## 04. System Architecture

React Router가 학부모·교사·관리자 화면의 접근을 역할별로 제어합니다. 인증·문의·관리자 검토는 환경 변수에 따라 Mock 또는 HTTP 어댑터를 사용합니다.

```mermaid
flowchart LR
    UI["React 화면 · 역할별 라우팅"] --> API["API 어댑터"]
    API -->|Mock| LOCAL["예시 데이터 · 브라우저 저장소"]
    API -->|HTTP| PROXY["/api · Vite 프록시 또는 Vercel rewrite"]
    PROXY --> BE["Spring Boot API"]

    style UI fill:#3b5bdb,stroke:#314fca,color:#ffffff
    style API fill:#ebeffb,stroke:#3b5bdb,color:#1c1a1a
```

```text
src/
├── app/router/       # 라우팅과 인증·역할 검사
├── layouts/          # 공개 화면과 역할별 레이아웃
├── pages/            # 경로별 화면 진입점
├── features/         # 인증, 문의, 답변, 관리자 공유·검토
└── shared/           # 공통 UI, API 클라이언트, 타입과 스타일
tests/                # Playwright 테스트와 예시 데이터
docs/                 # 개발 문서, 발표 자료와 화면 캡처
```

<br />

## 05. 시작하기

### Mock 모드

아래 명령은 Node.js 22와 npm 기준입니다. 기본 Mock 모드에서 백엔드 없이 역할별 화면을 둘러볼 수 있습니다.

```bash
npm ci
npm run dev
```

기본 주소는 `http://localhost:5173`입니다. 학부모·교사·관리자 로그인 정보는 [Mock 테스트 계정](docs/auth-mock-testing.md#수동-테스트-계정)에서 확인할 수 있습니다.

### 백엔드 연동

로컬 백엔드를 실행하고, [`.env.example`](.env.example)을 참고해 `.env.local`에 아래 값을 설정한 뒤 개발 서버를 시작합니다. Vercel 배포 설정은 [배포 가이드](docs/deployment.md)에 정리되어 있습니다.

```dotenv
VITE_API_BASE_URL=/api
VITE_API_PROXY_TARGET=http://localhost:8080
VITE_AUTH_API=http
VITE_MESSAGE_API=http
VITE_ESCALATION_API=http
```

### 빌드와 테스트

| 명령 | 용도 |
| --- | --- |
| `npm run dev` | 로컬 개발 서버 실행 |
| `npm run build` | TypeScript 검사 후 프로덕션 빌드 |
| `npm run lint` | ESLint 검사 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run test:auth` | 데스크톱·모바일 인증, 메시지, 공통 UI 회귀 테스트 |

Playwright 테스트를 처음 실행할 때는 `npx playwright install chromium`으로 Chromium을 설치합니다.

<br />

## 06. 개발 문서

| 주제 | 문서 |
| --- | --- |
| 학부모 문의와 회원가입 | [문의 작성·분석·제출](docs/parent-message-api.md) · [문의 내역](docs/parent-message-history.md) · [회원가입 정보](docs/parent-signup-child-info.md) |
| 교사 메시지함과 답변 | [메시지함](docs/teacher-inbox-api.md) · [분석 화면](docs/teacher-message-analysis.md) · [답변](docs/teacher-reply-api.md) · [답변 예시 편집](docs/teacher-reply-templates.md) |
| 관리자 검토와 안전 | [관리자 공유·재검토](docs/admin-escalation.md) · [개인정보 및 안전 UI](docs/privacy-safety-ui.md) |
| API와 배포 | [API 계약 점검](docs/api-contract-audit.md) · [배포 가이드](docs/deployment.md) |
| 디자인 | [디자인 시스템](DESIGN.md) · [공통 UI 적용 및 검증](docs/ui-style-improvements.md) |

---

<div align="center">

**2026 · TEACHER HUB**

*학부모의 마음이 잘 전해지고, 선생님의 하루가 조금 더 편안해지기를.*

</div>
