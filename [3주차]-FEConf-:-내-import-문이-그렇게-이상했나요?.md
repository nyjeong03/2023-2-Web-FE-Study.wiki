## FEConf : 내 import 문이 그렇게 이상했나요? https://www.youtube.com/watch?v=mee1QbvaO10

### 1. 우리가 쓰는 import문의 문제점
- 모듈 : 프로그램을 구성하는 구성요소. 관련된 데이터와 함수를 하나로 묶은 단위. 분리된 파일(대개 클래스나 특정 목적을 가진 여러 개의 함수로 구성되 라이브러리로 구성)
- 프레임워크 : 기본 뼈대. 라이브러리(모듈)이 포함되어 있음
- 모듈이 없었을 때 전역변수 `<scipt>`를 import하면 전역변수에 lodash, jQuery 등이 채워지는 형식으로 라이브러리를 관리함.
  - 참조의 문제점 : 변수 이름 중복(JavaScript는 파일마다 독립적인 파일 스코프를 가지고 있지 않고 하나의 전역객체를 공유하여 사용), 파일 가져오기 힘듦
  - lodash : array, collection, date 등 데이터의 필수적인 구조를 쉽게 다룰 수 있게 하는 JavaScript 라이브러리
  - jQuery : 자바스크립트 언어를 간편하게 사용할 수 있도록 단순화시킨 오픈 소스 기반의 JavaScript 라이브러리. jQuery를 이용하면 문서 객체 모델(DOM)과 이벤트에 관한 처리를 손쉽게 구현 가능
- CommonJS 모듈 시스템 : Node.js 서버를 위해 만드어진 모듈 시스템.
  - 이 모듈 안에 있는 `require()`함수로 라이브러리 호출 가능.
  - exports 객체 : 외부에 데이터를 공개하는데 사용되는 객체
  - require 함수 : 모듈 지정자로 다른 CJS 모듈에서 해당 스코프로 가져오는 함수
- 모듈 시스템의 장점
  - 파일 단위의 개발
  - 수많은 JS 파일로 분리 가능
  - 손쉬운 라이브러리 함수 재사용
- TypeScript(TSC)/ Babel의 트랜스파일링
  - 트랜스파일링 : 한 언어로 작성된 소스 코드를 비슷한 수준의 추상화를 가진 다른 언어(여기서는 CJS)로 변환하는 것
    - 예 : `import React from 'react';` -> `const React = require('react');`
    - vs 컴파일 : 한 언어로 작성된 코드를 다른 언어로 변환하하는 것

### 2. CommonJS의 문제점
- 언어 표준이 아니라서 지원되는 환경에서만 사용 가능
- 정적 분석의 어려움
  - 정적 분석 : 소스 코드의 실행 없이 정적으로 프로그램의 문제를 찾는 과정. 비 런타임 환경에서 수행
  - 예 : require()를 조건적으로 호출, require()의 대상이 동적으로 변함, 다른 변수에 require() 저장 후 사용
- 비동기 모듈 정의 불가능
  - 비동기 <-> 동기
- 조용한 require 함수 재정의

### 3. ECMAScript Modules(ESM) 장점
- 직관적으로 함수를 export/import 가능
  - export : 모듈의 함수, 객체, 변수를 다른 모듈에서 가져다 사용할 수 있도록 내보낼 때 사용
- 쉬운 정적 분석
- JavaScript파일을 줄여야하는 환경에서 사용 용이
- 쉬운 비동기 모듈(feat. Top-level await)
  - await : Promise(비동기 작업이 맞이할 미래의 완료 또는 실패와 그 결과값)를 기다리기 위해 사용. async function 내부에서만 사용 가능
- 언어 표준임

### 4. ESM의 문제점
- 비동기 함수 : 서버에 요청을 보냈을 때 응답 상태와 상관없이 다음 동작 수행. 비동기적 코드의 실행 결과는 동기적 코드가 전부 실행 되고 나서 값 반환. Promise나 Callback같은 함수로 반환
- 동기 함수 : 서버에서 요청을 보냈을 때 응답이 돌아와야 다음 동작 수행
- 비동기 함수(새 ESM 프로젝트)에서는 동기 함수(기존 CommonJS 프로젝트)를 호출하기 쉽고 동기 함수(기존 CommonJS 프로젝트)에서는 비동기 함수(새 ESM 프로젝트)를 호출하기 어려움
  - 예 : await import('react')

### 5. Node.js에서의 ESM 규칙
- package.jsondp module 타입 추가 => type이 module이면 ESM으로 동작. 패키지 하위의 모든 코드가 ESM으로 동작
- .cjs는 항상 CommonJS(type을 module로 설정하더라도), .mjs는 항상 ESM

### 6. 올바른 import문
- import하는 파일은 반드시 확장자가 명시되어야 함
  - 예 : `import {Componenet} from './MyComponent.js'`
- 올바른 TypeScript : .js로 import 하기
  - 예 : ./add.ts만 있다고 해도 ./add.js로 import해야 함

### 7. 서비스를 ESM으로 옮기기
- 옮기기 가능한 서비스
  - TypeScript를 사용하고 있지 않을 때. 또는 .js 확장자를 쓰는 것도 괜찮을 때
  - 사용하는 라이브러리가 ESM 환경을 지원할 때
  - Jest, Yarn Pnp, ts-node 등을 사용하지 않을 때
- 옮기는 방법
  - 패키지를 EMS으로 옮기기 : package.json에 type을 module로 
  - 파일 확장자 추가
  - require()을 import로 바꾸기
  - require()을 써야한다면 createRequire 사용