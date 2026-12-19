# Robot Anomaly Detection Using Reverse Distillation

## 1. Project Overview

로봇 및 산업 설비의 이상 상태를 탐지하기 위한 딥러닝 기반 이상 탐지 모델 실습 프로젝트입니다.

Reverse Distillation 기반의 Teacher-Student 구조를 학습하고, 정상 데이터의 특징을 활용하여 이상을 탐지하는 원리를 이해하는 것을 목적으로 진행했습니다.

## 2. Tech Stack

- Python
- PyTorch
- Deep Learning
- Computer Vision
- Jupyter Notebook

## 3. Model Architecture

Reverse Distillation은 Teacher 모델에서 추출한 특징을 Student 모델이 복원하도록 학습하는 이상 탐지 방법입니다.

- **Teacher Encoder:** 입력 이미지의 특징 추출
- **Bottleneck:** 추출된 특징을 압축하고 전달
- **Student Decoder:** Teacher의 특징 복원
- **Anomaly Detection:** Teacher와 Student의 특징 차이를 활용한 이상 탐지

## 4. Implementation

- 입력 데이터 및 전처리 과정 확인
- Teacher-Student 모델 구조 분석
- 모델 학습 과정 및 손실 함수 이해
- 특징 차이를 활용한 이상 탐지 원리 학습

## 5. Results

실험 결과 및 이상 탐지 시각화 자료 추가 예정

## 6. What I Learned

- CNN 기반 이미지 특징 추출 원리
- Teacher-Student 모델의 역할과 구조
- Bottleneck을 통한 특징 전달 과정
- 특징 복원 오차를 활용한 이상 탐지 원리

## 7. Future Work

- PyTorch 기반 모델 구조 직접 구현
- 정상 및 이상 데이터에 대한 정량적 성능 평가
- 다양한 산업 환경의 이미지 데이터를 활용한 모델 검증

## 8. Project Background

본 프로젝트는 로봇 AI 및 딥러닝 기반 이상 탐지 교육 과정에서 진행한 실습 프로젝트입니다. 제공된 실습 코드를 바탕으로 모델 구조와 이상 탐지 원리를 학습했습니다.
