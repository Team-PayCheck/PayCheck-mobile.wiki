# PayCheck Mobile Wiki

PayCheck 모바일 앱의 기술 문서입니다.

## 📱 프로젝트 개요

- **앱 이름**: PayCheck Mobile
- **플랫폼**: iOS, Android (React Native + Expo)
- **목적**: 근로자와 고용주 간의 급여 관리 및 소통 앱

## 📚 문서 목록

### 플로우 (Flows)
| 문서 | 설명 | 상태 |
|------|------|------|
| [[Auth-Flow]] | 인증 플로우 (온보딩, 로그인, 회원가입, 토큰 관리) | ✅ 완료 |
| [[Worker-Flow]] | 근로자 기능 플로우 (주간/월간 캘린더, 근무 추가/정정 요청, 급여명세서) | ✅ 완료 |
| [[Employer-Flow]] | 고용주 기능 플로우 (일간 캘린더, 직원관리, 근무지 관리, 받은 요청, 송금관리) | ✅ 완료 |
| [[Notification-Flow]] | 알림 기능 플로우 (인앱 알림, 푸시 알림, SSE, 딥링크, 알림 설정) | ✅ 완료 |

### 개발 프로세스
| 문서 | 설명 | 상태 |
|------|------|------|
| [[Development-Workflow]] | Claude Code 하네스 엔지니어링 체계 (에이전트·스킬, Issue 기반 작업 흐름) | ✅ 완료 |

### 기술 문서
| 문서 | 설명 | 상태 |
|------|------|------|
| [[State-Management]] | 상태 관리 (Zustand + AsyncStorage) | 🚧 예정 |
| [[API-Spec]] | API 명세 | 🚧 예정 |

> 💡 기술 문서는 레포의 `docs/FRONTEND.md`, `docs/DESIGN.md`, `docs/generated/api-schema.md`에서 항상 최신 버전을 유지합니다.

## 🔗 관련 링크

- [GitHub Repository](https://github.com/Team-PayCheck/PayCheck-mobile)
- [Issues](https://github.com/Team-PayCheck/PayCheck-mobile/issues)
- [Pull Requests](https://github.com/Team-PayCheck/PayCheck-mobile/pulls)

## 📅 최근 업데이트

| 날짜 | 내용 |
|------|------|
| 2026-05-12 | 탈퇴 계정 복구/재가입 플로우 추가 (#75) — Auth-Flow 반영 |
| 2026-04-18 | Wiki 전체 점검 — 최신 PR(#40~#67) 반영, Development-Workflow 신규 추가 |
| 2026-04-13 | 드로어 알림 설정 메뉴 아이콘 교체 (#67) |
| 2026-04-09 | 이번 주 근무 리스트 상태별 정렬 적용 (#66) — Worker-Flow 반영 |
| 2026-04-07 | 근무지 관리 화면 근무지 이름 오표시 수정 (#64) |
| 2026-04-04 | Claude Code 하네스 엔지니어링 도입 (#63) — Development-Workflow 생성 |
| 2026-03-11 | 근무지 삭제 기능 추가 (#48) — Employer-Flow 반영 |
| 2026-03-10 | 계약 목록/급여 상세 API 필드 추가, N+1 호출 제거, 4대보험 개별 항목 (#47) — Worker-Flow 반영 |
| 2026-03-09 | 토큰 갱신 버그 수정 (#45), API 경로 동기화 + 알림 설정 서버 동기화 (#41) — Auth/Notification-Flow 반영 |
| 2026-03-07 | 에러 메시지 표준화 (Alert/Toast 규칙) (#40) |
| 2026-03-06 | Notification-Flow 문서 추가 (인앱 알림, 푸시 알림, SSE, 딥링크, 알림 설정) |
| 2026-03-05 | Employer-Flow 문서 추가 (일간 캘린더, 직원관리, 근무지 관리, 받은 요청) |
| 2026-02-18 | Worker-Flow 문서 추가 (주간 캘린더, 근무 추가/정정 요청) |
| 2026-02-10 | Wiki 생성, Auth-Flow 문서 추가 |

---
