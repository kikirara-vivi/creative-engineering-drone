# 창의적 공학설계 팀 프로젝트

## 쿼드드론 경량화 및 추 운반 기구 설계

수업에서 제공한 쿼드드론을 개조해 최대한 무거운 추를 운반하는 팀 프로젝트입니다. 기존 기체의 불필요한 부품을 줄이고, 3D 프린팅 프레임과 추 홀더를 설계·제작하며 비행 시범까지 진행했습니다.

- [설계 및 제작 과정](#설계-및-제작-과정)
- [시범 운행 영상](#5-최종-조립과-시범-운행)

## 설계 및 제작 과정

사진에 남아 있는 촬영 시간과 팀의 작업 순서를 참고해 정리했습니다. 촬영 시간이 없는 사진은 설명에 맞는 단계에 배치했습니다. 프레임과 홀더 작업은 일부 병행했습니다. 아래 시간은 파일에 남은 카메라 촬영 시각입니다.

| 촬영 시각 | 자료 |
| --- | --- |
| 2026.11.04 16:56 | [기체 내부 배선](drone-wiring.webp) |
| 2026.11.04 16:59 | [기체 배선 상세](media/photos/original-wiring-detail.webp) |
| 2026.11.04 17:39 | [추 장착 검토](drone-assembly.webp) |
| 2026.11.06 19:03 | [장착 사진 1](media/photos/weight-test-01.webp), [사진 2](media/photos/weight-test-02.webp), [사진 3](media/photos/weight-test-03.webp) |
| 2026.11.13 20:17 | [작업대의 분해 기체](media/photos/original-disassembly-workbench.webp) |
| 2026.11.25 19:07 | [프레임 조립과 배선](media/photos/frame-wiring-assembly.webp) |

### 1. 원래 기체 확인과 부품 경량화

처음에는 새 프레임을 만들기 전에 원래 기체에서 줄일 수 있는 무게를 살펴봤습니다. 시험에 필요하지 않은 카메라를 먼저 제거하고 비행했습니다. 이후 상부 덮개와 배터리 장착부를 분리해 배터리만 들어가도록 구조를 단순화했습니다. 기판과 배선의 배치도 확인했습니다.

팀이 기억하는 운반 무게는 원래 상태에서 약 65~70g, 부품을 줄인 뒤 약 75~80g입니다. 당시 기록을 다시 확인하기 전까지는 추정 범위로 봐야 합니다.

<a href="drone-disassembly.jpg"><img src="drone-disassembly.jpg" alt="분해된 기체와 기판" width="280"></a> <a href="drone-wiring.webp"><img src="drone-wiring.webp" alt="기체 내부 배선" width="280"></a> <a href="media/photos/original-wiring-detail.webp"><img src="media/photos/original-wiring-detail.webp" alt="배선과 기체 조립 상태" width="280"></a>

<a href="media/photos/original-battery-area.webp"><img src="media/photos/original-battery-area.webp" alt="배터리 장착부를 표시한 기체" width="260"></a> <a href="media/photos/original-board-on-foam.webp"><img src="media/photos/original-board-on-foam.webp" alt="기판을 드러낸 기체" width="260"></a> <a href="media/photos/original-disassembly-workbench.webp"><img src="media/photos/original-disassembly-workbench.webp" alt="작업대에서 분해한 기체" width="260"></a>

### 2. 새 프레임의 재료와 형상 선택

추가 경량화를 위해 3D 프린팅, 스티로폼, 발사나무를 후보로 검토했습니다. 팀은 원하는 프레임 형상과 체결부를 직접 설계하고 수정하기에 3D 프린팅이 적합하다고 판단했습니다.

프레임 중앙과 네 개의 암을 모델링하고, 모터 장착부의 형상을 여러 안으로 검토했습니다.

<a href="media/photos/frame-motor-cup-cad.webp"><img src="media/photos/frame-motor-cup-cad.webp" alt="원통형 모터 장착부가 있는 프레임 모델" width="330"></a> <a href="media/photos/frame-flat-motor-cad.webp"><img src="media/photos/frame-flat-motor-cad.webp" alt="평판형 모터 장착부 프레임 모델" width="330"></a>

### 3. 출력 후 간섭과 비틀림 개선

출력한 프레임을 조립하면서 프로펠러 간섭을 충분히 고려하지 못한 부분을 발견했습니다. 형상을 여러 차례 수정해 간섭을 줄이려 했고, 모터가 달린 암 끝과 연결부의 비틀림도 줄이기 위해 프레임을 다시 설계했습니다.

빨간 출력물과 파란 프레임은 설계 변경 과정을 보여줍니다. 파란 프레임 사진에는 암 뿌리 양옆의 보강 검토 위치가 표시되어 있습니다. 단면 비교 메모에는 T형과 U형, 리브 형상에 대한 검토 내용이 담겨 있습니다.

<a href="media/photos/frame-red-print.webp"><img src="media/photos/frame-red-print.webp" alt="빨간 프레임 출력물" width="250"></a> <a href="media/photos/frame-wiring-assembly.webp"><img src="media/photos/frame-wiring-assembly.webp" alt="파란 프레임 조립과 배선 확인" width="250"></a> <a href="media/photos/arm-root-reinforcement.webp"><img src="media/photos/arm-root-reinforcement.webp" alt="암 뿌리 보강 검토 표시" width="250"></a>

<details>
<summary>암 단면과 리브 검토 메모</summary>

<a href="media/photos/arm-section-review.webp"><img src="media/photos/arm-section-review.webp" alt="암 단면과 리브 형상 비교" width="500"></a>

</details>

### 4. 추 고정 방식 검토와 홀더 제작

처음에는 찍찍이로 추를 붙였지만 과제 규정에 맞지 않아 별도 홀더를 만들었습니다. 비행 중 추가 움직이지 않도록 고정하고, 무게중심에 최대한 가깝게 배치하는 것을 목표로 했습니다. 레일형과 탈부착형 아이디어를 검토한 뒤 최종 시범에는 레일형 홀더를 사용했습니다.

아래 사진은 초기 추 장착 검토, 홀더 스케치와 CAD, 출력물 기록입니다. 11월 4일과 6일 사진에는 초기 장착 검토 모습이 남아 있습니다.

<a href="drone-assembly.webp"><img src="drone-assembly.webp" alt="기체에 추를 장착해 보는 모습" width="280"></a> <a href="media/photos/weight-test-01.webp"><img src="media/photos/weight-test-01.webp" alt="추 장착 검토 사진 1" width="280"></a> <a href="media/photos/weight-test-02.webp"><img src="media/photos/weight-test-02.webp" alt="추 장착 검토 사진 2" width="280"></a> <a href="media/photos/weight-test-03.webp"><img src="media/photos/weight-test-03.webp" alt="추 장착 검토 사진 3" width="280"></a>

<a href="media/photos/holder-sketch.webp"><img src="media/photos/holder-sketch.webp" alt="홀더 관련 형상 스케치" width="260"></a> <a href="media/photos/holder-rail-cad.webp"><img src="media/photos/holder-rail-cad.webp" alt="레일형 홀더 CAD" width="260"></a> <a href="media/photos/holder-print-layout.webp"><img src="media/photos/holder-print-layout.webp" alt="홀더 부품 출력 배치 화면" width="260"></a>

<a href="media/photos/holder-block.webp"><img src="media/photos/holder-block.webp" alt="원통형 구멍이 있는 출력물" width="260"></a> <a href="drone-parts.jpg"><img src="drone-parts.jpg" alt="추와 격자형 홀더 부품" width="260"></a>

### 5. 최종 조립과 시범 운행

3D 프린팅한 기체에 레일형 추 홀더를 장착하고 시범 운행을 진행했습니다. 조립 중에는 기판과 모터 배선을 연결하고 프로펠러 간섭과 홀더 고정 상태를 확인했습니다.

[시범 운행 영상 보기](media/video/flight-demo.mp4)

공개용 영상은 인물 식별을 줄이기 위해 일부 배경을 흐리게 처리하고 소리를 제거했습니다. 최종 기체의 최대 운반 무게와 반복 비행 결과는 측정 기록을 확인할 수 없어 기재하지 않았습니다.

## 과정에서 배운 점

- 부품을 줄인 뒤에도 배선과 기판 배치를 함께 고려해야 했습니다.
- 출력물은 실제 조립 과정에서 프로펠러 간섭과 암의 비틀림을 확인하며 수정할 필요가 있었습니다.
- 추 고정 방식은 규정, 무게중심, 비행 중 움직임을 함께 고려해 선택했습니다.
