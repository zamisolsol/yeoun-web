<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/"><img width="27%" src="assets/yeoun.png" alt="여운 Yeoun · 데이트 코스 짜주는 사이트"></a>
  <a href="https://yeoun.kimsol3932.workers.dev/"><img width="70%" src="assets/afternoon.jpg" alt="여운의 두 번째 표지, 파도 끝에 남은 우리"></a>
</p>

<h1 align="center">여운 &nbsp; <i>Yeoun</i></h1>

<p align="center">
  <strong>이번 주말, 우리 어디 갈까?</strong><br>
  둘이 걷기 좋은 데이트 코스를 찾고,<br>
  다녀온 곳에 사진과 일기를 남겨요.
</p>

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/"><img src="assets/visit.png" width="208" alt="여운 바로가기"></a>
</p>

<br>

<sub>01　/　서울 성수　 ·　데이트 코스</sub>

### 성수에서 둘이 5만 원이면?

예산을 **5만 원 이하**로 맞추고 **뚜벅이**를 골랐어요. 난포에서 점심을 먹고 카페까지 걸어서 9분, 커피 한 잔 마시고 서울숲 보행전망교까지 6분. 가장 긴 구간도 10분이 채 안 걸려요.

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/#courses"><img width="100%" src="assets/seongsu.gif" alt="성수에서 예산과 이동 수단을 고른 뒤 추천 코스의 도보 경로와 구간별 시간을 확인하는 과정"></a>
</p>

<p align="center">
  <sub>2인 예상 35,000원　 ·　도보 1.1km　 ·　약 15분</sub><br>
  <a href="https://yeoun.kimsol3932.workers.dev/#courses"><b>우리 동네 코스 찾기 ↗</b></a>
</p>

<br>

<sub>02　/　부산　 ·　나만의 동선</sub>

### 가고 싶은 곳은 아홉 군데, 여행은 사흘

장소를 한 줄에 하나씩 적고 **2박 3일**을 고르면 여운이 날짜별로 동선을 짜줘요. **2일 차**를 눌러보니 광안리해수욕장과 민락해변공원, 민락수변공원이 차례로 지도에 떠요.

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/#planner"><img width="100%" src="assets/busan.gif" alt="부산 2박 3일 예시를 불러와 아홉 곳의 일정을 짜고 2일 차를 선택하는 과정"></a>
</p>

<p align="center">
  <sub>부산 2박 3일 예시　 ·　점선은 방문 순서를 나타내요.</sub><br>
  <a href="https://yeoun.kimsol3932.workers.dev/#planner"><b>나만의 동선 짜기 ↗</b></a>
</p>

<br>

<sub>03　/　부산 광안리　 ·　추억 지도</sub>

### 사진에 안 찍힌 건 일기로 남겨요

> 파도를 피하다가 둘 다 신발이 젖었다.  
> 집에 가는 내내 그 얘기만 했다.

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/#map"><img width="100%" src="assets/journal.gif" alt="추억 지도의 부산 수영구에 광안리 사진과 짧은 일기를 저장하는 과정"></a>
</p>

<p align="center">
  <sub>다녀온 곳을 다시 누르면 그날의 사진과 일기가 열려요.</sub><br>
  <a href="https://yeoun.kimsol3932.workers.dev/#map"><b>추억 지도 열기 ↗</b></a>
</p>

<details>
<summary>둘이 함께 보기　·　커플 공유 베타</summary>

각자 계정을 만들고 한 사람이 **초대 코드**를 보내요. 상대가 수락한 뒤 초대한 사람이 확인 번호를 입력해 연결을 마치면, 이후에 남긴 **추억 지도의 사진과 일기**와 **식당 좋아요**를 함께 볼 수 있어요.

연결 전에 쓴 일기와 기존 좋아요는 자동으로 공유되지 않아요. 비회원 기록은 작성한 브라우저에만 남아요. 개인 로그인 키는 상대에게도 보내지 마세요. 베타 기간에는 민감한 사진이나 정보를 올리지 않는 걸 권해요.

</details>

<br>

---

<p align="center"><i>Next date</i><br><strong>다음 약속은 어디로 할까요?</strong></p>

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/#popups"><img width="32%" src="assets/popups.jpg" alt="팝업 스토어 일정 보기"></a>
  <a href="https://yeoun.kimsol3932.workers.dev/#omakase"><img width="32%" src="assets/omakase.jpg" alt="오마카세 가격과 대표 메뉴 비교하기"></a>
  <a href="https://yeoun.kimsol3932.workers.dev/#family"><img width="32%" src="assets/family.jpg" alt="상견례 식당과 인원별 예상 비용 보기"></a>
</p>

<p align="center">
  <a href="https://yeoun.kimsol3932.workers.dev/"><b>여운에서 시작하기 ↗</b></a><br>
  <sub>너와 나의 어느 오후</sub>
</p>

<details>
<summary>만든 방법과 지도 출처</summary>

- **화면과 지도**　React와 TypeScript로 화면을 만들고, Leaflet으로 코스와 여행 동선을 표시했어요.
- **기록과 공유**　비회원 기록은 브라우저의 IndexedDB에 저장해요. 계정과 커플 공유에는 Cloudflare Workers와 Durable Objects를 사용했어요.
- **화면 예시**　여운의 실제 화면을 편집한 GIF예요. 추억 지도는 예시 사진과 일기로 시연했어요. 추천 결과와 예상 비용, 이동 시간은 달라질 수 있어요.
- **지도 자료**　[© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [추억 지도 경계 자료와 이용 조건](https://yeoun.kimsol3932.workers.dev/credits.txt)

</details>
