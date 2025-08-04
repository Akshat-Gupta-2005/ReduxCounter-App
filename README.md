# 🧮 Redux Counter App

A simple React + Redux-based counter application created to practice Redux state management. This project simulates a minimal version of a feature you might find in an e-commerce site (like item quantity adjustments in a cart), making it ideal for understanding Redux fundamentals.

Live Repo: [GitHub - ReduxCounter-App](https://github.com/Akshat-Gupta-2005/ReduxCounter-App)

---


## 🛠️ Tech Stack

| Category     | Tools / Libraries                      |
|--------------|-----------------------------------------|
| Frontend     | React.js                                |
| State Mgmt   | Redux Toolkit, React-Redux              |
| Tooling      | CRA (Create React App)           |
| Styling      | CSS                                     |
| Version Ctrl | Git & GitHub                            |

---

## 📁 Project Structure

```plaintext
ReduxCounter-App/
├── node_modules/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── app/
│   │   └── store.js               # Redux store setup 
│   ├── features/
│   │   └── counter/
│   │       └── counterSlice.js    # Redux logic (reducers + actions)
│   ├── App.js                     # Main component using Redux state
│   ├── index.js                   # ReactDOM entry point
│   └── setupTests.js
├── .gitignore
├── package-lock.json
├── package.json
└── README.md
```
---
| File                 | Purpose                                  |
| -------------------- | ---------------------------------------- |
| `App.js`             | React component using Redux state        |
| `store.js`  | Store configuration (with Redux Toolkit) |
| `counterSlice.js`    | Redux logic (actions + reducers)         |


---

## 🔧 Setup and Installation

1. Clone the repo  
    ```bash
    git clone https://github.com/Akshat-Gupta-2005/ReduxCounter-App.git
    cd ReduxCounter-App
    ```

2. Install dependencies
    ```bash
    npm install
    ```

3. Start the development server
    ```bash
    npm start
    ```
   

---

## 🧠 Concepts Learned

### 🔹 Redux Toolkit Basics
- `createSlice`: Combines action creators and reducers in a single, elegant API.
- `configureStore`: Simplifies store configuration with built-in best practices.
- `useSelector`: Reads data from the Redux store state.
- `useDispatch`: Dispatches actions to the store.


### 🔹 Redux State Flow

```plaintext
UI Interaction → Dispatch Action → Reducer (updates state) → Store → UI Rerenders
```

