Step 1: Create a New Project
    Run this in your terminal:
    npm create vite@latest my-react-app
    Choose React or React + TypeScript when prompted.
        cd my-react-ap
==============================================================
 Step 2: Install Dependencies
        Install required packages:
        npm install
        If you want ESLint:
        npm install eslint vite-plugin-eslint --save-dev
================================================================
 Step 3: Add React Plugin
        Choose one of the official plugins:
        Babel version:
        npm install @vitejs/plugin-react
        SWC version (faster):
        npm install @vitejs/plugin-react-swc
        Update vite.config.js:
        import { defineConfig } from 'vite'
        import react from '@vitejs/plugin-react'
        export default defineConfig({
        plugins: [react()],
        })
=================================================================
 Step 4: Run Development Server
            Start your app:
            npm run dev
            Opens at http://localhost:5173
            Supports Hot Module Replacement (HMR)
======================================================
Step 5: Expand ESLint (Optional but Recommended)
        For TypeScript projects:
        npm install -D typescript @typescript-eslint/parser @typescript-eslint/eslint-plugin
        Update .eslintrc.cjs:
        module.exports = {
        parser: '@typescript-eslint/parser',
        plugins: ['@typescript-eslint'],
        extends: [
            'eslint:recommended',
            'plugin:@typescript-eslint/recommended',
            'plugin:react/recommended'
        ],
        }
=================================================================
 Step 6: Build for Production
        Build your app:
        npm run build
        Output in dist/ folder
        Preview production build:
        npm run preview