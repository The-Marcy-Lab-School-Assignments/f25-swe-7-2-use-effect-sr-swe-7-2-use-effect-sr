# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```


**Your answer:**


--- `useEffect` is used to run side effects in a React component, examples are fetching data, updating the DOM, and setting up event listeners. The role of the dependency array is to contact React to tell it when to run the effect again. If you so happened to call `useEffect(sideEffect);` with no dependency array then you would be running the effect after every render. A mount is needed to ensure that the effect is only ran once -->`useEffect(sideEffect, [])`. calling `useEffect(sideEffect, [currentUser]);` runs the effect when the component mounts and only once again when the `currentUser` value changes.


## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
 const { data } = await loadData();
 setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

--- The error in this code is because the function passed to the `useEffect`  cannot be an async function because it returns a Promise instead of a cleanup function or nothing. React is expecting a cleanup function or nothing. A correct way to troubleshoot this code is to create an async function inside the effect and call it from there, allowing the asynchronous code to run while keeping the `useEffect` callback synchronous.


## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**


--- The **refetch-after-write** pattern is requesting the updated data from the server after making a POST, PATCH, or DELETE request. We do this because the server is the source of truth, and it may make changes that the frontend does not know about. Refetching keeps the frontend state synchronized with the database and prevents stale or incorrect data from being displayed. It also makes the application more reliable because every user sees the most current information displayed.


## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**


a. Without a proxy, `fetch('/api/entries')` sends the request to the same origin as the React app, which is `http://localhost:5173`. Since the Express server is running on a different origin, the request will not reach it.


b. The Vite proxy forwards requests that start with /api from http://localhost:5173 to the Express server at http://localhost:8080. This lets the React app communicate with the backend during development without running into cross origin issues.


c. In production, the frontend and backend are usually served from the same origin. Because they share the same domain and port, the browser sends requests directly to the backend, so a proxy is no longer needed.




## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
 const [query, setQuery] = useState('');
 const [posts, setPosts] = useState([]);
 const [count, setCount] = useState(0);

 // Bug is here
 useEffect(() => {
   const load = async () => {
     if (!query) return;
     const { data } = await searchPosts(query);
     setPosts(data);
   };
   load();
 });


 return (
   <>
     <button onClick={() => setCount(c => c + 1)}>Clicked {count} times</button>
     <input value={query} onChange={e => setQuery(e.target.value)} />
     <button onClick={() => {}}>Search</button>
     <PostList posts={posts} />
   </>
 );
};
```

**Your answer:**


--- The bug is that `useEffect` is missing a dependency array. Without one, the effect runs after every render, so updating any state, including the count, causes the fetch to run again even though the search query has not changed. To fix the problem, the effect should include a dependency array so it only runs when the query changes. Using `useEffect(() => { ... }, [query])` prevents unnecessary requests and only fetches new posts when the search query is updated.





