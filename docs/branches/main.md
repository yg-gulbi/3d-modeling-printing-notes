# main 작업 기록

## 2026-12-30 · 밸런싱 로봇 실물 사진을 첫 화면에 배치

- `README.md` 상단에 있던 `portfolio/_overview/images/stl-turntable.gif`와 STL 원본 3종 및 조립품 시트 링크를 `Quick Start`의 3번 항목으로 함께 옮겼다. 상단 사진 아래에 회전 GIF 바로가기를 남겼다.
- 제작한 로봇의 내부 배치와 주행 모습을 먼저 비교할 수 있도록 기존 `portfolio/balancing-robot/images/balancing-robot/robot_open_front.png`와 `portfolio/balancing-robot/images/balancing-robot/tethered_driving_practice.jpg`를 각각 너비 22%, 75%로 나란히 배치했다. 사진을 누르면 원본이 열린다. 주행 연습에는 보조줄을 사용했다고 명시했다.
- `README.md`와 `docs/branches/main.md`를 함께 반영한다. 두 실물 사진, 회전 GIF와 기존 원본 파일은 경로 및 내용을 유지한다.

## 2026-12-30 · 보드 플레이트와 사이클론 부품, 스프링의 3D 회전

기존 조립품 시트는 950×2280으로 길어 첫 화면에서 개별 형상을 보기 어려웠다. `portfolio/` 아래 `balancing-robot/exports/public-cad/balancing_robot_board_plate.stl`, `cyclone-systems/exports/stl/이중사이클론/이중_사이클론_3.STL`, `mechanical-design-exercises/exports/stl/기계설계2_2/스프링.STL`을 각각 다른 축척과 색으로 렌더링해 회전하는 모습을 보여 준다. 원본 세 개와 `portfolio/_overview/images/assembly-preview-contact-sheet.png`는 GIF 아래 직접 연결했다. 원본 형상은 변경하지 않았다.

`README.md` 상단과 새 파일 `portfolio/_overview/images/stl-turntable.gif`을 함께 반영한다. 960×348, 96프레임, 6초 반복. 이미지 전체 디코딩과 추가한 상대 경로를 확인했다.
