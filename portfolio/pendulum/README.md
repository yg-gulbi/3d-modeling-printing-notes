[프로젝트 갤러리](../../README.md) · [3D 프린팅 모음](../../prints/README.md)

# 진자 미로의 손잡이와 골인 컵

그리퍼가 손잡이를 옮기면 줄 끝의 공이 흔들립니다. 같은 손잡이를 쓰면서 공을 키웠을 때 골인 컵의 여유가 얼마나 줄어드는지 비교했습니다.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="images/v1.png"><b>V1 · 지름 24 mm</b></a><br><a href="images/v1.png"><img src="images/v1.png" width="100%" alt="V1 · 지름 24 mm"></a><br><sub>설계 조립도 · 공과 컵 사이 한쪽 8 mm</sub></td>
<td align="center" valign="top" width="50%"><a href="images/v2.png"><b>V2 · 지름 38 mm</b></a><br><a href="images/v2.png"><img src="images/v2.png" width="100%" alt="V2 · 지름 38 mm"></a><br><sub>설계 조립도 · 공과 컵 사이 한쪽 1 mm</sub></td>
</tr>
</table>

두 컵의 입구 내경은 모두 40 mm입니다. 한쪽 여유는 입구 내경에서 공 지름을 뺀 값의 절반입니다. 컵 높이는 21 mm에서 29 mm로 바뀌었습니다.

**확인 범위**　조립도와 회전 GIF는 설계 형상입니다. [미로 주행 화면](https://github.com/yg-gulbi/input-shaper#readme)은 시뮬레이션이며 실물 실험 영상은 확인되지 않았습니다.

그림을 누르면 해당 STL이 열립니다. 표시한 치수는 파일의 X, Y, Z 방향 외곽 크기입니다. 단위는 mm이며 그림마다 확대 비율이 다릅니다.

## V2 · 공과 컵, 손잡이

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v2/ball_38.stl"><b>Ø38 공</b></a><br><a href="exports/pendulum-v2/ball_38.stl"><img src="images/rotation/print-302.gif" width="100%" alt="Ø38 공"></a><br><sub>STL　·　38 × 37.99 × 36.93 mm</sub></td>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v2/goal_cup.stl"><b>골인 컵</b></a><br><a href="exports/pendulum-v2/goal_cup.stl"><img src="images/rotation/print-303.gif" width="100%" alt="골인 컵"></a><br><sub>STL　·　56 × 55.99 × 29 mm</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v2/rg2_handle.stl"><b>RG2 손잡이</b></a><br><a href="exports/pendulum-v2/rg2_handle.stl"><img src="images/rotation/print-304.gif" width="100%" alt="RG2 손잡이"></a><br><sub>STL　·　28 × 22 × 38 mm</sub></td>
<td></td>
</tr>
</table>

[조립 안내와 STEP 원본](https://github.com/yg-gulbi/input-shaper/tree/ad7a843179b440a30065ecc1450802b853339e1f/hardware/pendulum_v2)

## V1 · 공과 컵, 손잡이

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v1/ball_24.stl"><b>Ø24 공</b></a><br><a href="exports/pendulum-v1/ball_24.stl"><img src="images/rotation/print-305.gif" width="100%" alt="Ø24 공"></a><br><sub>STL　·　24 × 23.99 × 22.89 mm</sub></td>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v1/goal_cup.stl"><b>골인 컵</b></a><br><a href="exports/pendulum-v1/goal_cup.stl"><img src="images/rotation/print-306.gif" width="100%" alt="골인 컵"></a><br><sub>STL　·　56 × 55.99 × 21 mm</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="50%"><a href="exports/pendulum-v1/rg2_handle.stl"><b>RG2 손잡이</b></a><br><a href="exports/pendulum-v1/rg2_handle.stl"><img src="images/rotation/print-304.gif" width="100%" alt="RG2 손잡이"></a><br><sub>STL　·　28 × 22 × 38 mm</sub></td>
<td></td>
</tr>
</table>

[조립 안내와 STEP 원본](https://github.com/yg-gulbi/input-shaper/tree/ad7a843179b440a30065ecc1450802b853339e1f/hardware/pendulum_v1)

## 네 부품을 한 판에 배치한 사례

진자 V2의 세 부품과 [스크래퍼 받침](../paving-tools/gallery/scrapers.md)을 한 판에 놓았습니다. 받침은 협동로봇 공구에 쓰입니다.

[![진자 세 부품과 스크래퍼 받침 배치](images/rotation/print-384.gif)](exports/mixed-plate/RG2_4parts_V2.stl)

[4종 배치 STL](exports/mixed-plate/RG2_4parts_V2.stl)
