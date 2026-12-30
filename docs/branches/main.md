# main 작업 기록

## 2026-12-30 · 누름식 고정장치와 왕복기관 전체 조립

기준은 공개판 `8142edf`와 로컬판 `0d70f18`이다. 원본의 파일명, 상대 경로, 조립 참조는 유지한다.

| 파일 | 변경 전 → 변경 후 | 이유와 같이 반영할 자료 |
|---|---|---|
| `README.md` | 신호등·미세먼지 표시 → 푸시 래치·눌러서 고정. 회전축 1 단품 → 왕복기관 전체 조립 시뮬레이션 | 설계자가 설명한 고정 기능과 왕복 운동을 첫 화면에 표시한다. 왕복기관의 그림과 제목은 모두 `portfolio/utility-and-mechanism-models/gallery/engine.md`로 연결한다. |
| `portfolio/dust-signal-light/README.md`, `cad.md` | 본체와 열림 동작 중심 → 판을 눌러 고정하는 두 설계안 비교. 본체 초기안은 접힌 참고 자료로 이동 | 중앙 스프링 1개와 좌우 스프링 2개를 비교한다. 같은 경로 아래 `images/views/dust-signal-light-solution-1.gif`와 `-2.gif`의 제목을 각각 ‘눌러서 고정하는 장치 · 설계안 1’과 ‘설계안 2’로 수정한다. 기존 분해도와 조립 화면 4장 및 CAD 41개를 유지한다. |
| `portfolio/README.md`, `prints/README.md`, `portfolio/mechanical-design-exercises/README.md`, `notes/version-iteration-notes.md` | 신호등 개폐 또는 잠금 방식 추정 → 누름식 고정장치. 프로젝트 목록의 회전 GIF 링크 → 왕복기관 조립 예시 | 목록, 부품 페이지와 설계 이력에서 기능을 일관되게 설명한다. 본체와 원본명은 보존한다. |
| `portfolio/utility-and-mechanism-models/README.md`와 `gallery/engine.md` | 회전축 단품과 부품별 GIF 4개 → 조립 예시를 먼저 표시하고 짧은 암, 긴 암, 두 회전축은 각각 유지 | 같은 폴더의 `images/views/reciprocating-assembly.gif`를 함께 옮긴다. `images/rotation/utility-183-shaft-1.gif`는 단품으로 유지한다. |
| `gallery.html`, `docs/branches/model-previews.csv` | 검색 588 → 589항목, 고유 이미지 556 → 557개, 조립·시연 13 → 14개 | 누름식 고정장치로 분류명과 설계안 제목을 수정한다. CAD 41개와 캡처 6개의 분류, 캡처 GIF 해시, 암 명칭을 갱신하고 아래 세 원본과 조립 GIF의 대응을 추가한다. |

### 왕복기관 운동 예시 재현

`portfolio/utility-and-mechanism-models/exports/stl/왕복운동기관/` 아래 `왕복기관_회전운동축_1.STL`, `왕복기관_회전운동축_2.STL`, `왕복기관_암_2.STL`을 썼다. 축 2 기준으로 축 1을 Z 방향으로 30 mm 옮기고 긴 암의 바닥을 Z 35.25 mm에 맞춘다. 중심 (15, 15)에서 편심 거리 30 mm로 두 축을 함께 돌린다. 암 구멍 간격은 약 150.0675 mm다. 작은 구멍 중심의 Y를 15 mm로 두고 X를 편심핀 X + √(150.0675² − (편심핀 Y − 15)²)로 정했다. 45°에서 시작해 프레임당 4.5°씩 회전한다. 576 × 504, 80프레임, 20 fps로 4초마다 반복한다.

조립 원본과 직선 가이드가 없어 이 배치는 하나의 운동 예시다. 짧은 암은 별도 모델로 유지한다. 두 암의 합계 두께는 9 mm로 핀의 유효 폭 5 mm보다 크다. 오각 결합부도 STL 단면상 면당 약 0.0016 mm 겹치므로 실제 조립이나 작동을 검증한 자료로 취급하지 않는다.

## 2026-12-30 · 실물과 모델 비교, GitHub GIF 표시 수정

기준은 공개판 `d0f8862`와 오프라인 사본 `ae0855e`다. GitHub에서 제목과 GIF를 한 링크로 감싼 13개 문서의 GIF 111곳이 표시되지 않았다. 브라우저에서 이미지가 로드된 경우에도 표시 크기는 0이었다. 제목과 이미지의 링크를 분리해 GIF가 독립적으로 재생되도록 했다.

| 문서 | 변경 전 → 변경 후 | 이유와 함께 유지할 자료 |
|---|---|---|
| `README.md` | 로봇 표지, 중복 소개와 12개 카드 → 실물 4종과 모델을 나란히 배치하고 설계 7종은 별도 분류 | 프로젝트, 부품, 원본으로 바로 연결한다. 사진과 모델 GIF의 가로 비율을 행별로 맞췄다. |
| `portfolio/README.md` | 목록만 제공 → 기존 상단 문서에 있던 세 부품 회전 모음과 비교 이미지도 보관 | 상대 경로를 이 문서 기준으로 수정했다. |
| `prints/README.md` | 높이가 다른 실물 4종을 반복 → 실물 측정 롤러와 분해도를 짝지어 제시 | 출력 설계와 목록, 초기 설계와 배치 경로는 유지했다. |
| `portfolio/balancing-robot/README.md`, `portfolio/pendulum/README.md`, `portfolio/paving-tools/README.md` | 제목과 사진이 같은 링크 안에 있음 → 제목과 이미지 링크 분리 | 실물 영상과 조립 예시, STL의 목적지는 유지했다. 복도·장애물 영상의 폭을 100%에서 각각 65%와 59%로 조정했다. |
| `portfolio/paving-tools/gallery/`의 `roller-v1.md`부터 `roller-v6.md`, `scrapers.md`, `plates.md` | 부품명과 회전 GIF를 하나의 링크로 묶음 → 각각 독립 링크로 분리 | 8개 문서와 상위 공구 문서를 함께 옮긴다. 부품명, 치수와 STL 링크를 유지했다. |

공개판과 오프라인판 모두 같은 구성을 사용하고, 다운로드 안내는 각 환경에 맞게 유지한다. STL과 CAD, GIF 원본 및 `gallery.html`은 바뀌지 않았다.

## 2026-12-30 · 이전 공구 설계와 출력판 공개

기준 커밋은 `91e9272`다. 설계가 바뀐 이유를 이전 형상과 함께 살펴볼 수 있도록 STL 71경로와 회전 GIF 61개를 추가했다. 같은 파일이 다른 버전이나 출력판에 다시 쓰인 경우 원본 경로는 각각 남겼다.

| 경로 | 이전 → 이후 | 함께 옮길 자료와 이유 |
|---|---|---|
| `portfolio/paving-tools/exports/roller-v1` ~ `roller-v5` | V6만 수록 → V1~V6 | 이전 부품·시험편 48경로와 `gallery/roller-v1.md` ~ `roller-v5.md`, 공구 README의 버전별 링크를 함께 둔다. |
| `portfolio/paving-tools/exports/scrapers`, `coupons` | 스크래퍼 4경로 → 13경로(받침·시험편 포함) | 4개 수정안과 5개 시험편을 `gallery/scrapers.md`에서 비교한다. |
| `portfolio/paving-tools/exports/plates-v2`, `plates-v4`, `plates-v5`, `plates-v6` | 7경로 → 20경로 | 이전 배치 12경로와 최종 핀·키 묶음 1경로를 `gallery/plates.md`에서 구분한다. |
| `portfolio/pendulum/exports/mixed-plate` | 진자 6경로 → 7경로 | 손잡이·공·컵·스크래퍼 받침을 한 판에 배치한 STL과 README, 회전 그림을 함께 둔다. |
| 두 프로젝트의 `images/rotation/`와 `docs/branches/model-previews.csv` | 공구 GIF 60개, 진자 GIF 1개 추가 | 각 원본 경로별 Git 객체, GIF 경로와 SHA-256을 CSV에서 확인한다. |
| `README.md`, `prints/README.md`, `gallery.html` | STL 242 → 313경로, 고유 STL 221 → 282개, 갤러리 527 → 588항목 | 파일별 링크와 버전 비교, 검색 목록을 동기화했다. 실물 제작 4종과 출력 설계의 구분은 유지한다. |


## 2026-12-30 · 실물과 출력 파일 모음

| 경로 | 이전 → 이후 | 이유와 함께 옮길 항목 |
|---|---|---|
| `README.md`, `summary-snippets.md`, `portfolio/README.md`, `prints/README.md`, `prints/lab-print-practice.md` | 8개 프로젝트와 실물 2종 → 11개 프로젝트와 실물 4종, 출력 파일별 목록 | 실물과 설계 단계 구분. 각 프로젝트의 README와 이미지 경로를 함께 유지 |
| `portfolio/paving-tools/` | 없음 → STL 22경로 | 공구와 받침, 파지 시험편과 출력판 구분. `exports/`, `gallery/`, `images/`와 README를 묶어서 이동 |
| `portfolio/pendulum/`, `portfolio/camera-guard/` | 없음 → 진자 6경로와 D435i 1경로 | 기존 개발 저장소는 유지. 출력 형상과 검증 범위를 각 README에 기록. 조립도 및 GIF 포함 |
| `portfolio/intelligent-chair/`, `portfolio/balancing-robot/`, `portfolio/passing-elevator/` | 설계안 및 일부 시험 화면 → 축소·실물 의자, 복도·장애물 주행, 시험대 사진 | 각 README와 `images/`, 밸런싱 로봇의 이미지 목록 동기화 |
| `gallery.html`, `docs/branches/model-previews.csv` | 489 → 527개 항목, STL 213 → 242경로, 고유 STL 198 → 221개 | 실물 사진 10건, 시연 7건 필터 추가. STL 29경로를 원본 기준 23개 회전 GIF로 연결. SHA-256 및 원본 Git 객체는 CSV 참조 |
| `notes/source-inventory.md`, `notes/publication-policy.md`, `notes/version-iteration-notes.md` | 영상 예외·출처·버전 일부 누락 → 출처와 실물 확인 범위, 엘리베이터 바닥·선 정리·지지대와 공구·진자·의자의 변경 근거 | 참조한 프로젝트별 하위 문서와 출력물 모음 동시 이동 |

회전 GIF는 STL 원본을 4초 동안 한 바퀴 회전한 화면이다. 크기는 STL 좌표의 외곽 범위이며 실측값과 구별한다. 기존 CAD와 원본 자료는 그대로 유지한다.


## 2026-12-30 · 내려받은 폴더에서 모델 검색

- `README.md`의 프로젝트 갤러리에 ZIP 내려받기와 `gallery.html` 실행 방법을 추가했다. 여러 폴더를 오가지 않고 모델명과 파일 형식으로 원하는 부품을 찾을 수 있게 했다.
- `gallery.html`은 `e54ac05`의 기존 미리보기 458개를 상대 경로로 사용한다. 회전 항목 202개, 조립·시연과 회전 모음 15개, CAD 파일 272개가 들어 있다. 그림이 없는 CAD 2개도 원본으로 연결한다. 원본 파일과 문서 링크는 GitHub를 연다.
- `README.md`, 이 기록과 `gallery.html`을 함께 옮기고 `portfolio/` 아래 파일 경로를 유지한다. 새 모델을 추가할 때는 HTML의 `items` 목록도 함께 갱신한다. 390px와 1280px에서 검색, 8개 필터와 확대 보기를 확인했다.

## 2026-12-30 · 실물에서 설계와 부품으로 찾아가는 3D 포트폴리오

기준 커밋은 `024c645`다. CAD와 출력 파일을 옮기지 않고 문서에서 찾는 경로를 바꿨다. [원본과 미리보기 대응표](model-previews.csv)에 원본 경로, 원본 Git 객체 ID, 추가한 파일과 SHA-256을 기록했다.

| 위치 | 이전 | 변경과 이유 |
|---|---|---|
| `README.md` | 실물 사진과 긴 폴더 설명, 회전 예시 하나 | 실물 사진 2장을 유지하고 8개 프로젝트를 두 칸씩 배치했다. 엘리베이터 실물 비교, 파일별 찾기와 FAQ를 연결했다. 기존 회전 예시와 모음 시트는 ‘원본 찾기’에서 펼칠 수 있다. |
| `portfolio/README.md`, `portfolio/*/README.md` 8곳 | 폴더 이름 및 일부 정지 사진 | 설계 목적, 조립·출력 자료, 원본 및 회전 보기로 연결한다. MAPXIII의 용도와 성능은 추정하지 않았다. |
| `portfolio/*/gallery/*.md` 23개, `images/rotation/` | 개별 회전 이미지 없음 | STL 213경로를 Git 파일 내용 기준 198개로 묶고 STEP 4개를 추가했다. 202개 항목에 대해 동일한 GIF는 한 번만 저장해 188개가 됐다. 파일 내용이 달라도 축척과 방향에 따라 같은 화면이 나올 수 있어 원본 링크는 모두 남겼다. |
| `portfolio/*/cad.md` 8개, `images/cad/` | CAD를 열어 형상 확인 | 포트폴리오의 부품·조립품·도면 272개 중 270개에 파일 내부 미리보기 255개를 연결했다. 사이클론의 바디1과 몸통 실험3 도면은 유효한 그림이 없어 원본만 연결했다. 5바이트짜리 작업 잠금 파일 10개는 기존 위치에 두고 목록에서 제외했다. |
| `portfolio/*/images/views/` | 캡처와 촬영본이 별도 폴더에 있음 | CAD 화면 12개와 패싱·논패싱 실물 2개를 GIF로 만들었다. 정지 화면은 원본에 있는 장면만 전환한다. |

**회전 보기**는 STL 형상과 Gmsh로 삼각분할한 STEP 표면을 VTK 평행 투영으로 한 바퀴 돌려 4초로 표시한다. 원본의 크기와 색상은 변경하지 않았다. `images/rotation/`의 색상은 프로젝트를 구분하며 화면상 축척은 부품마다 다르다. 미리보기로 공차나 실제 기구 동작을 판정하지 않는다.

**실물 영상**은 `portfolio/passing-elevator/images/media/passing.mp4`의 14.20~38.20초와 `non-passing.mp4`의 7.65~31.65초 구간을 사용했다. 각 512×470, 6배속, 24프레임, 4초 반복이다. 동일한 시작 신호에 맞춘 실험이 아니다.

**이관 범위**는 위 README 10개, 회전 목록과 CAD 목록, 대응표의 미리보기 전체와 이 기록이다. 기존 모델·사진·영상·설계 노트의 경로를 유지해야 한다. 문서 41개의 상대 경로, 쪽 내 이동, 원본 연결과 GIF 전체 프레임을 확인했다.


## 2026-12-30 · 밸런싱 로봇 실물 사진을 첫 화면에 배치

- `README.md` 상단에 있던 `portfolio/_overview/images/stl-turntable.gif`와 STL 원본 3종 및 조립품 시트 링크를 `Quick Start`의 3번 항목으로 함께 옮겼다. 상단 사진 아래에 회전 GIF 바로가기를 남겼다.
- 제작한 로봇의 내부 배치와 주행 모습을 먼저 비교할 수 있도록 기존 `portfolio/balancing-robot/images/balancing-robot/robot_open_front.png`와 `portfolio/balancing-robot/images/balancing-robot/tethered_driving_practice.jpg`를 각각 너비 22%, 75%로 나란히 배치했다. 사진을 누르면 원본이 열린다. 주행 연습에는 보조줄을 사용했다고 명시했다.
- `README.md`와 `docs/branches/main.md`를 함께 반영한다. 두 실물 사진, 회전 GIF와 기존 원본 파일은 경로 및 내용을 유지한다.

## 2026-12-30 · 보드 플레이트와 사이클론 부품, 스프링의 3D 회전

기존 조립품 시트는 950×2280으로 길어 첫 화면에서 개별 형상을 보기 어려웠다. `portfolio/` 아래 `balancing-robot/exports/public-cad/balancing_robot_board_plate.stl`, `cyclone-systems/exports/stl/이중사이클론/이중_사이클론_3.STL`, `mechanical-design-exercises/exports/stl/기계설계2_2/스프링.STL`을 각각 다른 축척과 색으로 렌더링해 회전하는 모습을 보여 준다. 원본 세 개와 `portfolio/_overview/images/assembly-preview-contact-sheet.png`는 GIF 아래 직접 연결했다. 원본 형상은 변경하지 않았다.

`README.md` 상단과 새 파일 `portfolio/_overview/images/stl-turntable.gif`을 함께 반영한다. 960×348, 96프레임, 6초 반복. 이미지 전체 디코딩과 추가한 상대 경로를 확인했다.
