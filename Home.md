**#include <iostream> **
**using namespace std;**

**1. iostream 이라는 헤더파일 사용**

cout 함수를 사용하기 위해 **"iostream"(input/output stream** 이라는 뜻) 인용


**2. 이름공간(namespace)**
* namespace std : 표준 네임 스페이스 사용

* 소속을 나타냄 - 변수 이름이나 함수 이름과 같이 명칭을 사용하는 공간
  -> 영희네 강아지와 철수네 강아지 구분
  네임스페이스라는 소속 공간에 따라서 변수나 함수가 같은 이름임에도 다른 식으로 구분이 될 수 있다는 것

* [namespace]::[변수 혹은 함수]

* namespace가 하나의 객체 단위

A,B 라이브러리에서 각각 ABC()라는 함수를 만들었을때 
A::ABC()
B::ABC() 
