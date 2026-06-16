# React Interview Coach: Spoken Answers (1 Year Exp, Ahmedabad Jobs)

**How to Use**: Read questions from previous file. Practice saying these aloud. Sound natural, like chatting. Smile, pause, think before answering.

## React Basics

**Q1: What is React? Virtual DOM?**  
**Short Best**: "React builds UIs fast. Virtual DOM is like a preview – changes only what's needed, not whole page."  
**Detailed**: "Yeah, React is a JS library for making interactive apps, like dashboards. Virtual DOM? It's React's copy of the page in memory. When data changes, it compares old and new copies, updates just the difference. Like editing one word instead of rewriting the book. Example: Counter clicks – only number updates."

**Q2: Props?**  
**Short Best**: "Props pass data from parent to child, like arguments to a function. Can't change them in child."  
**Detailed**: "Props are how parents send info to kids. Say parent has user name, sends to child component: `<Child name={user.name}/>` . Child reads `props.name`. Immutable, so child displays but doesn't edit. Good for reusability."

**Q3: Functional vs Class Components?**  
**Short Best**: "Functional simpler, use hooks. Class older with this.state. Now mostly functional."  
**Detailed**: "I prefer functional – shorter code. Like `const [count, setCount] = useState(0);` vs class state. Hooks handle side effects too. Classes? Only for error boundaries sometimes."

## Hooks

**Q4: useEffect?**  
**Short Best**: "useEffect for side stuff like API calls. Runs after render. Empty array = once."  
**Detailed**: "It's like componentDidMount + update. `useEffect(() => { fetch data }, [deps]);` . Dependencies control when it runs. Empty [] for mount only, cleanup return function for unmount."

**Q5: useState vs useReducer?**  
**Short Best**: "useState for simple count. useReducer for complex like cart logic."  
**Detailed**: "useState great for one value. useReducer like mini-Redux: dispatch actions, reducer updates state. Better for multiple related values, predictable changes."

## State Management

**Q6: Context API?**  
**Short Best**: "Shares data app-wide without prop drilling. Good for theme or user."  
**Detailed**: "Wrap app in Provider, kids use useContext. No passing props 10 levels deep. But for big frequent updates, Redux better."

**Q7: Redux?**  
**Short Best**: "One global store. Actions tell reducer to update. Central data."  
**Detailed**: "Store holds state. Dispatch action like {type: 'ADD', item}. Reducer: switch, return new state. Provider connects components. Toolkit simplifies boilerplate."

## API & Forms

**Q8: Fetch API data?**  
**Short Best**: "useEffect fetch, states for loading/error/data. Show spinner first."  
**Detailed**: "In useEffect: fetch(url).then(json).then(setData), catch error. Loading true first, false after. If error, show message. Axios same but easier."

**Q9: Forms? Controlled?**  
**Short Best**: "Controlled: value from state, onChange updates state."  
**Detailed**: "Input value={state}, onChange={e => setState(e.target.value)}. Submit prevents default. Easy to validate – check email before send."

## JS Essentials

**Q10: let vs const vs var?**  
**Short Best**: "const no change, let change, var avoid – hoists weird."  
**Detailed**: "const for values/objects (reassign no, mutate yes). let block scope. var function scope, hoists undefined – bugs."

**Q11: Arrow functions?**  
**Short Best**: "Shorter: () => {}. No own this, lexical."  
**Detailed**: "const click = () => setCount(c+1). Keeps this from parent, good for callbacks. Normal function changes this."

**Q12: Promises vs async/await?**  
**Short Best**: "await cleaner: try { data = await fetch() } catch {}"  
**Detailed**: "Promise chains .then(). Async/await reads like sync. Wrap in async func, await promises. Try/catch errors."

**Q13: map/filter/reduce?**  
**Short Best**: "map new list transform, filter keep some, reduce to one value."  
**Detailed**: "items.map(i => <li>{i}</li>). Filter nums.filter(n>5). Reduce sum.reduce((acc,n)=>acc+n,0). Immutable, new arrays."

## Advanced

**Q14: Optimize React?**  
**Short Best**: "React.memo, useMemo callback, lazy load."  
**Detailed**: "Memo skips re-render same props. useCallback memo func, useMemo heavy calc. List keys, lazy routes."

**Q15: Error Boundary?**  
**Short Best**: "Class catches child errors, shows fallback."  
**Detailed**: "getDerivedStateFromError sets error state. Render fallback if error. Not for event handlers."

## HTML/CSS

**Q16: Flexbox?**  
**Short Best**: "display:flex, justify center, align center."  
**Detailed**: "Row of items: flex-direction:row. Space: justify:space-between. Items center: align-items:center."

**Q17: Responsive?**  
**Short Best**: "Media queries: @media (max-width:600px) { stack column }"  
**Detailed**: "Mobile first. Small screen styles default, larger @media add."

## Ahmedabad Tips
- Speak slow, clear. "In my project, I did..."
- Code live if asked (simple counter).
- Ask: "Any specific part explain more?"

Practice these 2-4 lines. Record yourself. Good luck cracking that Ahmedabad role! 💪

