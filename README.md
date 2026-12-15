# 공간 데이터 분석 · 지도 서비스 개발

지리학을 전공하고, 데이터를 모아 분석하고 지도 위에 올리는 일을 해 왔습니다.<br>
잘 된 부분과 못 한 부분을 함께 기록합니다. 프로젝트 6개의 자세한 정리는 [포트폴리오 블로그](https://caramelpopcornkhu.github.io)에 있습니다.

## 대표 프로젝트

| 무엇을 풀었나 | 내가 한 일 | 링크 |
|---|---|---|
| **공공 주소 데이터로 만든 전국 지오코더** (2026.12)<br>주소를 좌표로(지오코딩), 좌표를 주소로(역지오코딩) 바꾸는 서버를 상용 API 없이 행정안전부 주소DB·내비게이션용DB·도로명주소 전자지도와 연속지적도로 직접 구축. 자체 지오코딩·역지오코딩 엔진을 써 보는 택시 호출 시연까지 만들었습니다 | 개인 프로젝트. 전국 주소 643만·필지 3,990만·건물 도형 1,068만의 대규모 공간정보 PostGIS 적재, 같은 평가셋 1,883건으로 외부 지오코딩 API 4곳과 비교(정답 91.0%·오답 0.4%, 외부 4곳은 정답 71–81%·오답 6.5–11%), 상가 4,834곳 역지오코딩 99.1% | [GitHub](https://github.com/caramelpopcornKHU/korea-address-geocoder) · [시연 영상](https://youtu.be/S4eC5KRsiVo) |
| **아이119** (2025.09 – 2025.11)<br>응급실 앱의 '진료 중' 표시만 보고 갔다가 아이가 진료를 받지 못하는 일을 줄이려고, 응급실이 올린 공지를 AI로 읽어 아이를 받을 수 있는지 지도에 보여 주는 앱 | 6인 팀 팀장. 응급실 공지를 모아 AI로 판정하는 자동화, 지도 데이터 서버(GeoServer) 클라우드 배포, 안드로이드 길 안내 화면 | [Blog](https://caramelpopcornkhu.github.io/projects/p06-child119/) · [GitHub](https://github.com/caramelpopcornKHU/child119) · [Tistory](https://caramelpopcorn.tistory.com/2) |
| **서울 건물 특성으로 동네 나누기** (2025.03 – 2025.06)<br>서울 건물 42만 동을 높이·층수·건물 나이 같은 물리적 특성만으로 묶어 보려던 수업 프로젝트를, 1년 남짓 뒤 코드부터 다시 확인한 회고 기록. 확인해 보니 결과는 건물 특성보다 위치로 나뉜 것에 가까웠습니다 | 3인 팀 팀장. 주제 제안, 코드 전체 작성·실행(AI 생성 코드 사용), 1년 남짓 뒤 결함 재현(회기동, 직접 실행)과 재검증(AI 도구 대리 실행 포함) | [Blog](https://caramelpopcornkhu.github.io/projects/p05-geosom-retrospective/) · [GitHub](https://github.com/caramelpopcornKHU/GIS_Project) |
| **서울시 노인수요시설은 어디에 몰려 있나** (2024 봄학기)<br>경로당·병원·복지관 같은 노인 시설이 서울 어느 동네에 몰려 있고 어디가 비어 있는지를 지도와 통계로 확인한 연구 포스터. 대한지리학회 청년 학술대회 포스터 공모전 우수상 | 개인 프로젝트. 데이터 수집·정제·주소 좌표 변환(R), 공간통계 분석 4종(GeoDa·QGIS·ArcGIS), 포스터 작성 | [Blog](https://caramelpopcornkhu.github.io/projects/p02-seoul-senior-2sfca/) |

그 밖의 프로젝트: [원격탐사 토지피복분류](https://caramelpopcornkhu.github.io/projects/p01-landsat-landcover/) · [머신러닝 교통수단 선택 예측](https://caramelpopcornkhu.github.io/projects/p03-mobility-choice-ml/) · [드론 사진측량 3D 모델링·시각화](https://caramelpopcornkhu.github.io/projects/p04-drone-3d-modeling/)

## 프로젝트에서 쓴 기술

- **언어:** Python · R · Kotlin
- **공간 분석·GIS:** QGIS · GeoDa · ArcGIS · Erdas Imagine · 2SFCA 접근성 분석 · GeoServer · iPhone LiDAR · Unity · 팀 공동: PostGIS · Pix4D · MeshLab
- **데이터 분석·ML:** pandas · numpy · scikit-learn · K-Means · Gap Statistic · GEO-SOM · LLM API (Gemini)
- **백엔드·인프라:** MongoDB · FastAPI · 클라우드 VM · cron · Google Colab · PostgreSQL(판정 결과 갱신)

도구마다 어느 프로젝트에서 무엇을 했는지는 [블로그 Skills](https://caramelpopcornkhu.github.io/#skills)에 있습니다.

## 학습

수업과 강의 실습으로 배운 것입니다. 실습 저장소에는 `[학습]` 표시(`topic: study`)를 달았습니다.

Java · C/C++ · Spring (Boot · MVC · MyBatis · JPA) · Vue · React · TensorFlow

## Contact

[Portfolio](https://caramelpopcornkhu.github.io) · [Tech blog (Tistory)](https://caramelpopcorn.tistory.com/) · [Email](mailto:hyungmin3739@gmail.com)
