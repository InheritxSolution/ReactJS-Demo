# ⚛️ ReactJS Demo

A modern React application built with TypeScript, featuring reusable components and scalable architecture. Bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

---

## 🚀 Features

- ⚛️ React with **TypeScript** for type-safe development
- 🧩 Reusable component architecture (`List`, `MainButton`)
- 💅 Component-level styling with CSS
- 🛠️ CRA-powered build tooling (Webpack, Babel, ESLint)
- ✅ Testing setup with Jest & React Testing Library

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 17+ |
| Language | TypeScript |
| Styling | CSS Modules |
| Testing | Jest + React Testing Library |
| Build Tool | Create React App |

---

## 📁 Project Structure

```
ReactJS-Demo/
├── public/                   # Static assets & HTML template
├── src/
│   ├── Components/
│   │   ├── list.tsx          # List component
│   │   └── mainButton.tsx    # Reusable button component
│   ├── App.tsx               # Root application component
│   ├── App.css               # Global app styles
│   ├── App.test.tsx          # App-level tests
│   ├── Appstyle.ts           # Styled constants / theme tokens
│   ├── index.tsx             # Application entry point
│   ├── index.css             # Base/reset styles
│   ├── react-app-env.d.ts    # CRA TypeScript declarations
│   ├── serviceWorker.ts      # PWA service worker
│   └── setupTests.ts         # Test configuration
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js** >= 14.x
- **npm** >= 6.x

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ReactJS-Demo.git

# 2. Navigate into the project directory
cd ReactJS-Demo

# 3. Install dependencies
npm install
```

---

## ▶️ Available Scripts

### Start Development Server

```bash
npm start
```

Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in the browser. The page will hot-reload on file changes and lint errors will appear in the console.

---

### Run Tests

```bash
npm test
```

Launches the test runner in interactive watch mode. See [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more details.

---

### Build for Production

```bash
npm run build
```

Builds the optimized production bundle into the `build/` folder. React is bundled in production mode, assets are minified, and filenames include content hashes for cache busting.

```
build/
├── static/
│   ├── css/        # Minified stylesheets
│   └── js/         # Minified JavaScript bundles
└── index.html      # Entry HTML with injected assets
```

---

### Eject CRA Configuration

```bash
npm run eject
```

> ⚠️ **This is a one-way operation and cannot be undone.**

Ejects all CRA build configuration (Webpack, Babel, ESLint) directly into the project for full control. Only do this if you need advanced customization beyond what CRA supports.

---

## 🧩 Components

### `MainButton`
A reusable button component located in `src/Components/mainButton.tsx`.

### `List`
A list rendering component located in `src/Components/list.tsx`.

---

## 🔧 TypeScript Configuration

The project uses a strict TypeScript setup defined in `tsconfig.json`. CRA TypeScript declarations are provided via `react-app-env.d.ts`.

---

## 📦 Dependencies

```bash
npm install          # Install all dependencies from package.json
```

Key packages used:

| Package | Purpose |
|---------|---------|
| `react` | Core UI library |
| `react-dom` | DOM rendering |
| `typescript` | Static type checking |
| `react-scripts` | CRA build tooling |
| `@testing-library/react` | Component testing utilities |

---

## 🐛 Troubleshooting

**Port 3000 already in use**
```bash
# Kill the process using the port, then restart
npx kill-port 3000
npm start
```

**TypeScript errors on startup**
- Ensure `tsconfig.json` is present and valid
- Run `npm install` to restore any missing type definitions

**Build fails**
- Check for TypeScript type errors: `npx tsc --noEmit`
- Ensure all imports resolve correctly

---

## 📚 Learn More

- [Create React App Documentation](https://facebook.github.io/create-react-app/docs/getting-started)
- [React Documentation](https://reactjs.org/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

---

## 👨‍💻 Author

Built with ❤️ by **Bansi Borad**

---

<div align="center">
  <strong>⭐ Star this repository if you found it helpful!</strong>
</div>