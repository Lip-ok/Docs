Простой пример счётчика с логированием actions

## **1. Что будем использовать**

- React — пользовательский интерфейс.
- Redux Toolkit — управление состоянием.
- React-Redux — связь React с Redux.
- Middleware — промежуточная обработка Redux Actions.

## **2. Архитектура приложения**

**React Component**

Кнопки + и −

dispatch(action)

**Middleware**

Перехватывает Action, логирует и передаёт дальше

next(action)

**Redux Reducer**

Изменяет состояние Store

Новое состояние

**React Component**

Получает обновлённое значение через useSelector

## **3. Создаём проект**

Используем Vite:

```
npm create vite@latest redux-middleware-app -- --template react

cd redux-middleware-app

npm install

npm install @reduxjs/toolkit react-redux

npm run dev
```

## **4. Структура проекта**

```
src/
├── app/
│   └── store.js
├── middleware/
│   └── loggerMiddleware.js
├── features/
│   └── counter/
│       └── counterSlice.js
├── App.jsx
└── main.jsx
```

## **5. Создаём Slice**

`src/features/counter/counterSlice.js`

```
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',

  initialState: {
    value: 0,
  },

  reducers: {
    increment: (state) => {
      state.value += 1;
    },

    decrement: (state) => {
      state.value -= 1;
    },

    incrementByAmount: (state, action) => {
      state.value += action.payload;
    },
  },
});

export const {
  increment,
  decrement,
  incrementByAmount,
} = counterSlice.actions;

export default counterSlice.reducer;
```

## **6. Пишем собственный Middleware**

`src/middleware/loggerMiddleware.js`

Здесь начинается самое интересное.

```
const loggerMiddleware = (store) => (next) => (action) => {
  console.log('До выполнения Action:');
  console.log('Action:', action);
  console.log('State:', store.getState());

  const result = next(action);

  console.log('После выполнения Action:');
  console.log('State:', store.getState());

  return result;
};

export default loggerMiddleware;
```

Разберём конструкцию:

```
(store) => (next) => (action) => {}
```

- `store` — доступ к Redux Store.
- `next` — передаёт Action следующему Middleware или Reducer.
- `action` — действие, которое отправил компонент.
- `next(action)` — продолжает цепочку обработки Action.

Важно: если не вызвать `next(action)`, Action не дойдёт до Reducer.

## **7. Создаём Store**

`src/app/store.js`

```
import { configureStore } from '@reduxjs/toolkit';

import counterReducer from '../features/counter/counterSlice';
import loggerMiddleware from '../middleware/loggerMiddleware';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },

  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(loggerMiddleware),
});
```

Обрати внимание: `.concat()` добавляет наш Middleware к стандартным Middleware Redux Toolkit, не отключая их.

## **8. Подключаем Redux к React**

`src/main.jsx`

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';

import App from './App';
import { store } from './app/store';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

## **9. Создаём компонент**

`src/App.jsx`

```
import { useSelector, useDispatch } from 'react-redux';

import {
  increment,
  decrement,
  incrementByAmount,
} from './features/counter/counterSlice';

function App() {
  const count = useSelector((state) => state.counter.value);

  const dispatch = useDispatch();

  return (
    <div>
      <h1>Redux Toolkit Counter</h1>

      <h2>{count}</h2>

      <button onClick={() => dispatch(increment())}>
        +
      </button>

      <button onClick={() => dispatch(decrement())}>
        -
      </button>

      <button onClick={() => dispatch(incrementByAmount(5))}>
        +5
      </button>
    </div>
  );
}

export default App;
```

## **10. Проверяем результат**

Когда нажимаем кнопку `+`, в консоли браузера увидим примерно следующее:

```
До выполнения Action:
Action: { type: 'counter/increment' }
State: { counter: { value: 0 } }

После выполнения Action:
State: { counter: { value: 1 } }
```
