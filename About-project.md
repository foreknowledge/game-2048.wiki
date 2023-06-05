# 프로젝트 설명

### 프로젝트 목표

- TypeScript를 배운다
- React로 미니게임을 만들어본다

### 사용 기술

- Create React App
- TypeScript
- CSS Module

# 구현

프로젝트에서 핵심 로직을 어떻게 구성하고 구현했는지 소개합니다.

## Core

### 모델링

- Card : 카드 숫자 관리
- Field : 카드 위치 & 이동 관리
    - Square : 2차원 배열을 추상화한 자료구조
- Score : 점수 관리
- Game : Card, Field, Score 가지고 게임을 실행
    - 게임을 진행하는 외부 인터페이스 제공 (ex. move)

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

2048 게임의 core 로직을 구현한 뒤, 브라우저에서 실행할 수 있도록 붙여 주었습니다.

UI는 아래처럼 구성하였습니다.<br>
기본 배경으로 Field와 Tile을 깔고, Field를 기준으로 Card의 `top`, `left`를 조정해서 카드를 표시합니다.

<img width="450" alt="Screenshot 2023-06-06 at 2 36 48 AM" src="https://github.com/foreknowledge/game-2048/assets/29790944/44dca361-dca0-4703-a0bb-96aeaa31df5c">

### `<GameField>` 컴포넌트

주요 컴포넌트는 Field 렌더링을 담당하는 `<GameField>` 입니다.<br>
field 데이터를 가지고 Field, Tile, Card를 그리는 역할을 합니다.

화면에 표시하기 위해 먼저 UI 렌더링을 위한 타입을 선언해 줍니다.<br>
```ts
type UICard = {
  // 카드의 위치, 크기 정보
  top: number;
  left: number;
  size: number;
  // 카드 정보
  id: number;
  num: number;
  // 애니메이션을 위한 정보
  type: 'new' | 'move' | 'merge';
};
```

이제 field 데이터를 이용해 `uiCards: UICard[]`를 생성해서 각 `UICard`를  `<GameCard>` 컴포넌트에서 그려줍니다.<br>
대략적인 코드는 다음과 같습니다.

```tsx
// field 데이터를 받아 uiCards를 추출해서 렌더링합니다.
const GameField = ({ field }: Props) => {
  const [uiCards, setUICards] = useState<UICard[]>([]);

  useLayoutEffect(() => {
    const newUICards: UICard[] = [];
    // field에 있는 모든 카드 대상으로 uiCards를 만든다.
    field.getAllCards().forEach((card) => {
      // row, col에 해당하는 tile 찾기 (card의 position 설정을 위해)
      const { row, col } = field.getCardPos(card.id)!;
      const tile = grid.children[row * field.size + col] as HTMLElement;
      
      // 1. field에서 (병합되어) 사라진 카드 추가
      // - 현재 카드가 merged card라면(mergeLog가 있다면), 그 재료가 된 카드들을 'move' 타입으로 추가
      const mergeLog = field.getMergeLog(card.id);
      if (mergeLog) {
        mergeLog.cardIds.forEach((id) => {
          const prevUICard = uiCards.find((uiCard) => uiCard.id === id)!;
          newUICards.push({
            ...prevUICard,
            top: tile.offsetTop,
            left: tile.offsetLeft,
            type: 'move',
          });
        });
      }
      
      // 2. field에 있는 카드 추가
      // - 이전에도 있었다면 'move'
      // - mergeLog가 있다면 'merge'
      // - 모두 아니라면 'new'
      const prevUICard = uiCards.find((uiCard) => uiCard.id === card.id);
      newUICards.push({
        top: tile.offsetTop,
        left: tile.offsetLeft,
        size: tileSize,
        id: card.id,
        num: card.num,
        type: prevUICard ? 'move' : mergeLog ? 'merge' : 'new',
      });
    });

    setUICards(newUICards);
  }, [field]);

  return (
    <section>
      <!-- Tiles -->
      <div>
        {[...Array(field.size * field.size).keys()].map((i) => (
          <div key={i} className={styles.gameTile} />
        ))}
      </div>
      <!-- Cards -->
      {uiCards.map((uiCard) => (
        <GameCard key={uiCard.id} uiCard={uiCard} />
      ))}
    </section>
  );
};
```

### `<GameCard>` 컴포넌트

`<GameCard>` 컴포넌트는 `uiCard` 데이터를 가지고 화면에 그리는 역할을 합니다.<br>
카드의 애니메이션 효과를 주기 위해서는 `uiCard.type` 정보를 이용합니다.
- 'new' or 'merge' - 스타일에 `animation` 적용
- 'move' - `top`, `left` 속성을 변경
    - `<GameField>`에서 `<GameCard>` 선언할 때 key 값을 부여했기 때문에 React에서 알아서 이동 애니메이션이 적용된다.

```tsx
const GameCard = ({ uiCard }: { uiCard: UICard }) => {
  const newAnim = uiCard.type === 'new' ? styles.appear : '';
  const mergeAnim = uiCard.type === 'merge' ? styles.merge : '';
  const [pos, setPos] = useState({ top: 0, left: 0 });

  useEffect(() => {
    // 카드 위치 이동
    setPos({ top: uiCard.top, left: uiCard.left });
  }, [uiCard]);

  return (
    <div
      className={`${styles.card} ${getCardStyle(uiCard.num)} ${newAnim} ${mergeAnim}`}
      style={{
        width: uiCard.size,
        height: uiCard.size,
        top: `${pos.top}px`,
        left: `${pos.left}px`,
      }}
    >
      {uiCard.num}
    </div>
  );
};
```

여기까지가 렌더링의 핵심 로직이고, 컨트롤 방법이나 점수 표시 등 추가적인 기능을 붙여준 뒤 마무리 했습니다.

# 후기

2048 프로젝트를 통해 React는 게임을 개발하기 위해 적합한 프레임워크는 아니라는 것을 알게 되었습니다.<br>
React는 상태를 기반으로 화면을 알아서 동기화 하는 '선언적'인 웹 페이지에 적합한 반면, 게임은 상태 보다는 동작을 기반으로 하는 '명령형'에 가깝기 때문에 개념적 충돌을 해결하는 것이 쉽지는 않았습니다.<br>
코어 로직을 개발할 때까지는 큰 문제가 없었으나, React로 렌더링하는 과정에서 '요소의 크기나 좌표를 알아와야 한다'던지 '애니메이션을 적용'해야 하는 상황에서 어려움을 겪었습니다.

하지만 어쨋든 불가능한 것은 아니었고, 그 과정에서 공부도 많이 되었습니다.<br>
무엇보다 직접 게임을 만들었고, 누구나 게임을 할 수 있도록 배포도 했기 때문에 뿌듯하고 재미있는 경험이었습니다.
