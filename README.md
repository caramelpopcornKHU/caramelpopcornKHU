# 정형민 · 공간 데이터 · GIS 개발자

저는 공간데이터, 지도, GIS 개발자입니다. 게임학부에 재학하며 Java, C++, 이산수학, 자료구조, 컴퓨터 구조 등 개발에 대한 기본기를 쌓았고, 가상의 게임을 창조하는 것보다 현실의 문제를 해결하는 학문에 관심이 생겨 공간정보와 GIS를 다루는 경희대학교 지리학과에 편입했습니다.

지리학과에서는 여러 GIS 툴과 Python, R을 사용하여 공간 통계 및 데이터 분석을 진행했습니다. 공간 데이터를 다룰 수 있게 되니 공간 데이터를 활용한 서비스에 다시 흥미가 생겨 LX 공간정보 개발자 과정을 수료했고, 현재는 지도 서비스, 대규모 공간 정보 처리, HD Map 기술 등을 AI와 함께 분석하고 만들어 나가고 있습니다.

[포트폴리오](https://caramelpopcornkhu.github.io) · [기술 블로그](https://caramelpopcorn.tistory.com/) · [이메일](mailto:hyungmin3739@gmail.com)

## 대표 프로젝트

### 전국 지도 서비스

`개인` `2026.12` `PostGIS · Spring · Elasticsearch · FastAPI · MapLibre`

[![전국 지도 서비스 전체 아키텍처: 공공데이터 적재부터 타일·장소·주소 서버, 웹 지도까지](docs/images/korea-map-architecture.webp)](docs/images/korea-map-architecture.webp)

### 전국 지오코더

`개인` `2026.12` `Python · PostGIS · FastAPI`

[![지오코더로 만든 택시 호출 시연](https://raw.githubusercontent.com/caramelpopcornKHU/korea-address-geocoder/HEAD/docs/img/taxi_demo.gif)](https://youtu.be/S4eC5KRsiVo)

상용 지오코딩 API 없이 공공데이터로 만든 주소 ↔ 좌표 변환 서버입니다.

[GitHub](https://github.com/caramelpopcornKHU/korea-address-geocoder) · [시연 영상](https://youtu.be/S4eC5KRsiVo)

### 아이119 · 소아 응급실 안내 앱

`6인 팀 팀장` `2025.09 – 2025.11` `Python · Gemini API · GeoServer · Kotlin`

'진료 중' 표시만 보고 갔다가 아이가 진료받지 못하는 일을 줄이려고, 응급실 공지를 AI로 읽어 소아 진료 가능 여부를 지도에 보여 줍니다.

<p>
  <img src="https://raw.githubusercontent.com/caramelpopcornKHU/child119/HEAD/docs/images/app-emergency-map.jpg" width="30%" alt="응급실 지도: 병상 여유와 소아 진료 제한 표시">
  <img src="https://raw.githubusercontent.com/caramelpopcornKHU/child119/HEAD/docs/images/app-emergency-list.jpg" width="30%" alt="응급실 목록: 진료 조건, 소요 시간, 전화·길찾기">
  <img src="https://raw.githubusercontent.com/caramelpopcornKHU/child119/HEAD/docs/images/app-chatbot.jpg" width="30%" alt="AI 챗봇: 아이 정보와 주변 응급실 안내">
</p>

[상세 기록](https://caramelpopcornkhu.github.io/projects/p06-child119/) · [GitHub](https://github.com/caramelpopcornKHU/child119) · [배포 과정](https://caramelpopcorn.tistory.com/2)

### 서울시 노인수요시설 공간 분석

`개인` `2024 봄학기` `R · QGIS · GeoDa · ArcGIS`

경로당·병원·복지관 같은 노인 시설이 서울 어디에 몰려 있고 어디가 비어 있는지 분석한 연구 포스터입니다. **대한지리학회 청년 학술대회 포스터 공모전 우수상**을 받았습니다.

<a href="https://caramelpopcornkhu.github.io/images/p02/poster.webp"><img src="https://caramelpopcornkhu.github.io/images/p02/poster.webp" width="50%" alt="학술 포스터: 서울시 노인수요시설의 공간적 상황 탐색"></a>

- 시설 약 1.9만 개와 공원 1,884곳의 데이터를 정제하고 좌표로 변환
- Moran's I · 커널밀도 · 2SFCA · LISA로 강남·서초 권역 집중을 확인

[상세 기록](https://caramelpopcornkhu.github.io/projects/p02-seoul-senior-2sfca/)

### GEO-SOM을 활용한 서울시 건축물 군집 분석

`3인 팀 팀장` `2025.03 – 2025.06` `Python · GEO-SOM · K-Means · Gap Statistic`

인구·소득 같은 사회 변수 대신 건물의 물리적 특성으로 서울을 다시 나눠 보려 한 수업 프로젝트입니다. 서울 건물 42만 동의 용적률·건폐율·높이·층수·나이를 GEO-SOM으로 학습시킨 뒤, 건물 좌표와 군집 중심좌표에 K-Means를 적용해 14개 군집으로 정리했습니다. 주제를 제안하고 프로젝트 구조를 기획했습니다.

<img src="https://caramelpopcornkhu.github.io/images/p05/final-clusters.png" width="70%" alt="서울시 건축물 최종 14개 군집 지도">

[상세 기록](https://caramelpopcornkhu.github.io/projects/p05-geosom-retrospective/) · [GitHub](https://github.com/caramelpopcornKHU/GIS_Project)

**그 밖의 프로젝트:** [원격탐사 토지피복분류](https://caramelpopcornkhu.github.io/projects/p01-landsat-landcover/) · [머신러닝 교통수단 선택 예측](https://caramelpopcornkhu.github.io/projects/p03-mobility-choice-ml/) · [드론 사진측량 3D 모델링](https://caramelpopcornkhu.github.io/projects/p04-drone-3d-modeling/)
