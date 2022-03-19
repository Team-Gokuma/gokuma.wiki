# Data README file
## 인공지능 포지션 팀원
|  이름  |     이메일         |
| :---:  |    :---:           |
| 전현호 | sush0506@naver.com |
| 백정하 | junghabaek@gmail.com |

## 목차
* [Data](#1-data)
  - [데이터셋](#데이터셋)
  - [데이터 전처리](#데이터-전처리)
  - [크롤링](#크롤링)
* [YOLO](#2-yolo)
  - [라벨링](#라벨링)
  - [YOLOv5](#yolov5)
* [Recommendation](#3-recommendation)
  - [추천 알고리즘 소개](#추천-알고리즘-소개)
---
## 1. Data
### 데이터셋   
- [건강 관리를 위한 음식 이미지](https://aihub.or.kr/aidata/27674)
- [상품 이미지](https://aihub.or.kr/aidata/34145)  

### 데이터 전처리
- `Jupyter Notebook`을 사용하여 데이터셋을 분석 및 점검하고 서비스에 사용할 81개의 클래스를 선정
- 진행과정 : [데이터_전처리.ipynb](https://drive.google.com/file/d/1wwNWlVND_1-R4y7S_3R6Lqs32nTDD2KL/view?usp=sharing)

### 크롤링
- `Selenium`을 사용하여 YouTube에서 관련 레시피 동영상 링크를 수집
- 진행과정 : [crawlingYoutube.ipynb](https://drive.google.com/file/d/1Nn4oxKJg78h3GvveV3KRZPLrAoGR8jtQ/view?usp=sharing)


## 2. YOLO
### 커스텀 데이터셋
- 학습 준비
  - 학습 이미지(.jpg)
  - 라벨링 데이터(.txt)
  - data.ymal : 학습 이미지의 경로 및 클래스의 개수, 클래스 명 지정
  - hyp.yaml : 하이퍼 파라미터를 지정
- 데이터셋 폴더 구조
</br>
![image](uploads/42d7cb55821b0f44fdb8b563b00e9e77/image.png)


### YOLOv5
> YOLO는 단일 단계 방식의 객체 탐지 알고리즘으로, 이미지를 한 번만 보는 것으로 보다 빠르게 이미지에서 객체를 탐지하는 모델이다. 통합된 모델을 사용하여 사용하기 간단하며 실시간 객체 탐지 또한 가능하다. YOLOv5는 가장 최신의 버전으로 이전 버전들보다 낮은 용량과 빠른 학습속도를 자랑한다.
- 모델 학습 : yolov5/train.py

`$ python3 train.py --img 640 --weights yolov5n.pt --batch 32 --epochs 100 --hyp hyp.gokuma.yaml 
--name gokuma --optimizer Adam --data gokuma.yaml
`
```
--img : 학습에 사용되는 이미지 사이즈 조정
--weights : 전이학습(Transfer Learning)으로 사용할 pre-trained 모델
--batch : batch 사이즈 조정
--epochs : 전체 학습 epochs 수 조정
--hyp : 학습에 사용될 하이퍼 파라미터값들을 직접 설정해둔 yaml파일
--name : wandb.ai에서 확인할 수 있는 모델 이름
--optimizer : optimizer 지정(default=SGD)
--data : 학습에 사용할 데이터의 경로 및 클래스 정보가 있는 yaml파일
```
- detection
> back/ai/ingrds_detect.py : pytorch를 사용하여 모델을 불러와 이미지를 적용시키고, 결과에서 원하는 추론값으로 반환


## 3. Recommendation
### 추천 알고리즘 소개
1. 식재료를 가장 많이 포함하는 레시피
> Jaccard 유사도를 사용해 레시피의 개수 만큼만 연산하여 시간복잡도를 줄임
2. 즐겨찾는 레시피로 이용자의 취향을 분석한 레시피
> 레시피 설명글, 카테고리 등의 특징을 TfidfVectorizer로 벡터화하고 이를 통해 Cosine 유사도를 구하여 즐겨찾는 레시피에 있는 레시피들과 비슷한 레시피를 추천해준다.
3. 이용자들에게 가장 인기가 많은 레시피
4. 에디터가 추천해주는 레시피
5. 난이도별 추천 레시피
6. 조리시간별 추천 레시피
- 관련 파일 : [recipe_recommendation.ipynb](https://colab.research.google.com/drive/18VR52mN0rZK9foFL_Wgg1URz58FaTn3w?usp=sharing)