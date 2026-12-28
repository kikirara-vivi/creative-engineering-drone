# 창의적 공학설계 팀 프로젝트

## 쿼드드론 경량화 및 추 운반 기구 설계

수업에서 제공한 쿼드드론을 개조해 최대한 무거운 추를 운반하는 프로젝트입니다. 기존 기체의 무게를 줄이고, 프레임과 추 홀더를 직접 설계해 3D 프린팅한 뒤 시범 운행을 진행했습니다.

## 설계 및 제작 과정

### 1. 기존 기체에서 무게 줄이기

먼저 주어진 기체에서 시험에 필요하지 않은 부분을 찾았습니다. 빨간색으로 표시한 곳은 경량화를 위해 잘라낼 부분을 미리 표시한 위치입니다. 카메라를 먼저 제거하고 비행한 뒤 상부 덮개 등 불필요한 외장 부품을 더 분리했습니다.

팀이 기억하는 운반 무게는 원래 상태에서 약 65~70g, 부품을 줄인 뒤 약 75~80g입니다. 당시 측정 기록을 확인하기 전까지는 두 수치를 추정 범위로 봐야 합니다.

<table>
<tr>
<td><a href="media/photos/original-battery-area.webp"><img src="media/previews/original.webp" alt="잘라낼 부분을 미리 표시한 기체" width="240"></a><br><sub>절단 예정 부위 표시</sub></td>
<td><a href="drone-disassembly.jpg"><img src="media/previews/disassembled.webp" alt="분해한 기존 기체와 기판" width="240"></a><br><sub>기존 기체 분해</sub></td>
</tr>
</table>

### 2. 새 프레임의 재료와 형상 선택

기존 기체를 가볍게 만든 뒤에도 더 줄일 수 있는 부분을 찾았습니다. 프레임 제작 후보로 3D 프린팅, 스티로폼, 발사나무를 검토했습니다. 원하는 형상과 모터 장착부를 직접 모델링하고 수정하기에 3D 프린팅이 적합하다고 판단했습니다.

중앙에 필요한 부품을 배치할 공간을 두고 네 개의 암을 뻗는 형상을 모델링했습니다. CAD를 바탕으로 시제품을 출력해 실제 부품이 들어갈 공간과 조립 상태를 살펴봤습니다.

<table>
<tr>
<td><a href="media/photos/frame-motor-cup-cad.webp"><img src="media/previews/frame-cad.webp" alt="원통형 모터 장착부를 포함한 프레임 모델" width="240"></a><br><sub>프레임 CAD</sub></td>
<td><a href="media/photos/frame-red-print.webp"><img src="media/previews/frame-print.webp" alt="빨간색으로 출력한 프레임 시제품" width="240"></a><br><sub>프레임 출력 시제품</sub></td>
</tr>
</table>

### 3. 프로펠러 간섭과 암 비틀림 수정

초기 설계에서는 프로펠러가 회전할 때 필요한 공간을 충분히 고려하지 못했습니다. 출력물을 조립하면서 간섭을 발견했고, 암과 모터 장착부의 형상을 여러 차례 수정했습니다.

모터가 달린 암 끝과 중앙 프레임이 만나는 부분의 비틀림도 검토했습니다. 사진에 표시한 암 뿌리 양옆은 보강을 검토한 위치입니다. 무게를 늘리지 않으면서 필요한 강성을 확보할 수 있도록 프레임 형상을 다시 설계했습니다.

<table>
<tr>
<td><a href="media/photos/frame-flat-motor-cad.webp"><img src="media/previews/frame-flat-cad.webp" alt="평판형 모터 장착부 프레임 모델" width="240"></a><br><sub>모터 장착부 CAD</sub></td>
<td><a href="media/photos/frame-wiring-assembly.webp"><img src="media/previews/frame-wiring.webp" alt="출력 프레임에 기판과 프로펠러를 맞춰 보는 모습" width="240"></a><br><sub>부품 조립 확인</sub></td>
<td><a href="media/photos/arm-root-reinforcement.webp"><img src="media/previews/frame-reinforcement.webp" alt="암 뿌리 양옆에 표시한 보강 검토 위치" width="240"></a><br><sub>암 뿌리 보강 검토</sub></td>
</tr>
</table>

## 추 홀더 설계와 경량화

### 4. 추 고정 방식 선택

처음에는 찍찍이로 추를 기체에 붙였지만 과제 규정에 맞지 않았습니다. 별도 홀더를 만들어 추를 무게중심에 가깝게 배치하고, 비행 중 움직이지 않도록 고정하기로 했습니다.

레일형과 탈부착형 아이디어를 검토했습니다. 장착 위치와 고정 상태를 살펴본 뒤 최종 시범에는 레일형 홀더를 사용했습니다.

<table>
<tr>
<td><a href="media/photos/weight-test-03.webp"><img src="media/previews/weight-test.webp" alt="기체 위에 추를 놓고 장착 위치를 검토하는 모습" width="240"></a><br><sub>추 장착 위치 검토</sub></td>
<td><a href="media/photos/holder-sketch.webp"><img src="media/previews/holder-sketch.webp" alt="원형 부품의 형상을 검토한 스케치" width="240"></a><br><sub>홀더 형상 스케치</sub></td>
</tr>
</table>

### 5. 원통형 홀더에서 뼈대형 홀더로

초기에는 벽이 막힌 원통형 홀더를 설계했습니다. 추를 감싸는 원통과 기체에 연결할 부분을 함께 모델링해 장착 형태를 검토했습니다. 홀더 자체의 무게도 드론이 들어야 하므로 원통 벽에 들어가는 재료를 줄일 방법이 필요했습니다.

원통 벽의 일부를 창문처럼 뚫고 위아래 테두리와 이를 잇는 기둥만 남겼습니다. 추를 둘러싸는 형태를 유지하면서 벽에 쓰이는 재료를 줄이려는 설계였습니다.

<table>
<tr>
<td><a href="media/photos/holder-rail-cad.webp"><img src="media/previews/holder-solid.webp" alt="벽이 막힌 원통형 홀더의 CAD" width="240"></a><br><sub>초기 원통형 홀더 CAD</sub></td>
<td><a href="media/photos/holder-print-layout.webp"><img src="media/previews/holder-print.webp" alt="여러 원통형 홀더 부품의 출력 배치 화면" width="240"></a><br><sub>홀더 출력 배치</sub></td>
<td><a href="drone-parts.jpg"><img src="media/previews/holder-open.webp" alt="금속 추와 창을 낸 붉은 뼈대형 홀더" width="240"></a><br><sub>뼈대형 홀더와 추</sub></td>
</tr>
</table>

홀더 변경 전후의 정확한 질량은 확인 가능한 측정 기록이 없어 기재하지 않았습니다.

## 최종 조립과 시범 운행

3D 프린팅한 기체에 레일형 추 홀더를 장착했습니다. 기판과 모터 배선을 연결하고 프로펠러 간섭과 홀더 고정 상태를 확인하며 시범 운행을 진행했습니다.

<a href="media/video/flight-demo.mp4"><img src="media/previews/flight-thumbnail.webp" alt="시범 운행 영상 재생" width="320"></a>

*썸네일을 누르면 시범 운행 영상이 열립니다.*

공개용 영상은 인물 식별을 줄이기 위해 일부 배경을 흐리게 처리하고 소리를 제거했습니다. 최종 기체의 최대 운반 무게와 반복 비행 결과는 측정 기록을 확인할 수 없어 기재하지 않았습니다.
