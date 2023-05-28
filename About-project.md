# 프로젝트 설명

### 주제 선정

React+JavaScript 까지 공부한 뒤, TypeScript는 직접 뭔가를 만들면서 공부하자 싶어 시작한 프로젝트 입니다. <br />
주제를 고민하다가 평소에 즐겨하던 2048 게임을 만들면 재미있겠다 싶어 Figma로 간단히 프로토타입과 색상 테마를 정한 뒤 개발에 들어갔습니다.

### 목표

- TypeScript를 배운다
- React로 미니게임을 만들어본다

### 사용 기술

- Create React App
- TypeScript
- CSS Module

# 구현

## Core

### 모델링

- Card : 카드 숫자 관리
- Field : 카드 위치 & 이동 관리
    - Square : 2차원 배열을 추상화한 자료구조
- Score : 점수 관리
- Game : Card, Field, Score 가지고 게임을 실행

### Move and merge cards

2048의 주요 기능인 카드를 한 방향으로 움직이고 합치는 기능은 다음과 같다.<br>

예를 들어, 4x4 필드의 한 줄이 `[0, 2, 2, 2]`라고 하자. (편의상 카드가 없는 곳을 `0`으로 표현했다.)<br>
이 줄을 왼쪽으로 정렬 시킨다면, **(1) 같은 숫자를 합친 뒤 (2) 숫자를 왼쪽으로 이동시킨다.**<br>

즉, `[0, 2, 2, 2]` -> `[0, 4, 0, 2]` -> `[4, 2, 0, 0]` 이 되는 것이다.<br>

작성한 코드는 다음과 같다.<br>

```ts
class Field {
  ...

  private moveLeft() {
    // 각 행 별로 merge & move 시킨다.
    this.square.getRows().forEach((row, idx) => {
      const newRow = this.alignLeft(this.mergeLeft(row));
      this.square.setRow(idx, newRow);
    });
  }

  private mergeLeft(cards: (Card | null)[]): (Card | null)[] {
    const mergedCards = [...cards];
    const N = cards.length;

    for (let i = 0; i < N - 1; i++) {
      const card = mergedCards[i];
      if (card === null) continue;
      for (let t = i + 1; t < N; t++) {
        const other = mergedCards[t];
        if (other === null) continue;

        if (card.num === other.num) {
          const newCard = generateCard(card.num * 2);
          mergedCards[i] = newCard;
          mergedCards[t] = null;
        }
        break;
      }
    }

    return mergedCards;
  }

  private alignLeft(cards: (Card | null)[]): (Card | null)[] {
    const N = cards.length;
    const nonNullCards = cards.filter((card) => card !== null);

    return padRight(nonNullCards, N - nonNullCards.length);
  }
}

/**
 * items 오른쪽에 count만큼 null을 채운다.
 */
function padRight(
  items: readonly (Card | null)[],
  count: number
): (Card | null)[] {
  return [...items, ...Array(count).fill(null)];
}
```

좌측 정렬을 구현했으니, 상/하/우측 정렬은 이 함수들을 이용해 쉽게 구현할 수 있었다.

### Merge log



## View

### New, Move, Merge 애니메이션

