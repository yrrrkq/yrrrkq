안녕하세요, AI로 금융·보안 문제를 푸는 서비스를 만드는 김유림입니다.<br>
기능을 만든 뒤 직접 평가하고, 부족한 점을 찾아 고치는 과정을 중요하게 생각합니다.

<br>

### Tech Stack

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">

<br>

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

<table>
<tr>
<td width="48%"><img src="assets/komap-prediction.png" alt="KoMaP 현미경 이미지, 정답, 예측 비교"></td>
<td>

광학현미경 이미지를 4개 상(Al · Al3Ni · Primary Si · Eutectic Si)으로 나누는 과제. 학습 데이터 70장, **외부 데이터와 사전학습 없이** 진행

**결과 정리**
- 검증 mIoU **76.44% → 80.63%** (베이스라인 ResNet34 U-Net 대비, 주최 측 참고 기준 약 75%)
- 상별 IoU: Al 94.3 · Al3Ni 76.3 · Primary Si 91.6 · Eutectic Si 61.8
- 6단계 개선: U²-Net 도입 → 클래스 가중치 제거 → 라벨 보간 크롭 → 앙상블 → Si 덩어리 단위 투표 → 해상도별 앙상블
- 상 분율 자동 산출: 평균 절대 오차 1.6%p 이하, 상관계수 0.88 이상

</td>
</tr>
</table>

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
