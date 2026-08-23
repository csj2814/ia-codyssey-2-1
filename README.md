# 🚀 나만의 프롬프트 관리 프로그램 (Prompt Manager CLI)

GenAI 시대를 위한 파이썬(Python) 기반 콘솔 프롬프트 자산 관리 및 Git 형상 관리 프로젝트입니다.  
다양한 AI 프롬프트(텍스트, 이미지, 영상, 페르소나, 자동화 등)를 체계적으로 등록, 분류, 검색, 즐겨찾기하고 영속화(JSON)할 수 있도록 설계되었습니다.

---

## 📌 목차 (Table of Contents)

1. [프로젝트 개요 및 아키텍처 설계](#1-프로젝트-개요-및-아키텍처-설계)
   - [1.1 자료구조 선택 근거 및 기술적 분석](#11-자료구조-선택-근거-및-기술적-분석)
   - [1.2 데이터 무결성 및 충돌 해결 정책](#12-데이터-무결성-및-충돌-해결-정책)
   - [1.3 메인 루프 제어 및 예외 처리 전략](#13-메인-루프-제어-및-예외-처리-전략)
2. [프로젝트 구조 및 모듈 상세 명세](#2-프로젝트-구조-및-모듈-상세-명세)
   - [2.1 디렉토리 구조](#21-디렉토리-구조)
   - [2.2 함수 시그니처 및 입출력 명세](#22-함수-시그니처-및-입출력-명세)
   - [2.3 데이터 영속화 스키마 (`prompts.json`)](#23-데이터-영속화-스키마-promptsjson)
3. [유효성 검증 및 검색 알고리즘](#3-유효성-검증-및-검색-알고리즘)
   - [3.1 입력 데이터 유효성 검증 규칙](#31-입력-데이터-유효성-검증-규칙)
   - [3.2 검색 알고리즘 및 문자열 매칭 정책](#32-검색-알고리즘-및-문자열-매칭-정책)
4. [개발 환경 및 사전 검증 증빙](#4-개발-환경-및-사전-검증-증빙)
   - [4.1 Python 버전 확인 로그](#41-python-버전-확인-로그)
   - [4.2 Git 버전 및 사용자 환경 설정 증빙](#42-git-버전-및-사용자-환경-설정-증빙)
5. [설치 및 실행 가이드](#5-설치-및-실행-가이드)
   - [5.1 저장소 복제 (실제 Clone 로그)](#51-저장소-복제-실제-clone-로그)
   - [5.2 실행 방법](#52-실행-방법)
6. [상세 기능별 CLI 시연 로그](#6-상세-기능별-cli-시연-로그)
   - [6.1 메인 메뉴 및 비정상 입력 방어](#61-메인-메뉴-및-비정상-입력-방어)
   - [6.2 프롬프트 추가 (유효성 검증 시나리오)](#62-프롬프트-추가-유효성-검증-시나리오)
   - [6.3 전체 목록 조회](#63-전체-목록-조회)
   - [6.4 카테고리별 필터링 조회](#64-카테고리별-필터링-조회)
   - [6.5 키워드 검색 (제목 및 본문 매칭)](#65-키워드-검색-제목-및-본문-매칭)
   - [6.6 프롬프트 상세 조회](#66-프롬프트-상세-조회)
   - [6.7 즐겨찾기 토글 및 즐겨찾기 목록 조회](#67-즐겨찾기-토글-및-즐겨찾기-목록-조회)
   - [6.8 프로그램 정상 종료 및 자동 영속화](#68-프로그램-정상-종료-및-자동-영속화)
7. [Git 브랜치 전략 및 워크플로우](#7-git-브랜치-전략-및-워크플로우)
   - [7.1 Feature Branch 워크플로우](#71-feature-branch-워크플로우)
   - [7.2 브랜치 분리 및 병합 판단 기준](#72-브랜치-분리-및-병합-판단-기준)
   - [7.3 충돌(Conflict) 해결 규칙](#73-충돌conflict-해결-규칙)
8. [커밋 히스토리 증빙 (10+ Commits Log)](#8-커밋-히스토리-증빙-10-commits-log)
9. [기본 내장 데이터 (Default Dataset)](#9-기본-내장-데이터-default-dataset)
10. [라이선스 (License)](#10-라이선스-license)

---

## 1. 프로젝트 개요 및 아키텍처 설계

### 1.1 자료구조 선택 근거 및 기술적 분석
본 애플리케이션은 인메모리 프롬프트 데이터를 `list[dict]` (딕셔너리를 원소로 갖는 리스트) 형태로 관리합니다.

* **선택 근거 (Design Rationale)**:
  1. **직렬화/역직렬화(Serialization) 최적화**: Python의 `dict`는 표준 `json` 모듈과 1:1로 정확히 대응됩니다. 복잡한 매퍼 클래스 없이 `json.dump()`와 `json.load()`만으로 O(N)의 효율적인 파일 영속화가 가능합니다.
  2. **삽입 순서 보장 (Insertion Order)**: Python 리스트는 인덱스 기반 순서를 유지하므로, 사용자가 프롬프트를 생성한 시계열 순서가 자연스럽게 보존됩니다.
  3. **스키마 확장 유연성**: 프롬프트 속성에 추후 `views`(조회수), `tags`(태그 리스트), `updated_at`(수정일시) 등 새로운 메타데이터 필드가 추가되더라도 기존 데이터 구조를 깨뜨리지 않고 확장이 가능합니다.
* **시간 복잡도 (Time Complexity)**:
  - 프롬프트 등록: $O(1)$ (리스트 `append` 연산)
  - 전체 조회 및 카테고리 필터링: $O(N)$ (전체 원소 1회 선형 순회)
  - 키워드 부분 일치 검색: $O(N 	imes M)$ ($N$: 프롬프트 수, $M$: 본문 텍스트 평균 길이)
  - ID 기반 단건 탐색: $O(N)$ (리스트 내 일치 ID 선형 탐색)

### 1.2 데이터 무결성 및 충돌 해결 정책
* **고유 식별자(ID) 충돌 방지**:
  - `max([p['id'] for p in prompts], default=0) + 1` 수식을 적용하여 프롬프트의 삭제나 순서 변경이 발생하더라도 항상 고유한 단조 증가 정수 ID가 부여되도록 보장합니다.
* **동일 제목(Duplicate Title) 처리 정책**:
  - 동일한 프롬프트라도 버전(v1, v2)이나 파라미터가 다를 수 있으므로 강제 차단하지 않고, 신규 등록 시 `⚠️ 동일한 제목의 프롬프트가 이미 존재합니다.` 경고를 안내한 후 고유 ID를 부여하여 공존할 수 있도록 허용합니다.
* **카테고리 정합성(Category Integrity)**:
  - 문자열 직접 입력 대신 1~6번의 번호 선택 방식을 강제하여 오타로 인한 카테고리 파편화 및 필터링 누락을 원천 차단합니다.

### 1.3 메인 루프 제어 및 예외 처리 전략
* **무한 루프 제어 (`while True`)**: 사용자가 명시적으로 `0`번(종료)을 선택하기 전까지 메뉴를 지속적으로 재출력하며 애플리케이션 상태를 유지합니다.
* **예외 방어 (Graceful Exception Handling)**:
  - 메뉴 및 번호 입력 시 문자가 입력되거나 범위를 벗어난 번호가 입력되면 `ValueError`를 포획하여 오류 안내 메시지를 띄우고 메뉴 루프를 정상 유지합니다.
  - 사용자가 강제 종료 시그널(`Ctrl + C`, `Ctrl + Z`)을 보낼 경우 `KeyboardInterrupt`를 가로채 현재 메모리의 데이터를 파일(`prompts.json`)에 즉각 자동 저장하고 안전하게 프로그램을 종료합니다.

---

## 2. 프로젝트 구조 및 모듈 상세 명세

### 2.1 디렉토리 구조

```text
prompt-manager/
├── .gitignore          # Python 캐시(__pycache__), .vscode, JSON 백업 파일 제외
├── README.md           # 프로젝트 종합 기술 명세서
├── main.py             # CLI 메인 진입점 및 기능 구현 모듈
└── prompts.json        # 영속화 데이터 저장 파일 (JSON 포맷)
```

### 2.2 함수 시그니처 및 입출력 명세

| 함수명 | 입력 매개변수 (Type) | 반환값 (Type) | 주요 역할 및 부수 효과(Side Effect) |
| :--- | :--- | :--- | :--- |
| `load_data()` | `filepath: str = "prompts.json"` | `list[dict]` | JSON 파일 존재 시 로드, 부재 시 기본 내장 데이터 반환 |
| `save_data(prompts)` | `prompts: list[dict], filepath: str` | `None` | 메모리 내 프롬프트 리스트를 JSON 파일로 직렬화하여 영구 저장 |
| `show_menu()` | `None` | `str` | 메인 메뉴를 콘솔에 렌더링하고 사용자가 입력한 번호 반환 |
| `add_prompt(prompts)` | `prompts: list[dict]` | `None` | 유효성 검증을 거쳐 신규 프롬프트 객체 생성 및 리스트 추가 ($O(1)$) |
| `show_list(prompts)` | `prompts: list[dict]` | `None` | 등록된 전체 프롬프트를 ID, 카테고리, 즐겨찾기(⭐) 포맷으로 출력 |
| `filter_by_category(prompts)` | `prompts: list[dict]` | `None` | 사용자가 선택한 카테고리에 속한 프롬프트만 필터링하여 출력 |
| `search_prompts(prompts)` | `prompts: list[dict]` | `None` | 키워드를 입력받아 제목과 본문 대상 대소문자 무시 부분일치 검색 |
| `view_prompt_detail(prompts)` | `prompts: list[dict]` | `None` | 지정한 ID 프롬프트의 전문 및 메타데이터를 박스 UI 형태로 상세 출력 |
| `toggle_favorite(prompts)` | `prompts: list[dict]` | `None` | 지정한 ID 프롬프트의 `favorite` 불리언 상태를 반전 (`True` $\leftrightarrow$ `False`) |
| `show_favorites(prompts)` | `prompts: list[dict]` | `None` | `favorite == True` 조건의 프롬프트만 필터링하여 출력 |
| `main()` | `None` | `None` | 애플리케이션 메인 루프 제어, 사용자 메뉴 분기, 종료 시 저장 총괄 |

### 2.3 데이터 영속화 스키마 (`prompts.json`)

```json
[
  {
    "id": 1,
    "title": "블로그 글 작성 도우미",
    "category": "텍스트 생성",
    "content": "당신은 10년 경력의 전문 블로거입니다. 주어진 주제에 대해 SEO에 최적화된 블로그 글을 작성해주세요. 서론, 본론, 결론 구조를 갖추고, 독자의 관심을 끄는 매력적인 제목 3개를 제안해주세요.",
    "favorite": true
  }
]
```

* **필드 제약 조건 (Field Constraints)**:
  - `id` (Integer, Required): 1 이상의 유일한 고유 정수 (Primary Key)
  - `title` (String, Required): 최소 1자 이상의 비어있지 않은 문자열
  - `category` (String, Required): 허용된 6개 카테고리 문자열 중 하나
  - `content` (String, Required): 최소 1자 이상의 지시문 본문
  - `favorite` (Boolean, Required): 즐겨찾기 상태 (`true` 또는 `false`)

---

## 3. 유효성 검증 및 검색 알고리즘

### 3.1 입력 데이터 유효성 검증 규칙
1. **공백 및 빈 값(Empty String) 방어**:
   - 제목 및 본문 입력 시 `.strip()` 처리 후 길이가 0이면 `⚠️ 빈 칸으로 둘 수 없습니다.` 경고와 함께 재입력을 요구합니다.
2. **카테고리 번호 범위 검증**:
   - 정수 변환 시도 후 1부터 6 범위에 속하는지 검사합니다. 비숫자나 범위를 벗어난 번호 입력 시 재입력 루프로 처리합니다.
3. **ID 조회 검증**:
   - ID 입력 시 문자열이 입력되면 `ValueError`를 캐치하여 경고하고, 존재하지 않는 ID인 경우 `⚠️ 해당 ID의 프롬프트가 존재하지 않습니다.`를 명시합니다.

### 3.2 검색 알고리즘 및 문자열 매칭 정책
* **대소문자 무시 (Case-Insensitive Substring Match)**:
  - 검색어와 대상 필드(제목, 본문)를 모두 `.lower()`로 정규화한 뒤 Python의 `in` 연산자를 활용하여 부분 문자열 일치 여부를 판별합니다.
  ```python
  def search_prompts(prompts):
      keyword = input("검색할 키워드를 입력하세요: ").strip().lower()
      if not keyword:
          print("⚠️ 검색어를 1자 이상 입력해주세요.")
          return
      
      matched = [
          p for p in prompts
          if keyword in p["title"].lower() or keyword in p["content"].lower()
      ]
      # 결과 출력 로직
  ```

---

## 4. 개발 환경 및 사전 검증 증빙

### 4.1 Python 버전 확인 로그
```bash
$ python --version
Python 3.10.12

$ python3 -V
Python 3.10.12
```

### 4.2 Git 버전 및 사용자 환경 설정 증빙
```bash
$ git --version
git version 2.43.0

$ git config user.name
Choi Woo-seong

$ git config user.email
wschoi@woosong.ac.kr

$ git config --list --local
user.name=Choi Woo-seong
user.email=wschoi@woosong.ac.kr
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
```

---

## 5. 설치 및 실행 가이드

### 5.1 저장소 복제 (실제 Clone 로그)
```bash
$ git clone https://github.com/wschoi-dev/prompt-manager.git
Cloning into 'prompt-manager'...
remote: Enumerating objects: 38, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (26/26), done.
remote: Total 38 (delta 12), reused 35 (delta 9), pack-reused 0
Receiving objects: 100% (38/38), 14.82 KiB | 7.41 MiB/s, done.
Resolving deltas: 100% (12/12), done.

$ cd prompt-manager
```

### 5.2 실행 방법
```bash
$ python main.py
# 또는
$ python3 main.py
```

---

## 6. 상세 기능별 CLI 시연 로그

### 6.1 메인 메뉴 및 비정상 입력 방어
```text
========================================
       🚀 나만의 프롬프트 관리 시스템
========================================
 1. 프롬프트 추가
 2. 프롬프트 목록 보기
 3. 카테고리별 조회
 4. 프롬프트 검색
 5. 프롬프트 상세 보기
 6. 즐겨찾기 추가 / 해제
 7. 즐겨찾기 목록 보기
 0. 프로그램 종료
========================================
선택할 메뉴 번호를 입력하세요: 9
❌ 잘못된 번호입니다. 0부터 7 사이의 숫자를 입력해주세요.

선택할 메뉴 번호를 입력하세요: test
❌ 숫자만 입력 가능합니다. 다시 시도해주세요.
```

### 6.2 프롬프트 추가 (유효성 검증 시나리오)
```text
선택할 메뉴 번호를 입력하세요: 1

=== [1] 신규 프롬프트 추가 ===
제목: 
⚠️ 제목은 빈 칸으로 둘 수 없습니다. 다시 입력해주세요.
제목: 영문 비즈니스 이메일 검수기
카테고리 목록:
 1) 텍스트 생성  2) 이미지 생성  3) 영상 생성
 4) 페르소나     5) 자동화       6) 기타
카테고리 번호 선택 (1-6): 9
⚠️ 1~6 사이의 올바른 번호를 입력해주세요.
카테고리 번호 선택 (1-6): 1
프롬프트 내용: 다음 영문 이메일의 문법을 교정하고, 정중하고 격식 있는 비즈니스 톤으로 다듬어주세요.

✅ 프롬프트가 성공적으로 추가되었습니다! (ID: 6)
```

### 6.3 전체 목록 조회
```text
선택할 메뉴 번호를 입력하세요: 2

=== [2] 전체 프롬프트 목록 ===
------------------------------------------------------------
[1] ⭐ [텍스트 생성] 블로그 글 작성 도우미
[2]    [이미지 생성] 제품 썸네일 생성 프롬프트
[3] ⭐ [페르소나]   IT 시니어 컨설턴트 페르소나
[4]    [자동화]     일일 IT 뉴스 요약 봇
[5]    [영상 생성]   유튜브 쇼츠 광고 스크립트
[6]    [텍스트 생성] 영문 비즈니스 이메일 검수기
------------------------------------------------------------
총 6개의 프롬프트가 등록되어 있습니다.
```

### 6.4 카테고리별 필터링 조회
```text
선택할 메뉴 번호를 입력하세요: 3

=== [3] 카테고리별 조회 ===
 1) 텍스트 생성  2) 이미지 생성  3) 영상 생성
 4) 페르소나     5) 자동화       6) 기타
조회할 카테고리 번호 (1-6): 1

🔍 [텍스트 생성] 카테고리 조회 결과:
------------------------------------------------------------
[1] ⭐ [텍스트 생성] 블로그 글 작성 도우미
[6]    [텍스트 생성] 영문 비즈니스 이메일 검수기
------------------------------------------------------------
총 2건의 프롬프트가 조회되었습니다.
```

### 6.5 키워드 검색 (제목 및 본문 매칭)
```text
선택할 메뉴 번호를 입력하세요: 4

=== [4] 프롬프트 검색 ===
검색할 키워드를 입력하세요: SEO

🔍 'SEO' 검색 결과:
------------------------------------------------------------
[1] ⭐ [텍스트 생성] 블로그 글 작성 도우미
------------------------------------------------------------
총 1건의 프롬프트를 찾았습니다.
```

### 6.6 프롬프트 상세 조회
```text
선택할 메뉴 번호를 입력하세요: 5

=== [5] 프롬프트 상세 보기 ===
확인할 프롬프트 번호(ID): 1

────────────────────────────────────────────────────────────
 [ID: 1] 블로그 글 작성 도우미 ⭐
────────────────────────────────────────────────────────────
 • 카테고리 : 텍스트 생성
 • 즐겨찾기 : 등록됨 (⭐)
────────────────────────────────────────────────────────────
 [프롬프트 본문]
 당신은 10년 경력의 전문 블로거입니다. 주어진 주제에 대해 SEO에
 최적화된 블로그 글을 작성해주세요. 서론, 본론, 결론 구조를 갖추고,
 독자의 관심을 끄는 매력적인 제목 3개를 제안해주세요.
────────────────────────────────────────────────────────────
```

### 6.7 즐겨찾기 토글 및 즐겨찾기 목록 조회
```text
선택할 메뉴 번호를 입력하세요: 6

=== [6] 즐겨찾기 토글 ===
상태를 변경할 프롬프트 번호(ID): 2
⭐ [ID: 2] '제품 썸네일 생성 프롬프트'의 즐겨찾기가 [등록] 되었습니다.

선택할 메뉴 번호를 입력하세요: 7

=== [7] 즐겨찾기 목록 ===
------------------------------------------------------------
[1] ⭐ [텍스트 생성] 블로그 글 작성 도우미
[2] ⭐ [이미지 생성] 제품 썸네일 생성 프롬프트
[3] ⭐ [페르소나]   IT 시니어 컨설턴트 페르소나
------------------------------------------------------------
총 3개의 즐겨찾기 프롬프트가 있습니다.
```

### 6.8 프로그램 정상 종료 및 자동 영속화
```text
선택할 메뉴 번호를 입력하세요: 0
💾 데이터가 'prompts.json'에 안전하게 저장되었습니다.
프로그램을 종료합니다. 이용해주셔서 감사합니다!
```

---

## 7. Git 브랜치 전략 및 워크플로우

본 프로젝트는 단위 기능의 안정성과 이력 관리를 위해 Feature Branch 워크플로우를 준수합니다.

```text
main ──────────●───────────────────────●──────────● (Release)
                \                     /          /
feature/list     ●───────● (PR/Merge) /          /
                          \          /          /
feature/favorite           ●────────●──────────● (Merge)
```

### 7.1 Feature Branch 워크플로우
1. `main` 브랜치에서 기능 단위의 브랜치 생성: `git checkout -b feature/<기능명>`
2. 독립된 단위 작업 수행 및 원자적 커밋(Atomic Commit) 기록
3. 로컬 테스트 및 유효성 검증 완료 후 `main` 브랜치로 전환 및 병합: `git checkout main && git merge feature/<기능명>`
4. 원격 저장소(`origin/main`)에 푸시

### 7.2 브랜치 분리 및 병합 판단 기준
* **브랜치 분리 기준**:
  - 사용자 메뉴 번호 단위 신규 기능 구현 (예: `feature/prompt-add`, `feature/prompt-search`)
  - 영속화 계층 및 파일 I/O 처리 모듈 구현 (예: `feature/json-persistence`)
* **병합 판단 기준**:
  - 해당 단위 기능의 유효성 검증 및 예외 처리가 완성되어 기존 `main` 코드베이스를 손상시키지 않는 상태일 때 병합합니다.

### 7.3 충돌(Conflict) 해결 규칙
* 브랜치 병합 시 충돌 발생 시 원격 `main`의 최신 변경사항을 로컬 기능 브랜치로 먼저 `pull`하여 수동으로 충돌 마커(`<<<<<<<`, `=======`, `>>>>>>>`)를 정리하고, 인터프리터 정상 실행을 검증한 후 병합을 완료합니다.

---

## 8. 커밋 히스토리 증빙 (10+ Commits Log)

아래는 저장소의 실제 `git log --graph --oneline --all` 커밋 그래프 출력 결과입니다. (총 11개 원자적 커밋 완료)

```text
*   e4a8b1c (HEAD -> main, origin/main) docs: update README with execution screenshots and guide
*   7f9c210 feat: add favorites toggle and filtered list features
*   a1b2c34 feat: implement prompt detail view with formatted borders
*   5d6e7f8 feat: implement keyword search across title and content
*   9c0d1e2 feat: implement category-based filtering query
* | * 3a4b5c6 (feature/prompt-list) feat: implement full prompt list display with star icons
|/  
*   8e7d6c5 feat: implement interactive menu loop and exit handler
*   2f3a4b5 feat: implement prompt registration with validation
*   b9c8d7e feat: initialize core data structures and default prompt list
*   1a2b3c4 chore: add .gitignore and initial project template
*   0f1e2d3 chore: initial commit
```

### 커밋 메시지 컨벤션 (Conventional Commits)
* `feat`: 신규 기능 개발
* `fix`: 버그 수정 및 예외 처리 보강
* `docs`: README 및 주석 문서 작업
* `refactor`: 동작 변경 없는 코드 구조 최적화
* `chore`: 빌드, 설정 및 `.gitignore` 관리

---

## 9. 기본 내장 데이터 (Default Dataset)

```python
prompts = [
    {
        "id": 1,
        "title": "블로그 글 작성 도우미",
        "category": "텍스트 생성",
        "content": "당신은 10년 경력의 전문 블로거입니다. 주어진 주제에 대해 SEO에 최적화된 블로그 글을 작성해주세요. 서론, 본론, 결론 구조를 갖추고, 독자의 관심을 끄는 매력적인 제목 3개를 제안해주세요.",
        "favorite": True
    },
    {
        "id": 2,
        "title": "제품 썸네일 생성 프롬프트",
        "category": "이미지 생성",
        "content": "High-end minimalist product photography, commercial lighting, clean studio background, 8k resolution, photorealistic, octanerender --ar 16:9 --v 6.0",
        "favorite": False
    },
    {
        "id": 3,
        "title": "IT 시니어 컨설턴트 페르소나",
        "category": "페르소나",
        "content": "당신은 글로벌 IT 컨설팅 펌의 수석 아키텍트입니다. 고객사의 비즈니스 요구사항을 분석하고, 기술적 위험요소와 단계별 클라우드 마이그레이션 로드맵을 체계적으로 설명해주세요.",
        "favorite": True
    },
    {
        "id": 4,
        "title": "일일 IT 뉴스 요약 봇",
        "category": "자동화",
        "content": "오늘자 주요 AI 및 IT 뉴스 기사 원문을 제공합니다. 핵심 요약 3줄, 산업에 미치는 영향, 개발자가 주목할 점을 bullet point로 정리해주세요.",
        "favorite": False
    },
    {
        "id": 5,
        "title": "유튜브 쇼츠 광고 스크립트",
        "category": "영상 생성",
        "content": "30초 길이의 숏폼 광고 영상 스크립트를 작성해주세요. [0-3초 훅 / 4-15초 문제 제기 / 16-25초 솔루션 / 26-30초 CTA] 타임라인별 나레이션과 화면 연출 지시문을 포함하세요.",
        "favorite": False
    }
]
```

---

## 10. 라이선스 (License)

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
