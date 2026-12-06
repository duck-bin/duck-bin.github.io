# 개인 사이트 제작 가이드라인 (Hyunbin)

> 이 파일은 Claude Code가 이 저장소에서 작업할 때 따르는 기준이다.
> 저장소 루트에 `CLAUDE.md`로 두면 Claude Code가 자동으로 읽는다.

---

## 1. 목표
- **용도**: CV + 자기소개 (연구자 / 의대생 / BCI writer)
- **톤**: 미니멀, 깔끔, 연구자 느낌. 과한 장식 없이 내용 중심.
- **언어**: EN / KR 이중 언어 (기본 언어: EN, 전환 버튼으로 KR)
- **레퍼런스**:
  - 구조/분위기: hyungkwonko.info (사진 + 소개문, About / News 2단, hover 효과)
  - 미니멀함: psych.ai.kr (Klisé)

---

## 2. 기술 스택
| 항목 | 선택 |
|---|---|
| 사이트 생성기 | Hugo (extended) |
| 테마 | [hugo-coder](https://github.com/luizdepra/hugo-coder) (git submodule로 `themes/hugo-coder`) |
| 저장소 | `duck-bin/duck-bin.github.io` (**Public**). 공개 전 계정명을 `hyunbinkim`으로 바꿀 예정 → 그때 저장소명·`baseURL`도 함께 변경 |
| 배포 | GitHub Pages + GitHub Actions (main push → 자동 배포) |
| 주소 | 현재 https://duck-bin.github.io → 추후 https://hyunbinkim.github.io |
| 도메인 | 당분간 없음 (나중에 붙일 수 있게 `baseURL`만 설정으로 관리) |
| 커스텀 스타일 | `assets/css/custom.css` |

### 절대 규칙
1. **`themes/hugo-coder/` 안의 파일은 직접 수정하지 않는다.**
   수정이 필요하면 같은 경로로 `layouts/`에 복사해서 덮어쓴다.
2. 스타일 변경은 `assets/css/custom.css`에서만 한다.
3. 정적 사이트 원칙 유지 — 서버/DB가 필요한 기능은 넣지 않는다.
   (댓글: Giscus, 폼: Formspree, 통계: GoatCounter 같은 외부 서비스만 허용)
4. main에 push하면 곧바로 공개 사이트에 반영된다. 큰 변경은 브랜치 → PR로 올리고,
   Hyunbin이 변경 내용을 확인한 뒤 merge한다. 오타·문구 수정 정도는 main에 직접 커밋 가능.
5. 커밋 메시지는 영어, 짧고 명확하게 (`Add Research section to home`).
6. **저장소가 Public이다.** 공개 확인되지 않은 개인 정보([확인] 항목)는
   커밋 전에 반드시 Hyunbin에게 확인받는다. 비밀번호·API 키는 절대 커밋하지 않는다.

---

## 3. 디렉터리 구조
```
my-site/
 ├─ CLAUDE.md
 ├─ .github/workflows/hugo.yml   # GitHub Pages 배포
 ├─ hugo.toml                 # 사이트 설정, 메뉴, 언어
 ├─ themes/hugo-coder/        # 원본 테마 (수정 금지)
 ├─ layouts/
 │   └─ partials/
 │       ├─ home.html         # 메인 페이지 덮어쓰기
 │       └─ home/
 │           ├─ intro.html    # 소개 문단
 │           ├─ research.html # Research 섹션
 │           ├─ news.html     # News 섹션
 │           └─ writing.html  # 최근 글 / Substack
 ├─ assets/css/custom.css
 ├─ data/
 │   ├─ news.yaml             # News 항목 (날짜, 내용, 링크)
 │   └─ research.yaml         # 연구 항목
 ├─ content/
 │   ├─ about.en.md / about.ko.md
 │   ├─ cv.en.md   / cv.ko.md
 │   ├─ projects/             # 프로젝트별 md (en/ko)
 │   └─ posts/                # 글 (en/ko)
 └─ static/
     ├─ images/avatar.jpg
     └─ cv/Hyunbin_CV.pdf
```

**원칙**: 반복되는 항목(News, Research)은 HTML에 하드코딩하지 말고 `data/*.yaml`에서 읽어 렌더링한다.
→ 이후 "News 하나 추가해줘"는 yaml 한 줄 추가로 끝나야 한다.

---

## 4. 페이지 구성

### 메뉴
`About` · `Research` · `Projects` · `Writing` · `CV` · `EN | KR`

### 메인 페이지 (위 → 아래)
1. **Hero**: 사진 · 이름 · 한 줄 소개 · 아이콘(GitHub, LinkedIn, Substack, Email, Google Scholar)
2. **Intro**: 2~3문단 소개
3. **About | News** 2단 레이아웃 (모바일에서는 1단)
4. **Research**: 연구 카드 3~4개
5. **Writing**: Substack 최근 글 링크 3개

### 다크모드
hugo-coder 기본 토글 사용 (`colorScheme = "auto"`).

---

## 5. 콘텐츠 초안 (본인 확인 후 확정)

> ⚠️ 아래는 초안이다. **[확인]** 표시는 공개 여부·표현을 Hyunbin이 최종 확인해야 한다.

### 한 줄 소개
- EN: *Medical student working at the intersection of clinical medicine, computational neuroscience, and brain–computer interfaces.*
- KR: *임상의학 · 계산신경과학 · BCI의 교차점을 탐구하는 의대생*

### Intro (EN 초안)
I'm Hyunbin, a medical student at Dankook University (currently on leave, returning in 2027).
I've done computational neuroscience research at KIST and the Computational Brain Science Lab at Yonsei University,
working on neural population dynamics and MEG-based speech decoding.
I'm interested in where clinical medicine, neural interfaces, and technology entrepreneurship meet —
and I write about BCIs on Substack.

### About
- Medical Student, Dankook University (3rd year, on leave → return 2027)
- Research: KIST / Yonsei University Computational Brain Science Lab

### Research (data/research.yaml)
| 주제 | 키워드 |
|---|---|
| Neural population dynamics | jPCA, fixed-point RNN, DSA — 회전 동역학 재현 (`duck-bin/neural-dynamics`) |
| MEG speech decoding | PNPL LibriBrain 2026 competition (deep track) |
| Epilepsy network modeling | Seizure onset zone prediction with DMD, NNMF, functional connectivity |
| iBCI decoder stability | Drift correction 리서치 **[확인]** 공개 수준 |

### Writing
- Substack (KR, BCI 중심) — URL: **TODO**
- 대표 글 후보: "BCI 산업은 미래의 Big Wave가 될 수 있을까?" **[확인]** 공개 시점

### News (data/news.yaml) — 예시 형식
```yaml
- date: 2026-12
  en: "Launched personal website"
  ko: "개인 웹사이트 오픈"
```
**TODO**: 실제 News 항목 Hyunbin에게 받기

### 링크 (TODO)
GitHub: `duck-bin` **[확인]** · LinkedIn · Substack · Email · Google Scholar(있으면)

---

## 6. 디자인 가이드
| 항목 | 기준 |
|---|---|
| 폰트 | 본문 산세리프 (Pretendard — 한글/영문 모두), 제목은 세리프 포인트 가능 |
| 강조색 | 1개만 사용 (예: 딥레드 `#9b1c2e` 또는 네이비 `#1f3a5f`) **[확인]** |
| 레이아웃 | 최대 폭 ~960px, 여백 넉넉하게 |
| hover | 링크 밑줄 슬라이드, News 행 배경 살짝 강조, 아이콘 테두리 색 변화 (모두 `transition .2~.3s`) |
| 모바일 | 2단 → 1단, 터치 영역 충분히 |

---

## 7. 작업 순서 (Claude Code용)
1. [ ] Hugo 사이트 생성 + hugo-coder submodule 추가
2. [ ] `hugo.toml`: 기본 정보, 메뉴, EN/KR 언어 설정
3. [ ] `hugo server`로 로컬 확인
4. [ ] 메인 페이지 `layouts/partials/home.html` 덮어쓰기 → 섹션 partial 분리
5. [ ] `data/news.yaml`, `data/research.yaml` 생성 및 렌더링
6. [ ] About / CV / Projects 페이지 (en/ko) 작성
7. [ ] `custom.css`: 폰트, 강조색, hover 효과, 2단 레이아웃
8. [ ] `.github/workflows/hugo.yml` 작성 (GitHub 공식 Hugo Pages 워크플로 기반, Hugo extended, submodules 체크아웃 포함)
       → Hyunbin이 Settings → Pages → Source를 **GitHub Actions**로 설정 → main push 후 배포 확인
9. [ ] 모바일 / 다크모드 / 언어 전환 점검
10. [ ] (선택) 도메인 연결, GoatCounter 통계

---

## 8. 수정 요청 처리 규칙
| 요청 예시 | 처리 |
|---|---|
| "News 추가해줘" | `data/news.yaml`에 en/ko 둘 다 추가 |
| "About 수정해줘" | `about.en.md`, `about.ko.md` 둘 다 반영 (한쪽만 요청해도 다른 쪽 번역 제안) |
| "새 섹션 넣어줘" | `layouts/partials/home/`에 partial 추가 → `home.html`에 include |
| "디자인 바꿔줘" | `custom.css`만 수정 |
| 콘텐츠 사실관계 | **추측해서 쓰지 말 것.** 모르면 TODO로 남기고 질문 |
