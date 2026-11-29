<div align="center">

<br>

<h1>김유림</h1>

<h3>만들고, 재고, 고칩니다.</h3>

금융과 보안의 문제를 AI로 풀고, 그 결과를 숫자로 증명합니다.

<br>

<table>
<tr>
<td align="center" width="200"><h3>80.63%</h3><sub>합금 현미경 이미지 분할 mIoU<br>학습 데이터 70장</sub></td>
<td align="center" width="200"><h3>37 / 37</h3><sub>내부망 접속 차단 테스트 통과<br>SafeShield</sub></td>
<td align="center" width="200"><h3>2,293건</h3><sub>재무 위험 예측 학습 데이터<br>금사통</sub></td>
<td align="center" width="200"><h3>4% → 42%</h3><sub>산호 백화 "없음" 재현율 개선<br>해수 기록 프로젝트</sub></td>
</tr>
</table>

<br>

<img src="https://img.shields.io/badge/Python-1F2937?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/JavaScript-1F2937?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
<img src="https://img.shields.io/badge/Node.js-1F2937?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/FastAPI-1F2937?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/PyTorch-1F2937?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/scikit--learn-1F2937?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/Docker-1F2937?style=flat-square&logo=docker&logoColor=white" alt="Docker">

</div>

---

## 한눈에 보기

<table>
<tr><td width="130" align="center"><b>관심 분야</b></td><td>금융 서비스 · 보안 · 머신러닝 / 딥러닝 · 블록체인</td></tr>
<tr><td width="130" align="center"><b>일하는 방식</b></td><td>기능을 만드는 데서 끝내지 않고 <b>평가셋을 직접 만들어 성능을 재고</b>, 약점을 찾아 고친 뒤 <b>배포까지</b> 가져갑니다</td></tr>
<tr><td width="130" align="center"><b>주요 경험</b></td><td>AI 금융 기사 통역 서비스 개발·배포 · 피싱 탐지 시스템 평가와 보안 강화 · 재료 현미경 이미지 분할 공모전 · 해수 기록 기반 산호 백화 예측 · 블록체인 송금 앱 백엔드</td></tr>
</table>

---

## 대표 프로젝트

### 금사통 — 온톨로지 기반 금융 이해력 지원 에이전트
<sub>Team NodeFi · 제4회 대한민국 청년 인재 양성 프로젝트 iM:POSSIBLE Challenger</sub>

<table>
<tr>
<td width="48%"><img src="https://raw.githubusercontent.com/yrrrkq/GEUMSATONG/main/docs/images/demo-preview.gif" alt="금사통 화면 미리보기"></td>
<td>

기사 주소 하나로 **내 수준에 맞는 용어 설명**, **원인→결과 흐름도**, **DART 공시 재무 데이터**, **다음 분기 재무 위험 예측**까지 보여 주는 웹 서비스

**내가 한 일**
- 웹 서비스 전체 개발 (Node.js · Express, 화면)
- LLM 한 번 호출로 초급·중급·고급 설명 동시 생성
- 위험 예측 모델: 71개 기업 2,293건, LightGBM, 목적이 다른 **2단계 경보** 설계
- Node + Python을 한 이미지로 묶어 **Docker · Railway 배포**

[저장소 보기 →](https://github.com/yrrrkq/GEUMSATONG)

</td>
</tr>
</table>

### SafeShield — AI 샌드박스 + 블록체인 기반 스미싱 탐지·검증 시스템

<table>
<tr>
<td width="48%"><img src="https://github.com/user-attachments/assets/718edbe5-f6d5-4b6f-be43-1daefc58b901" alt="SafeShield 데모"></td>
<td>

의심 URL을 AI 샌드박스에서 분석하고, 탐지된 위협을 블록체인에 올려 여러 검증자가 확정하는 시스템

**내가 한 일**
- 헷갈리는 정상 문자까지 넣은 **평가셋 110건**을 직접 만들어 측정
  → 기존 키워드 방식의 **스미싱 탐지율 26.7%** 라는 약점을 숫자로 확인
- 분석 서버가 내부망에 접속하지 못하게 막는 **보안 장치** 구현 — 차단 테스트 **37/37 통과**
- 빠진 의존성 때문에 AI가 조용히 꺼지던 문제 수정

[저장소 보기 →](https://github.com/yrrrkq/SafeShield)

</td>
</tr>
</table>

### KoMaP 공모전 — 고탄성 알루미늄 합금 현미경 이미지 상 분할
<sub>팀 Al13</sub>

광학현미경 이미지를 4개 상(Al · Al3Ni · Primary Si · Eutectic Si)으로 나누는 과제. 데이터는 학습 70장뿐인 **소규모 데이터** 환경입니다.

<table>
<tr><td width="110" align="center"><b>접근</b></td><td>팀의 U²-Net 앙상블(검증 80.03%)을 먼저 그대로 재현한 뒤, <b>오류를 상·해상도·경계별로 쪼개 분석</b></td></tr>
<tr><td width="110" align="center"><b>발견</b></td><td>틀린 픽셀의 76.6%가 상 경계 위에 있고, 이미지 해상도에 따라 잘 맞는 모델이 다름</td></tr>
<tr><td width="110" align="center"><b>개선</b></td><td>이미지 해상도에 따라 다른 모델 묶음을 쓰는 <b>해상도 인지 라우팅</b> + Si 상 투표 보정</td></tr>
<tr><td width="110" align="center"><b>결과</b></td><td>검증 mIoU <b>80.03% → 80.63%</b> (주최 측 참고 기준 약 75%) · 외부 데이터·사전학습 가중치 없이</td></tr>
<tr><td width="110" align="center"><b>기술</b></td><td>PyTorch, U²-Net, 앙상블 · TTA, Kaggle GPU(T4 ×2)</td></tr>
</table>

실험마다 "확인된 사실 / 가설 / 오류 분석"을 따로 기록하며 진행했습니다.

### 해수 기록으로 산호 백화 예측하기

수온·pH·해양열파 같은 **해수 관측 기록**으로 산호 백화가 일어날지 예측하고, 어떤 요인이 영향을 주는지 해석한 머신러닝 프로젝트

<table>
<tr><td width="110" align="center"><b>문제</b></td><td>처음 백화 심각도 4단계를 그대로 맞히려 하자 랜덤 포레스트 정확도가 <b>23%</b> — 무작위로 찍는 수준(25%)과 다르지 않았음</td></tr>
<tr><td width="110" align="center"><b>바꾼 것</b></td><td>과제를 <b>백화 발생 여부(2분류)</b> 로 다시 정의하고, 누적 열 스트레스 지표를 직접 만듦 — 12주 이동 DHW, 누적 DHW, 수온 변화량</td></tr>
<tr><td width="110" align="center"><b>발견</b></td><td>랜덤 포레스트는 정확도 64%였지만 사실상 전부 "백화"로 찍어 <b>백화가 없는 경우를 4%만</b> 맞힘 → 정확도만 보면 속는다는 것을 확인</td></tr>
<tr><td width="110" align="center"><b>개선</b></td><td>AdaBoost + 클래스 균형 맞추기(언더샘플링) + F1 기준 판정선 조정 → 정확도 <b>62.9%</b>, F1 <b>0.717</b>, 백화 없음 재현율 4% → <b>42%</b></td></tr>
<tr><td width="110" align="center"><b>해석</b></td><td>SHAP · 순열 중요도 · 부분 의존도로 요인 분석 (위도·경도·pH·수온 변화 순), 지도 시각화</td></tr>
<tr><td width="110" align="center"><b>기술</b></td><td>Python, scikit-learn, SHAP, pandas, folium</td></tr>
</table>

[저장소 보기 →](https://github.com/yrrrkq/modeling)

### Finance Compass — 유학생 생활비 송금·환전 앱 (XRPL)
<sub>팀 Xfer · 백엔드 담당</sub>

해외 유학생의 생활비 충전, 자동 환전, 여러 통화 보관, 소비 증빙 리포트를 XRPL 블록체인 위에서 처리하는 앱

- **기술**: FastAPI · PostgreSQL · SQLAlchemy · xrpl-py · React Native(Expo) · Docker
- [저장소 보기 →](https://github.com/yrrrkq/XRPL_Project)

---

## 기술 스택

| 구분 | 사용해 본 기술 |
|---|---|
| 언어 | Python, JavaScript |
| 백엔드 | Node.js · Express, FastAPI |
| 프론트엔드 | HTML · CSS · JavaScript |
| AI · 데이터 | PyTorch, scikit-learn, LightGBM, XGBoost, pandas, SHAP, folium |
| LLM | Groq(Llama 3.3 70B), Google Gemini |
| 데이터베이스 · 배포 | PostgreSQL, Docker, Railway, Kaggle · Colab GPU |
