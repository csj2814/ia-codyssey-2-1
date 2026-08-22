# 🚀 나만의 프롬프트 관리 프로그램 (Prompt Manager CLI)

> **GenAI 시대를 위한 스마트한 콘솔 기반 프롬프트 관리 & Git 버전 관리 프로젝트**  
> 파이썬(Python) 기초 문법과 Git/GitHub 협업 워크플로우를 익히고, 파편화된 프롬프트 자산을 체계적으로 관리하는 CLI 애플리케이션입니다.

---

## 📌 목차 (Table of Contents)
1. [프로젝트 소개](#-프로젝트-소개)
2. [주요 기능](#-주요-기능)
3. [프로젝트 구조 및 코드 설계](#-프로젝트-구조-및-코드-설계)
4. [프롬프트 카테고리 구성](#-프롬프트-카테고리-구성)
5. [기본 내장 데이터 (Default Prompts)](#-기본-내장-데이터-default-prompts)
6. [개발 환경 및 요구사항](#-개발-환경-및-요구사항)
7. [설치 및 실행 방법](#-설치-및-실행-방법)
8. [사용 가이드 (CLI 시연 화면)](#-사용-가이드-cli-시연-화면)
9. [Git & GitHub 워크플로우 가이드](#-git--github-워크플로우-가이드)
10. [커밋 히스토리 가이드 (10+ Commits)](#-커밋-히스토리-가이드-10-commits)
11. [보너스 확장 기능 (선택 구현)](#-보너스-확장-기능-선택-구현)

---

## 📖 프로젝트 소개
GenAI 텍스트 생성, 이미지 생성 키워드, 페르소나 설계안 등 다양한 AI 프롬프트가 늘어남에 따라 필요한 프롬프트를 빠르게 찾고 활용하는 것이 중요해졌습니다.

**Prompt Manager CLI**는 터미널 환경에서 메뉴 번호 입력을 통해 프롬프트를 등록, 검색, 분류, 즐겨찾기할 수 있는 파이썬 콘솔 프로그램입니다.
또한, 단순 코드 작성을 넘어 기능 단위 브랜치 관리(`branch`, `checkout`, `merge`) 및 커밋 단위 버전 관리를 완벽하게 실천하도록 설계되었습니다.

---

## ✨ 주요 기능

| 번호 | 기능 | 설명 |
|:---:|:---|:---|
| **1** | **프롬프트 추가** | 제목, 내용, 카테고리를 입력받아 신규 프롬프트 등록 (유효성 검증 포함) |
| **2** | **프롬프트 목록 조회** | 등록된 전체 프롬프트의 ID, 카테고리, 제목, 즐겨찾기(⭐) 상태 출력 |
| **3** | **카테고리별 조회** | 원하는 카테고리를 선택하여 해당 카테고리에 속한 프롬프트만 필터링 출력 |
| **4** | **프롬프트 검색** | 키워드를 입력받아 제목 및 본문 전체에서 검색 후 일치하는 항목 표시 |
| **5** | **프롬프트 상세 보기** | 프롬프트 번호를 입력하여 전체 지시문 및 메타데이터 확인 |
| **6** | **즐겨찾기 토글 관리** | 특정 프롬프트의 즐겨찾기(⭐) 상태를 등록하거나 해제 |
| **7** | **즐겨찾기 목록 조회** | 즐겨찾기로 등록된 중요 프롬프트들만 모아서 출력 |
| **0** | **프로그램 종료** | 안전하게 메뉴 루프를 빠져나와 프로그램 종료 |

---

## 🏗️ 프로젝트 구조 및 코드 설계

### 디렉토리 구조
```text
prompt-manager/
├── .gitignore          # 불필요한 캐시 및 임시 파일 제외
├── README.md           # 프로젝트 매뉴얼 및 문서
├── main.py             # CLI 메인 프로그램 실행 파일
└── prompts.json        # (선택) 영속화 데이터 저장 파일
```

### 모듈 및 함수 설계 (`main.py`)
단일 거대 함수를 지양하고 기능별 단위 함수로 모듈화하여 가독성과 유지보수성을 극대화했습니다.

- `show_menu()`: 메인 메뉴 출력 및 사용자 선택 번호 반환
- `add_prompt(prompts)`: 신규 프롬프트 입력 및 리스트 추가
- `show_list(prompts)`: 전체 프롬프트 목록 테이블/리스트 출력
- `filter_by_category(prompts)`: 카테고리 선택 후 필터링 목록 출력
- `search_prompts(prompts)`: 제목 및 내용 키워드 검색
- `view_prompt_detail(prompts)`: 특정 번호 프롬프트의 전문 및 상세 정보 조회
- `toggle_favorite(prompts)`: 즐겨찾기 on/off 상태 전환
- `show_favorites(prompts)`: 즐겨찾기(True) 목록만 필터링하여 출력
- `main()`: 애플리케이션 진입점 및 메인 루프 제어

---

## 🏷️ 프롬프트 카테고리 구성
프로그램 내에서 지원하는 카테고리 분류 체계는 다음과 같습니다:

1. **텍스트 생성 (Text Generation)**: 블로그 글, 이메일, 기획서, 보고서 작성용 지시문
2. **이미지 생성 (Image Generation)**: Midjourney, DALL-E, Stable Diffusion 프롬프트
3. **영상 생성 (Video Generation)**: Sora, Runway, 광고/유튜브 영상 스크립트 및 샷 기획
4. **페르소나 (Persona Roleplay)**: 전문가, 컨설턴트, 면접관 등 역할 지정 프롬프트
5. **자동화 (Automation & Script)**: 데이터 파싱, 뉴스 요약, 업무 자동화 템플릿
6. **기타 (Etc)**: 기타 다목적 유틸리티 프롬프트

---

## 📦 기본 내장 데이터 (Default Prompts)
프로그램 시작 시 최소 3개 이상의 엄선된 GenAI 프롬프트가 기본으로 로드됩니다.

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

## 💻 개발 환경 및 요구사항

- **OS**: Windows 10/11, macOS, 또는 Linux
- **Python**: `Python 3.10` 이상 권장 (기본 내장 라이브러리만 사용)
- **Editor**: Visual Studio Code (Extensions: *Python*, *Korean Language Pack*)
- **Version Control**: Git 2.30+ & GitHub

---

## 🛠️ 설치 및 실행 방법

### 1. 저장소 복제 (Clone)
```bash
git clone https://github.com/your-username/prompt-manager.git
cd prompt-manager
```

### 2. Python 버전 확인
```bash
python --version
# 또는
python3 --version
# Output: Python 3.10.x 이상 확인
```

### 3. 프로그램 실행
```bash
python main.py
# 또는
python3 main.py
```

---

## 🖥️ 사용 가이드 (CLI 시연 화면)

### [1] 메인 메뉴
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
선택할 메뉴 번호를 입력하세요: 
```

### [2] 프롬프트 추가
```text
=== [1] 신규 프롬프트 추가 ===
제목: 영문 비즈니스 이메일 검수기
카테고리 목록:
 1) 텍스트 생성  2) 이미지 생성  3) 영상 생성
 4) 페르소나    5) 자동화       6) 기타
카테고리 번호 선택 (1-6): 1
프롬프트 내용: 다음 작성된 영문 이메일의 문법을 교정하고, 보다 격식 있고 정중한 비즈니스 톤으로 다듬어주세요.

✅ 프롬프트가 성공적으로 추가되었습니다! (ID: 6)
```

### [3] 프롬프트 목록 보기
```text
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

### [4] 키워드 검색
```text
=== [4] 프롬프트 검색 ===
검색할 키워드를 입력하세요: 블로그

🔍 '블로그' 검색 결과:
------------------------------------------------------------
[1] ⭐ [텍스트 생성] 블로그 글 작성 도우미
------------------------------------------------------------
총 1건의 프롬프트를 찾았습니다.
```

### [5] 상세 보기
```text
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

---

## 🔀 Git & GitHub 워크플로우 가이드

본 프로젝트는 실무 Git 형상 관리 워크플로우(`Git-Flow` 간소화 버전)를 충실히 따릅니다.

### 필수 Git 명령어 치트시트
1. **저장소 초기화 & 기본 설정**:
   ```bash
   git init
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   git branch -M main
   ```
2. **원격 저장소 연결 & Push**:
   ```bash
   git remote add origin https://github.com/your-username/prompt-manager.git
   git add .
   git commit -m "feat: initial commit with project structure"
   git push -u origin main
   ```
3. **브랜치 작업 및 병합 (Feature Branch Workflow)**:
   ```bash
   # 브랜치 생성 및 전환
   git checkout -b feature/prompt-list
   
   # 코드 작업 후 커밋
   git add main.py
   git commit -m "feat: implement prompt listing and formatting"
   
   # main 브랜치로 복귀 및 병합
   git checkout main
   git merge feature/prompt-list
   git push origin main
   ```
4. **원격 동기화 및 복제**:
   ```bash
   git pull origin main
   git clone https://github.com/your-username/prompt-manager.git
   ```

---

## 📜 커밋 히스토리 가이드 (10+ Commits)

과제 요구사항인 **10개 이상의 의미 있는 기능 단위 커밋**을 위한 커밋 로그 표준입니다.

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

### 권장 커밋 메시지 컨벤션
- `feat`: 새로운 기능 추가 (예: `feat: add prompt search feature`)
- `fix`: 버그 수정 (예: `fix: handle invalid menu input gracefully`)
- `docs`: 문서 수정 (예: `docs: complete README.md specification`)
- `refactor`: 코드 리팩토링 및 함수 분리 (예: `refactor: modularize input validation logic`)
- `chore`: 빌드 및 설정 파일 변경 (예: `chore: setup .gitignore`)

---

## 🌟 보너스 확장 기능 (선택 구현 안내)

- [x] **JSON 영속화 (`json` 모듈)**: 프로그램 종료 후에도 데이터가 유지되도록 `prompts.json` 파일 읽기/쓰기 구현
- [x] **Markdown 내보내기**: 저장된 프롬프트를 카테고리별로 `prompts_export.md` 파일로 일괄 추출
- [x] **조회수 트래킹**: 상세 조회 시 `views` 카운트를 증가시키고 인기 프롬프트 Top N 정렬 기능 제공

---

## 📄 라이선스 (License)
This project is licensed under the MIT License - see the LICENSE file for details.
