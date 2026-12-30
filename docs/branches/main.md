# main 작업 기록

## 2026-12-30 · 보드 플레이트와 사이클론 부품, 스프링의 3D 회전

기존 조립품 시트는 950×2280으로 길어 첫 화면에서 개별 형상을 보기 어려웠다. `portfolio/` 아래 `balancing-robot/exports/public-cad/balancing_robot_board_plate.stl`, `cyclone-systems/exports/stl/이중사이클론/이중_사이클론_3.STL`, `mechanical-design-exercises/exports/stl/기계설계2_2/스프링.STL`을 각각 다른 축척과 색으로 렌더링해 회전하는 모습을 보여 준다. 원본 세 개와 `portfolio/_overview/images/assembly-preview-contact-sheet.png`는 GIF 아래 직접 연결했다. 원본 형상은 변경하지 않았다.

`README.md` 상단과 새 파일 `portfolio/_overview/images/stl-turntable.gif`을 함께 반영한다. 960×348, 96프레임, 6초 반복. 이미지 전체 디코딩과 추가한 상대 경로를 확인했다.
