[프로젝트 갤러리](../../README.md) · [3D 프린팅 모음](../../prints/README.md)

# 협동로봇의 평탄화 공구

스크래퍼로 골재를 고르고, 보도블록을 놓은 뒤 롤러를 굴려 높이 차이를 확인합니다. 두 공구 모두 RG2 그리퍼가 양옆 홈을 잡고 전용 받침에 돌려놓습니다.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="gallery/scrapers.md"><b>스크래퍼로 골재 쓸기</b></a><br><a href="gallery/scrapers.md"><img src="images/sweep.gif" width="100%" alt="스크래퍼로 골재 쓸기"></a><br><sub>현장 촬영 · 날과 손잡이 보기</sub></td>
<td align="center" valign="top" width="50%"><a href="gallery/roller-v6.md"><b>롤러로 단차 검사</b></a><br><a href="gallery/roller-v6.md"><img src="images/roller.gif" width="100%" alt="롤러로 단차 검사"></a><br><sub>현장 촬영 · 바퀴와 포크 보기</sub></td>
</tr>
</table>

[스크래퍼와 받침](gallery/scrapers.md) · [롤러 V6](gallery/roller-v6.md) · [출력 배치](gallery/plates.md) · [공구별 설계 원본](https://github.com/yg-gulbi/Yarikkiri-Construction/tree/67647404b5345a5641904ed2902ada42e3e504a1/hardware/cad)

## 공구가 손에서 미끄러지지 않게 하려면

스크래퍼는 날의 휨과 손잡이의 미끄러짐을 나눠 살펴봤습니다. 날 두께와 패드가 걸리는 턱을 바꾸면서, 같은 받침에 다시 꽂을 수 있도록 날 아래쪽 형상은 유지했습니다. 롤러는 바퀴가 벽에 닿기 전에 잠금판이 먼저 걸리는 문제를 줄이기 위해 포크 안에 쐐기 키를 넣었습니다.

<table>
<tr>
<td align="center" valign="top" width="50%"><a href="images/docks.jpg"><b>작업판 옆의 두 받침</b></a><br><a href="images/docks.jpg"><img src="images/docks.jpg" width="100%" alt="작업판 옆의 두 받침"></a><br><sub>실물 · 공구 거치 위치</sub></td>
<td align="center" valign="top" width="50%"><a href="images/exploded.png"><b>롤러 조립 순서</b></a><br><a href="images/exploded.png"><img src="images/exploded.png" width="100%" alt="롤러 조립 순서"></a><br><sub>CAD · 포크, 축, 바퀴와 키</sub></td>
</tr>
</table>

## 최종 설계와 출력 파일

| 대상 | 설계에서 확인할 점 | 출력용 STL과 회전 GIF |
|---|---|---|
| 스크래퍼 V5 | 폭 75 mm 날과 손잡이 양쪽 홈 | [공구와 받침](gallery/scrapers.md) |
| 스크래퍼 받침 V1 | 56 × 94 × 35 mm, 날끝을 받는 턱 | [안착 예시](images/stand.png) · [STL](exports/scrapers/rg2_scraper_stand_v1.stl) |
| 롤러 V6 | 6.3, 6.4, 6.5 mm 축 구멍과 쐐기 키 | [부품과 시험편](gallery/roller-v6.md) · [출력 배치](gallery/plates.md) |

## 측정 롤러의 변화

| 버전 | 바퀴 지름 × 폭 (mm) | 바꾼 점 |
|---|---|---|
| [V6 부품 11개](gallery/roller-v6.md) | Ø64 × 24 | 바퀴 지름을 64 mm로 키우고 포크와 받침 레일을 8 mm 높였습니다. Ø48 버전과 받침이 다릅니다. |
| [V5 부품 11개](gallery/roller-v5.md) | Ø48 × 24 | 바퀴 지름을 48 mm로 키우면서 받침이 포크 아래를 지지하도록 바꿨습니다. |
| [V4 부품 11개](gallery/roller-v4.md) | Ø32 × 24 | 한 번에 더 넓게 닿도록 바퀴 폭을 10 mm에서 24 mm로 넓혔습니다. |
| [V3 부품 11개](gallery/roller-v3.md) | Ø32 × 10 | 벽 쪽으로 튀어나오던 잠금판을 포크 안에 넣는 쐐기 키로 바꿨습니다. |
| [V2 부품 9개](gallery/roller-v2.md) | Ø24 × 14 | 핀을 지름 6 mm로 키우고 세로로 끼우는 잠금판을 추가했습니다. |
| [V1 부품 6개](gallery/roller-v1.md) | Ø24 × 14 | 지름 4 mm 핀과 클립으로 바퀴를 고정했습니다. 초기 설계 자세 그대로 저장된 부품입니다. |

현장 영상에는 평탄화와 단차 검사에 사용한 공구가 나옵니다. 시험편과 모든 수정안을 각각 출력해 사용했다는 뜻은 아닙니다.

팀 프로젝트에서 공구 치수와 제작 방식을 정하고 실물 관찰과 현장 보정을 맡았습니다. 형상 생성과 간섭 계산에는 AI 도구를 함께 사용했습니다. [설계 변경 및 실물 시험 기록](https://github.com/yg-gulbi/Yarikkiri-Construction/blob/67647404b5345a5641904ed2902ada42e3e504a1/docs/parts/flatten/history/02-hardware.md)
