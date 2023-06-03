# 프로젝트 설명

### 프로젝트 목표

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

2048 게임의 메인 동작인 카드를 한 방향으로 움직이고 합치는 기능이 있습니다.

예를 들어, 4x4 필드의 한 줄을 `[0, 2, 2, 2]`라고 한다면, 왼쪽으로 이동 시켰을 때 `[4, 2, 0, 0]`이 됩니다.<br>
이는 같은 숫자를 만나면 숫자를 합친 뒤(merge), 한 쪽으로 몰아넣는(align) 방식으로 만들었습니다.

그림으로 표현하면 다음과 같습니다.

<img width="200" alt="Screenshot 2023-06-03 at 12 53 54 AM" src="https://github.com/foreknowledge/game-2048/assets/29790944/570ee7a1-64e5-483d-864b-ffc0b7147f98">

코드는 다음과 같습니다.

```ts
class Field {
  ...

  private moveLeft() {
    // 각 행 별로 merge & align 시킨다.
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

우측 정렬은 이미 구현한 `mergeLeft`, `alignLeft` 를 이용해 구현할 수 있습니다.

```js
  private mergeRight(cards: (Card | null)[]): (Card | null)[] {
    return this.mergeLeft(cards.reverse()).reverse();
  }

  private alignRight(cards: (Card | null)[]): (Card | null)[] {
    return this.alignLeft(cards.reverse()).reverse();
  }
```

이 방식으로 기존 예시인 `[0, 2, 2, 2]`를 오른쪽으로 이동 시키면 아래 그림에서처럼 `[0, 0, 2, 4]`가 됩니다.

<img width="450" alt="Screenshot 2023-06-03 at 12 55 15 AM" src="https://github.com/foreknowledge/game-2048/assets/29790944/76bebd92-dd2c-4409-b4aa-06835229dc29">

좌우 이동이 row를 기준으로 이동시키는 것이라면, 상하 이동은 column을 기준으로 같은 작업을 하면 됩니다.<br>
즉, 위쪽 이동(moveUp)은 column을 기준으로 `mergeLeft`, `alignLeft`를, 아래쪽 이동(moveDown)은 column을 기준으로 `mergeRight`, `alignRight`을 수행하는 것입니다.

### Merge log

MergeLog는 Field에서 점수를 어떻게 계산하는지 모르게 하기 위해 만들어진 개념입니다.

2048에서 점수 계산은 합쳐진 카드의 숫자의 합 만큼 점수가 증가하는 시스템입니다.<br>
그러기 위해서 한 번 이동 할 때마다 어떤 카드가 합쳐졌는지 알아야 했습니다. 어떤 카드가 합쳐졌는지는 Field가 알고 있는 정보이지만, Field에서는 '점수'에 대해 모르게 하고 싶었습니다.
이를 어떻게 해결할 수 있을지 고민하다가 Field가 변경될 때마다 변경 로그를 남겨서 외부에서 그 로그를 가지고 필요한 정보를 도출하게끔 하면 좋겠다 싶었습니다. 좀 더 일반적으로 보면 모든 변경(이동, 병합) 로그를 다 저장하는 게 좋겠지만 지금 당장은 '병합'에 대한 정보만 필요하기 때문에 mergeLog로 개념을 잡고 매 턴 마다 어떤 카드들이 병합되었는지를 기록하도록 했습니다.

모든 카드는 고유한 id를 가지고 있습니다.<br>
병합이 일어나는 곳에서 `mergeLogs`에 데이터를 추가합니다.<br>

```ts
interface MergeLog {
  // 병합 재료가 된 카드들의 id
  cardIds: [number, number];
}

class Field {
  private mergeLogs: { [cid: number]: MergeLog } = {};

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
          // 병합 된 경우 mergeLog에 추가
          this.mergeLogs[newCard.id] = { cardIds: [card.id, other.id] };
        }
        break;
      }
    }

    return mergedCards;
  }
}
```

이제 밖에서는 `mergeLogs`를 이용해 점수를 계산하면 됩니다.

```ts
calcScore(): number {
  // 현재 필드의 모든 카드에 대해 mergeLog가 있다면 그 카드의 숫자를 모두 더한다.
  return this.field
    .getAllCards()
    .map((card) => {
	  const mergeLog = this.field.getMergeLog(card.id);
	  if (mergeLog) return card.num;
	  else return 0;
    })
    .reduce((sum, current) => sum + current);
}
```

뒤에 소개하겠지만 화면에 그릴 때 애니메이션 효과를 구현할 때에도 이 `mergeLogs`를 사용합니다.

## View

### 브라우저에 그리기

### New, Move, Merge 애니메이션

