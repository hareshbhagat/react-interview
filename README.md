React Interview Q&A – Complete Guide
Simple 3–4 line answers for all 200+ questions
REACT BASICS (Q1–25)
1. What is React?
•React is a JavaScript library used to build user interfaces.
•It uses reusable components to create UI.
•It follows component-based architecture and uses Virtual DOM for fast performance.

3. What is JSX?
•JSX is a syntax that looks like HTML but is written inside JavaScript.
•It makes UI code easy to write and read.
•Browsers cannot read JSX directly, so Babel converts it into normal JavaScript.

5. What is Virtual DOM?
•Virtual DOM is a lightweight copy of the real DOM kept in memory.
•When state changes, React updates the Virtual DOM first, then compares with the old one.
•Only updates the changed parts in the real DOM.

7. Real DOM vs Virtual DOM?
•Real DOM updates are slow because it re-renders the full page.
•Virtual DOM is fast because it only updates the changed parts.
•Virtual DOM compares old and new versions to find differences, making React performance efficient.

9. Functional vs Class Component?
•Functional components are simple JavaScript functions that return JSX.
•Class components use lifecycle methods and extend React.Component.
•Modern React prefers functional components because they are simpler and support Hooks.

11. What are Props?
•Props are used to pass data from parent component to child component.
•They are read-only and cannot be changed by the child.
•Props help in communication between components.
12. What is State?
•State is the internal data of a component that controls its behavior.
•When state changes, the component re-renders automatically.
•In functional components, state is managed using the useState hook.

14. Props vs State?
•Props are external, passed from parent, and are read-only.
•State is internal, managed within the component, and can be changed.
•Props come from outside, state lives inside the component.

16. Component Lifecycle?
•Component lifecycle has three phases: Mount (component is created), Update (state/props change), and Unmount (component is removed).
•Class components use lifecycle methods; functional components use useEffect hook.

18. What is Reconciliation?
•Reconciliation is the process React uses to update the DOM efficiently.
•React compares the old and new Virtual DOM to find differences (diffing).
•Only the changed elements are updated in the real DOM.

20. Why are Keys important?
•Keys uniquely identify list items so React can track changes.
•They help React know which item was added, removed, or changed.
•Using wrong or duplicate keys can cause rendering bugs.

22. Controlled Component?
•A controlled component is a form input whose value is controlled by React state.
•The value comes from state and onChange updates the state.
•This gives React full control over the form input.

24. Uncontrolled Component?
•An uncontrolled component is a form input handled by the DOM itself, not by React state.
•We use useRef to access the input value.
•It is simpler but gives less control compared to controlled components.

26. Controlled vs Uncontrolled?
•Controlled components use React state to manage form values and are more predictable.
•Uncontrolled components use DOM references (useRef) and are simpler to set up.
•Controlled is preferred for most cases.

28. React.createElement()?
•React.createElement() creates React elements.
•When we write JSX, Babel converts it into React.createElement() calls behind the scenes.
•It returns a virtual DOM object used by React for rendering.

30. Fragment (<> </>)?
•Fragment is used to wrap multiple elements without adding an extra div in the DOM.
•It keeps the DOM clean and avoids unnecessary wrapper elements.
•Syntax is <> </> or <React.Fragment>.

32. export default vs named export?
•Default export allows only one export per file and can be imported with any name.
•Named export allows multiple exports from a file.
•Import syntax is different: default uses no braces, named uses curly braces {}.

34. SPA (Single Page Application)?
•SPA is a web app that loads a single HTML page and updates content without full page reload.
•It gives a faster user experience.
•React Router is used to handle navigation in SPAs.

36. render() method?
•render() is used in class components to return JSX that displays the UI.
•It runs whenever state or props change.
•Functional components do not use render(); they directly return JSX.

38. React.StrictMode?
•StrictMode is a tool used in development to detect bugs and bad practices.
•It shows warnings for unsafe lifecycle usage and side effects.
•It has no effect on the production build.

40. createElement vs cloneElement?
•createElement creates a new React element from scratch.
•cloneElement copies an existing element and allows modifying its props.
•cloneElement is used to extend or customize child components.

42. Conditional Rendering?
•Conditional rendering means showing different UI based on a condition.
•We use if statements, ternary operators (?:), or && operator for this.
•It makes the UI dynamic and responsive to data.

44. Synthetic Events?
•Synthetic events are React's wrapper over native browser events.
•They provide consistent behavior across all browsers.
•This improves cross-browser compatibility and performance.

46. Handling events in React?
•Events in React use camelCase like onClick, onChange.
•We pass a function as the event handler.
•Arrow functions are commonly used, and the event object is automatically passed to the handler.

48. dangerouslySetInnerHTML?
•dangerouslySetInnerHTML is used to insert raw HTML into a component.
•It bypasses React's DOM protection, which can cause XSS security attacks.
•Use it only when absolutely necessary and with trusted content.

REACT HOOKS (Q26–50)
50. What are React Hooks?
•Hooks are special functions that let us use state and lifecycle features in functional components.
•They remove the need for class components.
•Common hooks are useState, useEffect, useRef, useMemo, and useCallback.

51. Rules of Hooks?
•Hooks must be called at the top level only, not inside loops or conditions.
•Only call hooks inside React functional components or custom hooks.
•Following these rules ensures hooks work correctly.

53. How does useState work?
•useState is used to add state to functional components.
•It returns two things: the current state value and a function to update it.
•When the setter function is called, the component re-renders with the new value.

55. How does useEffect work?
•useEffect is used to handle side effects like API calls, subscriptions, or DOM updates.
•It runs after the component renders.
•We can control when it runs using a dependency array.

57. Dependency Array in useEffect?
•Dependency array is the second argument of useEffect 
•It controls when the effect should run 
•The effect runs only when dependency values change 
•It helps avoid unnecessary execution and improves performance.

59. useEffect with empty []?
•When we pass an empty array [], useEffect runs only once after the first render.
•It works like componentDidMount in class components.
•This is used for one-time operations like fetching initial data.

61. useEffect with no dependency?
•If we pass no dependency array, useEffect runs after every single render.
•This can cause performance issues if not handled carefully.
•It should be used rarely and with caution.

63. Cleanup function in useEffect?
•Cleanup function is used to clean side effects in useEffect
•It runs before component unmounts or before next effect runs .
•This avoid memory leaks.

65. What is useRef?
•useRef is a React Hook used to create a mutable reference.
•It is used to access DOM elements directly.
•Updating it does not cause re-render.

67. What is useMemo?
•useMemo is used to cache the result of a function.
•It prevents unnecessary calculations.
•It runs again only when dependency values change.

69. What is useCallback?
•useCallback is used to cache a function 
•It prevents unnecessary function re-creation 
•It returns the same function unless dependencies change

71. useMemo vs useCallback?
•useMemo returns a memoized value (result of a function).
•useCallback returns a memoized function itself.
•Both are used to improve performance by avoiding unnecessary work on re-renders.

73. What is useContext?
•useContext is a React Hook used to access context data.
•It avoids prop drilling (passing props through many components) 
•It allows components to share data globally

75. What is useReducer?
•useReducer is a React Hook used for state management.
•It is used when state logic is complex 
•It works using a reducer function and actions

77. useState vs useReducer?
•useState is simple and best for single values or simple state.
•useReducer is better for complex state with multiple actions.
•Both manage component state, but useReducer is more powerful for complex scenarios.

79. What are Custom Hooks?
•Custom hooks are reusable functions that use built-in hooks inside them.
•They help avoid code duplication by sharing logic across multiple components.
•Custom hooks start with 'use' by convention, like useFetch.

81. useLayoutEffect vs useEffect?
•useEffect runs after the browser paints the screen.
•useLayoutEffect runs before the browser paints, which can block UI rendering.
•useLayoutEffect is used for measuring DOM elements; useEffect is used for most other cases.

83. What is useId?
•useId generates a unique ID that is stable across server and client renders.
•It is useful for accessibility attributes like htmlFor and id.
•It avoids ID conflicts and was introduced in React 18.

85. What is useTransition?
•useTransition marks certain state updates as low priority and non-urgent.
•This keeps the UI responsive during heavy updates.
•Introduced in React 18, it is used for things like filtering large lists.

87. Hooks in class components?
•Hooks cannot be used inside class components.
•They are only for functional components.
•Class components use lifecycle methods like componentDidMount and componentDidUpdate instead.

89. Why useEffect runs twice (dev)?
•In development mode with React StrictMode, useEffect runs twice intentionally.
•This helps React detect side effects that are not properly cleaned up.
•It does not happen in production builds.

91. What is forwardRef?
•forwardRef is used to pass ref from parent to child component 
•It allows parent to access child DOM element directly 
•It is useful for focus, input control, or DOM manipulation

93. useFetch custom hook?
•useFetch is a custom hook that handles API calls by combining useEffect and useState.
•It manages loading, error, and data states in one place.
•It improves code reuse across components that need to fetch data.



COMPONENT PATTERNS (Q51–65)
95. What is Prop Drilling?
•Prop drilling is passing data through many layers of components.
•It makes code messy and hard to manage.
•It is solved using Context API or state management tools like Redux.

96. What is Context API?
•Context API is used to share data globally without passing props manually .
•Any component can access the data directly using useContext hook.
•It is used for themes, user info, and language settings.

98. What is HOC (Higher-Order Component)?
•HOC is a function that takes a component and returns a new enhanced component.
•It is used to reuse logic across multiple components.
•A common example is an authentication wrapper that checks if user is logged in.

100. What is React.memo?
•React.memo is a Higher Order Component (HOC).
•It prevents unnecessary re-render of a component.
•It re-renders only when props change

102. What are Error Boundaries?
•Error boundaries are class components that catch JavaScript errors in their child components.
•They prevent the whole app from crashing and show a fallback UI instead.
•They are used for graceful error handling.

104. What is Lifting State Up?
•Lifting State Up is the process of moving state to a common parent component 
•It is used when multiple child components need the same data 
•The parent controls the state and passes it via props

106. Presentational vs Container Components?
•Presentational components only handle how the UI looks.
•Container components handle the logic and data fetching.
•This separation of concerns makes code more readable, maintainable, and testable.

108. What is Render Props?
•Render Props is a pattern where a component receives a function as a prop and uses it to render UI.
•It is a way to share logic between components.
•The function controls what gets rendered.

110. What is Component Composition?
•Component composition means building complex UI by combining multiple small components together.
•It is preferred over inheritance in React.
•It makes code flexible, reusable, and easier to understand.

112. What are Pure Components?
•Pure components automatically avoid unnecessary re-renders by doing a shallow comparison of props and state.
•They are available in class components as React.PureComponent.
•React.memo is the equivalent for functional components.

114. What is children prop?
•children is a special built-in prop in React that allows you to pass content between the opening and closing tags of a component.
•It is used to create wrapper or layout components.
•Access it using props.children.

116. What is Compound Components?
•Compound components are a group of components that work together and share internal state.
•They provide a flexible and expressive API to the user.
•A good example is a Tabs component with Tab and TabPanel children.

118. What are Portals in React?
•Portals allow rendering a component outside its parent DOM node.
•They are commonly used for modals, tooltips, and dropdowns to avoid CSS overflow issues.
•Created using ReactDOM.createPortal().

120. Pass data Child to Parent?
•To pass data from child to parent, the parent passes a callback function as a prop to the child.
•The child calls that function with the data as argument.
•The parent then receives the data through the callback.

122. Pass data between Siblings?
•To pass data between sibling components, lift the state up to their common parent.
•The parent holds the state and passes it down as props to each sibling.
•Context API can also be used for this purpose.

PERFORMANCE OPTIMIZATION (Q66–78)
124. What is React.lazy?
•React.lazy is used for lazy loading components,
•It loads component only when needed.
•This reduces the initial bundle size

125. What is Suspense?
•Suspense is a component that shows a fallback UI (like a loading spinner) while waiting for a lazy-loaded component to load.
•It is used together with React.lazy.
•It improves the user experience during loading.

127. What is Code Splitting?
•Code splitting divides the app into smaller chunks
•loads only the code needed at that moment.
•This reduces the initial load time and improves performance.

129. Optimize list rendering?
•To optimize list rendering, always use unique keys, avoid unnecessary re-renders with React.memo, and use virtualization for very large lists.
•Libraries like react-window render only the visible items for better performance.

131. Causes of unnecessary re-renders?
•Unnecessary re-renders happen when state or props change too frequently, when new objects or functions are created on each render, or when parent re-renders cause child re-renders.
•Memoization helps avoid this.

133. Re-render vs Re-mount?
•Re-render updates the existing component in place and keeps the state.
•Re-mount destroys and recreates the component, which resets state.
•Re-mount happens when a component's key changes.

135. What is Windowing / Virtualization?
•Windowing renders only the visible items in a large list instead of rendering everything at once.
•This greatly improves performance for long lists.
•Libraries like react-window or react-virtual are commonly used.

136. What is React Profiler?
•React Profiler is a tool in React DevTools that measures the performance of components.
•It shows how long each component took to render.
•It helps developers identify and fix slow components.

138. What is Debouncing?
•Debouncing delays the execution of a function until the user stops performing an action for a set time.
•It is commonly used in search inputs to reduce the number of API calls.
•It runs the function only after the user stops typing.

140. What is Throttling?
•Throttling limits how often a function can run by setting a fixed time interval between executions.
•It is used for events like scrolling or window resizing.
•It improves performance by preventing too many function calls.

142. Prevent child re-render?
•To prevent child re-renders, wrap the child component with React.memo.
•Use useCallback for function props and useMemo for computed value props.
•Avoid passing new objects or functions on every render.

144. What is Tree Shaking?
•Tree shaking removes unused code from the final JavaScript bundle.
•This reduces the bundle size and improves app performance.
•It is automatically done by bundlers like Webpack and Vite.

146. What is React.PureComponent?
•React.PureComponent is a class component that automatically does a shallow comparison of props and state before re-rendering.
•It avoids re-rendering if nothing has changed.
•It is the class equivalent of React.memo.

REACT ROUTER (Q79–95)
148. What is React Router?
•React Router is a library used to add navigation and routing to React apps.
•It allows switching between different pages without reloading the browser.
•It is mainly used in Single Page Applications (SPAs).

149. React Router v5 vs v6?
•React Router v6 is simpler and more optimized than v5.
•Switch is replaced by Routes, and exact prop is removed.
•v6 uses element={<Component/>} instead of component={Component}.

151. BrowserRouter vs HashRouter? => yaad nahi karna hai
•BrowserRouter uses clean URLs like /home and is SEO friendly.
•HashRouter uses # in URLs like /#/home and is used for static file hosting.
•BrowserRouter is preferred for modern web apps.

153. <Routes> and <Route>?
•Routes is a wrapper component that holds all the Route components.
•Each Route maps a URL path to a specific component.
•Together they define the navigation structure of the app.

155. What are Nested Routes?
•Nested routes are routes defined inside another route.
•They are used for dashboard or layout pages where a parent layout is shared.
•Child routes are rendered inside the parent using the Outlet component.

157. What is <Outlet>?
•Outlet is a placeholder component used inside a parent route's component to render the matched child route.
•It is essential for nested routing and layouts.
•Without Outlet, child routes won't be displayed.

159. What is useNavigate?
•useNavigate is a hook used to navigate programmatically to different routes.
•It replaces useHistory from React Router v5.
•Example: navigate('/home') redirects the user to the home page.

161. What is useParams?
•useParams is a hook used to access dynamic URL parameters.
•For example, in route /user/:id, useParams returns the id value.
•It helps build dynamic pages that change based on URL.

163. What is useSearchParams? => yaad nahi karna hai
•useSearchParams is a hook used to read and update query parameters from the URL.
•For example, ?name=abc. It returns key-value pairs and is useful for search filters and pagination.

165. What is useLocation?
•useLocation gives information about the current URL like pathname, search, and state.
•It is useful for tracking route changes or accessing data passed during navigation.
•It helps in conditional rendering based on current route.

167. Link vs NavLink?
•Both Link and NavLink are used for navigation without page reload.
•NavLink additionally adds an active class to the link when it matches the current route.
•NavLink is used for navigation menus with active state styling.

169. Protected / Private Routes?
•Protected routes restrict access to certain pages if the user is not logged in.
•Before rendering the page, we check if the user is authenticated.
•If not, we redirect them to the login page.

171. Handle 404 page?
•To handle a 404 page, add a wildcard route (*) as the last route in your Routes.
•This catches all unmatched URLs and shows a custom Not Found page.
•It improves user experience when a wrong URL is entered.

173. Redirect in React Router v6?
•In v6, we use the Navigate component to do redirects.
•Example: <Navigate to='/home' />.
•It replaces the old Redirect component from React Router v5.

175. What is <Navigate>?
•Navigate is a component in React Router v6 used for declarative redirection.
•It is used inside JSX to redirect the user to another route.
•It is commonly used in protected route logic.

177. Dynamic vs Static Routing?
•Static routes have fixed paths like /about or /contact.
•Dynamic routes use parameters like /user/:id where id can be any value.
•Dynamic routes are more flexible and used for profile pages or detail pages.

179. Lazy Loading routes?
•Lazy loading routes means loading route components only when the user navigates to them.
•This reduces the initial bundle size and improves app load time.
•It is done using React.lazy with Suspense.


API CALLS & DATA FETCHING (Q96–107)
181. How to make API calls in React?
•API calls are made using fetch or axios inside a useEffect hook.
•The response data is stored in state using useState.
•The UI is then updated automatically when the state changes.

182. Where to call APIs?
•APIs should be called inside useEffect so they run after the component mounts.
•Never call APIs directly in the render or component body as it causes infinite loops.
•useEffect with empty [] is the best place for initial data fetch.

184. fetch vs axios?
•fetch is a built-in browser API that does not need installation.
•axios is an external library with better error handling and support for interceptors.
•axios automatically parses JSON responses, while fetch requires manual .json() parsing.

186. Handle Loading, Error, Data?
•Use three state variables: loading, error, and data.
•Show a loading spinner while fetching.
•Show an error message if the request fails.
•Show the actual data when the fetch is successful.

188. Cancel API call on unmount?
•Use AbortController to cancel API calls when a component unmounts.
•Pass the signal to the fetch call and call abort() in the useEffect cleanup function.
•This prevents memory leaks and unwanted state updates.

190. API call on button click?
•Call the API inside an event handler function, not inside useEffect.
•The function is triggered when the user clicks the button.
•This is used for actions like form submission or search on demand.

192. What is async/await?
•async/await is a modern way to handle asynchronous code.
•It makes async code look like synchronous code and is easier to read.
•await pauses execution until the promise resolves, and we use try-catch for error handling.

194. Handle API errors?
•Wrap the API call inside a try-catch block to handle errors.
•In the catch block, set an error state and show a meaningful error message to the user.
•This improves user experience and prevents app crashes.

196. What is CORS?
•CORS (Cross-Origin Resource Sharing) is a browser security policy that blocks requests made to a different domain.
•It is controlled by the backend server using response headers.
•The backend needs to allow the frontend's origin to fix CORS issues.

198. HTTP Methods?
•GET is used to fetch data.
•POST is used to create new data.
•PUT/PATCH is used to update existing data.
•DELETE is used to remove data from the server.

200. Send headers / tokens?
•Authentication tokens are sent in the request headers.
•We use the Authorization header with the Bearer token format.
•This is used to secure API calls so only authenticated users can access protected data.
201. What is React Query?
•React Query is a powerful library for data fetching in React.
•It automatically handles caching, loading states, and error states.
•It reduces boilerplate code and improves performance by avoiding unnecessary API calls.

STATE MANAGEMENT (Q108–118)
203. What is State Management?
•State management is the process of handling and sharing data across components in an app.
•It controls how data flows and how the UI updates.
•Good state management is very important for large-scale applications.

204. Context API vs Redux?
•Context API is simple, built-in, and good for small to medium apps.
•Redux is more powerful, scalable, and better for large apps with complex state.
•Context can get messy with many nested providers; Redux keeps things organized.

206. What is Redux?
•Redux is a state management library that stores all global app data in a single store.
•Components can read from or update the store using actions and reducers.
•It provides a predictable and centralized state flow.

208. What is Redux Toolkit?
•Redux Toolkit is the official and simplified way to use Redux.
•It reduces the amount of boilerplate code needed.
•It provides useful utilities like createSlice, configureStore, and createAsyncThunk.

210. Actions, Reducers, Store?
•Action is a plain object describing what happened (like {type: 'increment'}).
•Reducer is a function that takes old state and action and returns new state.
•Store is the central place that holds the entire application state.

212. useSelector & useDispatch?
•useSelector is used to read data from the Redux store in a functional component.
•useDispatch is used to send actions to update the store.
•They replace the older connect() method used in class components.

214. Redux Thunk / Saga?
•Redux Thunk and Redux Saga are middleware for handling async operations in Redux like API calls.
•Thunk uses plain functions for async logic.
•Saga uses generator functions for more complex workflows.

216. createSlice in Redux Toolkit?
•createSlice automatically generates action creators and action types from a reducer.
•It combines the reducer and actions in one place, reducing code.
•It is the recommended way to write Redux logic in Redux Toolkit.

218. Redux vs Zustand vs Recoil?
•Redux is powerful and most widely used but has more boilerplate.
•Zustand is simple, lightweight, and easy to set up.
•Recoil is good for complex state with atoms and selectors.
•Choose based on project size and complexity.

220. Local State vs Global State?
•Local state is managed inside a single component using useState and is not shared.
•Global state is shared across the entire app using Redux or Context API.
•Use local state for simple UI and global state for shared data.

222. When NOT to use Redux?
•Do not use Redux for small apps with simple state.
•Avoid Redux when state is local to a few components.
•Redux adds complexity and boilerplate.
•Use useState or Context API for simpler cases.


MODERN REACT (Q119–129)
224. createRoot vs ReactDOM.render?
•createRoot is the new way to render React apps in React 18 and supports all new concurrent features.
•ReactDOM.render is the older method used before React 18.
•Always use createRoot for new projects.

225. What is Automatic Batching?
•Automatic batching groups multiple setState calls together into a single re-render.
•This reduces the number of re-renders and improves performance.
•It was improved in React 18 to work even inside setTimeout and Promises.

227. What is useTransition?
•useTransition marks certain state updates as low priority so the UI stays responsive.
•Heavy updates run in the background without blocking user interactions.
•Introduced in React 18, it is used for filtering or sorting large data.

229. What is useId?
•useId is a React 18 hook that generates a unique and stable ID.
•It is useful for accessibility attributes like htmlFor and id to link labels with inputs.
•It avoids ID conflicts especially in server-side rendering.

231. What are Server Components?
•Server Components are React components that render on the server, not in the browser.
•They reduce the JavaScript bundle size sent to the client.
•They are used in frameworks like Next.js for better performance and SEO.

233. 'use client' vs 'use server'?
•'use client' marks a component to run on the browser (client side).
•'use server' marks code to run on the server side.
•These directives are used in React Server Components to control where the code executes.

235. What is Streaming SSR?
•Streaming SSR sends HTML to the browser in smaller chunks instead of waiting for the full page to render.
•The user sees content faster even before the full page is ready.
•It was improved in React 18 and used with Suspense.

237. React 18 vs React 19?
•React 18 introduced concurrent features like useTransition, useDeferredValue, and automatic batching.
•React 19 further improves performance, enhances server components support, and adds new developer experience improvements.


STYLING (Q130–137)
239. Ways to style React components?
•You can use plain CSS files, inline styles, CSS Modules, Styled-Components, or Tailwind CSS in React.
•Each approach has its own advantages and use cases.
•The choice depends on project size and team preference.

240. Inline vs CSS Modules vs Styled-Components?
•Inline styles are simple but limited (no pseudo-classes).
•CSS Modules give locally scoped class names.
•Styled-Components use CSS-in-JS for dynamic, component-level styles.
•Each has different trade-offs.

242. What are CSS Modules?
•CSS Modules automatically scope class names to the component that imports them.
•This prevents style conflicts between different components.
•You import the CSS file as an object and use class names like styles.container.

244. What is Tailwind CSS?
•Tailwind CSS is a utility-first CSS framework that provides small, pre-defined classes.
•Instead of writing custom CSS, you apply classes like flex, text-center, or p-4 directly in JSX.
•It speeds up UI development greatly.

246. What is Styled-Components?
•Styled-Components is a CSS-in-JS library where CSS is written inside JavaScript using template literals.
•Styles are automatically scoped to the component and can use dynamic values from props.
•It is popular for component-based design.

248. Conditional classNames?
•Conditional class names apply CSS classes based on a condition.
•Use ternary operator or && inside className.
•Example: className={isActive ? 'active' : 'inactive'}.
•This enables dynamic styling.

250. classnames / clsx library?
•classnames or clsx are small libraries that make it easy to manage multiple conditional class names.
•They make the className code cleaner and more readable.
•Commonly used in React projects with Tailwind or CSS Modules.

252. What is CSS-in-JS?
•CSS-in-JS is an approach where CSS styles are written inside JavaScript files.
•Styles are scoped to components and can be dynamic.
•Popular libraries for CSS-in-JS include Styled-Components and Emotion.

TESTING IN REACT (Q138–142)
254. What is Unit Testing?
•Unit testing means testing individual functions or components in isolation.
•It ensures each small piece of code works correctly on its own.
•It helps catch bugs early and makes code more reliable.

255. What is React Testing Library?
•React Testing Library is a popular tool for testing React components.
•It focuses on testing the UI the way a real user would interact with it.
•It is commonly used together with Jest.

257. What is Jest?
•Jest is a JavaScript testing framework used to run test cases.
•It provides functions for assertions, mocking, and running tests.
•It works very well with React and React Testing Library.

259. How to test button click?
•Render the component using React Testing Library, then use fireEvent.click() or userEvent.click() to simulate a click.
•After clicking, check that the expected output or state change occurred using assertions.

261. What is Snapshot Testing?
•Snapshot testing takes a snapshot (picture) of the rendered UI and saves it.
•On future tests, it compares the new output with the saved snapshot.
•If they differ, it means something in the UI changed, helping detect regressions.


TOOLS & ECOSYSTEM (Q143–150)
263. What is Webpack?
•Webpack is a module bundler that takes all JavaScript files, CSS, and assets and bundles them into one or few output files.
•It optimizes files for production.
•It is used under the hood in create-react-app.

264. What is Babel?
•Babel is a JavaScript compiler that converts modern JavaScript and JSX into older JavaScript that browsers can understand.
•It ensures cross-browser compatibility.
•React relies on Babel to convert JSX into JavaScript.

266. create-react-app vs Vite?
•create-react-app is the older tool for setting up React projects but is slower.
•Vite is a modern build tool that is much faster in development startup and hot module replacement.
•Vite is now preferred for new React projects.

268. What is Next.js?
•Next.js is a React framework that adds server-side rendering, static site generation, and file-based routing on top of React.
•It improves SEO and performance.
•It is used for full-stack React applications.

270. npm vs yarn vs pnpm?
•All three are JavaScript package managers used to install dependencies.
•npm is the default one that comes with Node.js.
•yarn is faster than npm.
•pnpm is most efficient with disk space.
•All three work well with React.

272. package.json vs package-lock.json?
•package.json lists the project's dependencies and their version ranges.
•package-lock.json locks the exact versions installed so every developer gets the same versions.
•Both files should be committed to version control.

274. What is ESLint and Prettier?
•ESLint is a tool that finds and reports code errors and bad practices.
•Prettier is a code formatter that automatically formats code consistently.
•Using both together improves code quality and readability across teams.

276. What are React DevTools?
•React DevTools is a browser extension for debugging React applications.
•It allows you to inspect the component tree, view props and state, and measure performance.
•It is an essential tool for every React developer.

TRICKY QUESTIONS (Q151–160)
278. Why console.log shows old state?
•State updates in React are asynchronous, meaning the state is not updated immediately.
•When console.log runs right after setState, it still reads the old value.
•Use useEffect with the state as dependency to see the updated value.

279. What are Stale Closures?
•Stale closure happens when a function captures an old value of state or props from its creation time.
•In async operations, the function may use outdated data.
•Fix it using the dependency array in useEffect or using refs.

281. Why re-render when props look same?
•Even if prop values look the same, if a new object or function is created on each render, React sees it as a different reference.
•This causes unnecessary re-renders.
•Use React.memo, useMemo, or useCallback to fix this.

283. Can we use setState in useEffect?
•Yes, we can use setState inside useEffect.
•It updates state after the render completes.
•But be careful to add proper conditions or dependency array, otherwise it can cause an infinite loop of renders.

285. setState inside render()?
•Never call setState directly inside render() because it causes an infinite loop.
•Each setState triggers a re-render which calls render() again, repeating forever.
•The render function should be pure and only return JSX.

287. How to force re-render?
•To force a re-render, update a state variable even if nothing logically changed.
•In class components, forceUpdate() can be used.
•However, forcing re-renders is not recommended as it goes against React's design.

289. state vs ref?
•State causes the component to re-render when it changes, and it is used for UI data.
•ref does not cause re-renders when changed, and it is used for DOM access or storing values that don't affect the UI.

291. useState conditionally?
•No, you cannot call useState (or any hook) inside an if statement, loop, or nested function.
•React relies on the order of hooks being the same on every render.
•Conditional hooks break React's internal state tracking.

293. Share logic without HOC?
•Use custom hooks to share logic between components without HOC.
•Custom hooks are cleaner, simpler, and more composable than HOCs.
•This is the modern and recommended approach in functional React.

295. Same key for list items?
•Using the same key for multiple list items confuses React and it cannot properly identify each item.
•This leads to incorrect rendering, UI bugs, and poor performance.
•Always use unique keys like database IDs for list items.



JAVASCRIPT QUESTIONS (Q161–185)
297. var vs let vs const?
•var is function-scoped and can be re-declared.
•let and const are block-scoped.
•const cannot be reassigned after declaration.
•let can be updated.
•Prefer const by default and use let when you need to reassign.

298. What is Hoisting?
•Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their scope before execution.
•var is hoisted and initialized as undefined.
•let and const are hoisted but not initialized (Temporal Dead Zone).

300. What is Closure?
•A closure is a function that remembers the variables from its outer scope even after the outer function has finished executing.
•It is used for data privacy and in callbacks.
•Closures are a fundamental concept in JavaScript.

302. Arrow vs Regular Function?
•Arrow functions do not have their own this; they use the this from the surrounding scope (lexical this).
•Regular functions have their own this that depends on how they are called.
•Arrow functions are shorter and preferred in React.

304. What is this keyword?
•this refers to the current execution context.
•In regular functions, this depends on how the function is called.
•In arrow functions, this is lexically inherited from the outer scope.
•In React class components, this refers to the component instance.

306. What are Promises?
•Promises represent the eventual result of an asynchronous operation.
•A promise can be in three states: pending, fulfilled (success), or rejected (error).
•We use .then() for success and .catch() for errors.

308. What is async/await?
•async/await is a cleaner way to write asynchronous code using Promises.
•An async function always returns a Promise.
•await pauses execution until the Promise resolves.
•Use try-catch to handle errors.

310. Promise.all vs race vs allSettled?
•Promise.all waits for all promises to resolve and fails if any one fails.
•Promise.race returns the result of the first promise that settles.
•Promise.allSettled waits for all and returns results whether fulfilled or rejected.

312. What is Event Loop?
•The event loop is JavaScript's mechanism for handling asynchronous operations.
•It takes tasks from the callback queue and puts them on the call stack when the stack is empty.
•It allows JavaScript to be non-blocking despite being single-threaded.

314. setTimeout vs setInterval?
•setTimeout runs a function once after a specified delay.
•setInterval runs a function repeatedly at a fixed time interval.
•Both are asynchronous.
•Use clearTimeout and clearInterval to cancel them.

316. == vs ===?
•== checks only value and does type coercion (converts types before comparing).
•=== checks both value and type strictly without conversion.
•Always prefer === to avoid unexpected bugs caused by automatic type conversion.

318. null vs undefined?
•undefined means a variable has been declared but no value has been assigned yet.
•null is an intentional empty value assigned by the developer.
•Both mean 'no value' but undefined is automatic and null is deliberate.

320. Array methods?
•map() transforms each element and returns a new array.
•filter() returns elements that pass a condition.
•reduce() accumulates values into a single result.
•forEach() just loops through elements without returning anything.

322. Spread & Destructuring?
•Spread operator (...) expands an array or object into individual elements.
•Destructuring extracts values from arrays or objects into variables.
•Both make code cleaner and are widely used in React for props and state.

324. Deep vs Shallow Copy?
•Shallow copy copies only the top-level values; nested objects still share the same reference.
•Deep copy creates a completely independent copy including nested objects.
•Use JSON.parse(JSON.stringify()) or libraries for deep copy.

326. Template Literals?
•Template literals use backticks (`) instead of quotes and allow embedding variables directly with ${variable}.
•They support multi-line strings without special characters.
•They make string concatenation much cleaner.

328. call, bind, apply?
•All three are used to set the value of this manually.
•call() calls the function immediately with individual arguments.
•apply() calls immediately but takes an array of arguments.
•bind() returns a new function with this bound, without calling it.

330. Event Bubbling & Capturing?
•Event bubbling means an event starts at the target element and bubbles up to the parent elements.
•Event capturing is the opposite, going from parent down to the target.
•Default behavior is bubbling.
•Use stopPropagation() to stop it.

332. localStorage vs sessionStorage vs Cookies?
•localStorage stores data permanently until manually cleared.
•sessionStorage stores data only for the current browser tab session.
•Cookies are sent with every HTTP request and can have expiry times.
•Each has different security and storage use cases.

334. JSON.parse vs stringify?
•JSON.stringify() converts a JavaScript object to a JSON string for sending data.
•JSON.parse() converts a JSON string back to a JavaScript object after receiving data.
•Both are essential for API communication.

336. Callback Hell?
•Callback hell is when too many nested callbacks create deeply indented, hard-to-read code.
•It makes code difficult to maintain and debug.
•It is solved by using Promises or async/await for cleaner asynchronous code.

338. Object methods?
•Object.keys() returns an array of the object's keys.
•Object.values() returns an array of the values.
•Object.entries() returns an array of [key, value] pairs.
•These are useful for looping through or transforming objects.

340. typeof operator?
•typeof is used to check the data type of a variable and returns a string like 'string', 'number', 'boolean', 'object', 'undefined', or 'function'.
•It is useful for debugging and type checking.


HTML/CSS (Q186–195)
342. What is Flexbox?
•Flexbox is a CSS layout system for one-dimensional layouts (row or column).
•It makes it easy to align, distribute, and space items.
•Key properties include display: flex, justify-content, and align-items.

343. CSS Grid vs Flexbox?
•CSS Grid is for two-dimensional layouts (both rows and columns at the same time).
•Flexbox is for one-dimensional layouts (either row or column).
•Use Grid for complex page layouts and Flexbox for simple component alignment.

345. What is Box Model?
•The CSS Box Model describes the rectangular box around every element.
•It consists of content, padding (inside space), border, and margin (outside space).
•Understanding the box model is essential for controlling layout and spacing.

347. position properties?
•relative positions an element relative to its normal position.
•absolute positions relative to its nearest positioned parent.
•fixed stays fixed on the screen while scrolling.
•sticky sticks to a position when scrolling past a threshold.

349. What is Responsive Design?
•Responsive design makes a website look good on all screen sizes from mobile to desktop.
•It uses flexible layouts, flexible images, and CSS media queries.
•It ensures a good user experience on any device.

351. What are Media Queries?
•Media queries are CSS rules that apply styles based on screen size or device type.
•They use the @media rule with conditions like max-width or min-width.
•They are the foundation of responsive web design.

353. display none vs visibility hidden?
•display: none completely removes the element from the page layout and it takes no space.
•visibility: hidden hides the element visually but it still occupies space in the layout.
•Both make the element invisible.

355. What is z-index?
•z-index controls the stacking order of elements on the page.
•An element with a higher z-index appears on top of elements with lower z-index.
•It only works on elements with a position other than static.

357. What are Semantic HTML tags?
•Semantic HTML tags have meaningful names that describe their content, like header, footer, article, section, and nav.
•They improve SEO and accessibility by helping search engines and screen readers understand the page structure.

359. em vs rem vs px vs %?
•px is a fixed unit.
•em is relative to the parent element's font size.
•rem is relative to the root element's font size and is more consistent.
•% is relative to the parent element.
•rem is preferred for scalable typography.


SECURITY (Q196–200)
361. Authentication in React?
•Authentication verifies who the user is using login credentials.
•After successful login, a token (like JWT) is stored.
•Protected routes check this token before showing private pages.
•On logout, the token is cleared.

362. What is JWT?
•JWT (JSON Web Token) is a compact, secure token used for authentication.
•It contains encoded user information and is sent with each API request in the Authorization header.
•The server verifies the token to grant access.

364. Store JWT (localStorage vs Cookie)?
•localStorage is easy to use but vulnerable to XSS attacks.
•Cookies with httpOnly flag are more secure because JavaScript cannot access them.
•For security-sensitive apps, always prefer httpOnly cookies over localStorage.

366. What is XSS?
•XSS (Cross-Site Scripting) is a security attack where a hacker injects malicious JavaScript code into a web page.
•This script can steal user data like tokens or cookies.
•Prevent it by sanitizing all user inputs and avoiding dangerouslySetInnerHTML.

368. What is CSRF?
•CSRF (Cross-Site Request Forgery) tricks a logged-in user into unknowingly sending malicious requests to a website.
•It exploits the user's active session without their knowledge.
•Prevent it using CSRF tokens and SameSite cookie attributes.


PROJECT & HR QUESTIONS
1. Tell me about yourself?
•I am a React.js developer with 1.6 years of experience building scalable web applications.
•I have strong knowledge of React, Redux Toolkit, API integration, and performance optimization.
•Currently working at Rutusoft as a frontend developer.

3. Explain your IMS project?
•I worked on an Incident Management System to centralize workflow tracking.
•I built a dashboard using React and Redux for state management.
•The focus was on performance and a user-friendly interface.

5. How did you build the dashboard?
•I created reusable React components and used API data to show dynamic content on the dashboard.
•State was managed using Redux Toolkit.
•I also ensured the UI was responsive for different screen sizes.

7. Why did you use Redux?
•Redux was used to manage global state that needed to be shared across many components.
•It avoids prop drilling and makes data flow predictable.
•Redux Toolkit made the implementation simpler with less boilerplate code.

9. How did you call APIs?
•I used Axios for API calls inside useEffect hook so they run after the component mounts.
•The response data was stored in state and used to update the UI.
•Loading and error states were also managed.

11. How did you handle loading and error?
•I used separate useState variables for loading, error, and data.
•While loading, a spinner was shown.
•If the API failed, an error message was displayed.
•On success, the actual data was shown to the user.

13. How did you handle dynamic forms?
•I used state to manage form data and onChange to update state on each input change.
•Fields were validated before submitting.
•I also created reusable form components to avoid code duplication.

15. How did you optimize performance?
•I used React.memo to prevent unnecessary component re-renders.
•Used useMemo for expensive calculations and useCallback for stable function references.
•Applied lazy loading for routes and heavy components.

17. How did you handle routing?
•I used React Router v6 for navigation.
•Routes were defined using Route components inside Routes.
•Used useNavigate for programmatic redirects and created protected routes to restrict unauthorized access.

19. What challenges did you face?
•Managing large and complex state was a challenge, which I solved using Redux Toolkit.
•Performance issues with re-renders were fixed using memoization techniques like React.memo and useCallback.

21. Why should we hire you?
•I have practical React experience building real-world projects.
•I understand state management, API integration, performance optimization, and routing.
•I am a quick learner, team player, and always write clean, maintainable code.

23. If API is slow, what will you do?
•I will show a loading indicator so the user knows something is happening.
•I will optimize API calls using debouncing or caching.
•I will also coordinate with the backend team to identify and fix the root performance issue.

25. If UI is freezing, what will you do?
•I will use React Profiler to identify the slow component.
•Then I will apply useMemo, useCallback, or React.memo to reduce unnecessary renders.
•Heavy tasks can also be broken up using lazy loading or code splitting.

27. If too many API calls happening?
•I will use debouncing to delay API calls while the user is still typing.
•I will ensure the dependency array in useEffect is correct.
•Caching previous results with React Query can also prevent repeated calls.

29. If API is failing, what will you do?
•I will handle errors using try-catch and show a proper error message to the user.
•I will retry the call if needed or provide a fallback.
•All errors will be logged for debugging and tracking.

31. If large data is loading, what will you do?
•I will implement pagination or infinite scrolling to avoid loading all data at once.
•For lists, I will use virtualization (react-window) to render only visible items.
•This keeps the app fast and the user experience smooth.
