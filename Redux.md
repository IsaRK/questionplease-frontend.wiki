# Tutorial/Examples I used (ranked from most to less useful) :

[Carl Rippon - Managing State with Redux and TypeScript](https://www.carlrippon.com/managing-app-state-with-redux-and-typescript-p1/)

[Official Tutorial - Basic Redux Data Flow](https://redux.js.org/tutorials/essentials/part-3-data-flow)

![Basic Flow](https://medium.com/swinginc/react-redux-typescript-into-the-better-frontend-tutorial-d32f46e97995)

[FreeCodeCamp - Simple Store/Reducer/ActionCreator example](https://www.freecodecamp.org/news/how-to-use-redux-in-your-react-typescript-app/)

[React TypeScript with Thunks Tutorial](https://levelup.gitconnected.com/set-up-a-typescript-react-redux-project-35d65f14b869)

[More complex React/Redux/TypeScript tutorial on Medium](https://medium.com/swinginc/react-redux-typescript-into-the-better-frontend-tutorial-d32f46e97995)

## React/Typescript cheatSheets : 
[https://github.com/typescript-cheatsheets/react](https://github.com/typescript-cheatsheets/react)

[https://github.com/piotrwitek/react-redux-typescript-guide](https://github.com/piotrwitek/react-redux-typescript-guide)

# Definitions

## Actions and action creators

Actions creators are functions that create and return action objects

## Reducer
The reducer is a function that will update the state

## Store
We create a function to create the store which uses the createStore function from Redux:

## Connecting components

We pass a function into useSelector that takes in the state from the store and returns the relevant piece of data. 

We can use the useDispatch hook to invoke store actions.
useDispatch returns a function that we name dispatch. We then invoke actions using dispatch by passing our action creators into it:

[Official Standard Redux pattern](https://redux.js.org/tutorials/fundamentals/part-7-standard-patterns)

## Thunk

[Dave Ceddia very good simple explanation](https://daveceddia.com/what-is-a-thunk/)

Redux needs a library like Redux Thunk to handle asynchronous actions. React components interact with synchronous and asynchronous actions in the same way. The main difference is in the action creators. Asynchronous action creators return a function that eventually dispatches an action object, whereas synchronous action creators return the action object immediately.

Example :
From the UI, you can dispatch a Thunk :

```
export function setNewIdentity(accountInfo: AccountInfo) {
    return async function (dispatch: (arg0: any) => void, getState: any) {
        const result = new Identity(accountInfo, undefined);
        try {
            const userInfo = await result.getUserInfo();
            result.login = userInfo.login;
            dispatch(loginSignedIn(result));
        } catch (error) {
            dispatch(networkError(error));
        }
    };
}
```

The thunk will dispatch actions creators. These actions creator will be catched by our reducer and the state will be updated.

Redux Thunk is middleware that allows you to return functions, rather than just actions, within Redux. 
This allows for delayed actions, including working with promises.

One of the main use cases for this middleware is for handling actions that might not be synchronous, for example, using axios to send a GET request. 
Redux Thunk allows us to dispatch those actions asynchronously and resolve each promise that gets returned.

We can also chain dispatch if necessary [Tutorial for dispatch chaining](https://blog.jscrambler.com/async-dispatch-chaining-with-redux-thunk/)