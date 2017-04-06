## 설치 방법

1) `whale://extensions` 페이지 열기

2) `압축 해제 된 앱 로드` 선택

![image.png](https://media.oss.navercorp.com/user/18/files/e0d26564-0e2c-11e7-94b1-6d47c4edead0)

3) 익스텐션 소스의 폴더 선택

![image.png](https://media.oss.navercorp.com/user/18/files/f11076b4-0e2c-11e7-993b-3aba86b416e3)

4) 익스텐션 설치 확인

![image.png](https://media.oss.navercorp.com/user/18/files/0a3101a4-0e2d-11e7-8eb5-0fb2bab6ba77)


## 디버깅 방법
* 사이드바 익스텐션의 경우, 사이드바 패널에서 우클릭 > 요소보기

![image.png](https://media.oss.navercorp.com/user/18/files/40bc5c1e-0e2d-11e7-80ec-4137936a3bff)

* 백그라운드 스크립트 디버깅
  * `whale://inspect` 접속
  * `Extension` > 개발중인 익스텐션 선택 
  * `Source` 탭에서 백그라운드 스크립트 디버깅 가능
![image.png](https://media.oss.navercorp.com/user/18/files/7fa170fe-0e2d-11e7-9402-538293aacb71)

* content script 디버깅
  * 아래와 같이 특정 url 에 js 나 css를 injection 한다면 
![image.png](https://media.oss.navercorp.com/user/18/files/25eb21f8-0e2e-11e7-8c6f-1c71d9cfab07)
  * 해당 페이지에서 디버거 실행
  * `Source` 탭에서 `Ctrl+O` 로 content script 를 선택하면
![image.png](https://media.oss.navercorp.com/user/18/files/5dcfef0e-0e2e-11e7-9527-cabe957718d3)
  * 아래와 같이 해당 소스 디버깅 가능
![image.png](https://media.oss.navercorp.com/user/18/files/74c4ad62-0e2e-11e7-9831-c77bfa0808f9)