# Backend README file
## 백엔드 포지션 팀원
|  이름  |     이메일         |
| :---:  |    :---:           |
| 장서우 | serajang1679@gmail.com |
| 장훈 | wkdal904@naver.com |

## 목차
* [DB](#1-db)
  - [테이블 구조도](#테이블-구조도)
  - [테이블 설명](#테이블-설명)
  - [관련 파일](#관련-파일)
* [API](#2-api)
  - [API 명세서](#api-명세서)
  - [Flask-restx](#flask-restx)
  - [관련 파일](#관련-파일)
* [Docker](#3-docker)
  - [Docker 실행 명령어](#docker-실행-명령어)
---
## 1. DB
### 테이블 구조도   
  ![gokuma_ERD](uploads/132a7490c7850838ec37381e26e00101/gokuma_ERD.png)

### 테이블 설명
- User: 유저 정보
- ShoppingList: 장보기 리스트
- Recipe: 레시피 기본 정보
- RecipeIngrd: 레시피에 들어있는 재료
- RecipeProcess: 레시피 과정
- IngrdCategory: 재료 카테고리
- Ingredients: 재료 정보
- Refrigerator: 냉장고
- Bookmark: 즐겨찾기 리스트
- UserLike: 레시피 좋아요


### 관련 파일
> models_db.py : sqlalchemy ORM 구조 확인

---

## 2. API
### API 명세서
- [Swagger](https://app.swaggerhub.com/apis/Gokuma/gokuma_api_docs/1.0.0#/)
- 5000번 포트 /api-docs 에서도 확인 가능

### flask-restx
- Swagger를 내장해 REST API를 문서화해주는 Flask 확장 프레임워크
- [docs](https://flask-restx.readthedocs.io/en/latest/swagger.html)
- [참고자료](https://justkode.kr/python/flask-restapi-2)


### 관련 파일
> back/api/bookmark.py : 즐겨찾는 레시피 관련 api   
> back/api/user.py : user 관련 api
> back/api/recipe.py : 메인 추천 레시피 관련 api + 재료 인식 api
> back/api/recipe_related.py : 다양한 추천 레시피 api
> back/api/refrigerator.py : 냉장고 관련 api
> back/api/shoppingList.py : 장보기 리스트 관련 api
> back/api/userlike.py : 레시피 좋아요 관련 api
> back/ai/ingrds_detect.py : 재료 인식 인공지능 모델 적용 api
   
> back/api_model: swagger 문서에 정의되는 request body parameter model 정의


## 3. Docker
### Docker 실행 명령어

#### docker-compose 실행

`$ docker-compose up -d`

- -d 옵션: 백그라운드 실행

#### 서버 종료 하기

`$ docker-compose down`

#### 서버 전체 삭제 하기

`$ docker rmi $(docker images -q)`

- 서버를 종료해야 삭제가 가능합니다.

#### 생성된 컨테이너 확인

`$ docker ps`

#### 위에 생성된 컨테이너 중 원하는 컨테이너 cmd창 열기

mac > `$ docker exec -it {container 이름} /bin/bash`  
window > `$ docker exec -it {container 이름} //bin//bash`

#### 배포 하기

`$ docker-compose -f docker-compose.prod.yml up -d`

- 개발 서버 도커 이미지가 있다면 상단 서버 삭제하기 명령어를 통해 삭제 후 실행