# MERN Stack — Web Application Development
### Aditya University — Department of AI & ML
### Repo: [karthik-ryali/mern-stack](https://github.com/karthik-ryali/mern-stack)

---

## Index

| Week | Topic |
|------|-------|
| [Week 01](#week-01--html-basics) | HTML — Lists, Links, Images, Tables, Forms |
| [Week 02](#week-02--html5--css-fundamentals) | HTML5 Semantic Tags, Audio/Video, CSS Colors, Box Model |
| [Week 03](#week-03--css-selectors--javascript-intro) | CSS Selectors, Internal & External JS, Output Methods |
| [Week 04](#week-04--javascript-objects-conditionals-loops) | JS Built-in Objects, Conditionals, Loops |
| [Week 05](#week-05--javascript-functions--nodejs) | JS Functions, Node.js HTTP Server, File System |
| [Week 06](#week-06--typescript) | TypeScript Types, Function Signatures |
| [Week 07](#week-07--expressjs-routing--templating) | Express Routing, HTTP Methods, EJS Templates |
| [Week 08](#week-08--expressjs-auth--mongodb) | Sessions, Authentication, MongoDB CRUD |
| [Week 09](#week-09--expressjs-forms--sessions) | EJS Lists, Form Data, Session Flow |
| [Week 10](#week-10--react-basics) | React Render, JSX, Props, State |
| [Week 11](#week-11--react-lists-conditions--routing) | Conditional Render, Lists, React Router |
| [Week 12](#week-12--react-hooks--components) | Hooks, Shared State, To-Do App |
| [How to Run](#how-to-run) | Run instructions per type |
| [MongoDB — Local vs Atlas](#mongodb--local-vs-atlas) | Setup and differences |

---

## Week 01 — HTML Basics

**Files:** [week01/](https://github.com/karthik-ryali/mern-stack/tree/main/week01)

### Lists
HTML has three list types. Ordered lists use numbers, unordered lists use bullets, and definition lists pair terms with descriptions. Lists can be nested inside each other — you can put an `<ol>` inside a `<ul>` item.

### Hyperlinks
The `<a>` tag creates a clickable link. The `href` attribute holds the destination URL. The `target="_blank"` attribute opens the link in a new browser tab. You can wrap an `<img>` tag inside `<a>` to make an image clickable.

### Images
The `<img>` tag embeds an image. The `src` attribute points to the image file, `width` and `height` set dimensions, and `alt` provides fallback text. Wrapping the image in `<a>` makes it a clickable link.

### Tables
Tables are built with `<table>` as the container. `<tr>` is a row, `<th>` is a header cell, `<td>` is a data cell. The `colspan` attribute makes a cell span multiple columns. The `rowspan` attribute makes a cell span multiple rows.

### Forms
The `<form>` tag wraps all input elements. The `<input>` tag changes behaviour based on its `type` attribute — `text` for plain text, `password` to hide characters, `number` for numeric input, `date` for a date picker, `submit` for the submit button.

---

## Week 02 — HTML5 & CSS Fundamentals

**Files:** [week02/](https://github.com/karthik-ryali/mern-stack/tree/main/week02)

### HTML5 Semantic Tags
Semantic tags describe the purpose of their content. `<header>` is the top section, `<nav>` holds navigation links, `<main>` wraps the primary content, `<section>` groups related content, `<article>` is a self-contained piece of content, `<aside>` holds side content, `<footer>` is the bottom section. `<figure>` and `<figcaption>` wrap images with captions. `<div>` and `<span>` are non-semantic containers — `div` is block-level, `span` is inline.

### Audio and Video
The `<audio>` tag embeds sound. The `<video>` tag embeds video. Both use `controls` attribute to show play/pause/volume buttons. The `<source>` tag inside them specifies the file and its MIME type (like `audio/mpeg` or `video/mp4`).

### CSS Colors
CSS supports multiple color formats. Named colors are plain English words like `red` or `blue`. Hex codes like `#ff6600` represent red, green, blue values in base-16. `rgb(r, g, b)` uses decimal 0–255 values. `rgba()` adds a fourth value for opacity (0 = transparent, 1 = solid). `hsl(hue, saturation, lightness)` is a human-friendly format.

### CSS Box Model
Every HTML element is a box. From inside out: **content** is the actual text or image, **padding** is space between content and border, **border** is the visible edge, **margin** is space outside the border separating it from other elements. Setting `width` controls the content area, not including padding or border by default.

---

## Week 03 — CSS Selectors & JavaScript Intro

**Files:** [week03/](https://github.com/karthik-ryali/mern-stack/tree/main/week03)

### CSS Selectors
Selectors target which HTML elements a style rule applies to.

- **Element selector** — targets all elements of a tag name, e.g. all `<p>` tags
- **ID selector** — targets one element with a specific `id` attribute, written as `#idname`
- **Class selector** — targets all elements with a specific `class`, written as `.classname`
- **Group selector** — applies same style to multiple selectors separated by commas
- **Universal selector** — `*` targets every element on the page
- **Descendant selector** — `div p` targets `<p>` anywhere inside a `<div>`
- **Child selector** — `div > p` targets `<p>` that is a direct child of `<div>`
- **Adjacent sibling** — `h1 + p` targets the `<p>` immediately after an `<h1>`
- **General sibling** — `h1 ~ p` targets all `<p>` elements after an `<h1>` in the same parent

### Internal vs External JavaScript
Internal JS is written inside a `<script>` tag directly in the HTML file. External JS is written in a separate `.js` file and linked using `<script src="filename.js">`. External is preferred for larger code because it keeps HTML and JS separate and the JS file can be reused across pages.

### JavaScript Output Methods
- `console.log()` — prints to browser developer console, used for debugging
- `alert()` — pops up a dialog box
- `document.write()` — writes directly into the HTML document
- `element.innerHTML` — sets the HTML content of a specific element

---

## Week 04 — JavaScript Objects, Conditionals, Loops

**Files:** [week04/](https://github.com/karthik-ryali/mern-stack/tree/main/week04)

### Built-in Objects
JavaScript has several built-in objects with useful properties and methods.

**window** — represents the browser window. `window.innerWidth` gives the viewport width. In a browser, `window` is the global object so you can call its methods directly.

**document** — represents the HTML page. `document.title` gets the page title. `document.getElementById()` selects an element by its `id`.

**Math** — a utility object for math operations. `Math.max()` returns the largest value, `Math.sqrt()` returns square root, `Math.PI` is the constant π, `Math.random()` returns a random number between 0 and 1.

**String** — string values have methods you call on them. `.toUpperCase()` converts to caps, `.length` gives character count, `.includes()` checks if a substring exists, `.slice()` extracts part of a string.

### Conditionals
`if`, `else if`, and `else` run code based on a condition. The condition is any expression that evaluates to true or false. Comparison operators: `===` strict equal, `!==` not equal, `>`, `<`, `>=`, `<=`. Logical operators: `&&` (and), `||` (or).

### Loops
- `for` loop — used when you know how many times to repeat. Has init, condition, and increment in one line.
- `while` loop — repeats as long as a condition is true. Condition checked before each run.
- `do-while` loop — same as while but condition is checked after, so it always runs at least once.

---

## Week 05 — JavaScript Functions & Node.js

**Files:** [week05/](https://github.com/karthik-ryali/mern-stack/tree/main/week05)

### Functions
A function is a reusable block of code. It can take inputs (parameters) and return an output. A recursive function is one that calls itself — useful for problems that can be broken into smaller versions of the same problem (like factorial: `5! = 5 × 4!`).

### Node.js
Node.js lets you run JavaScript outside the browser — on a server. It uses an event-driven, non-blocking model, meaning it doesn't wait for one task to finish before starting another.

### http Module
Node's built-in `http` module creates a web server. `http.createServer()` takes a callback with `req` (request) and `res` (response) parameters. `res.writeHead()` sets the status code and headers. `res.write()` sends data. `res.end()` finishes the response. `server.listen(port)` starts listening for requests.

### fs Module
Node's built-in `fs` (file system) module reads and writes files. `fs.readFile(path, encoding, callback)` reads a file asynchronously — it doesn't block the program while reading, and calls the callback when done with either an error or the file data.

---

## Week 06 — TypeScript

**Files:** [week06/](https://github.com/karthik-ryali/mern-stack/tree/main/week06)

### What is TypeScript
TypeScript is JavaScript with type annotations. You declare what type a variable or function parameter must be. TypeScript compiles to plain JavaScript — browsers and Node don't run `.ts` files directly.

**Compile:** `npx tsc filename.ts` → generates `filename.js` → run with `node filename.js`

### Basic Types
- `string` — text values
- `number` — integers and decimals
- `boolean` — true or false
- `null` — intentional absence of value
- `undefined` — variable declared but not assigned
- `any` — disables type checking for that variable (use sparingly)

### Union Types
A variable can hold more than one type using `|`. For example `string | number` means the variable can be either. TypeScript will allow operations valid for both types.

### Function Types
You annotate each parameter with its type and specify the return type after the closing parenthesis. If a function doesn't return anything, its return type is `void`. This catches bugs at compile time — if you pass the wrong type, TypeScript errors before the code runs.

---

## Week 07 — Express.js Routing & Templating

**Files:** [week07/](https://github.com/karthik-ryali/mern-stack/tree/main/week07)

**Run:** `node filename.js` → `http://localhost:3000`

### Express.js
Express is a minimal Node.js web framework. It simplifies routing, middleware, and request/response handling compared to raw `http` module.

### Routing
A route maps an HTTP method + URL path to a handler function. `app.get("/path", handler)` handles GET requests. `app.post()`, `app.put()`, `app.delete()` handle other methods. The handler receives `req` (request) and `res` (response).

### Route Parameters
A colon in a path like `/user/:id` defines a route parameter. The actual value from the URL is accessed via `req.params.id`. Useful for routes that work on a specific resource.

### Query Parameters
Query parameters appear after `?` in a URL like `/search?q=hello`. They're accessed via `req.query.q`. Used for filtering, searching, or optional inputs.

### Middleware
Middleware is a function that runs between the request arriving and the response being sent. `express.json()` parses JSON request bodies and makes them available as `req.body`. You add middleware with `app.use()`.

### EJS Templating
EJS (Embedded JavaScript) is a template engine. Instead of sending plain strings, you render HTML files with dynamic data. `res.render("viewname", { key: value })` renders the view. Inside the `.ejs` file, `<%= variable %>` outputs a value, `<% code %>` runs code without output (like loops).

---

## Week 08 — Express.js Auth & MongoDB

**Files:** [week08/](https://github.com/karthik-ryali/mern-stack/tree/main/week08)

**Run:** MongoDB must be running → `node filename.js`

### Sessions
HTTP is stateless — each request is independent with no memory of previous ones. Sessions solve this by storing user data on the server between requests. `express-session` middleware manages this. When a user logs in, you store data in `req.session`. On the next request, that data is still there. `req.session.destroy()` clears it on logout.

### Password Hashing with bcryptjs
You never store plain text passwords. `bcrypt.hash(password, saltRounds)` converts a password into a fixed-length hash that can't be reversed. The `saltRounds` value (typically 10) controls how much processing is done — higher is more secure but slower. `bcrypt.compare(plainPassword, hash)` checks if a password matches its hash during login.

### MongoDB
MongoDB is a NoSQL database. Instead of tables and rows, it stores data as documents (JSON-like objects) inside collections. No fixed schema — each document can have different fields.

### Mongoose
Mongoose is an ODM (Object Document Mapper) library for MongoDB in Node.js. It adds structure through schemas and models. A **schema** defines the shape of documents. A **model** is the interface for querying the collection. Key methods: `new Model(data).save()` inserts, `Model.find()` retrieves all, `Model.findByIdAndUpdate()` updates, `Model.findByIdAndDelete()` deletes.

### MongoDB — Local vs Atlas

| | Local | Atlas |
|---|---|---|
| Where data lives | Your machine | MongoDB cloud |
| Internet needed | No | Yes |
| Setup | Install MongoDB app | Create free account |
| Connection string | `mongodb://localhost:27017/dbname` | `mongodb+srv://user:pass@cluster.../dbname` |
| Good for | Offline dev, lab | Anywhere access, deployment |

**Atlas setup:**
1. Go to `mongodb.com/atlas` → free account
2. Create cluster → M0 Free tier
3. Database Access → add a user with username and password
4. Network Access → add IP `0.0.0.0/0` (allow all)
5. Connect → Drivers → copy connection string
6. Replace `mongoose.connect()` string in your code with it

---

## Week 09 — Express.js Forms & Sessions

**Files:** [week09/](https://github.com/karthik-ryali/mern-stack/tree/main/week09)

**Run:** `node filename.js` → `http://localhost:3000`

### EJS with Dynamic Lists
When you pass an array to `res.render()`, you can loop over it inside the EJS template using `<% array.forEach(item => { %>`. Each iteration outputs HTML with `<%= item.property %>`. This generates one HTML element per array item.

### Handling Form Submissions
HTML forms with `method="POST"` send data to the server in the request body. Express needs `express.urlencoded({ extended: true })` middleware to parse this. After that, form field values are available via `req.body.fieldName` where `fieldName` matches the `name` attribute on the input element.

### Session Login Flow
A full session flow has three routes. A login route checks credentials and sets `req.session.user` if valid. A protected route checks if `req.session.user` exists — if not, it redirects to login. A logout route calls `req.session.destroy()` and redirects.

---

## Week 10 — React Basics

**Files:** [week10/](https://github.com/karthik-ryali/mern-stack/tree/main/week10)

**Run:** `cd week10` → `npm run dev` → `http://localhost:5173`

### What is React
React is a JavaScript library for building user interfaces. Instead of manually updating the DOM, you describe what the UI should look like and React updates it efficiently when data changes.

### ReactDOM and Rendering
`ReactDOM.createRoot(element)` attaches React to a real DOM node (usually `<div id="root">`). `.render(jsx)` tells React what to display inside it. This is the entry point of every React app.

### JSX
JSX looks like HTML written inside JavaScript. It's not actual HTML — it compiles to `React.createElement()` calls. Key rules: use `className` instead of `class`, every tag must be closed, and you embed JavaScript expressions using `{}`.

### Components
A component is a JavaScript function that returns JSX. Components let you split the UI into independent, reusable pieces. Names must start with a capital letter so React can distinguish them from plain HTML tags.

### Props
Props (properties) are how you pass data from a parent component to a child component. The parent passes data as attributes on the component tag. The child receives them as a `props` object (or you can destructure them directly). Props are read-only — a child never modifies its own props.

### State with useState
State is data that belongs to a component and can change over time. When state changes, React re-renders the component. `useState(initialValue)` returns the current value and a setter function. You never modify state directly — always use the setter. The setter triggers a re-render with the new value.

---

## Week 11 — React Lists, Conditions & Routing

**Files:** [week11/](https://github.com/karthik-ryali/mern-stack/tree/main/week11)

**Run:** `cd week11` → `npm run dev` → `http://localhost:5173`

### Conditional Rendering
In React you conditionally show components using JavaScript expressions inside JSX. The ternary operator `condition ? <A /> : <B />` renders one component or another. The `&&` operator renders something only when a condition is true — if the condition is false, nothing renders.

### Rendering Lists
To render an array of items, use `.map()` which transforms each item into a JSX element. Each element needs a `key` prop — a unique identifier that helps React track which items changed, were added, or removed. Using array index as key is acceptable for static lists. For dynamic lists that change, use a unique ID from the data.

### React Router
By default React apps are a single page — the URL never changes. `react-router-dom` adds client-side routing so different URLs show different components without a full page reload. `<BrowserRouter>` wraps the whole app. `<Routes>` is the container for route definitions. `<Route path="/" element={<Component />}>` maps a URL to a component. `<Link to="/path">` is used instead of `<a>` to navigate without a page refresh.

---

## Week 12 — React Hooks & Components

**Files:** [week12/](https://github.com/karthik-ryali/mern-stack/tree/main/week12)

**Run:** `cd week12` → `npm run dev` → `http://localhost:5173`

### useEffect Hook
`useEffect` runs side effects in a component — things like updating the document title, fetching data, or setting up a timer. It takes a function and a dependency array. The function runs after every render where the listed dependencies changed. An empty dependency array `[]` means it runs only once after the first render.

### Sharing State Between Components
State lives in one component. To share it with others, you **lift state up** — move it to the closest common parent. The parent holds the state and passes the current value down as props. It also passes a setter function (or a function that calls the setter) as a prop, so children can trigger updates. Data flows down through props, events flow up through callbacks.

### Controlled Inputs
A controlled input is one where React controls its value. The `value` attribute is bound to a state variable, and `onChange` updates the state on every keystroke. This means React always knows exactly what's in the input field, making validation and submission straightforward.

### To-Do List Pattern
A to-do list uses an array in state. Adding an item creates a new array with the item appended using spread operator — you never mutate the existing array. Deleting uses `.filter()` to return a new array without the target item. React sees the new array reference and re-renders the list.

---

## How to Run

| File Type | Command |
|-----------|---------|
| `.html` | Open directly in browser |
| `.js` (Node/Express) | `node filename.js` |
| `.ts` (TypeScript) | `npx tsc filename.ts` then `node filename.js` |
| React (week10-12) | `cd weekXX` → `npm run dev` → open `http://localhost:5173` |

**For Express weeks (07-09), test endpoints with:**
- VS Code extension: **Thunder Client**
- Or: **Postman**

---

## MongoDB — Local vs Atlas

### Local
```
Download: mongodb.com/try/download/community
Install → runs as Windows background service automatically
Verify: open terminal → type mongosh → see > prompt
Connection string: mongodb://localhost:27017/yourdbname
```

### Atlas (Cloud)
```
1. mongodb.com/atlas → sign up free
2. Create cluster → M0 Free
3. Database Access → Add user (username + password)
4. Network Access → Add IP 0.0.0.0/0
5. Connect → Drivers → copy connection string
Connection string: mongodb+srv://user:pass@cluster0.xxxxx.mongodb.net/yourdbname
```

Both work identically in code — only the connection string changes in `mongoose.connect()`.

---

*Aditya University — B.Tech AI & ML — Web Application Development using MERN Stack*