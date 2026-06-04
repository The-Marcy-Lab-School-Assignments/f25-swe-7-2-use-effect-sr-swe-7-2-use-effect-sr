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

---
useEffect lets you run side effects —code that reaches outside the component, like fetching data, setting up a timer, or updating the document title  after React finishes rendering. Without a dependency array, useEffect(sideEffect) runs after every render, which is rarely what you want. useEffect(sideEffect, []) runs only once, after the component first mounts, because the empty array tells React "there are no values to watch for changes." useEffect(sideEffect, [currentUser]) runs once on mount and then again any time the value of currentUser changes between renders, making it useful for re-fetching data when a key piece of state or a prop updates.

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

--- 
useEffect expects its callback to either return nothing or return a cleanup function. When you mark a function async, it automatically returns a Promise — and useEffect doesn't know what to do with a Promise, which causes the error. The standard workaround is to define a separate async function inside the effect and call it immediately, as shown below. That way the effect callback itself stays synchronous and returns nothing, while the inner function handles all the await logic.

```jsx

useEffect(() => {
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

loadData(),
}[]);
```

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

---
The refetch-after-write pattern means that after any mutating request (POST, PATCH, or DELETE), you immediately call your loadEntries function again to pull the current list fresh from the server. The alternative — manually splicing the new item into state or filtering out the deleted one — only reflects what you think the server did, not what it actually did. If the server applied a default value, triggered a database constraint, or another user made a change at the same moment, your local state would be out of sync. Refetching guarantees the UI always matches the true state of the database, at the cost of one extra network request.
## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?
 Without a proxy, fetch('/api/entries') uses a relative URL, so the request goes to whatever origin is serving the page — http://localhost:5173. That means it never reaches the Express server on port 8080 at all; it just hits the Vite dev server, which has no /api route and returns a 404.
(b) What does the Vite proxy do, and how does it solve that problem?
 The Vite proxy intercepts any request whose path starts with /api and forwards it to http://localhost:8080 on your behalf, then relays the response back to the browser. From the browser's perspective the request stayed on localhost:5173, so there's no cross-origin issue; the proxy silently bridges the two servers behind the scenes.
(c) Why don't we need the proxy in production?
In production, the React app is compiled into static files that are typically served by the same Express server (or the same domain/CDN), so fetch('/api/entries') really does go to the correct origin without any forwarding needed. The proxy is a development-only tool that compensates for the two separate dev servers; once everything runs from one origin, it's unnecessary
**Your answer:**

---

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
The bug is that useEffect is called with no dependency array, so React re-runs the effect after every single render, regardless of what changed. Clicking the counter updates count, which triggers a re-render, which fires the effect again — even though query is identical. The fix is to add [query] as the dependency array, which tells React to only re-run the effect when query actually changes. However, since the Search button should control when the fetch fires (not every keystroke), the cleanest approach is to move the fetch into the button's onClick handler entirely and remove useEffect for this feature altogether.


```jsx
useEffect(() => {
  const load = async () => {
    if (!query) return;
    const { data } = await searchPosts(query);
    setPosts(data);
  };
  load();
}, [query]);
```


---
