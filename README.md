# 🎬 Video Gallery App (React + RTK Query)

A modern video management web application built with **React**, **Redux Toolkit**, and **RTK Query** for efficient API data handling, caching, and automatic updates.


# ⚛️ React + Redux Toolkit + TailwindCSS Boilerplate

A modern and reusable **React 19** boilerplate built with:

- ⚡ [Vite 6](https://vitejs.dev)
- 🧠 [Redux Toolkit + RTK Query](https://redux-toolkit.js.org)
- 🎨 [TailwindCSS 4](https://tailwindcss.com)
- 🔁 [React Router DOM](https://reactrouter.com)
- ⚙️ JSON Server** (Mock API for local development)

---

## 🚀 Features

✅ Fetch all videos from API  
✅ View single video details  
✅ Add new videos  
✅ Edit existing videos  
✅ Automatic data refetch after add/edit (using `invalidatesTags`)  
✅ Error and success message handling  
✅ Built with clean and modular React components  

---

## 📂 Folder Structure

src/
├── app/ # Redux store setup
├── components/ # Shared UI components
├── features/ # Redux slices + feature components
├── hooks/ # Custom Redux hooks
├── layouts/ # Main layout & Header
├── pages/ # Page-level components
├── styles/ # TailwindCSS styles
├── utils/ # Helper & API files
├── App.jsx
├── main.jsx
└── router.jsx

---

## ⚙️ Installation & Setup

# 1️⃣ Install dependencies

npm install

# 2️⃣ Start development server

npm run dev

# 3️⃣ Build for production

npm run build

# 4️⃣ Preview production build

npm run preview

# 4️⃣ Run mock API using JSON Server

npx json-server --watch db.json --port 9000
