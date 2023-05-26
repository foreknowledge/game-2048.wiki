# 프로젝트 설명

### 주제 선정

React+JavaScript까지 공부한 뒤, TypeScript는 직접 뭔가를 만들면서 공부하는게 빠르겠다 싶어 시작한 프로젝트 입니다. <br />
주제를 고민하다가 평소에 즐겨하던 2048 게임을 만들면 재미있겠다 싶어 Figma로 간단히 프로토타입과 색상 테마를 정한 뒤 개발에 들어갔습니다.

### 목표

- TypeScript를 배운다
- React로 미니게임을 만들어본다

### 사용 기술

- Create React App
- TypeScript
- CSS Module

# 구현

## 0. 모델링

- Card : 카드 숫자 관리
- Field : 카드 위치 & 이동 관리
    - Square : 2차원 배열을 추상화한 자료구조
- Score : 점수 관리
- Game : Card, Field, Score 가지고 게임을 실행

## 1. 게임 로직 만들기

게임의 주요 로직은 Field에 있습니다.

### 새로운 카드 생성



## 2. 