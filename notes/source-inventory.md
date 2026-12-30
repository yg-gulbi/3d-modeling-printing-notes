# Source Inventory

이 저장소에는 모든 원본 자료를 무작정 넣지 않고, 직접 만든 것, 공개해도 되는 것, 학습 과정 설명에 필요한 것을 중심으로 선별했습니다.

## Included

| Type | Included examples | Why |
| --- | --- | --- |
| Portfolio project folders | `portfolio/<project>/README.md`, `assemblies/`, `parts/`, `exports/`, `images/` | 한 프로젝트의 설명, 부품, assembly, preview를 함께 읽을 수 있게 하기 위해 |
| CAD exports | `portfolio/*/exports/` | GitHub에서 바로 확인하거나 다운로드하기 쉬운 STL/STEP 파일 |
| Source CAD | `portfolio/*/parts/source-cad/` | assembly와 부품 맥락을 보존하기 위해 |
| Images | `portfolio/*/images/edrawings/`, `portfolio/*/images/previews/` | 설계 의도와 조립 흐름을 설명하기 위한 시각 자료 |
| Archive | `archive/` | 프로젝트 단위로 바로 묶기 애매한 mixed source와 legacy manifest 보존 |
| Notes | `notes/` | workflow, print practice, publication policy, iteration notes |

## Not Included

| Type | Reason |
| --- | --- |
| Unorganized or unclear folders | 직접 만든 것인지, 출력 연습용 외부 모델인지 맥락을 확인하기 어려운 경우 제외 |
| Download-only folders | 직접 만든 결과물과 혼동되지 않도록 `download_file`, 외부 모델 묶음은 제외 |
| G-code / slicer outputs | 프린터/필라멘트/설정 의존성이 커서 장기 보관 가치가 낮음 |
| Raw videos | 패싱 엘리베이터의 실물 확인용 MP4 3건은 예외로 보관 |

## Current Inclusion Rule

- Include: project-level folders where the design story, assembly, source parts, exports, and images can be read together.
- Archive: mixed or uncertain source folders that should be preserved but are not yet narratively organized.
- Keep context: some assembly folders may contain reference component models used for fit-checking. They are kept as part of the modeling study context, not claimed as original product designs.


## 3D 프린팅 제작 자료

[실물 제작과 STL](../prints/README.md)을 기준으로 사진과 시연, 시험편과 대체 부품을 구분합니다. 원본 저장소의 설계 문서와 현재 모음의 연결 관계는 다음과 같습니다.

| 설계 자료 | 원본 출처 | 모음에 담은 자료 |
|---|---|---|
| [협동로봇 공구](../portfolio/paving-tools/) | [공구 CAD](https://github.com/yg-gulbi/Yarikkiri-Construction/tree/67647404b5345a5641904ed2902ada42e3e504a1/hardware/cad) · [현장 기록](https://github.com/yg-gulbi/Yarikkiri-Construction/blob/67647404b5345a5641904ed2902ada42e3e504a1/docs/parts/flatten/history/02-hardware.md) | 스크래퍼, 롤러, 받침, 시험편, 출력 배치와 현장 시연 |
| [진자 미로](../portfolio/pendulum/) | [진자 설계](https://github.com/yg-gulbi/input-shaper/tree/ad7a843179b440a30065ecc1450802b853339e1f/hardware) | 두 버전의 출력 STL과 조립도 |
| [손목 보호대](../portfolio/camera-guard/) | [설계 묶음](https://github.com/yg-gulbi/wrist_block/blob/d6e73799e4ca5e8241842cd075833ca4bb11d4e9/docs/parts/camera_guard/d435i_guard.zip) | ZIP에서 꺼낸 STL 원본 |
| [밸런싱 로봇](../portfolio/balancing-robot/) | [주행 기록](https://github.com/yg-gulbi/Self-Balancing-Robot-with-Arduino-and-ROS/tree/addff7636617fc4d7eba3561dc1aff764ffb2b95/media) | 복도와 장애물 주행 GIF |

스마트 의자와 공구의 실물 사진은 개인 포트폴리오의 제작 기록에서 가져왔습니다. 전달받은 블록 적재대와 팀원이 만든 다짐판은 개인 설계 목록에서 제외했습니다.
