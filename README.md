# Streaming Algorithm Comparison

## 프로젝트 개요

빅데이터분석 과제 4: 스트리밍 알고리즘 2종 구현 및 정확도/메모리 트레이드오프 분석

MovieLens 1M 데이터셋을 활용하여 Bloom Filter와 Count-Min Sketch를 직접 구현하고 성능을 비교한다.

## 구현 알고리즘

- Bloom Filter
- Count-Min Sketch

## 데이터셋

- MovieLens 1M Dataset
- 전체 레코드: 1,000,209개
- 고유 영화 ID: 3,706개
- 출처: https://grouplens.org/datasets/movielens/1m/

## 실험 내용

- 스트리밍 데이터 처리
- Ground Truth 기반 정확도 검증
- 메모리 사용량 측정
- 전체 처리 시간 및 초당 처리량 측정
- 파라미터 비교 실험
- 정확도와 메모리의 트레이드오프 분석
- 실험 결과 시각화

## 실행 방법

1. Streaming_Algorithm_Comparison.ipynb 파일을 연다.
2. Open in Colab 버튼을 클릭한다.
3. Google Colab에서 런타임 연결을 진행한다.
4. 런타임 메뉴에서 모두 실행을 선택한다.

데이터셋은 실행 시 공식 서버에서 자동으로 다운로드되므로 별도의 파일 업로드나 개발 환경 설정이 필요하지 않다.

## 개발 환경

- Google Colab
- Python
- NumPy
- Pandas
- Matplotlib
- Hashlib
- Requests
