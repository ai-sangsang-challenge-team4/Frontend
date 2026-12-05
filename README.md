# Teacher Hub · 티처허브

학부모는 문의를 보내기 전에 표현을 점검하고, 교사는 AI 분석과 관련 규정을 참고해 대응할 수 있는 학교 소통 서비스입니다.

> 🏆 **2026 AI 상상챌린지 우수상**
>
> 전체 참가자 **1,041명** 가운데 **72명(20팀)**이 본선에 진출했고, 티처허브(4팀)는 **본선 20팀 중 3위**를 기록했습니다.

[![티처허브 발표 표지. 교사 메시지함과 학부모 문의 작성 화면](docs/readme/teacherhub-cover.jpg)](docs/readme/teacherhub-presentation.pdf)

발표 자료에는 교사 피드백, 학부모·교사·관리자 화면, 위험 분석 구조와 평가 결과를 담았습니다. [발표 자료 발췌본 보기 (PDF, 10쪽)](docs/readme/teacherhub-presentation.pdf)

## 주요 기능

| 사용자 | 할 수 있는 일 |
| --- | --- |
| **학부모** | 문의를 보내기 전에 주의가 필요한 표현과 수정 제안을 확인하고, 개인정보가 마스킹된 내용을 검토합니다. 제출 후에는 문의 내역과 처리 상태를 확인합니다. |
| **교사** | 문의의 위험 표현과 판단 근거를 확인하고, 위험도에 따라 관련 규정·답변 초안·공식 대응 절차를 참고합니다. |
| **관리자** | 교사가 공유한 문의를 검토하고, 긴급 문의의 위험도 하향 요청을 승인하거나 거부합니다. |

현직 교사 4명 인터뷰와 10명 대상 설문·프로토타입 평가를 진행했습니다. 인터뷰에서 나온 피드백을 반영해, 위험도가 높은 문의에는 핵심 요구를 담은 완충 요약을 먼저 제공하고 교사가 필요할 때 원문을 열어볼 수 있게 설계했습니다.

## 시작하기

프론트엔드는 React, TypeScript, Vite로 개발했습니다.

```bash
npm install
npm run dev
```

로컬에서는 기본 Mock API로 백엔드 없이 인증 흐름을 확인할 수 있습니다. `VITE_AUTH_API=http`를 설정하면 서버 인증 API를 사용합니다. [테스트 계정 및 인증 테스트](docs/auth-mock-testing.md)

## 스크립트

| 명령 | 용도 |
| --- | --- |
| `npm run dev` | 로컬 개발 서버 실행 |
| `npm run build` | TypeScript 검사 후 프로덕션 빌드 |
| `npm run lint` | ESLint 검사 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run test:auth` | 데스크톱·모바일 인증, 메시지, 공통 UI 회귀 테스트 |

## 개발 문서

| 주제 | 문서 |
| --- | --- |
| 학부모 문의와 회원가입 | [문의 작성·분석·제출](docs/parent-message-api.md) · [문의 내역](docs/parent-message-history.md) · [회원가입 정보](docs/parent-signup-child-info.md) |
| 교사 메시지함과 답변 | [메시지함](docs/teacher-inbox-api.md) · [분석 화면](docs/teacher-message-analysis.md) · [답변](docs/teacher-reply-api.md) · [답변 예시 편집](docs/teacher-reply-templates.md) |
| 관리자 검토와 안전 | [관리자 공유·재검토](docs/admin-escalation.md) · [개인정보 및 안전 UI](docs/privacy-safety-ui.md) |
| API와 배포 | [API 계약 점검](docs/api-contract-audit.md) · [배포 가이드](docs/deployment.md) |
| 디자인 | [디자인 시스템](DESIGN.md) · [공통 UI 적용 및 검증](docs/ui-style-improvements.md) |
