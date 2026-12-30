<div align="center">

# 3D 프린팅 제작 기록

**실물 제작 4개 프로젝트와 출력용으로 설계한 부품을 모았습니다.**

[실물 제작](#실물-제작)　·　[출력 설계](#출력-설계)　·　[STL 목록](#stl-목록)　·　[전체 포트폴리오](../README.md)

</div>

## 실물 제작

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="../portfolio/paving-tools/README.md"><b>협동로봇 공구</b><br><img src="../portfolio/paving-tools/images/roller.gif" width="100%" alt="협동로봇 공구"></a><br><sub>측정 롤러 · 스크래퍼 · 공구 받침</sub></td>
<td align="center" valign="top" width="50%"><a href="../portfolio/balancing-robot/README.md"><b>밸런싱 로봇</b><br><img src="../portfolio/balancing-robot/images/balancing-robot/hallway.gif" width="100%" alt="밸런싱 로봇"></a><br><sub>본체 · 카메라 헤드 · 센서 케이스</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="../portfolio/intelligent-chair/README.md"><b>스마트 의자</b><br><img src="../portfolio/intelligent-chair/images/build/chair-big.jpg" width="100%" alt="스마트 의자"></a><br><sub>센서 배치용 축소 모형과 실물 크기 본체</sub></td>
<td align="center" valign="top" width="50%"><a href="../portfolio/passing-elevator/README.md"><b>패싱 엘리베이터</b><br><img src="../portfolio/passing-elevator/images/views/passing.gif" width="100%" alt="패싱 엘리베이터"></a><br><sub>캐빈 · 바닥 · 연결부 · 이송 축　/　실물 6배속</sub></td>
</tr>
</table>

| 제작물 | 설계하고 조립한 부분 | 부품별 보기 |
|---|---|---|
| 협동로봇 공구 | 날의 휨과 파지 문제를 따로 살펴보고 그립과 롤러 고정 방식을 바꿨습니다. | [스크래퍼·받침](../portfolio/paving-tools/gallery/scrapers.md) · [측정 롤러](../portfolio/paving-tools/README.md) · [배치](../portfolio/paving-tools/gallery/plates.md) |
| 밸런싱 로봇 | 카메라 높이와 전원·제어 보드 위치를 정하고 몸체를 나눠 조립했습니다. | [몸체](../portfolio/balancing-robot/gallery/body.md) · [헤드와 목](../portfolio/balancing-robot/gallery/sensors.md) · [장착판](../portfolio/balancing-robot/gallery/electronics.md) |
| 지능형 의자 | 1/5 모형으로 센서 위치를 검토하고 실물 크기 본체를 10조각으로 나눠 출력했습니다. | [제작 사진](../portfolio/intelligent-chair/README.md) · [몸체](../portfolio/intelligent-chair/gallery/shell.md) · [케이스](../portfolio/intelligent-chair/gallery/eyes.md) |
| 패싱 엘리베이터 | 캐빈과 바닥을 분리하고 배선을 정리하는 부품과 합판 지지대를 출력했습니다. | [바닥](../portfolio/passing-elevator/gallery/base.md) · [배선](../portfolio/passing-elevator/gallery/link.md) · [지지대](../portfolio/passing-elevator/gallery/fixture.md) · [시험 영상](../portfolio/passing-elevator/notes/printed-build.md) |

## 초기 설계와 출력 배치

- [측정 롤러 V1~V6](../portfolio/paving-tools/README.md#측정-롤러의-변화)에서 바퀴 지름이 24 mm에서 64 mm로 커지면서 포크와 받침이 어떻게 바뀌었는지 볼 수 있습니다.
- [스크래퍼 V1~V5와 그립 시험편](../portfolio/paving-tools/gallery/scrapers.md)에서 날 두께와 손잡이 홈을 비교할 수 있습니다.
- [롤러 출력판](../portfolio/paving-tools/gallery/plates.md)에는 최종 6파일 배치와 이전 배치가 있습니다. [진자와 스크래퍼 받침 4종 배치](../portfolio/pendulum/README.md#네-부품을-한-판에-배치한-사례)도 함께 볼 수 있습니다.

## 출력 설계

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="../portfolio/pendulum/README.md"><b>진자 미로</b><br><img src="../portfolio/pendulum/images/rotation/print-303.gif" width="100%" alt="진자 미로"></a><br><sub>V1·V2 공, 골인 컵과 공용 손잡이</sub></td>
<td align="center" valign="top" width="50%"><a href="../portfolio/camera-guard/README.md"><b>손목 카메라 보호대</b><br><img src="../portfolio/camera-guard/images/rotation/print-301.gif" width="100%" alt="손목 카메라 보호대"></a><br><sub>D435i 전면부와 체결 구멍</sub></td>
</tr>
</table>

두 프로젝트는 CAD 형상과 출력용 STL을 확인했습니다. 진자 미로의 주행은 시뮬레이션이며 카메라 보호대의 실제 장착과 충격 시험은 확인되지 않았습니다.

## STL 목록

목록의 수는 같은 내용의 파일을 하나로 센 값입니다. 한 파일에 여러 부품이 놓인 배치도 있고, 같은 부품의 시험안도 포함됩니다.

| 분류 | 고유 STL | 확인할 수 있는 자료 |
|---|---:|---|
| [협동로봇 공구](../portfolio/paving-tools/README.md) | 77 | 실물과 설계안 |
| [진자 미로](../portfolio/pendulum/README.md) | 6 | 출력용 설계 |
| [손목 카메라 보호대](../portfolio/camera-guard/README.md) | 1 | 출력용 설계 |
| [지능형 의자](../portfolio/intelligent-chair/README.md) | 52 | 실물과 설계안 |
| [2륜 밸런싱 로봇](../portfolio/balancing-robot/README.md) | 48 | 실물과 설계안 |
| [패싱 엘리베이터](../portfolio/passing-elevator/README.md) | 27 | 실물과 설계안 |
| [사이클론 집진기](../portfolio/cyclone-systems/README.md) | 25 | 모델별 출력 여부 미확인 |
| [기계요소 설계](../portfolio/mechanical-design-exercises/README.md) | 27 | 모델별 출력 여부 미확인 |
| [생활용품과 기구](../portfolio/utility-and-mechanism-models/README.md) | 19 | 모델별 출력 여부 미확인 |

**전체 313경로 · 고유 STL 282개.** [원본 파일별 미리보기 목록](../docs/branches/model-previews.csv)에는 STEP과 CAD도 함께 들어 있습니다. 실물이 있는 프로젝트에서도 모든 버전의 출력을 확인한 것은 아닙니다.

[미세먼지 신호등](../portfolio/dust-signal-light/README.md)과 [MAPXIII](../portfolio/mapxiii/README.md)는 조립 화면과 CAD 원본을 볼 수 있습니다. [진행 중인 헤드풀](https://github.com/yg-gulbi/SKULLIFT#readme)에서는 P12 조립 렌더와 진행 상태를 공개합니다.

## 부품을 찾는 방법

[저장소 ZIP](https://github.com/yg-gulbi/3d-modeling-printing-notes/archive/refs/heads/main.zip)을 풀고 `gallery.html`을 열면 프로젝트, 파일명, 형식으로 검색할 수 있습니다.

| 보고 싶은 내용 | 선택 | 확인할 점 |
|---|---|---|
| 완성품과 실제 움직임 | 실물 사진 · 실물 시연 | 완성품과 시험 중인 장면 |
| 출력 모델 | 회전 GIF에서 `STL` 검색 | 부품, 시험편, 배치 구분 |
| 수정 전후 차이 | 프로젝트별 설계 기록 | 치수 변경과 조립 순서 |

<details>
<summary><b>같은 부품의 STL이 여러 개면 모두 출력하나요?</b></summary>

같은 버전의 개별 부품과 출력판은 중복될 수 있습니다. 롤러의 축 구멍 크기와 키처럼 대안을 비교하는 부품도 있습니다. 사용할 버전을 고른 다음 단위, 출력 방향, 공차를 확인하세요.

[출력 연습과 실패 기록](lab-print-practice.md) · [설계에서 출력까지](../notes/design-to-print-workflow.md) · [설계 변경](../notes/version-iteration-notes.md)

</details>
