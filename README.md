# LearningReact

A collection of small, focused **React 19** apps. Each one practises a specific React idea, from `useState` and `useEffect` to custom hooks, React Router loaders and the Context API, and each is a complete Vite project you can run on its own.

---

## 📦 Projects

Listed roughly from simplest to most advanced.

| Project | What it does | React concepts practised |
| ------- | ------------ | ------------------------ |
| [basic-counter](basic-counter) | Counter with Add, Subtract and Reset, limited to −10…+10 with a warning message | `useState`, event handlers, conditional rendering |
| [background-changer](background-changer) | Buttons that change the page background colour | `useState`, dynamic Tailwind classes |
| [password-generator](password-generator) | Random password of 6–30 characters, optional numbers and symbols, copy to clipboard | `useState`, `useCallback`, `useEffect`, `useRef`, controlled inputs |
| [currency-converter](currency-converter) | Converts between currencies with live rates and a swap button | Custom hook (`useCurrencyInfo`), `useEffect` data fetching, reusable `InputBox` with `useId` |
| [react-router-project](react-router-project) | Multi-page site: Home, About, Contact, GitHub and `user/:userId` | React Router v7: `createBrowserRouter`, nested routes with `Outlet`, `NavLink`, `useParams`, route `loader` + `useLoaderData`, `useNavigation` |
| [minicontext](minicontext) | Login form that stores a user in context and a profile that greets them | `createContext`, provider component, `useContext` |
| [theme-switcher](theme-switcher) | Light/dark toggle applied to a product card | Context with a `ThemeProvider`, React 19 `use()` hook, Tailwind v4 dark variant via a class on `<html>` |
| [todo-app-contextApi-localStorage](todo-app-contextApi-localStorage) | Add, edit, complete and delete todos, saved in the browser | Context API with actions, `localStorage` persistence, lazy `useState` initialiser, immutable updates |

### Project details

<details>
<summary><strong>basic-counter</strong></summary>

- `src/App.jsx` keeps `counter` and `message` in state.
- Add and Subtract stop at +10 and −10 and show a message instead of going past the limit; Reset clears both.

</details>

<details>
<summary><strong>background-changer</strong></summary>

- `src/App.jsx` stores the current Tailwind background class (for example `bg-blue-300`) in state.
- A floating bar of seven buttons (Blue, Lavender, Green, Yellow, Pink, Indigo, Gray) swaps that class.

</details>

<details>
<summary><strong>password-generator</strong></summary>

- `passwordGenerator` is wrapped in `useCallback` and re-run by `useEffect` whenever length, numbers or symbols change.
- A range slider (6–30) and two checkboxes control the options.
- `useRef` selects the password field before copying it with `navigator.clipboard.writeText`.

</details>

<details>
<summary><strong>currency-converter</strong></summary>

- `src/hooks/useCurrencyInfo.js` fetches rates for the selected base currency from the free currency API at `latest.currency-api.pages.dev` (no API key needed).
- `src/components/InputBox.jsx` is one reusable component for both the "From" and "To" rows.
- Swap exchanges the two currencies and their amounts; Convert multiplies by the latest rate.

</details>

<details>
<summary><strong>react-router-project</strong></summary>

- `src/main.jsx` builds the router with `createRoutesFromElements` (an object-based version is kept in comments for comparison).
- `src/Layout.jsx` renders `Header`, an `Outlet` and `Footer`, and shows "Loading..." while a loader runs.
- `src/components/Github` fetches a GitHub profile in a route `loader` and shows its follower count and avatar.
- `src/components/User` reads `:userId` with `useParams`.
- Header links use `NavLink` to highlight the active page; Contact uses a reusable `InputField`.

</details>

<details>
<summary><strong>minicontext</strong></summary>

- `src/context/UserContext.js` creates the context and `UserContextProvider.jsx` holds `user` / `setUser`.
- `Login.jsx` writes the user into context; `Profile.jsx` reads it and shows "Welcome &lt;username&gt;" or "Please log in".
- Styled with plain CSS (no Tailwind).

</details>

<details>
<summary><strong>theme-switcher</strong></summary>

- `src/contexts/theme/theme-context.js` exports `ThemeContext` and a `useTheme()` hook that throws if used outside the provider.
- `src/contexts/theme/ThemeProvider.jsx` keeps `themeMode` and adds `light` or `dark` to the `<html>` element.
- `src/index.css` defines the Tailwind v4 `dark` variant as `@custom-variant dark (&:where(.dark, .dark *))`.
- `ThemeButton.jsx` is a toggle switch; `Card.jsx` shows the dark styles.

</details>

<details>
<summary><strong>todo-app-contextApi-localStorage</strong></summary>

- `src/contexts/TodoProvider.jsx` owns the todo list and exposes `addTodo`, `updateTodo`, `deleteTodo` and `toggleComplete`.
- Todos are read from `localStorage` once on start and saved back on every change.
- `TodoItem.jsx` supports inline editing; completed todos are struck through and cannot be edited.

</details>

---

## 🛠️ Tech Stack

- **React 19** with the **React Compiler** (`babel-plugin-react-compiler`) enabled in every project
- **Vite** (v7 in most projects, v8 in the todo app)
- **Tailwind CSS v4** through `@tailwindcss/vite` (all projects except `minicontext`, which uses plain CSS)
- **React Router v7** (`react-router-project` only)
- **ESLint** with the React Hooks and React Refresh plugins

## 🗂️ Repository Structure

Every folder is an independent Vite app with the same layout:

```text
LearningReact/
├── basic-counter/
├── background-changer/
├── password-generator/
├── currency-converter/
├── react-router-project/
├── minicontext/
├── theme-switcher/
└── todo-app-contextApi-localStorage/
    ├── index.html          # Vite entry HTML
    ├── package.json        # Scripts and dependencies for this app only
    ├── vite.config.js      # React plugin, React Compiler, Tailwind
    ├── eslint.config.js
    └── src/
        ├── main.jsx        # Mounts <App /> (or the router)
        ├── App.jsx
        ├── components/     # In the bigger projects
        ├── contexts/       # Context projects
        └── hooks/          # currency-converter
```

Each project also has its own `README.md` with more detail.

## 🚀 Running a Project

**Requirements:** Node.js 20.19+ or 22.12+ (needed by current Vite) and npm.

```bash
git clone https://github.com/AdityaJollyy/LearningReact.git
cd LearningReact/password-generator   # or any other project folder
npm install
npm run dev
```

Open the local URL that Vite prints (usually `http://localhost:5173`).

Other scripts available in every project:

| Command | What it does |
| ------- | ------------ |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

No environment variables are needed. `currency-converter` and the GitHub page of `react-router-project` need an internet connection because they call public APIs.
