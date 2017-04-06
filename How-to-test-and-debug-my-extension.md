## 설치 방법

1) `whale://extensions` 페이지 열기

2) `압축 해제 된 앱 로드` 선택

![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image1.png)

3) 익스텐션 소스의 폴더 선택

![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image2.png)

4) 익스텐션 설치 확인

![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image3.png)


## 디버깅 방법
* 사이드바 익스텐션의 경우, 사이드바 패널에서 우클릭 > 요소보기

![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image4.png)

* 백그라운드 스크립트 디버깅
  * `whale://inspect` 접속
  * `Extension` > 개발중인 익스텐션 선택 
  * `Source` 탭에서 백그라운드 스크립트 디버깅 가능
![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image5.png)

* content script 디버깅
  * 아래와 같이 특정 url 에 js 나 css를 injection 한다면 
![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image6.png)
  * 해당 페이지에서 디버거 실행
  * `Source` 탭에서 `Ctrl+O` 로 content script 를 선택하면
![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image7.png)
  * 아래와 같이 해당 소스 디버깅 가능
![image.png](https://github.com/naver/whale-developers/blob/master/docs/wiki_image8.png)