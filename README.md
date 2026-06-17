# 서울 치킨집 생존 분석 🍗

"치킨집은 정말 3년 안에 망할까?" — 공공데이터로 서울 치킨집의 생존과 폐업을 분석한 프로젝트.

## 데이터

| 출처 | 내용 |
|---|---|
| LOCALDATA | 전국 일반·휴게음식점 인허가 데이터 (개업일·폐업일·업태·주소) |
| KOSIS | 동별 인구·연령 구조 (2015–2025) |
| KOSIS Open API | 구별 주민등록인구·1인가구 |

원본 CSV 다운로드 링크와 전처리 과정은 노트북 상단에 있다. LOCALDATA 원본에서 상호·업태 패턴으로 **치킨집만 골라내고**, 행정동 인구 데이터와 결합해 점포 단위 데이터셋을 만든다.

## 분석 파이프라인

1. **EDA** — 변수 분포, 프랜차이즈 vs 개인 (t-검정), 브랜드 등급 vs 3년 생존 (카이제곱), ANOVA + Tukey HSD, 동네 특성과 생존기간 상관분석, PCA
2. **폐업 타이밍 분석** — 개업 후 몇 개월째에 폐업이 몰리는지
3. **생존분석** — Cox 비례위험 모델로 생존에 영향을 주는 요인 추정, 브랜드별 생존곡선 비교
4. **폐업 예측** — 여러 분류 모델 성능 비교
5. **치킨 지수** — 동네별 치킨집 생존 환경을 요약한 지표 제작

차트와 결과는 [chicken_survival.ipynb](chicken_survival.ipynb)에 출력과 함께 담겨 있다.

## 실행

```bash
pip install pandas numpy scipy statsmodels scikit-learn lifelines matplotlib seaborn requests
jupyter notebook chicken_survival.ipynb
```

- 원본 CSV를 노트북과 같은 폴더에 두고 실행
- KOSIS Open API 키 필요 (`KOSIS_API_KEY` 변수에 입력, [kosis.kr](https://kosis.kr)에서 무료 발급)
