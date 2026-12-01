# 프로젝트 템플릿

Claude와 어떤 주제의 프로젝트든 같은 방식으로 진행·관리하기 위한 운영 매뉴얼과 양식이다.
현재 매뉴얼 버전은 `manual/core.md` 맨 위에, 변경 이력은 `manual/CHANGELOG.md`에 있다.

## 구성

```
project-template/
├── CLAUDE.md          이 원본 저장소용 진입점 (새 프로젝트에는 복사하지 않음)
├── README.md          이 파일
├── manual/            매뉴얼 전체. 새 프로젝트에 통째로 복사한다
│   ├── core.md        항상 읽는 핵심 규칙, "언제 무엇을 읽나" 표
│   ├── CHANGELOG.md   버전별 변경과 "기존 프로젝트에서 할 일"
│   ├── rules/         상황별 세부 규칙 (tasks, records, decisions, process, manual)
│   ├── modules/       특정 성격의 프로젝트용 추가 규칙
│   └── templates/     pm/ 파일 양식, 새 프로젝트용 CLAUDE.md 양식
└── pm/                이 템플릿 자체의 진행 기록
```

## 새 프로젝트 시작하기

1. 새 폴더를 만들고 이 저장소의 `manual/` 폴더를 통째로 복사한다.
2. `manual/templates/project-CLAUDE.md`를 새 폴더 맨 위에 `CLAUDE.md`라는 이름으로 복사하고, 첫 줄에 프로젝트 이름을 적는다.
3. 그 폴더에서 Claude Code를 시작한다. `pm/STATUS.md`가 없으므로 Claude가 새 프로젝트로 보고 질문을 시작한다. `pm/` 폴더와 git 저장소도 이때 만든다.

GitHub를 쓴다면 이 저장소를 "템플릿 저장소"로 설정하고, 새 저장소를 만든 뒤 맨 위 `CLAUDE.md`, `README.md`, `pm/`을 지우고 2번부터 하면 된다.

새 프로젝트의 모습:
```
my-project/
├── CLAUDE.md          @manual/core.md + 이 프로젝트 메모
├── manual/            복사본, 고치지 않음
├── pm/                진행 기록 (Claude가 만듦)
└── (결과물: src/, docs/ 등)
```

## 매뉴얼 업그레이드

1. 프로젝트의 `manual/` 폴더를 이 저장소의 최신 `manual/`로 통째로 바꾼다. 맨 위 `CLAUDE.md`와 `pm/`은 그대로 둔다.
2. 다음 세션을 시작하면 Claude가 버전 차이를 알리고, CHANGELOG의 "기존 프로젝트에서 할 일"을 보여주며 적용할지 묻는다.

프로젝트에만 필요한 조정은 `manual/`이 아니라 `pm/PROCESS.md`에 적혀 있으므로, 폴더를 바꿔도 사라지지 않는다.

## 불러오기 확인 (D-008, 선택)

공식 문서(https://code.claude.com/docs/en/memory)로 `@path` 불러오기 지원은 확인했다. 직접 확인하고 싶을 때만 아래를 한다.

1. 빈 시험 폴더에 위 "새 프로젝트 시작하기" 1~2번을 한다.
2. Claude Code를 시작하고 "core.md 0절의 원칙 6번이 뭐야?"라고 묻는다. 파일을 열지 않고도 "대안과 비교"를 답하면 불러오기가 된 것이다.
3. Claude Code에서 `/memory`를 실행하면 읽힌 메모리 파일 목록도 볼 수 있다.
4. 결과를 이 저장소의 `pm/DECISIONS.md` D-008에 적는다. 안 되면 맨 위 CLAUDE.md에 core.md 내용을 직접 넣는 방식으로 바꾼다(D-006 재검토).

## 이 템플릿 고치기

이 저장소도 매뉴얼로 관리한다. 이 폴더에서 Claude Code를 시작하면 `pm/`을 읽고 브리핑한다.
매뉴얼을 고치면 `manual/rules/manual.md`의 규칙에 따라 버전을 올리고 CHANGELOG에 남긴다.
