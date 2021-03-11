# What is a HOC ?

A higher-order component (HOC) is an advanced technique in React for reusing component logic. HOCs are not part of the React API, per se. 
They are a pattern that emerges from React’s compositional nature.

Concretely, a higher-order component is a function that takes a component and returns a new component.

`const EnhancedComponent = higherOrderComponent(WrappedComponent);`

Whereas a component transforms props into UI, a higher-order component transforms a component into another component.

HOCs are common in third-party React libraries, such as Redux’s connect and Relay’s createFragmentContainer.

# What are uncontrolled elements ?

Components live and breathe through their state and prop. What HTML form elements have in common with React components is that they naturally keep some internal state. Their values are also automatically stored in their value attribute.

Allowing form elements to manage their own state in React makes them uncontrolled components. That’s just a fancy way of saying the DOM handles the state instead of React. And while that works, it is often easier to use controlled components, where React handles the state and serves as the single source of truth rather than the DOM.

# What are render props ?

The term “render prop” refers to a technique for sharing code between React components using a prop whose value is a function.
A component with a render prop takes a function that returns a React element and calls it instead of implementing its own render logic.

```
<DataProvider render={data => (
  <h1>Hello {data.target}</h1>
)}/>
```


Libraries that use render props include React Router, Downshift and Formik.

See [Official Doc for Render Props](https://react.js.org/docs/render-props.html)

# What are hooks ?

Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.

Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes.

Hooks let us abstract different pieces of complexity from our functional components. They are regular functions that you import directly from the react library and call in your components. Different hooks do different things:

## useEffect
useEffect is a hook for encapsulating code that has ‘side effects,’ and is like a combination of componentDidMount, componentDidUpdate, and componentWillUnmount. Previously, functional components didn’t have access to the component life cycle, but with useEffect you can tap into it.

```
// Similar to componentDidMount and componentDidUpdate:
  useEffect(() => { // Update the document title using the browser API
    document.title = "You clicked ${count} times";
  });
```

## useState 
useState is a hook that encapsulates local state management. Previously, functional components were called “stateless components,” but no longer! With useState, we can utilize what seems like local state for storing values. Actually, they’re more like “state variables” that React keeps track of by the order you declared them. useState saves us from having to create class-based components for state-related responsibilities, since it gives functional components the power and flexibility to handle it themselves.

`const [count, setCount] = useState(0);`

We call it inside a function component to add some local state to it. React will preserve this state between re-renders. useState returns a pair: the current state value and a function that lets you update it.
The only argument to useState is the initial state.
The array destructuring syntax lets us give different names to the state variables we declared by calling useState.

## useContext 
useContext is a hook for getting broadly shared application data from context providers.

Source : [quick-intro-to-react-hooks Tuto](https://codeburst.io/quick-intro-to-react-hooks-6dd8ecb898ed)
