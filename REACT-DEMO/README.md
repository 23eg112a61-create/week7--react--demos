React + Vite Quick Notes
This starter template gives you a lightweight setup to run React inside Vite with Hot Module Replacement (HMR) and some basic ESLint rules for cleaner code.
=====================================================================================
 Official Plugins
Two main plugins are available to enable Fast Refresh:

@vitejs/plugin-react (github.com in Bing) → Uses Babel (or oxc when paired with rolldown-vite).

@vitejs/plugin-react-swc (github.com in Bing) → Uses SWC, a faster alternative to Babel.
=======================================================================================
 Both options ensure smooth live reloading while you code.
 React Compiler
Not included by default in this template.

Reason: It can slow down development and build performance.

If you want to enable it, follow the React Compiler installation guide
==========================================================================================
ESLint Configuration
For production‑ready apps, TypeScript is highly recommended.

TypeScript + ESLint = stronger, type‑aware linting rules.

Check out the React + TS template.

Use typescript-eslint to catch type‑related issues early.
=================================================================================
Key Reminders
Vite + React = fast, modern dev setup.

Choose Babel or SWC depending on your preference for speed vs. compatibility.

Add React Compiler only if you’re comfortable with the performance trade‑off.

For serious projects, expand ESLint and switch to TypeScript.