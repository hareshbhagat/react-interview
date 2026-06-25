
1. What is React?
•React is a JavaScript library used to build user interfaces.
•It uses reusable components to create UI.
•It follows component-based architecture and uses Virtual DOM for fast performance.
2. What is JSX?
•JSX is a syntax that looks like HTML but is written inside JavaScript.
•It makes UI code easy to write and read.
•Browsers cannot read JSX directly, so Babel converts it into normal JavaScript.
3. What is Virtual DOM?
•Virtual DOM is a lightweight copy of the real DOM kept in memory.
•React uses it to check changes first, and then updates only the changed parts in the real DOM.
•Improves performance and speed.
4.Props vs State?
•Props are external, passed from parent, and are read-only.
•State is internal, managed within the component, and can be changed.
•Props come from outside, state lives inside the component.
5. What is Reconciliation?
•Reconciliation is the process React uses to update the DOM efficiently.
•React compares the old and new Virtual DOM to find differences (diffing).
•Only the changed elements are updated in the real DOM.
6. Why are Keys important?
•Keys uniquely identify list items so React can track changes.
•They help React know which item was added, removed, or changed.
•Using wrong or duplicate keys can cause rendering bugs.

7. How does useState work?
•useState is used to add state to functional components.
•It returns two things: the current state value and a function to update it.
•When the setter function is called, the component re-renders with the new value.

8. What is State?
State is internal data of a component.
It controls dynamic UI behavior.
State changes cause re-render.
Managed using useState hook.

9. How does useEffect work?
•use-effect is used to handle side effects like API calls, subscriptions, or DOM updates.
•It runs after the component renders.
•We can control when it runs using a dependency array.
10. Dependency Array in useEffect?
•Dependency array is the second argument of use-effect 
•It controls when the effect should run 
•The effect runs only when dependency values change 
•It helps avoid unnecessary execution and improves performance.
11. useEffect with empty []?
•When we pass an empty array [], useEffect runs only once after the first render.
•It works like componentDidMount in class components.
•This is used for one-time operations like fetching initial data.
12. useEffect with no dependency?
•If we pass no dependency array, useEffect runs after every single render.
•This can cause performance issues if not handled carefully.
•It should be used rarely and with caution.
13. Cleanup function in useEffect?
•Cleanup function is used to clean side effects in useEffect
•It runs before component unmounts or before next effect runs .
•This avoid memory leaks.
14. What is useRef?
•useRef is a React Hook used to create a mutable reference.
•It is used to access DOM elements directly.
•Updating it does not cause re-render.
15. What is useMemo?
•useMemo is used to cache the result of a function.
•It prevents unnecessary calculations.
•It runs again only when dependency values change.
16. What is useCallback?
•useCallback is used to cache a function 
•It prevents unnecessary function re-creation 
•It returns the same function unless dependencies change
17. useMemo vs useCallback?
•useMemo returns a memoized value (result of a function).
•useCallback returns a memoized function itself.
•Both are used to improve performance by avoiding unnecessary work on re-renders.
18. What is Prop Drilling?
•Prop drilling is passing data through many layers of components.
•It makes code messy and hard to manage.
•It is solved using Context API or state management tools like Redux.
19. What is Context API?
•Context API is used to share data globally without passing props manually .
•Any component can access the data directly using useContext hook.
•It is used for themes, user info, and language settings.
20. What is React.memo?
•React.memo is a Higher Order Component (HOC).
•It prevents unnecessary re-render of a component.
•It re-renders only when props change 
21. What is Lifting State Up?
•Lifting State Up is the process of moving state to parent component 
•so multiple child components can use same data 
•parent passes data using props .

22. Controlled Component
Form input is controlled by React state.
Value comes from state variable.
onChange updates the state.
Provides full control over form.

23. Fragment (<> </>)
Used to wrap multiple elements.
Avoids adding extra div in DOM.
Keeps DOM clean and optimized.
Syntax is <> </> or React.Fragment.
24. Controlled vs Uncontrolled?
•Controlled components use React state to manage form values and are more predictable.
•Uncontrolled components use DOM references (useRef) and are simpler to set up.
•Controlled is preferred for most cases.
25. What is React.lazy?
•React.lazy is used for lazy loading components,
•It loads component only when needed.
•This reduces the initial bundle size
26. What is Suspense?
•Suspense is a component that shows a fallback UI (like a loading spinner) while waiting for a lazy-loaded component to load.
•It is used together with React.lazy.
•It improves the user experience during loading.
27. What is Code Splitting?
•Code splitting divides the app into smaller chunks
•loads only the code needed at that moment.
•This reduces the initial load time and improves performance.
28. Re-render vs Re-mount?
•Re-render updates the existing component in place and keeps the state.
•Re-mount destroys and recreates the component, which resets state.
•Re-mount happens when a component's key changes.
29. What is Debouncing?
•Debouncing is a technique to delay function execution
•It helps to reduce unnecessary API calls or function calls.
•It runs the function only after the user stops typing.
30. What is Throttling?
•Throttling is a technique that runs a function at fixed time intervals.
•It does not execute on every user action. 
•It Skips extra calls between intervals
31. What is useReducer?
•useReducer is a React Hook used for state management.
•It is used when state logic is complex 
•It works using a reducer function and actions 
32. What are Custom Hooks?
•Custom hooks are reusable functions that use built-in hooks inside them.
•It is used to reuse logic across components.
•Custom hooks start with 'use' by convention, like useFetch.
33. What is React Router?
•React Router is a library used to add navigation and routing to React apps.
•It allows switching between different pages without reloading the browser.
•It is mainly used in Single Page Applications (SPAs).

34. How to make API calls in React?
•API calls are made using fetch or axios inside a useEffect hook.
•The response data is stored in state using useState.
•The UI is updated automatically when the state changes.
35. Where to call APIs?
•APIs should be called inside useEffect so they run after the component mounts.
•Never call APIs directly in the render or component body as it causes infinite loops.
•useEffect with empty [] is the best place for initial data fetch.
36. fetch vs axios?
•fetch is a built-in browser API that does not need installation.
•axios is an external library with better error handling and support for interceptors.
•axios automatically parses JSON responses, while fetch requires manual .json() parsing.
37. What is State Management?
•State management is the process of handling and sharing data across components in an app.
•It controls how data flows and how the UI updates.
•Good state management is very important for large-scale applications.
38. Context API vs Redux?
•Context API is simple, built-in, and good for small to medium apps.
•Redux is more powerful, scalable, and better for large apps with complex state.
•Context can get messy with many nested providers; Redux keeps things organized.
39. What is Redux?
•Redux is a state management library that stores all global app data in a single store.
•Components can read from or update the store using actions and reducers.
•It provides a predictable and centralized state flow.

40. Why do we use Redux?
•To share data between multiple components.
•To avoid prop drilling.
•To manage large-scale application state easily.

41.Flow of redux
 ->  Action
-> dispatch
 → reducer 
→ store updates
→ UI re-renders
42. What is Redux Toolkit?
•Redux Toolkit is the official and simplified way to use Redux.
•It reduces the amount of boilerplate code needed.
•It provides useful utilities like createSlice, configureStore, and createAsyncThunk.
43. Actions, Reducers, Store?
•Action is a plain object javascript ,that describedit what happened in the application and is dispatched to update the state.

What is reducer
•Reducer is a function that takes old state and action and returns new state.

store
•Store is the central place that holds the entire application state.

44.What is useSelector and useDispatch?
🔹 useSelector (Redux)
useSelector allows a component to access and subscribe to Redux store state.
Takes a function to select required data.
Component re-renders when selected state changes. 
Used in Redux with React.

🔹 useDispatch (Redux)
useDispatch is used to send actions to Redux store 
It triggers state updates 
Calls action creators 
Updates data via reducers 
Used in Redux
45.What is Redux Thunk / Redux Saga?
🔹 Redux Thunk
Redux Thunk is a middleware that lets you write async logic and dispatch functions in Redux.
Used for API calls (async logic) 
Simple and easy to use 
🔹 Redux Saga
Redux Saga is a middleware used to handle async operations using generator functions. 
Handles side effects like API calls, delays, etc. 
Better for large and complex apps.

What is zustand?
Zustand is a lightweight state management library for React used to manage global state without prop drilling.
It provides a simple API using hooks, requires no provider setup, and has minimal boilerplate compared to Redux. 

46.What is createSlice in Redux Toolkit?
· createSlice is a function from Redux Toolkit used to create reducers and actions together in a simpler way.
·  Reduces boilerplate code in Redux 
·  Automatically generates action creators 
·  Combines state, reducers, and actions in one place.

47.what is middleware in react
Middleware is a function that sits between action and reducer to handle async logic or side effects.

What is error handling.

Error handling in React means managing errors in the application so it doesn’t crash.
It uses try-catch for API calls and Error Boundaries for UI errors.
This ensures a stable app and better user experience.

What is component based articture 
Divide UI into small reusable components
Each component is independent (own logic + UI)
Components can be reused across the app
Makes code easy to maintain and scale
  

48.What is <Routes> and <Route>
·  <Routes> is a wrapper that contains all route definitions 
·  It matches the URL and renders the correct component 
·  <Route> is used to define a path and its component 
·  Each <Route> has path and element props

49.What are Nested Routes? How to implement?
·  Nested routes means routes inside another route (parent-child routing) 
·  Used to create layouts with shared UI (header, sidebar, etc.) 
·  Child routes render inside parent component 
·  Helps in better structure and code organization

50.What is useNavigate? How to use it?
·  useNavigate is a hook used to navigate between routes programmatically 
·  Used for navigation on button click, form submit, etc. 
·  Returns a function to change route

 51.What is useParams?

·  useParams is a hook used to get URL parameters 
·  It returns an object of key-value pairs 
·  Used for dynamic routing (e.g., /user/:id)

52.How to implement Protected / Private Routes?
·  Protected routes restrict access to certain pages (like dashboard) 
·  Used for authentication (login required) 
·  Check if user is logged in or has token 
·  If authenticated → show component




53.  What is the difference between Real DOM and Virtual DOM?
🔹 Real DOM
Real DOM is the actual DOM present in the browser 
Any change updates the entire DOM (slow performance) 
Direct manipulation is expensive (takes more time) 
🔹 Virtual DOM
Virtual DOM is a lightweight copy of the real DOM kept in memory 
React uses it to detect changes efficiently 
Only updates the changed parts in the real DOM (fast performance)


55.What is uncontrolled component
·  An uncontrolled component is a form element whose value is handled by the DOM 
·  The input value is not stored in React state 
·  We use ref (useRef) to access the input value

56.What is SPA (Single Page Application)?
·  SPA is a web application that loads a single HTML page 
·  Content updates dynamically without reloading the page 
·  Uses JavaScript to update UI 
·  Provides fast and smooth user experience

57. What is the role of render() method?
·  render() method is used to return JSX (UI) in a component 
·  It tells what should be displayed on the screen 
·  It updates UI whenever state or props change 
·  It is used in class components

58. What is React.StrictMode?
·  React StrictMode is a tool for highlighting potential problems in the app 
·  It helps in detecting unsafe lifecycle methods 
·  It gives warnings for deprecated features.

59. What is Conditional Rendering in React?
·  Conditional rendering means showing UI based on a condition 
·  It works like JavaScript conditions (if/else) 
·  Used to display different content dynamically 
·  Common methods: if/else, ternary ? :, && operator

60. How to handle events in React?
·  Events are handled using functions (event handlers) 
·  Use camelCase syntax (e.g., onClick, onChange) 
·  Pass function as a callback (not string) 
·  Can use arrow function or normal function

61.What are React Hooks? Why were they introduced?
·  React Hooks are functions that let you use state and lifecycle features in functional components 
·  Remove need of class components.
·  it make code simpler and reusable 

62.What are the Rules of Hooks?
·  Hooks can only be used inside functional components 
·  Hooks must be called at the top level (not inside loops, conditions, or nested functions) 
·  Hooks cannot be used inside class components

63.What is useContext?
·  useContext is a hook used to access data from Context API 
·  It helps share data without prop drilling 
·  Directly gets value from a context 
·  Makes code cleaner and easier 
·  Used for global data like theme, user, auth
 
64.How to create a useFetch custom hook?
·  A custom hook is a reusable function that uses other hooks 
·  useFetch is used to fetch API data 
·  Uses useState to store data, loading, error 
·  Uses useEffect to call API on mount 
·  Returns data, loading, and error

65.What is Higher-Order Component (HOC)? Give example.
·  HOC is a function that takes a component and returns a new enhanced component 
·  Used to reuse component logic 
·  Does not modify original component.

66.What are Error Boundaries?
·  Error Boundaries are components that catch JavaScript errors in child components 
·  They prevent the whole app from crashing 
·  Show fallback UI instead of broken UI

67.How to pass data between Sibling components?
·  Sibling components cannot directly share data 
·  Data is passed using common parent (lifting state up) 
·  Store data in parent state 
·  Pass data via props to both siblings

68.What is the children prop?
·  children prop is used to pass content between opening and closing tags 
·  It allows components to wrap and display nested content 
·  Makes components reusable and flexible 
·  Accessed using props.children

69.How to optimize list rendering in React?
·  Use unique key for each list item 
·  Use React.memo to prevent unnecessary re-renders 
·  Use useMemo for expensive calculations


70.What causes unnecessary re-renders?
·  State changes on every render 
·  Parent component re-renders → child also re-renders 
·  Passing new object/array/function every time

71.What is React Profiler? How to use it?
·  React Profiler is a tool to measure performance of components 
·  It shows which components are re-rendering 
·  Helps find slow or unnecessary renders.

72.How to handle API errors in React? (try-catch)
 ·  Use try...catch with async/await 
·  Wrap API call inside try block 
·  Handle error in catch block 
·  Store error in state using useState 
·  Show error message in UI 
·  Always handle loading and error separately

73.What is CORS? How to fix CORS error
·  CORS is a security feature in browsers 
·  It blocks requests from different origin (domain/port/protocol) 
·  Prevents unauthorized API access 
·  Happens when frontend and backend are on different domains

74.What are HTTP Methods (GET, POST, PUT, PATCH, DELETE)?
 🔹 HTTP Methods
HTTP methods are used to perform operations on server/API 
Define what action we want to do with data 

🔹 GET
Used to fetch data from server 
No data is changed 
Safe and read-only 

🔹 POST
Used to send new data to server 
Creates new resource 
Data is sent in request body
 🔹 PUT
Used to update full data 
Replaces entire resource 
Sends complete object 

🔹 PATCH
Used to update partial data 
Only changes specific fields 
More efficient than PUT 

🔹 DELETE
Used to remove data from server 
Deletes resource


javascript



1. var vs let vs const?
•var is function-scoped and can be re-declared.
•let and const are block-scoped.
•const cannot be reassigned after declaration.
•let can be updated.
•Prefer const by default and use let when you need to reassign.

3. What is Hoisting?
•Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their scope before execution.
•var is hoisted and initialized as undefined.
•let and const are hoisted but not initialized (Temporal Dead Zone).

4. What is Closure?
•Closure is a feature in JavaScript where an inner function can access variables of its outer function even after it has executed.
•It is used for data privacy and in callbacks.
•Closures are a fundamental concept in JavaScript.

5. Arrow vs Regular Function?
•Arrow functions do not have their own this; they use the this from the surrounding scope (lexical this).
•Regular functions have their own this that depends on how they are called.
•Arrow functions are shorter and preferred in React.

6. What is this keyword?
•this keyword refers to the object that is executing the current function, and its value depends on how the function is called
•this refers to the current execution context.
•In regular functions, this depends on how the function is called.
•In arrow functions, this is lexically inherited from the outer scope.
•In React class components, this refers to the component instance.

7. What are Promises?
•A Promise is an object that handles asynchronous operations.
•A promise can be in three states: pending, fulfilled (success), or rejected (error).
•We use .then() for success and .catch() for errors.

8. What is async/await?
•async/await is a cleaner way to write asynchronous code using Promises.
•An async function always returns a Promise.
•await pauses execution until the Promise resolves.
•Use try-catch to handle errors.

9. What is Event Loop?
•Event Loop handles asynchronous operations in JavaScript (since JS is single-threaded).
•It continuously checks if the Call Stack is empty.
•If empty, it moves tasks from the Callback Queue to the Call Stack for execution

11. setTimeout vs setInterval?
•setTimeout runs a function once after a specified delay.
•setInterval runs a function repeatedly at a fixed time interval.
•Both are asynchronous.
•Use clearTimeout and clearInterval to cancel them.

13. == vs ===?
•== checks only value and does type coercion (converts types before comparing).
•=== checks both value and type strictly without conversion.
•Always prefer === to avoid unexpected bugs caused by automatic type conversion.

15. null vs undefined?
•undefined means a variable has been declared but no value has been assigned yet.
•null is an intentional empty value assigned by the developer.
•Both mean 'no value' but undefined is automatic and null is deliberate.

17. Array methods?
•map() transforms each element and returns a new array.
•filter() returns elements that pass a condition.
•reduce() accumulates values into a single result.
•forEach() just loops through elements without returning anything.

19. Spread & Destructuring?
•Spread operator (...) expands an array or object into individual elements.
•Destructuring extracts values from arrays or objects into variables.
•Both make code cleaner and are widely used in React for props and state.

21. Deep vs Shallow Copy?
•Shallow copy copies only the top-level values; nested objects still share the same reference.
•Deep copy creates a completely independent copy including nested objects.
•Use JSON.parse(JSON.stringify()) or libraries for deep copy.

23. Template Literals?
•Template literals use backticks (`) instead of quotes and allow embedding variables directly with ${variable}.
•They support multi-line strings without special characters.
•They make string concatenation much cleaner.

25. call, bind, apply?
•All three are used to set the value of this manually.
•call() calls the function immediately with individual arguments.
•apply() calls immediately but takes an array of arguments.
•bind() returns a new function with this bound, without calling it.

27. Event Bubbling & Capturing?
•Event bubbling means an event starts at the target element and bubbles up to the parent elements.
•Event capturing is the opposite, going from parent down to the target.
•Default behavior is bubbling.
•Use stopPropagation() to stop it.

29. localStorage vs sessionStorage vs Cookies?
•localStorage stores data permanently until manually cleared.
•sessionStorage stores data only for the current browser tab session.
•Cookies are sent with every HTTP request and can have expiry times.
•Each has different security and storage use cases.

31. JSON.parse vs stringify?
•JSON.stringify() converts a JavaScript object to a JSON string for sending data.
•JSON.parse() converts a JSON string back to a JavaScript object after receiving data.
•Both are essential for API communication.

33. Object methods?
•Object.keys() returns an array of the object's keys.
•Object.values() returns an array of the values.
•Object.entries() returns an array of [key, value] pairs.
•These are useful for looping through or transforming objects.

35. typeof operator?
•typeof is used to check the data type of a variable and returns a string like 'string', 'number', 'boolean', 'object', 'undefined', or 'function'.
•It is useful for debugging and type checking.

37. If API is slow, what will you do?
•I will show a loading indicator so the user knows something is happening.
•I will optimize API calls using debouncing or caching.
•I will also coordinate with the backend team to identify and fix the root performance issue.

39. If UI is freezing, what will you do?
•I will use React Profiler to identify the slow component.
•Then I will apply useMemo, useCallback, or React.memo to reduce unnecessary renders.
•Heavy tasks can also be broken up using lazy loading or code splitting.

24.: What is the difference between map, forEach, and for...of?
-> map returns a new array by transforming each element.
Does not modify the original array

->  forEach(): Iterates over elements but returns nothing (undefined).

->  for...of: Loops over iterable values directly.
Supports break and continue for better control..

-> for loop: It is used to execute a block of code multiple times based on a condition.
It includes initialization, condition checking, and increment/decrement in one line.


25: What is a Pure Function?
A function that always returns the same output for the same input and has no side effects. Reducers in Redux must be pure functions.
26. If too many API calls happening?
•I will use debouncing to delay API calls while the user is still typing.
•I will ensure the dependency array in useEffect is correct.
•Caching previous results with React Query can also prevent repeated calls.

27. If API is failing, what will you do?
•I will handle errors using try-catch and show a proper error message to the user.
•I will retry the call if needed or provide a fallback.
•All errors will be logged for debugging and tracking.

29. If large data is loading, what will you do?
•I will implement pagination or infinite scrolling to avoid loading all data at once.
•For lists, I will use virtualization (react-window) to render only visible items.
•This keeps the app fast and the user experience smooth.

HTML/CSS (Q186–195)
100. What is Flexbox?
•Flexbox is a CSS layout system for one-dimensional layouts (row or column).
•It makes it easy to align, distribute, and space items.
•Key properties include display: flex, justify-content, and align-items.

101. CSS Grid vs Flexbox?
•CSS Grid is for two-dimensional layouts (both rows and columns at the same time).
•Flexbox is for one-dimensional layouts (either row or column).
•Use Grid for complex page layouts and Flexbox for simple component alignment.

103. What is Box Model?
•The CSS Box Model describes the rectangular box around every element.
•It consists of content, padding (inside space), border, and margin (outside space).
•Understanding the box model is essential for controlling layout and spacing.

105. position properties?
•relative positions an element relative to its normal position.
•absolute positions relative to its nearest positioned parent.
•fixed stays fixed on the screen while scrolling.
•sticky sticks to a position when scrolling past a threshold.

107. What is Responsive Design?
•Responsive design makes a website look good on all screen sizes from mobile to desktop.
•It uses flexible layouts, flexible images, and CSS media queries.
•It ensures a good user experience on any device.

109. What are Media Queries?
•Media queries are CSS rules that apply styles based on screen size or device type.
•They use the @media rule with conditions like max-width or min-width.
•They are the foundation of responsive web design.

111. display none vs visibility hidden?
•display: none completely removes the element from the page layout and it takes no space.
•visibility: hidden hides the element visually but it still occupies space in the layout.
•Both make the element invisible.

107.What is z-index?
•z-index controls the stacking order of elements on the page.
•An element with a higher z-index appears on top of elements with lower z-index.
•It only works on elements with a position other than static.

113. What are Semantic HTML tags?
•Semantic HTML tags have meaningful names that describe their content, like header, footer, article, section, and nav.
•They improve SEO and accessibility by helping search engines and screen readers understand the page structure.

115. em vs rem vs px vs %?
•px is a fixed unit.
•em is relative to the parent element's font size.
•rem is relative to the root element's font size and is more consistent.
•% is relative to the parent element.
•rem is preferred for scalable typography.

























