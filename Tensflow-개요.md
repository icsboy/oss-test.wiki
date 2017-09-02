# 프로젝트명 Learn how to React 
##### - 분야 정보: 페이스북과 인스타그램의 웹 UI를 개발할 때 사용하려고 만든 자바스크립트 라이브러리
##### - 사용 언어: javascript


# React JS 특징
### JSX(JavaScript XML)
##### - JSX는 React JS에서 확장자 명이기도 하고, JavaScript + XML 이라는 뜻을 갖고 있다. 이는 기존 XML을 허용하는 JavaScript 확장 문법으로 JavaScript에 마크업 코드(Markup Code)를 작성할 수 있게 허용한다. 예를 들어, JS 내에서 div DOM을 생성하려면
```
React.createEleemtn('div', {className: "commentBox"}, "Hello World)
```
와 같이 작성해야 하지만 JSX를 이용하면
```
<div className="commentBox"Hello World</div>
```
와 같이 사용할 수 있다.
### 가상 DOM(Virtual DOM)
실제 HTML의 DOM이 아닌 React에서 사용하는 Virtual DOM이란 것이 존재한다. Virtual DOM에는 ReactElement, ReactElement Factory, ReactNode, ReactComponent 그리고 ReactComponent Class가 있다.
### 단방향 데이터 플로우 (Unidirectional Data Flow)
