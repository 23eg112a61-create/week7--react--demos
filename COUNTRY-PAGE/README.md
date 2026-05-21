Step 1: Create a new Vite project
bash
npm create vite@latest my-app
Choose React (or React + TypeScript if you prefer).
==================================================
Step 2: Navigate into the project folder
bash
cd my-app
==================================================
Step 3: Install dependencies
bash
npm install
==================================================
Step 4: Install ESLint and React plugin
bash
npm install eslint @vitejs/plugin-react --save-dev
==================================================
Step 5: Configure Vite (vite.config.js)
js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
==================================================
Step 6: Create entry files
index.html in public/
main.jsx in src/
App.jsx in src/
Example src/main.jsx:
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
==================================================
Step 7: Add a simple React component (src/App.jsx)
jsx
function App() {
  return (
    <div>
      <h1>Hello Vite + React!</h1>
    </div>
  )
}
export default App
==================================================
Step 8: Run the development server
bash
npm run dev
This starts the app with Hot Module Replacement (HMR).
==================================================
Step 9: Expand ESLint configuration
Create .eslintrc.cjs:
module.exports = {
  env: { browser: true, es2021: true },
  extends: ['eslint:recommended', 'plugin:react/recommended'],
  parserOptions: { ecmaVersion: 'latest', sourceType: 'module' },
  plugins: ['react'],
  rules: {},
}
==================================================
Step 10: Optional — Add React Compiler
Follow React Compiler installation docs if you want advanced optimizations.
==================================================
Step 11: Optional — Use TypeScript
If you want type safety:
npm install typescript @types/react @types/react-dom --save-dev
Then rename files to .tsx and configure tsconfig.json.
==================================================