# The Complete Redux Journey: From Origins to Modern Day (2015-2026)

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Problem Redux Solved](#the-problem-redux-solved)
3. [Historical Timeline](#historical-timeline)
4. [Core Concepts & Architecture](#core-concepts--architecture)
5. [Classical Redux (2015-2019)](#classical-redux-2015-2019)
6. [The Pain Points](#the-pain-points)
7. [The Evolution: Redux Toolkit (2019-Present)](#the-evolution-redux-toolkit-2019-present)
8. [Modern Redux (2020-2026)](#modern-redux-2020-2026)
9. [Redux Toolkit Query (RTK Query)](#redux-toolkit-query-rtk-query)
10. [Redux vs Alternatives](#redux-vs-alternatives)
11. [Best Practices & Patterns](#best-practices--patterns)
12. [The Future of Redux](#the-future-of-redux)
13. [Learning Roadmap](#learning-roadmap)

---

## Executive Summary

**Redux** is a predictable state container for JavaScript applications, primarily used with React. Over its 11-year journey (2015-2026), Redux evolved from a verbose, boilerplate-heavy library to a streamlined, developer-friendly state management solution through Redux Toolkit.

**Key Milestones:**
- **2015**: Redux created by Dan Abramov
- **2019**: Redux Toolkit released (official recommended approach)
- **2021**: RTK Query introduced for data fetching
- **2024-2026**: Continued refinements, React 18+ optimizations

**Why Redux Matters:**
- Industry standard for complex state management
- Time-travel debugging capabilities
- Predictable state updates
- Excellent DevTools
- Large ecosystem and community

---

## The Problem Redux Solved

### State Management Before Redux (2013-2015)

Before Redux, React applications faced several challenges:

#### 1. **Prop Drilling Hell**

```jsx
// Passing data through multiple layers
<App>
  <Header user={user} onLogout={handleLogout} />
  <Sidebar user={user} />
  <MainContent user={user}>
    <Dashboard user={user}>
      <UserProfile user={user} onUpdate={handleUpdate} />
    </Dashboard>
  </MainContent>
</App>

// UserProfile is 5 levels deep, but needs data from App
// Every intermediate component must pass props down
```

**Problems:**
- Components become coupled to data they don't use
- Refactoring becomes nightmare
- Hard to track data flow
- Intermediate components re-render unnecessarily

#### 2. **Shared State Chaos**

```jsx
// Multiple components need same data
<Cart items={cartItems} /> // needs cart data
<Header cartCount={cartItems.length} /> // needs cart data
<Checkout items={cartItems} /> // needs cart data

// Where do you keep cartItems?
// How do components update it?
// How do they stay in sync?
```

#### 3. **Unpredictable State Updates**

```jsx
// Component A
this.setState({ user: { ...user, name: 'John' } });

// Component B (somewhere else)
this.setState({ user: { ...user, age: 30 } });

// What's the final state? Race conditions!
// No way to track who changed what, when
```

### Early Solutions (Pre-Redux)

#### **Flux Architecture (2014)**
Facebook introduced Flux pattern:
- Unidirectional data flow
- Actions → Dispatcher → Store → View
- Multiple stores, complex synchronization

**Problems with Flux:**
- Too much boilerplate
- Multiple stores hard to manage
- No time-travel debugging
- Difficult testing

#### **Other Attempts:**
- **Reflux**: Simplified Flux, but still complex
- **Alt**: Another Flux implementation
- **MobX**: Observable-based (different paradigm)

---

## Historical Timeline

### 2015: The Birth of Redux

**Creator**: Dan Abramov
**Initial Release**: June 2015
**Motivation**: Abramov wanted to implement time-travel debugging for his React Europe talk

**Key Innovation:**
Redux combined:
- Flux architecture (unidirectional data flow)
- Elm architecture (pure functions, immutability)
- Simplified to single store

**Initial Features:**
- Single source of truth
- State is read-only
- Changes via pure functions (reducers)
- Time-travel debugging

```javascript
// Redux in 2015 - Revolutionary but verbose
const reducer = (state = { count: 0 }, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    default:
      return state;
  }
};

const store = createStore(reducer);
```

### 2015-2016: Rapid Adoption

**Why it caught on:**
- Dan Abramov joined Facebook
- Excellent documentation
- Free Egghead.io course by Dan
- React community embraced it
- DevTools were game-changing

**Problems emerged:**
- Too much boilerplate
- Configuration complexity
- Steep learning curve
- Immutability was error-prone

### 2016-2018: The Boilerplate Era

Community created helper libraries:
- **redux-actions**: Simplified action creators
- **redux-thunk**: Async action middleware (most popular)
- **redux-saga**: Complex async with generators
- **redux-observable**: RxJS-based async
- **Reselect**: Memoized selectors
- **Normalizr**: Data normalization

**Typical Project Structure:**
```
redux/
├── actions/
│   ├── types.js          // Action type constants
│   ├── userActions.js    // User action creators
│   └── postActions.js
├── reducers/
│   ├── userReducer.js
│   ├── postReducer.js
│   └── index.js          // Combine reducers
├── selectors/
│   ├── userSelectors.js
│   └── postSelectors.js
├── middleware/
│   └── logger.js
└── store.js
```

**Developer Pain:**
- 5-6 files to add one feature
- Manual immutability everywhere
- Lots of repetitive code

### 2019: The Turning Point - Redux Toolkit

**Release**: October 2019
**Goal**: "The official, opinionated, batteries-included toolset for efficient Redux development"

**What Changed:**
- Significantly less boilerplate
- Built-in Immer for immutability
- Automatic action creators
- Simplified store setup
- TypeScript support

**Reception:**
- Initially met with skepticism
- Gradually became recommended approach
- By 2020, official docs recommended RTK

### 2021: RTK Query Revolution

**Release**: March 2021
**Purpose**: Data fetching and caching built on Redux

**What it replaced:**
- Manual API call logic
- Redux-thunk for async
- Separate loading/error states
- Cache management code

**Impact:**
- Eliminated 90% of data-fetching boilerplate
- Automatic caching and invalidation
- Competed with React Query, SWR

### 2022-2024: Maturity & Refinement

**Key Updates:**
- React 18 concurrent rendering support
- Improved TypeScript inference
- Better DevTools integration
- Enhanced RTK Query features
- Listener middleware (like sagas, simpler)

### 2025-2026: Current State

**Redux Today:**
- Redux Toolkit is the ONLY recommended way
- RTK Query standard for data fetching
- Excellent TypeScript support
- React Server Components compatibility
- Still industry standard for complex apps

**Usage Statistics (2026):**
- ~8 million weekly npm downloads
- Used by: Facebook, Uber, Twitter, etc.
- Primary state management for 40% of React apps

---

## Core Concepts & Architecture

### The Three Principles

#### 1. **Single Source of Truth**

The entire application state is stored in a single JavaScript object tree within a single store.

```javascript
// The entire app state
{
  user: {
    id: 1,
    name: 'John Doe',
    email: 'john@example.com'
  },
  todos: [
    { id: 1, text: 'Learn Redux', completed: false },
    { id: 2, text: 'Build app', completed: true }
  ],
  ui: {
    isModalOpen: false,
    theme: 'dark'
  }
}
```

**Benefits:**
- Easy to debug (inspect one object)
- Easy to serialize (save/restore state)
- Undo/redo becomes trivial
- Consistent state across app

#### 2. **State is Read-Only**

The only way to change state is to emit an action, an object describing what happened.

```javascript
// Wrong - Direct mutation
state.user.name = 'Jane'; // ❌ Never do this

// Correct - Dispatch action
dispatch({ 
  type: 'user/nameChanged', 
  payload: 'Jane' 
}); // ✅
```

**Benefits:**
- Changes are explicit and trackable
- No mysterious state changes
- Can log every action
- Time-travel debugging possible

#### 3. **Changes Made with Pure Functions**

Reducers are pure functions that take previous state and action, return next state.

```javascript
// Pure function - same input always gives same output
function reducer(state = initialState, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, count: state.count + 1 };
    default:
      return state;
  }
}

// NOT pure - has side effects
function badReducer(state, action) {
  state.count++; // ❌ Mutation
  fetch('/api'); // ❌ Side effect
  console.log(state); // ❌ Side effect
  return state;
}
```

**Benefits:**
- Predictable behavior
- Easy to test
- Can replay actions
- No hidden side effects

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────┐
│                    React Component                   │
│                                                      │
│  1. User clicks button                              │
│  2. Component dispatches action                     │
└──────────────────┬──────────────────────────────────┘
                   │
                   ▼
        ┌──────────────────┐
        │   dispatch(action) │
        └──────────┬─────────┘
                   │
                   ▼
        ┌──────────────────┐
        │    Middleware     │ (optional - thunk, saga, etc.)
        │  - Async logic    │
        │  - Logging        │
        │  - API calls      │
        └──────────┬─────────┘
                   │
                   ▼
        ┌──────────────────┐
        │     Reducer       │
        │ (Pure Function)   │
        │ old state + action│
        │  → new state      │
        └──────────┬─────────┘
                   │
                   ▼
        ┌──────────────────┐
        │      Store        │
        │  (Updated State)  │
        └──────────┬─────────┘
                   │
                   ▼
        ┌──────────────────┐
        │   Subscribers     │
        │ (React Components)│
        │  Re-render with   │
        │   new state       │
        └───────────────────┘
```

### Core API Elements

#### **Store**
```javascript
const store = createStore(
  reducer,           // Root reducer
  initialState,      // Preloaded state (optional)
  enhancer          // Middleware (optional)
);

// Methods
store.getState();           // Get current state
store.dispatch(action);     // Dispatch action
store.subscribe(listener);  // Listen to changes
```

#### **Actions**
```javascript
// Action object
{
  type: 'todos/todoAdded',  // Required: string identifier
  payload: {                 // Optional: data
    id: 1,
    text: 'Learn Redux'
  }
}

// Action creator function
const addTodo = (text) => ({
  type: 'todos/todoAdded',
  payload: { id: Date.now(), text }
});
```

#### **Reducers**
```javascript
function todosReducer(state = [], action) {
  switch (action.type) {
    case 'todos/todoAdded':
      return [...state, action.payload];
    
    case 'todos/todoToggled':
      return state.map(todo =>
        todo.id === action.payload
          ? { ...todo, completed: !todo.completed }
          : todo
      );
    
    default:
      return state;
  }
}
```

#### **Selectors**
```javascript
// Selector - extract data from state
const selectAllTodos = (state) => state.todos;
const selectTodoById = (state, todoId) => 
  state.todos.find(todo => todo.id === todoId);

// Usage in component
const todos = useSelector(selectAllTodos);
```

---

## Classical Redux (2015-2019)

### The Old Way: Vanilla Redux

#### Complete Example: Counter App

**1. Action Types (constants)**
```javascript
// actionTypes.js
export const INCREMENT = 'counter/increment';
export const DECREMENT = 'counter/decrement';
export const INCREMENT_BY_AMOUNT = 'counter/incrementByAmount';
```

**2. Action Creators**
```javascript
// actions.js
import { INCREMENT, DECREMENT, INCREMENT_BY_AMOUNT } from './actionTypes';

export const increment = () => ({
  type: INCREMENT
});

export const decrement = () => ({
  type: DECREMENT
});

export const incrementByAmount = (amount) => ({
  type: INCREMENT_BY_AMOUNT,
  payload: amount
});

// Async action with redux-thunk
export const incrementAsync = (amount) => {
  return (dispatch) => {
    setTimeout(() => {
      dispatch(incrementByAmount(amount));
    }, 1000);
  };
};
```

**3. Reducer**
```javascript
// reducer.js
import { INCREMENT, DECREMENT, INCREMENT_BY_AMOUNT } from './actionTypes';

const initialState = {
  value: 0,
  loading: false,
  error: null
};

export default function counterReducer(state = initialState, action) {
  switch (action.type) {
    case INCREMENT:
      // Must return new object (immutability)
      return {
        ...state,
        value: state.value + 1
      };
    
    case DECREMENT:
      return {
        ...state,
        value: state.value - 1
      };
    
    case INCREMENT_BY_AMOUNT:
      return {
        ...state,
        value: state.value + action.payload
      };
    
    default:
      return state;
  }
}
```

**4. Store Configuration**
```javascript
// store.js
import { createStore, applyMiddleware, combineReducers } from 'redux';
import thunk from 'redux-thunk';
import { composeWithDevTools } from 'redux-devtools-extension';
import counterReducer from './counterReducer';
import userReducer from './userReducer';

const rootReducer = combineReducers({
  counter: counterReducer,
  user: userReducer
});

const store = createStore(
  rootReducer,
  composeWithDevTools(
    applyMiddleware(thunk)
  )
);

export default store;
```

**5. React Integration**
```javascript
// index.js
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

**6. Component Usage**
```javascript
// Counter.js
import React from 'react';
import { connect } from 'react-redux';
import { increment, decrement, incrementByAmount } from './actions';

class Counter extends React.Component {
  render() {
    return (
      <div>
        <h1>{this.props.value}</h1>
        <button onClick={this.props.increment}>+</button>
        <button onClick={this.props.decrement}>-</button>
        <button onClick={() => this.props.incrementByAmount(5)}>
          +5
        </button>
      </div>
    );
  }
}

// Map state to props
const mapStateToProps = (state) => ({
  value: state.counter.value
});

// Map dispatch to props
const mapDispatchToProps = {
  increment,
  decrement,
  incrementByAmount
};

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```

### Complex Example: Todo App with API

**Action Types**
```javascript
// todoActionTypes.js
export const FETCH_TODOS_REQUEST = 'todos/fetchRequest';
export const FETCH_TODOS_SUCCESS = 'todos/fetchSuccess';
export const FETCH_TODOS_FAILURE = 'todos/fetchFailure';
export const ADD_TODO_REQUEST = 'todos/addRequest';
export const ADD_TODO_SUCCESS = 'todos/addSuccess';
export const ADD_TODO_FAILURE = 'todos/addFailure';
export const TOGGLE_TODO = 'todos/toggle';
export const DELETE_TODO = 'todos/delete';
export const SET_FILTER = 'todos/setFilter';
```

**Async Action Creators**
```javascript
// todoActions.js
import * as types from './todoActionTypes';
import api from './api';

// Fetch todos
export const fetchTodosRequest = () => ({
  type: types.FETCH_TODOS_REQUEST
});

export const fetchTodosSuccess = (todos) => ({
  type: types.FETCH_TODOS_SUCCESS,
  payload: todos
});

export const fetchTodosFailure = (error) => ({
  type: types.FETCH_TODOS_FAILURE,
  payload: error
});

// Thunk action for async fetch
export const fetchTodos = () => {
  return async (dispatch) => {
    dispatch(fetchTodosRequest());
    try {
      const response = await api.get('/todos');
      dispatch(fetchTodosSuccess(response.data));
    } catch (error) {
      dispatch(fetchTodosFailure(error.message));
    }
  };
};

// Add todo
export const addTodo = (text) => {
  return async (dispatch) => {
    dispatch({ type: types.ADD_TODO_REQUEST });
    try {
      const response = await api.post('/todos', { text });
      dispatch({
        type: types.ADD_TODO_SUCCESS,
        payload: response.data
      });
    } catch (error) {
      dispatch({
        type: types.ADD_TODO_FAILURE,
        payload: error.message
      });
    }
  };
};

// Sync actions
export const toggleTodo = (id) => ({
  type: types.TOGGLE_TODO,
  payload: id
});

export const deleteTodo = (id) => ({
  type: types.DELETE_TODO,
  payload: id
});

export const setFilter = (filter) => ({
  type: types.SET_FILTER,
  payload: filter
});
```

**Complex Reducer**
```javascript
// todoReducer.js
import * as types from './todoActionTypes';

const initialState = {
  items: [],
  loading: false,
  error: null,
  filter: 'all' // 'all', 'active', 'completed'
};

export default function todoReducer(state = initialState, action) {
  switch (action.type) {
    case types.FETCH_TODOS_REQUEST:
    case types.ADD_TODO_REQUEST:
      return {
        ...state,
        loading: true,
        error: null
      };
    
    case types.FETCH_TODOS_SUCCESS:
      return {
        ...state,
        loading: false,
        items: action.payload
      };
    
    case types.ADD_TODO_SUCCESS:
      return {
        ...state,
        loading: false,
        items: [...state.items, action.payload]
      };
    
    case types.FETCH_TODOS_FAILURE:
    case types.ADD_TODO_FAILURE:
      return {
        ...state,
        loading: false,
        error: action.payload
      };
    
    case types.TOGGLE_TODO:
      return {
        ...state,
        items: state.items.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        )
      };
    
    case types.DELETE_TODO:
      return {
        ...state,
        items: state.items.filter(todo => todo.id !== action.payload)
      };
    
    case types.SET_FILTER:
      return {
        ...state,
        filter: action.payload
      };
    
    default:
      return state;
  }
}
```

**Selectors with Reselect**
```javascript
// todoSelectors.js
import { createSelector } from 'reselect';

// Input selectors
const selectTodoItems = (state) => state.todos.items;
const selectTodoFilter = (state) => state.todos.filter;

// Memoized selector
export const selectFilteredTodos = createSelector(
  [selectTodoItems, selectTodoFilter],
  (items, filter) => {
    switch (filter) {
      case 'active':
        return items.filter(todo => !todo.completed);
      case 'completed':
        return items.filter(todo => todo.completed);
      default:
        return items;
    }
  }
);

export const selectTodoStats = createSelector(
  [selectTodoItems],
  (items) => ({
    total: items.length,
    completed: items.filter(todo => todo.completed).length,
    active: items.filter(todo => !todo.completed).length
  })
);
```

---

## The Pain Points

### Why Developers Struggled with Classical Redux

#### 1. **Excessive Boilerplate**

To add a single feature, you needed:
```
✓ Action type constant
✓ Action creator function
✓ Reducer case
✓ Potentially multiple files
✓ Manual immutability
✓ Connect function wrapper
```

**Example**: Adding "mark all as complete" feature

```javascript
// 1. Action type
export const MARK_ALL_COMPLETE = 'todos/markAllComplete';

// 2. Action creator
export const markAllComplete = () => ({
  type: MARK_ALL_COMPLETE
});

// 3. Reducer
case MARK_ALL_COMPLETE:
  return {
    ...state,
    items: state.items.map(todo => ({
      ...todo,
      completed: true
    }))
  };

// 4. Component connection
const mapDispatchToProps = {
  markAllComplete
};
```

**Pain**: Simple feature requires changes in 3-4 places.

#### 2. **Immutability Errors**

```javascript
// Easy to make mistakes
case 'UPDATE_USER':
  // ❌ Wrong - mutates state
  state.user.name = action.payload;
  return state;
  
  // ❌ Wrong - shallow copy doesn't work for nested
  return {
    ...state,
    user: { name: action.payload }
  };
  
  // ✅ Correct - deep copy needed
  return {
    ...state,
    user: {
      ...state.user,
      name: action.payload
    }
  };

// Complex nested updates are nightmares
case 'UPDATE_NESTED':
  return {
    ...state,
    data: {
      ...state.data,
      users: state.data.users.map(user =>
        user.id === action.payload.userId
          ? {
              ...user,
              profile: {
                ...user.profile,
                address: {
                  ...user.profile.address,
                  city: action.payload.city
                }
              }
            }
          : user
      )
    }
  };
```

#### 3. **Async Complexity**

```javascript
// Redux only handles sync actions
// Need middleware for async

// Without middleware - impossible
dispatch(fetchTodos()); // ❌ Can't return promise

// With redux-thunk
const fetchTodos = () => async (dispatch) => {
  dispatch({ type: 'FETCH_REQUEST' });
  try {
    const data = await api.get('/todos');
    dispatch({ type: 'FETCH_SUCCESS', payload: data });
  } catch (error) {
    dispatch({ type: 'FETCH_FAILURE', payload: error });
  }
};

// Need 3 action types for one async operation
// Need manual loading/error state management
```

#### 4. **TypeScript Hell**

```typescript
// Classical Redux TypeScript was painful

// Define action types
interface IncrementAction {
  type: typeof INCREMENT;
}

interface DecrementAction {
  type: typeof DECREMENT;
}

interface IncrementByAmountAction {
  type: typeof INCREMENT_BY_AMOUNT;
  payload: number;
}

type CounterAction = 
  | IncrementAction 
  | DecrementAction 
  | IncrementByAmountAction;

// Reducer with type checking
function counterReducer(
  state: CounterState = initialState,
  action: CounterAction
): CounterState {
  // ... implementation
}

// Action creators
const increment = (): IncrementAction => ({
  type: INCREMENT
});

// Manual typing everywhere!
```

#### 5. **File Structure Explosion**

```
src/
├── actions/
│   ├── types/
│   │   ├── todoTypes.ts
│   │   ├── userTypes.ts
│   │   └── uiTypes.ts
│   ├── todoActions.ts
│   ├── userActions.ts
│   └── uiActions.ts
├── reducers/
│   ├── todoReducer.ts
│   ├── userReducer.ts
│   ├── uiReducer.ts
│   └── index.ts
├── selectors/
│   ├── todoSelectors.ts
│   ├── userSelectors.ts
│   └── uiSelectors.ts
├── middleware/
│   └── apiMiddleware.ts
└── store/
    ├── configureStore.ts
    └── types.ts

// 15+ files for basic state management!
```

#### 6. **Learning Curve**

Concepts developers had to learn:
- ✓ Immutability principles
- ✓ Pure functions
- ✓ Action creators pattern
- ✓ Reducer composition
- ✓ Middleware concept
- ✓ connect() HOC
- ✓ mapStateToProps/mapDispatchToProps
- ✓ Thunks or Sagas
- ✓ Selectors and memoization
- ✓ Normalizing state shape

**Result**: 2-3 weeks to become productive.

---

## The Evolution: Redux Toolkit (2019-Present)

### Why Redux Toolkit Was Created

**Quote from Redux team:**
> "Redux Toolkit was originally created to help address three common concerns about Redux:
> - Configuring a Redux store is too complicated
> - I have to add a lot of packages to get Redux to do anything useful
> - Redux requires too much boilerplate code"

### What Redux Toolkit Changed

#### 1. **configureStore() - Simplified Setup**

**Before (Classical):**
```javascript
import { createStore, applyMiddleware, combineReducers } from 'redux';
import thunk from 'redux-thunk';
import { composeWithDevTools } from 'redux-devtools-extension';
import logger from 'redux-logger';
import counterReducer from './counterReducer';
import userReducer from './userReducer';

const rootReducer = combineReducers({
  counter: counterReducer,
  user: userReducer
});

const store = createStore(
  rootReducer,
  composeWithDevTools(
    applyMiddleware(thunk, logger)
  )
);

export default store;
```

**After (RTK):**
```javascript
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';
import userReducer from './userSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
    user: userReducer
  }
  // DevTools, thunk, serialization checks included!
});

export default store;
```

**What's Automatic:**
- Redux Thunk middleware
- Redux DevTools Extension
- Serialization checks (development)
- Immutability checks (development)

#### 2. **createSlice() - The Game Changer**

**Before (Classical):**
```javascript
// Action types
const INCREMENT = 'counter/increment';
const DECREMENT = 'counter/decrement';
const INCREMENT_BY_AMOUNT = 'counter/incrementByAmount';

// Action creators
export const increment = () => ({ type: INCREMENT });
export const decrement = () => ({ type: DECREMENT });
export const incrementByAmount = (amount) => ({
  type: INCREMENT_BY_AMOUNT,
  payload: amount
});

// Reducer
const initialState = { value: 0 };

export default function counterReducer(state = initialState, action) {
  switch (action.type) {
    case INCREMENT:
      return { ...state, value: state.value + 1 };
    case DECREMENT:
      return { ...state, value: state.value - 1 };
    case INCREMENT_BY_AMOUNT:
      return { ...state, value: state.value + action.payload };
    default:
      return state;
  }
}
```

**After (RTK with createSlice):**
```javascript
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1; // "Mutation" allowed! (Immer magic)
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

**What createSlice() Does:**
- Automatically generates action types
- Automatically generates action creators
- Uses Immer for immutable updates
- Combines related logic in one place
- Full TypeScript support

#### 3. **Immer Integration - "Mutable" Updates**

**The Magic of Immer:**

```javascript
// Classical Redux - manual immutability
case 'UPDATE_USER':
  return {
    ...state,
    user: {
      ...state.user,
      profile: {
        ...state.user.profile,
        address: {
          ...state.user.profile.address,
          city: action.payload
        }
      }
    }
  };

// Redux Toolkit with Immer
reducers: {
  updateUserCity: (state, action) => {
    state.user.profile.address.city = action.payload;
    // Looks like mutation, but Immer creates immutable copy!
  }
}
```

**How Immer Works:**
1. Wraps your reducer in a proxy
2. Records all "mutations"
3. Produces a new immutable state
4. You write simple mutation code

**Complex Example:**
```javascript
// Add item to nested array and update property
reducers: {
  addCommentToPost: (state, action) => {
    const { postId, comment } = action.payload;
    const post = state.posts.find(p => p.id === postId);
    
    // Direct "mutation" - Immer handles immutability
    if (post) {
      post.comments.push(comment);
      post.commentCount += 1;
      post.updatedAt = Date.now();
    }
  }
}

// Classical Redux equivalent would be:
case 'ADD_COMMENT_TO_POST':
  return {
    ...state,
    posts: state.posts.map(post =>
      post.id === action.payload.postId
        ? {
            ...post,
            comments: [...post.comments, action.payload.comment],
            commentCount: post.commentCount + 1,
            updatedAt: Date.now()
          }
        : post
    )
  };
```

#### 4. **createAsyncThunk() - Simplified Async Logic**

**Before (redux-thunk):**
```javascript
// Multiple action types
const FETCH_USERS_REQUEST = 'users/fetchRequest';
const FETCH_USERS_SUCCESS = 'users/fetchSuccess';
const FETCH_USERS_FAILURE = 'users/fetchFailure';

// Thunk action creator
export const fetchUsers = () => async (dispatch) => {
  dispatch({ type: FETCH_USERS_REQUEST });
  try {
    const response = await api.get('/users');
    dispatch({ 
      type: FETCH_USERS_SUCCESS, 
      payload: response.data 
    });
  } catch (error) {
    dispatch({ 
      type: FETCH_USERS_FAILURE, 
      payload: error.message 
    });
  }
};

// Reducer
export default function usersReducer(state = initialState, action) {
  switch (action.type) {
    case FETCH_USERS_REQUEST:
      return { ...state, loading: true, error: null };
    case FETCH_USERS_SUCCESS:
      return { ...state, loading: false, users: action.payload };
    case FETCH_USERS_FAILURE:
      return { ...state, loading: false, error: action.payload };
    default:
      return state;
  }
}
```

**After (createAsyncThunk):**
```javascript
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// Async thunk
export const fetchUsers = createAsyncThunk(
  'users/fetchUsers',
  async () => {
    const response = await api.get('/users');
    return response.data;
  }
);

// Slice
const usersSlice = createSlice({
  name: 'users',
  initialState: {
    users: [],
    loading: false,
    error: null
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.users = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});
```

**What createAsyncThunk Provides:**
- Automatic generation of pending/fulfilled/rejected action types
- Automatic dispatch of lifecycle actions
- Built-in error handling
- Abort controller support
- TypeScript inference

**Advanced Example with Error Handling:**
```javascript
export const createUser = createAsyncThunk(
  'users/createUser',
  async (userData, { rejectWithValue }) => {
    try {
      const response = await api.post('/users', userData);
      return response.data;
    } catch (error) {
      // Return custom error payload
      return rejectWithValue({
        message: error.message,
        status: error.response?.status
      });
    }
  }
);

// In slice
extraReducers: (builder) => {
  builder
    .addCase(createUser.fulfilled, (state, action) => {
      state.users.push(action.payload);
      state.successMessage = 'User created!';
    })
    .addCase(createUser.rejected, (state, action) => {
      if (action.payload) {
        // Custom error from rejectWithValue
        state.error = action.payload.message;
      } else {
        // Generic error
        state.error = action.error.message;
      }
    });
}
```

#### 5. **TypeScript Support - First-Class**

**Classical Redux TypeScript:**
```typescript
// Define state type
interface CounterState {
  value: number;
}

// Define action types
enum ActionTypes {
  INCREMENT = 'INCREMENT',
  DECREMENT = 'DECREMENT',
  INCREMENT_BY_AMOUNT = 'INCREMENT_BY_AMOUNT'
}

// Define action interfaces
interface IncrementAction {
  type: ActionTypes.INCREMENT;
}

interface DecrementAction {
  type: ActionTypes.DECREMENT;
}

interface IncrementByAmountAction {
  type: ActionTypes.INCREMENT_BY_AMOUNT;
  payload: number;
}

type CounterActionTypes = 
  | IncrementAction 
  | DecrementAction 
  | IncrementByAmountAction;

// Typed action creators
const increment = (): IncrementAction => ({
  type: ActionTypes.INCREMENT
});

// Typed reducer
const counterReducer = (
  state: CounterState = { value: 0 },
  action: CounterActionTypes
): CounterState => {
  switch (action.type) {
    case ActionTypes.INCREMENT:
      return { ...state, value: state.value + 1 };
    default:
      return state;
  }
};
```

**Redux Toolkit TypeScript:**
```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CounterState {
  value: number;
}

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 } as CounterState,
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action: PayloadAction<number>) => {
      state.value += action.payload;
    }
  }
});

// Types are automatically inferred!
export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

**Typed Store Hooks:**
```typescript
// store.ts
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// hooks.ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;

// Usage in components - fully typed!
import { useAppSelector, useAppDispatch } from './hooks';

function Counter() {
  const count = useAppSelector(state => state.counter.value); // typed!
  const dispatch = useAppDispatch(); // typed!
  
  return (
    <button onClick={() => dispatch(increment())}>
      {count}
    </button>
  );
}
```

---

## Modern Redux (2020-2026)

### Complete Modern Redux Example

Let's build a full-featured todo app with modern Redux Toolkit:

#### **1. Store Setup**

```typescript
// src/store/store.ts
import { configureStore } from '@reduxjs/toolkit';
import todosReducer from './slices/todosSlice';
import uiReducer from './slices/uiSlice';

export const store = configureStore({
  reducer: {
    todos: todosReducer,
    ui: uiReducer
  },
  // Optional: custom middleware
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: ['todos/addTodo'],
        ignoredPaths: ['todos.items.0.date']
      }
    })
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

#### **2. Todos Slice with Async Operations**

```typescript
// src/store/slices/todosSlice.ts
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';

// Types
interface Todo {
  id: string;
  text: string;
  completed: boolean;
  priority: 'low' | 'medium' | 'high';
  createdAt: string;
}

interface TodosState {
  items: Todo[];
  loading: boolean;
  error: string | null;
  filter: 'all' | 'active' | 'completed';
}

// Async thunks
export const fetchTodos = createAsyncThunk(
  'todos/fetchTodos',
  async () => {
    const response = await fetch('/api/todos');
    if (!response.ok) throw new Error('Failed to fetch');
    return response.json();
  }
);

export const addTodoAsync = createAsyncThunk(
  'todos/addTodo',
  async (text: string) => {
    const response = await fetch('/api/todos', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ text })
    });
    return response.json();
  }
);

export const deleteTodoAsync = createAsyncThunk(
  'todos/deleteTodo',
  async (id: string) => {
    await fetch(`/api/todos/${id}`, { method: 'DELETE' });
    return id;
  }
);

// Initial state
const initialState: TodosState = {
  items: [],
  loading: false,
  error: null,
  filter: 'all'
};

// Slice
const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: {
    // Sync actions
    addTodo: (state, action: PayloadAction<string>) => {
      state.items.push({
        id: Date.now().toString(),
        text: action.payload,
        completed: false,
        priority: 'medium',
        createdAt: new Date().toISOString()
      });
    },
    
    toggleTodo: (state, action: PayloadAction<string>) => {
      const todo = state.items.find(t => t.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;
      }
    },
    
    deleteTodo: (state, action: PayloadAction<string>) => {
      state.items = state.items.filter(t => t.id !== action.payload);
    },
    
    updateTodoPriority: (
      state, 
      action: PayloadAction<{ id: string; priority: Todo['priority'] }>
    ) => {
      const todo = state.items.find(t => t.id === action.payload.id);
      if (todo) {
        todo.priority = action.payload.priority;
      }
    },
    
    setFilter: (state, action: PayloadAction<TodosState['filter']>) => {
      state.filter = action.payload;
    },
    
    clearCompleted: (state) => {
      state.items = state.items.filter(t => !t.completed);
    }
  },
  
  // Handle async actions
  extraReducers: (builder) => {
    builder
      // Fetch todos
      .addCase(fetchTodos.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchTodos.fulfilled, (state, action) => {
        state.loading = false;
        state.items = action.payload;
      })
      .addCase(fetchTodos.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message || 'Failed to fetch';
      })
      
      // Add todo
      .addCase(addTodoAsync.fulfilled, (state, action) => {
        state.items.push(action.payload);
      })
      
      // Delete todo
      .addCase(deleteTodoAsync.fulfilled, (state, action) => {
        state.items = state.items.filter(t => t.id !== action.payload);
      });
  }
});

// Export actions
export const {
  addTodo,
  toggleTodo,
  deleteTodo,
  updateTodoPriority,
  setFilter,
  clearCompleted
} = todosSlice.actions;

// Export reducer
export default todosSlice.reducer;

// Selectors
export const selectAllTodos = (state: { todos: TodosState }) => 
  state.todos.items;

export const selectFilteredTodos = (state: { todos: TodosState }) => {
  const { items, filter } = state.todos;
  switch (filter) {
    case 'active':
      return items.filter(t => !t.completed);
    case 'completed':
      return items.filter(t => t.completed);
    default:
      return items;
  }
};

export const selectTodoStats = (state: { todos: TodosState }) => {
  const items = state.todos.items;
  return {
    total: items.length,
    active: items.filter(t => !t.completed).length,
    completed: items.filter(t => t.completed).length
  };
};
```

#### **3. UI Slice for Application State**

```typescript
// src/store/slices/uiSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface UiState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  modalOpen: boolean;
  notifications: Array<{
    id: string;
    message: string;
    type: 'success' | 'error' | 'info';
  }>;
}

const initialState: UiState = {
  theme: 'light',
  sidebarOpen: false,
  modalOpen: false,
  notifications: []
};

const uiSlice = createSlice({
  name: 'ui',
  initialState,
  reducers: {
    toggleTheme: (state) => {
      state.theme = state.theme === 'light' ? 'dark' : 'light';
    },
    
    toggleSidebar: (state) => {
      state.sidebarOpen = !state.sidebarOpen;
    },
    
    openModal: (state) => {
      state.modalOpen = true;
    },
    
    closeModal: (state) => {
      state.modalOpen = false;
    },
    
    addNotification: (
      state, 
      action: PayloadAction<Omit<UiState['notifications'][0], 'id'>>
    ) => {
      state.notifications.push({
        ...action.payload,
        id: Date.now().toString()
      });
    },
    
    removeNotification: (state, action: PayloadAction<string>) => {
      state.notifications = state.notifications.filter(
        n => n.id !== action.payload
      );
    }
  }
});

export const {
  toggleTheme,
  toggleSidebar,
  openModal,
  closeModal,
  addNotification,
  removeNotification
} = uiSlice.actions;

export default uiSlice.reducer;
```

#### **4. Typed Hooks**

```typescript
// src/store/hooks.ts
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

#### **5. React Component Usage**

```typescript
// src/components/TodoList.tsx
import React, { useEffect } from 'react';
import { useAppDispatch, useAppSelector } from '../store/hooks';
import {
  fetchTodos,
  toggleTodo,
  deleteTodoAsync,
  selectFilteredTodos,
  selectTodoStats
} from '../store/slices/todosSlice';

export function TodoList() {
  const dispatch = useAppDispatch();
  const todos = useAppSelector(selectFilteredTodos);
  const stats = useAppSelector(selectTodoStats);
  const loading = useAppSelector(state => state.todos.loading);
  const error = useAppSelector(state => state.todos.error);
  
  useEffect(() => {
    dispatch(fetchTodos());
  }, [dispatch]);
  
  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;
  
  return (
    <div>
      <div className="stats">
        <span>Total: {stats.total}</span>
        <span>Active: {stats.active}</span>
        <span>Completed: {stats.completed}</span>
      </div>
      
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => dispatch(toggleTodo(todo.id))}
            />
            <span style={{ 
              textDecoration: todo.completed ? 'line-through' : 'none' 
            }}>
              {todo.text}
            </span>
            <button onClick={() => dispatch(deleteTodoAsync(todo.id))}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

```typescript
// src/components/AddTodoForm.tsx
import React, { useState } from 'react';
import { useAppDispatch } from '../store/hooks';
import { addTodoAsync } from '../store/slices/todosSlice';

export function AddTodoForm() {
  const [text, setText] = useState('');
  const dispatch = useAppDispatch();
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (text.trim()) {
      await dispatch(addTodoAsync(text));
      setText('');
    }
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Add a todo..."
      />
      <button type="submit">Add</button>
    </form>
  );
}
```

```typescript
// src/components/TodoFilters.tsx
import React from 'react';
import { useAppDispatch, useAppSelector } from '../store/hooks';
import { setFilter, clearCompleted } from '../store/slices/todosSlice';

export function TodoFilters() {
  const dispatch = useAppDispatch();
  const currentFilter = useAppSelector(state => state.todos.filter);
  
  return (
    <div className="filters">
      <button
        className={currentFilter === 'all' ? 'active' : ''}
        onClick={() => dispatch(setFilter('all'))}
      >
        All
      </button>
      <button
        className={currentFilter === 'active' ? 'active' : ''}
        onClick={() => dispatch(setFilter('active'))}
      >
        Active
      </button>
      <button
        className={currentFilter === 'completed' ? 'active' : ''}
        onClick={() => dispatch(setFilter('completed'))}
      >
        Completed
      </button>
      <button onClick={() => dispatch(clearCompleted())}>
        Clear Completed
      </button>
    </div>
  );
}
```

### Advanced Patterns

#### **1. Entity Adapter (Normalized State)**

```typescript
import { 
  createSlice, 
  createEntityAdapter, 
  PayloadAction 
} from '@reduxjs/toolkit';

interface User {
  id: string;
  name: string;
  email: string;
}

// Entity adapter provides CRUD methods
const usersAdapter = createEntityAdapter<User>({
  selectId: (user) => user.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name)
});

const usersSlice = createSlice({
  name: 'users',
  initialState: usersAdapter.getInitialState({
    loading: false,
    error: null as string | null
  }),
  reducers: {
    // Adapter provides these methods:
    userAdded: usersAdapter.addOne,
    usersAdded: usersAdapter.addMany,
    userUpdated: usersAdapter.updateOne,
    userRemoved: usersAdapter.removeOne,
    usersReceived: usersAdapter.setAll
  }
});

// Entity adapter provides selectors
export const {
  selectAll: selectAllUsers,
  selectById: selectUserById,
  selectIds: selectUserIds
} = usersAdapter.getSelectors((state: RootState) => state.users);

// Normalized state shape:
// {
//   ids: ['1', '2', '3'],
//   entities: {
//     '1': { id: '1', name: 'John', email: 'john@example.com' },
//     '2': { id: '2', name: 'Jane', email: 'jane@example.com' }
//   }
// }
```

#### **2. Listener Middleware (Side Effects)**

```typescript
import { createListenerMiddleware, addListener } from '@reduxjs/toolkit';

const listenerMiddleware = createListenerMiddleware();

// Listen for specific actions and perform side effects
listenerMiddleware.startListening({
  actionCreator: addTodoAsync.fulfilled,
  effect: async (action, listenerApi) => {
    // Show notification
    listenerApi.dispatch(addNotification({
      message: 'Todo added successfully!',
      type: 'success'
    }));
    
    // Auto-remove notification after 3 seconds
    await listenerApi.delay(3000);
    listenerApi.dispatch(removeNotification(/* id */));
  }
});

// Add to store
const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().prepend(listenerMiddleware.middleware)
});
```

#### **3. Selector Optimization with Reselect**

```typescript
import { createSelector } from '@reduxjs/toolkit';

// Input selectors
const selectTodos = (state: RootState) => state.todos.items;
const selectFilter = (state: RootState) => state.todos.filter;
const selectSearchQuery = (state: RootState) => state.ui.searchQuery;

// Memoized selector - only recomputes when inputs change
export const selectVisibleTodos = createSelector(
  [selectTodos, selectFilter, selectSearchQuery],
  (todos, filter, searchQuery) => {
    let filtered = todos;
    
    // Apply filter
    if (filter !== 'all') {
      filtered = filtered.filter(todo =>
        filter === 'completed' ? todo.completed : !todo.completed
      );
    }
    
    // Apply search
    if (searchQuery) {
      filtered = filtered.filter(todo =>
        todo.text.toLowerCase().includes(searchQuery.toLowerCase())
      );
    }
    
    return filtered;
  }
);

// Only recalculates when todos, filter, or searchQuery change
```

---

## Redux Toolkit Query (RTK Query)

### The Data Fetching Revolution

RTK Query is Redux Toolkit's solution for data fetching and caching, introduced in 2021.

#### **What Problem Does It Solve?**

**Before RTK Query:**
```typescript
// Tons of boilerplate for API calls
const fetchUsers = createAsyncThunk('users/fetch', async () => {
  const response = await fetch('/api/users');
  return response.json();
});

const usersSlice = createSlice({
  name: 'users',
  initialState: { data: [], loading: false, error: null },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});

// Component
function UserList() {
  const dispatch = useDispatch();
  const { data, loading, error } = useSelector(state => state.users);
  
  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);
  
  // Render logic...
}
```

**With RTK Query:**
```typescript
// API definition
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getUsers: builder.query<User[], void>({
      query: () => '/users'
    })
  })
});

export const { useGetUsersQuery } = apiSlice;

// Component - that's it!
function UserList() {
  const { data, isLoading, error } = useGetUsersQuery();
  
  // Render logic...
}
```

### Complete RTK Query Example

```typescript
// src/services/api.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

interface CreateTodoRequest {
  text: string;
}

interface UpdateTodoRequest {
  id: string;
  completed?: boolean;
  text?: string;
}

export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ 
    baseUrl: '/api',
    prepareHeaders: (headers) => {
      const token = localStorage.getItem('token');
      if (token) {
        headers.set('authorization', `Bearer ${token}`);
      }
      return headers;
    }
  }),
  
  // Tag types for cache invalidation
  tagTypes: ['Todo'],
  
  endpoints: (builder) => ({
    // Queries (GET)
    getTodos: builder.query<Todo[], void>({
      query: () => '/todos',
      // Provide tags for cache invalidation
      providesTags: (result) =>
        result
          ? [
              ...result.map(({ id }) => ({ type: 'Todo' as const, id })),
              { type: 'Todo', id: 'LIST' }
            ]
          : [{ type: 'Todo', id: 'LIST' }]
    }),
    
    getTodoById: builder.query<Todo, string>({
      query: (id) => `/todos/${id}`,
      providesTags: (result, error, id) => [{ type: 'Todo', id }]
    }),
    
    // Mutations (POST, PUT, DELETE)
    createTodo: builder.mutation<Todo, CreateTodoRequest>({
      query: (body) => ({
        url: '/todos',
        method: 'POST',
        body
      }),
      // Invalidate cache to refetch
      invalidatesTags: [{ type: 'Todo', id: 'LIST' }]
    }),
    
    updateTodo: builder.mutation<Todo, UpdateTodoRequest>({
      query: ({ id, ...patch }) => ({
        url: `/todos/${id}`,
        method: 'PATCH',
        body: patch
      }),
      // Invalidate specific todo and list
      invalidatesTags: (result, error, { id }) => [
        { type: 'Todo', id },
        { type: 'Todo', id: 'LIST' }
      ]
    }),
    
    deleteTodo: builder.mutation<void, string>({
      query: (id) => ({
        url: `/todos/${id}`,
        method: 'DELETE'
      }),
      invalidatesTags: (result, error, id) => [
        { type: 'Todo', id },
        { type: 'Todo', id: 'LIST' }
      ]
    })
  })
});

// Export hooks
export const {
  useGetTodosQuery,
  useGetTodoByIdQuery,
  useCreateTodoMutation,
  useUpdateTodoMutation,
  useDeleteTodoMutation
} = apiSlice;
```

**Store Setup with RTK Query:**
```typescript
import { configureStore } from '@reduxjs/toolkit';
import { apiSlice } from './services/api';

export const store = configureStore({
  reducer: {
    [apiSlice.reducerPath]: apiSlice.reducer
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(apiSlice.middleware)
});
```

**Component Usage:**
```typescript
function TodoList() {
  const { data: todos, isLoading, isError, error } = useGetTodosQuery();
  const [createTodo] = useCreateTodoMutation();
  const [updateTodo] = useUpdateTodoMutation();
  const [deleteTodo] = useDeleteTodoMutation();
  
  const handleAddTodo = async (text: string) => {
    try {
      await createTodo({ text }).unwrap();
      // Automatically refetches todos!
    } catch (err) {
      console.error('Failed to add todo:', err);
    }
  };
  
  if (isLoading) return <div>Loading...</div>;
  if (isError) return <div>Error: {error}</div>;
  
  return (
    <ul>
      {todos?.map(todo => (
        <li key={todo.id}>
          <span>{todo.text}</span>
          <button onClick={() => updateTodo({ 
            id: todo.id, 
            completed: !todo.completed 
          })}>
            Toggle
          </button>
          <button onClick={() => deleteTodo(todo.id)}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### RTK Query Advanced Features

#### **1. Polling**
```typescript
// Auto-refetch every 5 seconds
const { data } = useGetTodosQuery(undefined, {
  pollingInterval: 5000
});
```

#### **2. Conditional Fetching**
```typescript
const { data } = useGetTodoByIdQuery(todoId, {
  skip: !todoId // Don't fetch if no ID
});
```

#### **3. Optimistic Updates**
```typescript
const apiSlice = createApi({
  // ... base config
  endpoints: (builder) => ({
    updateTodo: builder.mutation<Todo, UpdateTodoRequest>({
      query: ({ id, ...patch }) => ({
        url: `/todos/${id}`,
        method: 'PATCH',
        body: patch
      }),
      // Optimistic update
      async onQueryStarted({ id, ...patch }, { dispatch, queryFulfilled }) {
        // Update cache immediately
        const patchResult = dispatch(
          apiSlice.util.updateQueryData('getTodos', undefined, (draft) => {
            const todo = draft.find(t => t.id === id);
            if (todo) {
              Object.assign(todo, patch);
            }
          })
        );
        
        try {
          await queryFulfilled;
        } catch {
          // Rollback on error
          patchResult.undo();
        }
      }
    })
  })
});
```

#### **4. Cache Behavior Customization**
```typescript
const { data } = useGetTodosQuery(undefined, {
  // Refetch on mount if data is older than 60s
  refetchOnMountOrArgChange: 60,
  
  // Refetch when window regains focus
  refetchOnFocus: true,
  
  // Refetch when network reconnects
  refetchOnReconnect: true
});
```

#### **5. Transforming Responses**
```typescript
endpoints: (builder) => ({
  getTodos: builder.query<Todo[], void>({
    query: () => '/todos',
    transformResponse: (response: { data: Todo[] }) => {
      // Transform backend response to frontend format
      return response.data.map(todo => ({
        ...todo,
        text: todo.text.trim(),
        createdAt: new Date(todo.createdAt)
      }));
    }
  })
})
```

#### **6. Code Splitting with Lazy Loading**
```typescript
// Base API
export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: () => ({})
});

// Inject endpoints in separate files
// todosApi.ts
export const todosApi = apiSlice.injectEndpoints({
  endpoints: (builder) => ({
    getTodos: builder.query<Todo[], void>({
      query: () => '/todos'
    })
  })
});

// usersApi.ts
export const usersApi = apiSlice.injectEndpoints({
  endpoints: (builder) => ({
    getUsers: builder.query<User[], void>({
      query: () => '/users'
    })
  })
});
```

---

## Redux vs Alternatives

### State Management Landscape (2026)

#### **1. Redux vs Context API**

**Context API:**
```typescript
// Simple but limited
const TodoContext = createContext<TodoContextType | null>(null);

function TodoProvider({ children }) {
  const [todos, setTodos] = useState<Todo[]>([]);
  
  const addTodo = (text: string) => {
    setTodos([...todos, { id: Date.now(), text, completed: false }]);
  };
  
  return (
    <TodoContext.Provider value={{ todos, addTodo }}>
      {children}
    </TodoContext.Provider>
  );
}
```

**Problems:**
- ❌ No middleware support
- ❌ No DevTools
- ❌ Context changes cause re-renders of all consumers
- ❌ No built-in async handling
- ❌ Can't easily split state into multiple providers

**When to use Context:**
- Simple, infrequent updates (theme, locale)
- Small apps with minimal state
- Passing props down component tree

**When to use Redux:**
- Complex state logic
- Frequent updates
- Need for time-travel debugging
- Large-scale applications
- Team collaboration

#### **2. Redux vs Zustand**

**Zustand:**
```typescript
import create from 'zustand';

const useTodoStore = create((set) => ({
  todos: [],
  addTodo: (text) => set((state) => ({
    todos: [...state.todos, { id: Date.now(), text, completed: false }]
  })),
  toggleTodo: (id) => set((state) => ({
    todos: state.todos.map(t => 
      t.id === id ? { ...t, completed: !t.completed } : t
    )
  }))
}));

// Usage - very simple!
function TodoList() {
  const todos = useTodoStore(state => state.todos);
  const addTodo = useTodoStore(state => state.addTodo);
  // ...
}
```

**Zustand Pros:**
- ✅ Much simpler API
- ✅ Less boilerplate
- ✅ Smaller bundle size
- ✅ Good TypeScript support

**Redux Pros:**
- ✅ Better DevTools
- ✅ Larger ecosystem
- ✅ More predictable (strict patterns)
- ✅ Better for large teams
- ✅ RTK Query for data fetching

**Recommendation:**
- **Zustand**: Small to medium apps, simple state
- **Redux**: Large apps, complex requirements, team projects

#### **3. Redux vs Recoil**

**Recoil (by Facebook):**
```typescript
import { atom, selector, useRecoilState, useRecoilValue } from 'recoil';

// Atoms (state)
const todosState = atom({
  key: 'todosState',
  default: []
});

// Selectors (derived state)
const todoStatsState = selector({
  key: 'todoStatsState',
  get: ({ get }) => {
    const todos = get(todosState);
    return {
      total: todos.length,
      completed: todos.filter(t => t.completed).length
    };
  }
});

// Usage
function TodoList() {
  const [todos, setTodos] = useRecoilState(todosState);
  const stats = useRecoilValue(todoStatsState);
  // ...
}
```

**Recoil Pros:**
- ✅ Fine-grained reactivity
- ✅ Async selectors built-in
- ✅ React-like API

**Redux Pros:**
- ✅ More mature and stable
- ✅ Better documentation
- ✅ Larger community
- ✅ Framework agnostic

#### **4. Redux vs MobX**

**MobX:**
```typescript
import { makeAutoObservable } from 'mobx';
import { observer } from 'mobx-react-lite';

class TodoStore {
  todos = [];
  
  constructor() {
    makeAutoObservable(this);
  }
  
  addTodo(text) {
    this.todos.push({ id: Date.now(), text, completed: false });
  }
  
  toggleTodo(id) {
    const todo = this.todos.find(t => t.id === id);
    if (todo) todo.completed = !todo.completed;
  }
}

const todoStore = new TodoStore();

// Component
const TodoList = observer(() => {
  return (
    <ul>
      {todoStore.todos.map(todo => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
});
```

**MobX Pros:**
- ✅ Less boilerplate
- ✅ Direct mutations
- ✅ Automatic reactivity

**Redux Pros:**
- ✅ More predictable
- ✅ Better debugging
- ✅ Easier to understand data flow
- ✅ Better for large teams

#### **5. Redux vs TanStack Query (React Query)**

**TanStack Query:**
```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function TodoList() {
  const queryClient = useQueryClient();
  
  const { data: todos } = useQuery({
    queryKey: ['todos'],
    queryFn: () => fetch('/api/todos').then(r => r.json())
  });
  
  const mutation = useMutation({
    mutationFn: (newTodo) => fetch('/api/todos', {
      method: 'POST',
      body: JSON.stringify(newTodo)
    }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    }
  });
  
  // ...
}
```

**For Data Fetching Only:**
- **TanStack Query**: Better if you only need data fetching
- **RTK Query**: Better if you already use Redux

**Comparison:**

| Feature | RTK Query | TanStack Query |
|---------|-----------|----------------|
| Bundle Size | Larger (with Redux) | Smaller |
| Learning Curve | Steeper | Gentler |
| State Management | Full Redux | Cache only |
| DevTools | Redux DevTools | React Query DevTools |
| Best For | Redux apps | Standalone |

---

## Best Practices & Patterns

### 1. **State Structure**

#### **❌ Anti-pattern: Deep Nesting**
```typescript
const state = {
  app: {
    user: {
      profile: {
        personal: {
          address: {
            street: '123 Main St'
          }
        }
      }
    }
  }
};

// Updating is painful
state.app.user.profile.personal.address.street = 'New St';
```

#### **✅ Good: Flat, Normalized Structure**
```typescript
const state = {
  users: {
    byId: {
      'user1': { id: 'user1', name: 'John', addressId: 'addr1' }
    },
    allIds: ['user1']
  },
  addresses: {
    byId: {
      'addr1': { id: 'addr1', street: '123 Main St' }
    },
    allIds: ['addr1']
  }
};

// Easy updates
state.addresses.byId['addr1'].street = 'New St';
```

### 2. **Action Naming Conventions**

```typescript
// ✅ Good: Domain/Event pattern
'todos/todoAdded'
'users/userLoggedIn'
'cart/itemRemoved'

// ❌ Bad: Generic or unclear
'ADD'
'UPDATE'
'doSomething'

// ✅ Good: Past tense for events
'order/orderPlaced'
'payment/paymentCompleted'

// ✅ Good: Present tense for requests
'api/fetchTodosRequest'
'api/createTodoRequest'
```

### 3. **Slice Organization**

```typescript
// ✅ Good: Feature-based slices
src/
  store/
    slices/
      todosSlice.ts      // All todo-related logic
      authSlice.ts       // All auth-related logic
      uiSlice.ts         // UI state

// ❌ Bad: Technical-based slices
src/
  store/
    slices/
      dataSlice.ts       // All data together
      loadingSlice.ts    // All loading states
      errorSlice.ts      // All errors
```

### 4. **Selector Patterns**

```typescript
// ✅ Good: Co-locate selectors with slices
// todosSlice.ts
export const selectAllTodos = (state: RootState) => state.todos.items;
export const selectTodoById = (state: RootState, id: string) =>
  state.todos.items.find(t => t.id === id);

// ✅ Good: Use createSelector for expensive computations
import { createSelector } from '@reduxjs/toolkit';

export const selectCompletedTodos = createSelector(
  [selectAllTodos],
  (todos) => todos.filter(t => t.completed)
);

// ✅ Good: Parameterized selectors
export const makeSelectTodoById = () => createSelector(
  [(state: RootState) => state.todos.items, (state, id: string) => id],
  (todos, id) => todos.find(t => t.id === id)
);
```

### 5. **Async Thunk Error Handling**

```typescript
// ✅ Good: Comprehensive error handling
export const fetchTodos = createAsyncThunk(
  'todos/fetchTodos',
  async (_, { rejectWithValue }) => {
    try {
      const response = await api.get('/todos');
      return response.data;
    } catch (error) {
      if (error.response) {
        // Server responded with error
        return rejectWithValue({
          message: error.response.data.message,
          status: error.response.status
        });
      } else if (error.request) {
        // Request made but no response
        return rejectWithValue({
          message: 'No response from server',
          status: 0
        });
      } else {
        // Something else happened
        return rejectWithValue({
          message: error.message,
          status: -1
        });
      }
    }
  }
);

// Handle in slice
extraReducers: (builder) => {
  builder
    .addCase(fetchTodos.rejected, (state, action) => {
      if (action.payload) {
        // Custom error from rejectWithValue
        state.error = action.payload.message;
        state.errorStatus = action.payload.status;
      } else {
        // Generic error
        state.error = action.error.message || 'Unknown error';
      }
    });
}
```

### 6. **Testing**

```typescript
// ✅ Good: Test reducers (pure functions)
describe('todosSlice', () => {
  it('should add a todo', () => {
    const initialState = { items: [], loading: false, error: null };
    const action = addTodo('New todo');
    
    const newState = todosReducer(initialState, action);
    
    expect(newState.items).toHaveLength(1);
    expect(newState.items[0].text).toBe('New todo');
  });
  
  it('should toggle a todo', () => {
    const initialState = {
      items: [{ id: '1', text: 'Test', completed: false }],
      loading: false,
      error: null
    };
    
    const newState = todosReducer(initialState, toggleTodo('1'));
    
    expect(newState.items[0].completed).toBe(true);
  });
});

// ✅ Good: Test async thunks
describe('fetchTodos', () => {
  it('should fetch todos successfully', async () => {
    const mockTodos = [{ id: '1', text: 'Test' }];
    api.get = jest.fn().mockResolvedValue({ data: mockTodos });
    
    const dispatch = jest.fn();
    const thunk = fetchTodos();
    
    await thunk(dispatch, () => ({}), undefined);
    
    const { calls } = dispatch.mock;
    expect(calls[0][0].type).toBe('todos/fetchTodos/pending');
    expect(calls[1][0].type).toBe('todos/fetchTodos/fulfilled');
    expect(calls[1][0].payload).toEqual(mockTodos);
  });
});

// ✅ Good: Test selectors
describe('selectors', () => {
  it('should select completed todos', () => {
    const state = {
      todos: {
        items: [
          { id: '1', completed: true },
          { id: '2', completed: false }
        ]
      }
    };
    
    const completed = selectCompletedTodos(state);
    expect(completed).toHaveLength(1);
    expect(completed[0].id).toBe('1');
  });
});
```

### 7. **Performance Optimization**

```typescript
// ✅ Good: Selective subscriptions
function TodoItem({ id }) {
  // Only subscribes to this specific todo
  const todo = useAppSelector(state => 
    state.todos.items.find(t => t.id === id)
  );
  
  // Component only re-renders when THIS todo changes
}

// ❌ Bad: Over-subscribing
function TodoItem({ id }) {
  // Subscribes to ALL todos
  const todos = useAppSelector(state => state.todos.items);
  const todo = todos.find(t => t.id === id);
  
  // Component re-renders when ANY todo changes
}

// ✅ Good: Memoized selectors
const selectTodoById = (id: string) => 
  createSelector(
    [(state: RootState) => state.todos.items],
    (items) => items.find(t => t.id === id)
  );

// ✅ Good: Shallow equality checks
const { name, email } = useAppSelector(
  state => ({
    name: state.user.name,
    email: state.user.email
  }),
  shallowEqual // From react-redux
);
```

### 8. **Code Splitting**

```typescript
// ✅ Good: Lazy load reducers
import { configureStore } from '@reduxjs/toolkit';

const store = configureStore({
  reducer: {
    // Core reducers loaded immediately
    auth: authReducer,
    ui: uiReducer
  }
});

// Add reducers dynamically
export const injectReducer = (key: string, reducer: Reducer) => {
  if (!store.asyncReducers) {
    store.asyncReducers = {};
  }
  store.asyncReducers[key] = reducer;
  store.replaceReducer(
    combineReducers({
      auth: authReducer,
      ui: uiReducer,
      ...store.asyncReducers
    })
  );
};

// Usage in lazy-loaded route
const AdminPage = lazy(async () => {
  const { default: AdminPage, adminReducer } = await import('./AdminPage');
  injectReducer('admin', adminReducer);
  return { default: AdminPage };
});
```

---

## The Future of Redux (2026 and Beyond)

### Current Trends

#### **1. React Server Components Integration**

Redux is adapting to React Server Components:

```typescript
// Server Component (data fetching)
async function TodosPage() {
  const todos = await fetchTodos(); // Server-side fetch
  
  return (
    <div>
      <TodoList initialTodos={todos} />
    </div>
  );
}

// Client Component (Redux for interactivity)
'use client';

function TodoList({ initialTodos }) {
  const dispatch = useAppDispatch();
  
  // Initialize store with server data
  useEffect(() => {
    dispatch(todosSlice.actions.setTodos(initialTodos));
  }, []);
  
  // Client-side state management for interactions
  const todos = useAppSelector(selectFilteredTodos);
  
  return (
    // Interactive UI
  );
}
```

#### **2. Improved TypeScript Experience**

```typescript
// Future: Better type inference
const slice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    // No need for PayloadAction typing
    increment: (state) => { state.value += 1; },
    add: (state, action) => { // action.payload auto-typed
      state.value += action.payload;
    }
  }
});

// Future: Better RTK Query typing
const api = createApi({
  endpoints: (build) => ({
    // Automatic inference from backend types
    getTodos: build.query<Todo>('/todos')
  })
});
```

#### **3. Signals and Fine-Grained Reactivity**

Redux team exploring signals (like SolidJS):

```typescript
// Potential future syntax
const [count, setCount] = createSignal(0);

// Only subscribes to specific value
const Count = () => <div>{count()}</div>;

// Doesn't re-render when other state changes
```

### What's Not Changing

- ✅ Core principles (single store, actions, reducers)
- ✅ Time-travel debugging
- ✅ Redux Toolkit as recommended approach
- ✅ Backward compatibility

### Alternatives Gaining Ground

- **Zustand**: For simpler apps
- **Jotai/Recoil**: For atomic state
- **TanStack Query**: For server state
- **Signals**: For fine-grained reactivity

### Redux's Position in 2026

**Still Dominant For:**
- Large enterprise applications
- Complex state management
- Teams requiring predictability
- Applications needing robust debugging

**Less Common For:**
- Simple apps (use Context or Zustand)
- Server-first apps (use Server Components)
- Purely data-fetching (use TanStack Query)

---

## Learning Roadmap

### **Phase 1: Fundamentals (Week 1-2)**

**Goals:**
- Understand core principles
- Learn basic Redux Toolkit

**Resources:**
- Official Redux docs: https://redux.js.org
- Redux Toolkit docs: https://redux-toolkit.js.org
- Free course: "Redux Essentials" (official tutorial)

**Practice:**
- Build a counter app
- Build a todo list
- Implement filters and search

### **Phase 2: Intermediate (Week 3-4)**

**Goals:**
- Master async operations
- Learn selectors and performance
- Understand middleware

**Topics:**
- createAsyncThunk
- Memoized selectors
- Entity adapters
- Listener middleware

**Practice:**
- Build an app with API integration
- Implement optimistic updates
- Add loading and error states

### **Phase 3: Advanced (Week 5-6)**

**Goals:**
- Master RTK Query
- Learn advanced patterns
- TypeScript mastery

**Topics:**
- RTK Query caching strategies
- Code splitting
- Testing strategies
- Performance optimization

**Practice:**
- Build a full-featured app
- Implement real-time updates
- Add comprehensive tests

### **Phase 4: Production (Week 7-8)**

**Goals:**
- Production-ready patterns
- DevTools proficiency
- Debugging skills

**Topics:**
- Error boundaries
- Monitoring and logging
- DevTools advanced features
- Performance profiling

**Practice:**
- Deploy a production app
- Monitor and optimize
- Handle edge cases

### Key Concepts Checklist

#### **Must Know:**
- [ ] Three Redux principles
- [ ] Actions and action creators
- [ ] Reducers and immutability
- [ ] configureStore
- [ ] createSlice
- [ ] useAppSelector and useAppDispatch
- [ ] createAsyncThunk
- [ ] Basic RTK Query

#### **Should Know:**
- [ ] Entity adapters
- [ ] Memoized selectors (createSelector)
- [ ] RTK Query cache invalidation
- [ ] Listener middleware
- [ ] TypeScript with Redux
- [ ] Testing strategies
- [ ] Performance optimization

#### **Nice to Have:**
- [ ] Redux DevTools mastery
- [ ] Code splitting
- [ ] Advanced RTK Query patterns
- [ ] Custom middleware
- [ ] Migration strategies

---

## Common Pitfalls and Solutions

### **1. Mutating State Directly**

```typescript
// ❌ Wrong
state.todos.push(newTodo);
state.user.name = 'John';

// ✅ Right (with Redux Toolkit)
state.todos.push(newTodo); // Actually OK with RTK/Immer!

// ✅ Right (without RTK)
return {
  ...state,
  todos: [...state.todos, newTodo],
  user: { ...state.user, name: 'John' }
};
```

### **2. Too Many Slices**

```typescript
// ❌ Bad: Too granular
slices/
  userNameSlice.ts
  userEmailSlice.ts
  userAgeSlice.ts

// ✅ Good: Group related state
slices/
  userSlice.ts // Contains all user state
```

### **3. Storing Derived Data**

```typescript
// ❌ Bad: Storing computed values
const slice = createSlice({
  name: 'todos',
  initialState: {
    items: [],
    completedCount: 0 // Derived from items!
  }
});

// ✅ Good: Use selectors
export const selectCompletedCount = createSelector(
  [selectTodos],
  (todos) => todos.filter(t => t.completed).length
);
```

### **4. Not Using RTK Query for API Calls**

```typescript
// ❌ Bad: Manual API state management
const fetchTodos = createAsyncThunk('todos/fetch', async () => {
  const response = await fetch('/api/todos');
  return response.json();
});

// ✅ Good: Use RTK Query
const api = createApi({
  endpoints: (build) => ({
    getTodos: build.query({ query: () => '/todos' })
  })
});
```

---

## Conclusion

### **The Redux Journey Summary**

**2015-2019**: Revolutionary but verbose
- Solved major React state problems
- Too much boilerplate
- Steep learning curve

**2019-2021**: Redux Toolkit transformation
- Reduced boilerplate by 80%
- Improved developer experience
- Better TypeScript support

**2021-2026**: Maturity and specialization
- RTK Query for data fetching
- Adapting to modern React
- Still industry standard

### **When to Use Redux in 2026**

**✅ Use Redux When:**
- Building large-scale applications
- Need predictable state management
- Require time-travel debugging
- Working in a team
- Complex state logic
- Need robust DevTools

**❌ Don't Use Redux When:**
- Building simple apps (use Context/Zustand)
- Only need data fetching (use TanStack Query)
- Server-first architecture (use Server Components)
- Prototyping quickly

### **Final Recommendations**

1. **Always use Redux Toolkit** - Never vanilla Redux
2. **Use RTK Query for API calls** - Don't reinvent caching
3. **Learn TypeScript** - Essential for modern Redux
4. **Master DevTools** - Powerful debugging capabilities
5. **Follow official docs** - They're excellent
6. **Start simple** - Add complexity as needed
7. **Test your reducers** - They're pure functions
8. **Optimize performance** - Use selectors wisely

### **Resources**

**Official:**
- Redux Toolkit: https://redux-toolkit.js.org
- Redux Core: https://redux.js.org
- RTK Query: https://redux-toolkit.js.org/rtk-query/overview

**Learning:**
- Redux Essentials Tutorial (official)
- Redux Fundamentals Tutorial (official)
- Egghead.io courses

**Community:**
- Redux Discord
- Stack Overflow
- GitHub Discussions

---

**Remember**: Redux has evolved significantly. If you learned it before 2019, you need to relearn with Redux Toolkit. The modern experience is dramatically better than classical Redux.

Good luck on your Redux journey! 🚀
