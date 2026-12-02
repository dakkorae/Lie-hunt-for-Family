# 라이헌트(라이어 게임) — 작업 안내

모바일 웹 파티 게임 "라이어 게임" 2종 중 하나. 두 앱은 **같은 코드에서 주제 카드와 이름만 다른 쌍둥이**다.

| 앱 | 저장소 | 배포 주소 | DB 경로 | localStorage 접두사 | 기본 주제 |
|---|---|---|---|---|---|
| for Family (가정용) | `dakkorae/Lie-hunt-for-Family` | https://liehuntfamily.vercel.app | `liar_family/rooms` | `lh_` | 136개 (아이·가족용) |
| for Everyone (일반용) | `dakkorae/Lie-hunt-for-Everyone` | https://liehunt.vercel.app | `liar_everyone/rooms` | `le_` | 99개 (성인용: 회사·연애·술 등) |

## 구조
- 빌드 도구 없음. **`index.html` 한 파일**에 HTML·CSS·JS가 모두 들어 있다.
- `main`에 push하면 Vercel이 자동 배포한다 (빌드 단계 없음).
- 외부 스크립트: Firebase compat SDK 10.12.2 (app, database), qrcodejs 1.0.0. 폰트는 Google Fonts Nanum Gothic.
- 흑백 미니멀 디자인, 최대 폭 480px, 한국어 UI (`word-break:keep-all`).

## 게임 규칙 (코드 기준)
- 3~6명. 역할: 라이어 1명(주제 모름, 범위만 봄, 단위도 숨김), 트롤 1명(라이어로 지목되는 게 목표), 나머지 관객.
- 단계(`room.phase`): `lobby` → `input`(숫자 제출) → `discuss`(주제 공개, 토론·동시 지목은 오프라인) → `reveal`(역할 공개, 호스트가 최다 지목자 선택) → `result`(승자·누적 승수).
- 승리: 라이어 지목 → 관객 승 / 트롤 지목 → 라이어·트롤 승 / 관객 지목 → 라이어 승.
- 호스트 기기가 진행을 맡는다: 모두 제출하면 `hostAutoAdvance()`가 `discuss`로 넘김. 최근 60개 주제는 다시 안 나옴(`room.recent`).
- 입장: 4자리 코드 또는 QR/초대 링크(`?room=코드&t=joinToken`). `joinToken`이 달라지면(=방이 새로 만들어지면) 예전 QR은 거부.
- 방은 6시간(`ROOM_TTL`) 지나면 다음 접속 때 클라이언트가 지움. 호스트가 나가거나 "게임 종료"하면 방 삭제.
- 직접 추가한 주제는 **호스트 휴대폰 localStorage**에만 저장(`*_custom`).

## Firebase (공용 서버)
- 프로젝트 `mahe-for-mobile` (Realtime Database, asia-southeast1). 마헤·텔레스트레이션과 **한 프로젝트를 공유**하고 게임별로 경로를 나눈다 (2026-12-02 통합 커밋).
- 보안 규칙은 이 저장소가 아니라 **`dakkorae/mahe` 저장소의 `database.rules.json`**에서 관리·배포한다. 현재 `liar_family/rooms/$code`, `liar_everyone/rooms/$code`는 `.read/.write: true`(로그인 없이 누구나 읽기·쓰기).
- 앱은 Firebase Auth를 쓰지 않는다. 플레이어 ID는 localStorage의 랜덤 값(`*_pid`).

## 작업 원칙
- **두 앱은 쌍둥이**: 게임 로직·UI 수정은 두 저장소 `index.html`에 똑같이 반영한다. 다른 곳은 제목/브랜드 문구, `BUILTIN_TOPICS`, DB 경로(`liar_family`↔`liar_everyone`), localStorage 접두사(`lh_`↔`le_`), 주제 입력 예시 문구뿐이다.
  - 동기화 확인: 두 파일을 diff 해서 위 항목 외 차이가 없어야 한다.
- 주제 카드 형식: `["주제", "단위", 최소, 최대]` (정수 범위, 최소 < 최대).
- DB 경로나 데이터 구조를 바꾸면 `mahe` 저장소의 규칙도 함께 바꿔야 한다.
- 커밋 메시지는 한국어로 짧게 (기존 기록과 같은 스타일).

## 확인 방법
- 로컬 미리보기: `python3 -m http.server` 후 브라우저(Playwright)로 열기. 실제 Firebase에 연결되므로 테스트 방은 끝나면 "게임 종료"로 지운다.
- 여러 명 흐름은 브라우저 컨텍스트 3개 이상(각자 다른 localStorage)으로 시험한다.

## 변경 기록
- 2026-10-31 ~ 11-01: 두 앱 최초 업로드 (GitHub 웹 업로드)
- 2026-11-08: 라이어 화면에서 숫자 단위 숨기기
- 2026-12-02: Firebase를 `mahe-for-mobile` 공용 프로젝트로 이전, 게임별 DB 경로 분리
- 2026-12-02: Claude Code 작업 환경 구성 (이 파일 추가)

## 알려진 한계 / 다음 후보
- DB 규칙이 완전 개방이라 누구나 방 데이터를 읽거나 지울 수 있고, 개발자도구로 다른 사람의 역할을 볼 수 있다 (가족·지인용이라 감수 중).
- 오래된 방 정리는 클라이언트가 접속할 때만 일어난다.
- 직접 추가한 주제는 기기 간 공유되지 않는다.
