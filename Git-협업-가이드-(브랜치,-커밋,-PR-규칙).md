# 🧭 Git 협업 가이드

이 문서는 `persona-signal-welfare` 프로젝트의 효과적인 코드 협업을 위한 Git 브랜치 전략, 커밋 컨벤션, Pull Request(PR) 및 머지 규칙을 정의합니다.

---

## 1. 브랜치 전략 (Branch Strategy)

우리 프로젝트는 **Git Flow 기반**의 단순화된 브랜치 전략을 사용합니다.

### 1.1. 기본 브랜치 (Main Branches)

| 브랜치 | 역할 및 목적 | 보호 규칙 |
|---|---|---|
| `main` | **운영/배포 대상 브랜치.** 항상 안정적인 상태를 유지하며, CI/CD의 최종 배포 대상이 됩니다. | **PM(프로젝트 관리자)만 최종 Merge 가능.** 다른 팀원의 직접 Push 및 Merge는 제한됩니다. |
| `dev` | **개발 통합 브랜치.** 모든 기능 개발 및 버그 수정 브랜치(`feature/*`, `bugfix/*`)는 이 `dev` 브랜치로 Merge됩니다. | **2명 이상의 리뷰 승인 필수.** 직접 Push 제한. 모든 변경은 PR을 통해서만 가능. |

### 1.2. 작업 브랜치 (Feature Branches)

| 브랜치 네이밍 | 역할 및 목적 |
|---|---|
| `feature/[기능명]` | 새로운 기능 개발을 위한 브랜치. `dev`에서 분기하며, 작업 완료 시 `dev`로 Merge됩니다. <br> (예: `feature/rag-persona-engine`, `feature/fastapi-api-setup`) |
| `bugfix/[이슈번호-설명]` | `dev` 브랜치에 존재하는 버그 수정 브랜치. `dev`에서 분기하며, 수정 완료 시 `dev`로 Merge됩니다. <br> (예: `bugfix/123-api-error-fix`) |
| `hotfix/[버전-설명]` | `main` 브랜치에 발생한 심각한 버그를 긴급 수정하는 브랜치. `main`에서 분기하며, `main`과 `dev` 모두에 Merge됩니다. <br> (해당 단계에서는 사용 지양) |

### 1.3. 브랜치 정리 (Cleanup)

* `dev` 브랜치로 Merge된 `feature/*` 및 `bugfix/*` 브랜치는 Merge 후 GitHub에서 삭제합니다.
* 로컬 브랜치도 주기적으로 정리하여 혼란을 방지합니다. (`git branch -d [브랜치명]`)

---

## 2. 커밋 컨벤션 (Commit Convention)

일관된 커밋 메시지는 코드 히스토리를 명확하게 파악하고, 변경 사항을 추적하며, 자동화된 도구(릴리즈 노트 생성 등)와 연동하는 데 필수적입니다.

### 2.1. 기본 포맷

```

\<type\>: \<summary\>

(optional) \<body\>

(optional) \<footer\>

```

* **`<type>`**: 커밋의 성격을 나타내는 분류 (필수)
* **`<summary>`**: 변경 내용을 요약하는 짧은 문구 (필수)
* **`<body>`**: 커밋의 상세 내용 (선택)
* **`<footer>`**: 관련 이슈 번호 등 (선택)

### 2.2. 주요 `<type>` 분류

| 타입 | 설명 | 예시 |
|---|---|---|
| `feat` | **새로운 기능 추가** | `feat: Add RAG-based persona generation module` |
| `fix` | **버그 수정** | `fix: Resolve pagination error in API response` |
| `docs` | 문서 변경 (코드에 영향을 주지 않는) | `docs: Update Git collaboration guide` |
| `style` | 코드 형식, 세미콜론 등 (코드 동작 변경 없음) | `style: Apply Black formatter to backend code` |
| `refactor` | 코드 리팩토링 (기능 변경 없음, 코드 구조 개선) | `refactor: Optimize data loading process in AI module` |
| `test` | 테스트 코드 추가/수정 (테스트만 변경) | `test: Add unit tests for persona generation service` |
| `chore` | 빌드, 환경 설정, 라이브러리 업데이트 등 (자잘한 변경) | `chore: Update Python dependencies in requirements.txt` |
| `build` | 빌드 시스템, 외부 의존성 등 변경 | `build: Update Dockerfile for new Python version` |
| `ci` | CI/CD 설정 파일 변경 | `ci: Add linting step to GitHub Actions workflow` |

### 2.3. 커밋 메시지 예시

```

feat: Implement initial FastAPI backend structure

  - API entrypoint (main.py) 설정
  - analysis\_router.py 및 api\_models.py 초기화
  - FastAPI 기본 의존성 추가
    Closes \#123

<!-- end list -->

````

---

## 3. Pull Request (PR) & Merge 가이드

### 3.1. PR 작성 규칙

* **PR 제목:** 커밋 컨벤션의 `<type>: <summary>` 형식을 따릅니다. (예: `feat: Add persona generation module`)
* **PR 설명:**
    * 어떤 기능/버그 수정인지 명확히 설명합니다.
    * 주요 변경 내용을 Bullet Point로 간결하게 정리합니다.
    * 관련 GitHub Issue가 있다면 `Closes #이슈번호` 또는 `Fixes #이슈번호` 등으로 연결하여 자동으로 이슈가 닫히도록 합니다.
* **작은 단위의 PR:** 너무 많은 변경 사항을 한 번에 PR 하지 않고, 기능 단위로 작게 나누어 자주 PR을 올리는 것을 권장합니다. 이는 리뷰 부담을 줄이고 빠른 피드백을 가능하게 합니다.

### 3.2. 머지 규칙 (Merge Rules)

* **`dev` 브랜치로의 Merge:**
    * **2명 이상의 리뷰 승인**이 필수적입니다. (PR 작성자 제외)
    * GitHub Actions의 CI 테스트가 **모두 통과**해야 합니다.
    * **`Squash and Merge`** 또는 **`Rebase and Merge`** 전략을 사용하여 `dev` 브랜치 히스토리를 깔끔하게 유지하는 것을 권장합니다. (PM이 설정)
* **`main` 브랜치로의 Merge:**
    * `dev` 브랜치에서 충분히 테스트되고 안정화된 버전에 한하여, **PM이 직접 PR을 생성하고 최종 승인 후 Merge**합니다. (주요 릴리즈 시점)

---

## 4. Git 워크플로우 예시 (시작부터 PR까지)

1.  **`dev` 브랜치를 최신 상태로 업데이트:**
    ```bash
    git checkout dev
    git pull origin dev
    ```
2.  **새로운 기능 브랜치 생성:**
    ```bash
    git checkout -b feature/my-new-feature
    ```
3.  **기능 개발 및 커밋 수행:**
    * 작업을 진행하고, 커밋 컨벤션에 맞춰 `git add`, `git commit`을 반복합니다.
    * **커밋은 기능 단위로 작게 나누어 하는 것을 권장합니다.**
    ```bash
    # 변경된 파일을 Git의 Staging Area에 추가합니다.
    # 모든 변경 파일을 추가할 경우:
    git add .
    # 특정 파일만 추가할 경우:
    # git add src/ai_modules/persona_generation/core.py
    # git add src/backend/services/orchestrator.py

    # 추가된 변경 사항을 로컬 저장소에 커밋합니다.
    # 커밋 메시지는 '커밋 컨벤션'을 준수합니다.
    git commit -m "feat: Implement basic persona data structure"
    ```
4.  **로컬 브랜치를 GitHub에 푸시:**
    ```bash
    git push origin feature/my-new-feature
    ```
5.  **GitHub 웹사이트에서 Pull Request 생성:**
    * `feature/my-new-feature` 브랜치에서 `dev` 브랜치로 향하는 PR을 생성합니다.
    * PR 제목과 설명을 작성합니다. (관련 이슈 연결)
6.  **코드 리뷰 및 승인 요청:**
    * 다른 팀원 2명에게 PR 리뷰 및 승인을 요청합니다. (GitHub `@멘션` 활용)
7.  **PR Merge:**
    * 필수 승인 수 및 CI 테스트가 통과되면 `Merge pull request` 버튼이 활성화됩니다.
    * `dev` 브랜치로 병합합니다.
8.  **로컬 브랜치 정리 :**
    * Merge 완료 후, 로컬 `feature` 브랜치를 삭제합니다.
    ```bash
    #1. dev 브랜치로 이동
    git checkout dev
    #2. 최신 dev 브랜치 내용을 로컬로 가져오기
    git pull origin dev
    #3. merge 완료된 로컬 브랜치 삭제
    git branch -d feature/my-new-feature
    #4. 원격 브랜치 삭제 
    git push origin --delete feature/my-new-feature

    #새로운 브랜치로 작업 시작 ~
    git checkout -b new-branch
    ```

---

## 5. 코드 리뷰 가이드라인

효율적인 코드 리뷰는 코드 품질 향상과 지식 공유에 큰 도움이 됩니다.

* **PR 작성자 (Reviewee):**
    * PR에 포함된 변경 내용이 명확히 드러나도록 설명을 구체적으로 작성합니다.
    * 너무 큰 단위의 PR은 지양하고, 작게 나누어 자주 PR을 올리는 것을 권장합니다.
* **리뷰어 (Reviewer):**
    * 기능 구현 의도와 코드가 일치하는지 확인합니다.
    * 불필요한 코드, 주석, 테스트 출력물 등이 없는지 확인합니다.
    * 기존 코드와의 충돌 가능성, 성능 저하 가능성 등을 검토합니다.
    * **팀 협업 가이드(브랜치/커밋 규칙) 준수 여부**를 확인합니다.
    * 가능하면 코드 라인 단위로 구체적인 피드백/질문을 남깁니다.
    * 단순한 오타나 문법 오류는 직접 수정해서 커밋해도 됩니다. (단, 큰 변경은 PR 작성자와 논의)

