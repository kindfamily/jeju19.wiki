# #1~44과정에서 알게 된 내용 정리

# django + PostgreSQL + react-native + aws(rds,s3,ec2)
** 장고기반으로 할수 있는 기술 목표점
![001](https://user-images.githubusercontent.com/12974446/52387189-8be13d00-2acc-11e9-9f54-76ab8ee55687.jpeg)

## django 업데이트 일정

![52118848-c5442380-265a-11e9-8b9c-9727b8df2116](https://user-images.githubusercontent.com/12974446/52633162-e7655d80-2f06-11e9-8107-1256f904bda1.jpeg)

# 참고 레퍼런스 문서 & 커뮤니티

[장고( 기본 튜터리얼만 한글로 지원 )](https://docs.djangoproject.com/ko/2.1/intro/) 

[생활코딩 전체강좌](https://seomal.org/)

[django 자습서](https://wikidocs.net)

[ask장고](https://www.askcompany.kr/r/sections/72d2474/)

[개발 바보들의 놀이터](https://www.devpools.kr/2017/02/05/%EC%B4%88%EB%B3%B4%EC%9A%A9-git-%EB%90%98%EB%8F%8C%EB%A6%AC%EA%B8%B0-reset-revert/)  
  
  
# 미션1 - crud ( 작동가능 )

[참고블로그](https://rayed.com/posts/2018/05/django-crud-create-retrieve-update-delete/
)  

# 미션2  cra ( 진행중 )

[참고블로그1->](https://velog.io/@killi8n/Django-React-%EB%A1%9C-%EC%B2%AB-%ED%99%94%EB%A9%B4-%EB%9D%84%EC%9B%8C%EB%B3%B4%EA%B8%B0-55jm970olw)
[따라한깃헙](https://github.com/tuntunkimpo/djcra
)블로그 내용대로 했으나 잘 안되었음

[참고블로그2](https://blog.rousek.name/2018/10/13/using-create-react-app-with-django/)아직 시도안해봄


[creat react app 설명 유튜브1](https://youtu.be/_Lf23lO13eI)

[creat react app 설명 유튜브2](https://youtu.be/s2knmog2j1U)

# 미션3  ajax ( 아직 안해봄 )
[참고유튜브](https://www.youtube.com/playlist?list=PLl7A6RG4XKeZgn0-oUs8khsXTTRhI9xoN)

[참고블로그](https://wayhome25.github.io/django/2017/06/25/django-ajax-like-button/)

### ajax로 가능할 것 같은 기능
1. 좋아요
2. 펄로우
3. 무한스크롤
4. 댓글추가 기능 구현




# 미션4  react-native ( 아직 안해봄 )
[참고블로그](https://medium.com/@hassanabid/creating-react-native-apps-with-django-rest-api-59e8417865e9)

## serializing 

[참고할내용1](https://docs.djangoproject.com/en/2.1/topics/serialization/)
[참고할내용2__노마드코더](https://academy.nomadcoders.co/courses/enrolled/216935)


# 기타 부수적으로 알게된 내용들

[슈퍼효율적인아이콘사이트](https://docs.djangoproject.com/en/2.1/topics/serialization/
)

## npx npm  설치 안되어있을때 

[스택오버플로우](https://stackoverflow.com/questions/34974535/install-latest-nodejs-version-in-ubuntu-14-04#34974626)

```
#apt-get 업데이트
sudo apt-get update

#curl 업데이트
sudo apt-get install curl

#node 설치
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

#nodejs 설치
sudo apt-get install -y nodejs
```





## 유용한 사이트__개발자로드맵
https://github.com/devJang/developer-roadmap/blob/master/readme.md?sfns=mo

## github
깃 충돌 브랜치에 대한 수업 (생코)
https://www.facebook.com/218158748272233/posts/2094968890591200/

ms인수이후 달라진점
projects todolist 기능 > 마치 트렐로 같은 ㅋㅋ
private 기능 지원
pages 유료화 ( private 저장소에서만 그런듯 )
marketplace
explore


## django + 외부 db 
[postgress](https://docs.djangoproject.com/ko/2.1/intro/tutorial02/)

## grid, reset css

[grid](https://developer.mozilla.org/ko/docs/Web/CSS/CSS_Grid_Layout/Basic_concepts_of_grid_layout
)

[reset css 에릭마이어](https://meyerweb.com/eric/tools/css/reset/)




## slack 공부 유튜브
https://www.youtube.com/playlist?list=PLRx0vPvlEmdAtVOoFv9AWC34xK6Iez_3-

## name을 이용하면 좀더 효과적으로 url을 사용할수 있다
![2019-01-25 1 26 11](https://user-images.githubusercontent.com/12974446/51725343-f8a81080-20a4-11e9-9608-5c3d72b26e4c.png)
![2019-01-25 1 26 29](https://user-images.githubusercontent.com/12974446/51725378-1ffedd80-20a5-11e9-91da-2e6844b04ff8.png)

## 아직 해결 못하고 미뤄둔 일
update.html, write.html 파일을 하나로 합치는 방법 찾기

로컬pc 설정


## 애자일 개발
[설명블로그](https://kangsunseng.tistory.com/498)

범재님 설명: 

기획-설계-개발-테스트-완료

이것을 굉장히 작고 짧게 반복하게 만들어서

기획-설계-개발-테스트-피드백-> 다시 기획-설계-개발...

하는 방식

좀더 조각조각으로 나눠서 개선해 나가는 방식

## 로컬에서 장고 테스트할때 쓸만한 서버들

호스팅서비스
https://www.iwinv.kr/account/web_host.html

파이썬 장고 기반이라면 독립적인 서버가 필요할테니
[vultr](https://www.vultr.com/pricing/ )

[AWS LightSail](https://aws.amazon.com/ko/lightsail/pricing/) 

그리고 무료로 서버를 쓰시고 싶다면 heroku를 이용한 방법도 추천드립니다.
[heroku](https://devcenter.heroku.com/articles/deploying-python)
