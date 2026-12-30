[전체 프로젝트](../../README.md) · [회전 GIF](#부품별-회전-보기) · [원본 CAD 79개](cad.md)

# 2륜 밸런싱 로봇

센서의 시야를 가리지 않으면서 배터리와 제어 보드를 꺼내기 쉽게 배치했습니다.

**[보드와 배터리](gallery/electronics.md) · [프레임과 패키지](gallery/body.md) · [머리와 센서](gallery/sensors.md) · [조립 부품](gallery/assembly.md) · [마운트와 바퀴](gallery/wheels.md) · [STEP 형상](gallery/step.md)**

<p align="center">
<a href="images/balancing-robot/robot_open_front.png"><img src="images/balancing-robot/robot_open_front.png" width="22%" alt="전면을 열어 카메라와 제어 보드, 배터리 위치를 표시한 밸런싱 로봇"></a>
<a href="images/balancing-robot/tethered_driving_practice.jpg"><img src="images/balancing-robot/tethered_driving_practice.jpg" width="75%" alt="보조줄을 연결한 2륜 밸런싱 로봇의 복도 주행 연습 사진 세 장"></a>
<br><sub>전면을 연 실물과 보조줄을 연결한 복도 주행 연습</sub>
</p>

[로봇 주행 시연과 제어 코드](https://github.com/yg-gulbi/Self-Balancing-Robot-with-Arduino-and-ROS#readme) · [바퀴 시험 사진](images/balancing-robot/wheel_bench_test.jpg) · [실물과 설계 사진](images/balancing-robot/)

## 출력한 본체와 센서 케이스

CATIA로 본체와 카메라 헤드, 센서 케이스를 설계하고 출력해 조립했습니다. 아래는 실제 주행 영상입니다.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="images/balancing-robot/hallway.gif"><b>복도 주행</b></a><br><a href="images/balancing-robot/hallway.gif"><img src="images/balancing-robot/hallway.gif" width="65%" alt="복도 주행"></a><br><sub>실물 · 직선 주행</sub></td>
<td align="center" valign="top" width="50%"><a href="images/balancing-robot/course.gif"><b>장애물 주행</b></a><br><a href="images/balancing-robot/course.gif"><img src="images/balancing-robot/course.gif" width="59%" alt="장애물 주행"></a><br><sub>실물 · 방향 전환</sub></td>
</tr>
</table>

[주행 영상 출처](https://github.com/yg-gulbi/Self-Balancing-Robot-with-Arduino-and-ROS/tree/addff7636617fc4d7eba3561dc1aff764ffb2b95/media) · [출력 부품 전체](../../prints/README.md)

## 케이스를 열면 무엇이 보이나요?

헤드에는 Gemini 335 카메라가, 본체에는 Arduino Mega, ODrive, BNO055, 수신기와 배터리가 들어갑니다. 센서의 시야, 케이블이 빠져나갈 자리, 보드를 꺼낼 순서가 부품 분할의 기준이었습니다.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="images/views/balancing-robot-v4.gif"><img src="images/views/balancing-robot-v4.gif" width="100%" alt="V4 조립 상태"></a><br><sub>V4 조립 상태</sub></td>
<td align="center" valign="top" width="50%"><a href="images/views/balancing-robot-components.gif"><img src="images/views/balancing-robot-components.gif" width="100%" alt="CATIA 본체 · 헤드 · 전장 배치"></a><br><sub>CATIA 본체 · 헤드 · 전장 배치</sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="images/rotation/robot-006-gemini335-case.gif"><img src="images/rotation/robot-006-gemini335-case.gif" width="100%" alt="Gemini 335 카메라 케이스"></a><br><sub>Gemini 335 카메라 케이스</sub></td>
<td align="center" valign="top" width="50%"><a href="images/rotation/robot-001-board-plate.gif"><img src="images/rotation/robot-001-board-plate.gif" width="100%" alt="제어 보드 장착판"></a><br><sub>제어 보드 장착판</sub></td>
</tr>
</table>

[카메라와 센서 고정 방식](notes/cases-and-mounts.md) · [CATIA 초기 조립 이력 V1~V4](images/views/balancing-robot-catia.gif) · [내부 배치 원본](images/balancing-robot/catia_internal_assembly_views.jpg)

**부품을 찾을 때** 배터리·브레드보드·라이다가 올라가는 판은 [전장 부품](gallery/electronics.md), 센서와 몸체를 잇는 목은 [머리와 센서](gallery/sensors.md)에서 볼 수 있습니다. 전자 제품 형상은 배치와 간섭을 확인하기 위한 참고 모델도 포함합니다.

## 부품별 회전 보기

| 부품 모음 | 미리보기 | 살펴볼 부분 |
|---|---:|---|
| [보드와 배터리](gallery/electronics.md) | 10개 | 전장 부품을 지지하는 판과 하우징을 비교합니다. |
| [프레임과 패키지](gallery/body.md) | 10개 | 초기 측판과 수정한 측판, 패키지와 보드 판의 차이를 살펴봅니다. |
| [머리와 센서](gallery/sensors.md) | 9개 | 머리 덮개와 카메라 케이스, 라이다 고정부와 목 연결부를 살펴봅니다. |
| [조립 부품](gallery/assembly.md) | 12개 | CATIA 조립 파일에서 내보낸 부품입니다. 전자 부품의 외곽 형상은 배치 검토용입니다. |
| [마운트와 바퀴](gallery/wheels.md) | 7개 | 조립품에서 분리한 장착판, 바퀴와 축의 시험 형상을 비교합니다. |
| [STEP 형상](gallery/step.md) | 4개 | STEP 파일 네 개의 표면을 메시로 변환해 표시했습니다. 두 장착판은 서로 다른 경로에서 가져왔습니다. |

## 원본 파일

[조립품](assemblies/) · [원본 부품](parts/source-cad/) · [내보낸 파일](exports/) · [조립 캡처](images/edrawings/) · [설계 메모](notes/)

[파일별 미리보기](cad.md) · STL 48개 · STEP 4개 · CAD 79개 · [전체 프로젝트](../../README.md)
