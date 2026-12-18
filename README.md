# job-matcher 📋

**채용공고와 내 이력서 · 포트폴리오를 나란히 놓고**, 요건마다 충족 여부를 원문 근거로 판정해 **적합도 · 어필 포인트 · 부족 역량 · 예상 면접 질문**을 보고서 하나로 돌려주는 Claude Code Agent 입니다.

> "이 공고, 지원해도 될까?" — 감이 아니라 **공고 문장 ↔ 내 이력서 문장**으로 판단합니다.

## 설치

### GitHub에서 설치
```
/plugin marketplace add KOO-SEUNGHOE/job-matcher-marketplace
/plugin install job-matcher@job-matcher-marketplace
```

### 로컬 폴더에서 설치 (개발·테스트용)
먼저 터미널에서 저장소를 clone합니다.
```
git clone https://github.com/KOO-SEUNGHOE/job-matcher-marketplace.git
```
그다음 Claude Code에서 clone한 폴더 경로로 설치합니다.
```
/plugin marketplace add <clone한 폴더의 전체 경로>
/plugin install job-matcher@job-matcher-marketplace
```

### 플러그인 없이 개인 Agent 로 쓰기
`plugins/job-matcher/agents/job-matcher.md` 파일을 아래 폴더에 복사하면 짧은 이름 `@agent-job-matcher` 로 부를 수 있습니다.

| OS | 위치 |
|---|---|
| Windows | `C:\Users\<사용자이름>\.claude\agents\` |
| macOS · Linux | `~/.claude/agents/` |

설치 후 Claude Code를 재시작하세요. `/agents` 에서 등록되었는지 확인할 수 있습니다.

## 사용법

이력서 · 포트폴리오(PDF)가 있는 폴더에서 Claude Code를 실행하고 Agent 를 부릅니다.

```
@agent-job-matcher:job-matcher https://www.wanted.co.kr/wd/12345 공고랑 @이력서.pdf @포트폴리오.pdf 매칭해 줘
```

- 입력창에 `@` 를 치고 목록에서 `job-matcher (agent)` 를 골라도 됩니다.
- 공고는 **링크 · PDF · 캡처 이미지 · 복사한 텍스트** 모두 가능합니다. 링크를 읽지 못하는 사이트(로그인 필요 등)면 Agent 가 본문을 붙여 달라고 요청합니다.
- "이 공고 지원해도 될까?"처럼 말로 요청해도, 공고와 이력서가 함께 있으면 Claude 가 이 Agent 에게 맡깁니다.

## 보고서 구성

| 순서 | 내용 |
|---|---|
| 한 줄 결론 | 적합도 % · 강력 추천 / 추천 / 보완 후 지원 / 비추천 · 이유 |
| 1. 공고 요약 | 주요 업무 · 회사가 강조하는 키워드 |
| 2. 요건별 매칭 | 필수 · 우대 요건마다 **공고 원문 ↔ 내 이력서 원문** 과 판정 (✅ 충족 · 🟡 부분 · ❌ 미충족) |
| 3. 어필 포인트 TOP 3 | 공고 키워드와 내 경험을 잇는 문장 예시 |
| 4. 부족 역량과 보완 | 지원 전에 할 수 있는 것 · 면접에서 말하는 법 |
| 5. 예상 면접 질문 3개 | 어떤 요건 · 경력에서 나올 질문인지 함께 |
| 6. 지원 전 체크 | 이력서에서 강조 순서 · 빠진 키워드 |

**적합도 계산**: ✅ = 1 · 🟡 = 0.5 · ❌ = 0 으로 셉니다.
`적합도 = 필수 충족률 × 70% + 우대 충족률 × 30%` (80% 이상 강력 추천 · 60~79% 추천 · 40~59% 보완 후 지원 · 40% 미만 비추천)
단, 학력 · 경력 연차 · 자격증처럼 당장 채울 수 없는 필수 요건이 ❌ 이면 결론에 먼저 알려 줍니다.

## 설계 원칙

| 원칙 | 이 Agent 에서 |
|---|---|
| 역할 (What) | **채용공고 ↔ 이력서 매칭 분석 한 가지**만 합니다. 자기소개서를 대신 써 주지 않습니다 |
| 시점 (When) | description 에 "지원할지 고민될 때, 자기소개서 · 면접 준비 전에" 부르도록 적었습니다 |
| 권한 (How) | `Read · Glob · Grep · WebFetch` 만 줍니다. 이력서를 **읽고 보고만 하고, 고치지 않습니다** |
| 공유 (Who) | git 저장소 · 플러그인으로 배포해 누구나 같은 분석가에게 검토받을 수 있습니다 |

- **근거 인용**: 판정마다 공고 · 이력서의 원문 문장을 인용하도록 해서, "잘 맞아요" 같은 막연한 평가를 막았습니다.
- **판정 예시 4개**: ✅ · 🟡 · ❌ 의 기준을 예시 문장으로 넣어 판정이 들쭉날쭉하지 않게 했습니다.
- **개인정보 보호**: 이력서의 주소 · 전화번호 · 생년월일 · 이메일은 보고서에 옮기지 않습니다.
- **지어내지 않기**: 이력서에 없는 경험 · 공고에 없는 요건은 판정에 넣지 않습니다.

## 한계

- 사람인 · 잡코리아 등 일부 채용 사이트는 로그인이나 스크립트 때문에 링크로 내용을 읽지 못할 수 있습니다. 이때는 본문을 복사해 붙이거나 PDF · 캡처로 주세요.
- Word(.docx) · PowerPoint(.pptx) 이력서는 읽기 권한만으로는 열 수 없어 PDF 로 저장해서 줘야 합니다.
- 적합도는 공고 문장과 이력서 문장을 비교한 **참고 지표**입니다. 실제 서류 합격 여부를 보장하지 않습니다.

## 구조

```
.claude-plugin/marketplace.json
plugins/job-matcher/
├─ .claude-plugin/plugin.json
└─ agents/
   └─ job-matcher.md      # Agent 정의 (역할 · 말투 · 분석 순서 · 판정 예시 · 보고서 형식 · 규칙)
```

## 라이선스

[MIT](LICENSE)
