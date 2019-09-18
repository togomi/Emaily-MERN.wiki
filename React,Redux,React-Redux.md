1. Redux
* Redux is a state container where you can store your application state in an efficient and convenient manner
 (JavaScript App을 위한 상태 컨테이너)

Why do we need?
- Main components consisting of child components
- These components need to access other "this.props.X".
- You can store entire application state in "store" (in one place)

Redux의 3가지 기본 Concepts
1. Actions
          - 일반 Javascript 객체
          - Action creator로 생성 (단순히 자바스크립 객채 return)

2.  Reducers
          - Reducer는 현재 state를 가지고, action에 따라 새로운 state를 반환
          - State는 절대 undefined일수가 없어서 기존 state를 가져야함 (initialState)

3.  Store
          - 'redux' package에서 import
          - 간단히 const store=createStore(reducer)로 만듬

주의할점
- 가능한 상태 값이 없는 Component를 개발. (밑에 설명한듯이 Pure function Component 형태이기 때문)
- Component에 state 값을 포함할때마다 어떤 component에서 이 상태 값을 변경하는지 Track하기
     => 어떤 컴포넌트가 redux container 역하를 하게 될지 결정됨
- App이 커질수록 많은 Component 상태값이 App 전체에 분산되는 느낌..
     => 다수 component에서 사용할수 있는 하나의 구조로 바꿔야함
     => 상위 component에 전달해서, 그 값을 관리하는 parent component에서 state를 변경하기

Principles:
1. Single Source of Truth
    - the state of your whole application is stored in an object tree within a single core
2. State is read-only
    - The only way to change the state is to emit an Action
3. Changes are made with pure functions
    - Reducers have to be pure functions

*Note: Immutable State and Pure Functions
Pure function - given the same input, it will always return the same result (have standard, returning true/false)
Impure function - given the same input, we can't be sure the result it will not change. (having variable outside... so it can change depending on threshold)

Immutability of State
1. When making operations with arrays. Don't use push(), splice() => USE concat(), slice(), or ...spread operator
2. When making operations with objects. USE Object.Assign() or ...spread operator



2. React-Redux
Why use this?
- react-redux를 사용하면 boilerplate 일부를 제거하고 최적화를 수행가능
- store를 listen하고 있는 component에 대해 "componentWillUnmount"를 define할 필요가 없음
- 더이상 this.state = {...}를 constructor에 define하지 않아도 됨

기본 Tools (import {Provider, connect} from 'react-redux')
     Provider 컴포넌트 & connect 함수

1. Provider 
          - connect() 함수를 사용해서 "connect"할수 있도록 App의 store를 "provide" 함
          - 이런식으로 Provide component를 App에 Wrapping하면 됨
<Provider store={store}>  
  <div className="App">
    ...
  </div>
</Provider> 

2. connect()
          - component를 store에 연결시켜줌
          - 2 parameters(mapStateToProps, mapDispatchToProps)를 받아서 component를 통과(pass)시키는 함수를 return

          - mapStateToProps: component의 props에 mapping할 state를 정의
               example: filterBy를 component props에 추가하는것
const mapStateToProps = (state) => {  
  return {
    filterBy: state.filterBy
  }
}
            - mapDispatchToProps: dispatcher를 component의 props에 matching함
const mapDispatchToProps = (dispatch) => {  
  return {
    updateFilter: (ev) => dispatch(setFilter(ev.target.value))
  }
}


React-Redux Setup
- Usually 5 elements
     1. Store
     2. Provider
     3. Actions
     4. Reducers
     5. Middleware (can be optional in certain scenarios)

In React Side: Smart components (Container) - Pass data as props -> Dumb Components
- Store: create and maintain entire props (application states)




Examples:
In client/src/index.js 

Example 1: Increment Counter 
import {createStore} from 'redux';

// Step 3: define reducers
const reducer = function (state={}, action){ // state initialize
    switch(action.type){
        case "Increment":
            return state + action.payload;
            break;
        case "Decrement":
            return state - action.payload; 
            break;
    }
    return state
}

// Step 1: Create the store
const store = createStore(reducer);
store.subscribe(function(){
    console.log('current state is: ' , store.getState())
})

// Step 2: Create and dispatch actions
store.dispatch({type:"INCREMENT", payload: 1});
 - payload can be anytihng

Example 2: Object (Book)
store.dispatch({
    type: "POST_BOOKS",
    payload: [{
        id: 1, 
        title: 'this is the book title',
        price: 33.33
    }, 
    {
        id:2, 
        title: ' second book title',
        price: 50
})


Dispatch Functions
it overrides previous state = > you need to append if you want access to previous ) => use concat function
OR
return { books: [...state.books, ...action.payload]}

This is equivalent to:
   var arr1 = [1, 2];
   var arr2 = [3, 4];
then arr1 = [...arr1, ...arr2] is equal to arr1=[1,2,3,4]


How to Update/Delete in Redux (reducers)
* Delete
  store.dispatch( {type: "DELETE_BOOK", payload: {id: 1} }
  1. create a copy of current array of books
         const temp = [...state.books]
   2. determine at which index in the books array is the book to be deleted
        const index = currentBook.findIndex( function(book){ return book.id==action.payload.id } }
   3. use slice to remove the book at the specified index.
        return {books: [...temp.slice(0, index), ...temp.slice(index+1) ] }

* Update
  store.dispatch( {type: "UPDATE_BOOK", payload: {id: 1} }
    => Same idea with delete


How to Combine Reducers
 => create "actions" and "reducers"; 

inside "reducers" have index.js
    import {combineReducers} from 'redux';

    // import reducers to be combined
    import {bookReducers} from './bookReducers';

    // combine the reducers => this is state object, all reducers in one single object
    export default combineReducers({
        books: bookReducers
    })


Actions
// make a function in actions/...
export function postBooks(book){}

// instead of having this function in app.js, import it and dispatch function
store.dispatch(postBooks([.xxxx]));


Middleware
it allows us to execute some task after an action has dispatch and then a user is executed.

npm install --save redux-logger
=> great tool to see state changes
import logger from 'redux-logger'

import {applyMiddleware} from 'redux';

const middleware= applyMiddleware(logger);
const store=createStore(reducers, middleware); // updated

3. React (+ react-redux)
리액트란?
- UI Library

Required Modules:
npm install react, react-dom, react-redux, react-router

Connect React Application to the Redux Store
import {Provider} from 'redux';

<Provider store={store}> </Provider>
=> This makes our react application be able to access the state from any component

in components (eg, bookLists.js)
import {connect} from 'react-redux';

class BooksList extends React.Component{
    render(){ something}
}
&&
function mapStateToProps(state){
    return{
        books: state.books.books
    }
}
&&
export default connect(mapStateToProps)(BooksList);
How does this connect(mapStateToProps) work?
- when pass mapStateToProps as an argument to "connect", the component is subscribing to the store.
- by doing so, it returns an updated state to our local component.
- store to log the current state
=> Can access any state using "this.props.books"


Dispatch Actions from React
Inside of react component, 

componentDidMount(){
    // dispatches an action
    this.props.getBooks();
}

function mapDispatchToProps(dispatch){
    return bindActionCreators( { getBooks:getBooks}, dispatch) } // can be imported from 'redux'
}

and add to connect function