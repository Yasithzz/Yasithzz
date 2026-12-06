# 🚀 Yasitha Prabodhana — Portfolio

Personal portfolio of **Yasitha Prabodhana**, an IT graduate and junior software engineer.

🌐 **Live site:** [yasithzz.github.io/yasitha-portfolio](https://yasithzz.github.io/yasitha-portfolio/)

Built with **React**, **Vite**, and **React Router**, with a dark charcoal and orange design.

## ✨ Features

- 🎨 Dark charcoal and orange theme
- 🧭 Multi-page navigation with React Router
- ⚡ Fast development and build with Vite
- 🗂 All content managed from a single data file
- 📱 Responsive layout
- 🔄 Automated deployment with GitHub Actions and GitHub Pages

## 🛠 Tech Stack

| Category | Technology |
|---|---|
| Framework | React |
| Build Tool | Vite |
| Routing | React Router |
| Linting | ESLint |
| Hosting | GitHub Pages |
| CI/CD | GitHub Actions |

## 📁 Project Structure

```
yasitha-portfolio/
├── .github/workflows/   # GitHub Actions workflow for deployment
├── public/              # Static assets (photo, icons)
├── src/                 # Application source code
│   ├── data.js          # All portfolio content
│   └── App.css          # Global styles and theme colours
├── index.html
├── eslint.config.js
├── vite.config.js
└── package.json
```

## 🚀 Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/Yasithzz/yasitha-portfolio.git
   cd yasitha-portfolio
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. Open the local URL shown in the terminal (usually `http://localhost:5173`).

## 🏗 Build for Production

```bash
npm run build
npm run preview
```

## ✏️ Customise the Content

Everything (name, links, skills, projects, experience, and certifications) lives in **`src/data.js`**.

- **Photo:** put `my-photo.jpeg` in the `public/` folder and set `photo: "/my-photo.jpeg"` in `data.js`.
- **Colours:** change the CSS variables such as `--orange` at the top of `src/App.css`.

## ☁️ Deployment

The site is deployed to **GitHub Pages**. Every push to the `main` branch triggers the GitHub Actions workflow in `.github/workflows`, which builds the project and publishes it automatically.

## 👤 Author

**Yasitha Prabodhana**

- Portfolio: [yasithzz.github.io/yasitha-portfolio](https://yasithzz.github.io/yasitha-portfolio/)
- GitHub: [@Yasithzz](https://github.com/Yasithzz)
