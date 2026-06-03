# Balaga Tharun - Premium Full Stack Portfolio Website

A premium, modern, ATS-friendly personal portfolio website designed for **Balaga Tharun**, a Python Full Stack Developer and Frontend Developer.

This project features a dark futuristic design with glassmorphism effects, dynamic typing/scroll animations, responsive layouts, a dark/light mode toggle, and a complete Flask REST API backend with dual database support (MySQL and SQLite).

## 🚀 Features

* **Glassmorphism Theme**: Dark futuristic default theme with frosted-glass layers, neon cyan/purple gradients, and interactive hover flows.
* **Dual Theme Toggle**: Instantly switches between Dark Futuristic and Light Tech styles.
* **Terminal Loading Screen**: Renders a mock terminal booting environment status messages before fading into the main website.
* **Custom Typing Animations**: Interactive typing loops for professional headings.
* **Scroll-Reveal Animations**: Natively driven viewport slide-in animations powered by the performant `IntersectionObserver` API.
* **Interactive Project Grid**: Features 5 customized project cards with glowing tech badges, demo/source buttons, and custom inline SVG graphics.
* **Flask REST API**: Handles contact form dispatches, executes validation, prints logs, and safely updates the database.
* **Dual Database Support**: SQLite out-of-the-box local developer fallback, easily upgradable to MySQL with environment parameters.
* **SMTP Email Integration**: Dispatches message notifications to your inbox upon form submission.
* **SEO Optimized**: Standard Google search titles, descriptions, Open Graph cards, and lightweight asset loading.

---

## 📁 Project Structure

```
├── backend/
│   ├── app.py           # Flask server & contact routing
│   ├── config.py        # Environment variables parser
│   ├── models.py        # SQLAlchemy database model
│   ├── requirements.txt # Python package requirements
│   ├── .env             # Active local backend variables
│   └── .env.example     # Configuration templates
│
└── frontend/
    ├── src/
    │   ├── components/  # Navbar, ThemeContext, LoadingScreen, FloatingSocials
    │   ├── sections/    # Hero, About, Skills, Experience, Projects, Achievements, Education, Contact
    │   ├── styles/      # Global index.css design tokens
    │   ├── App.jsx      # Root page layout
    │   └── main.jsx     # Frontend entrypoint
    ├── public/
    │   ├── resume.pdf   # Mock PDF file for resume download
    │   └── favicon.svg  # Emojis browser tab favicon
    ├── index.html       # SEO optimized landing markup
    ├── package.json     # Node scripts & dependencies
    ├── .env             # Active local frontend variables
    └── .env.example     # Frontend env template
```

---

## 🛠️ Getting Started

### Prerequisites

* **Node.js**: v18+ (tested on v22)
* **Python**: v3.9+ (tested on v3.13)
* **MySQL** (Optional): A running MySQL server instance.

---

### Step 1: Run the Backend (Flask)

1. Open your terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install the required Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up your environment variables. A default `.env` file has been created for you with SQLite local database setups. If you wish to use MySQL or hook up SMTP emails, edit the `.env` file:
   ```env
   PORT=5000
   CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
   
   # Un-comment below to use MySQL:
   # DATABASE_URL=mysql+mysqlconnector://root:YOUR_PASSWORD@localhost:3306/portfolio
   
   # Setup SMTP to get email notifications:
   # MAIL_USERNAME=your-email@gmail.com
   # MAIL_PASSWORD=your-app-password
   ```
4. Start the Flask development server:
   ```bash
   python app.py
   ```
   *The server will start on [http://localhost:5000](http://localhost:5000) and automatically compile database tables.*

---

### Step 2: Run the Frontend (React / Vite)

1. Open a new terminal and navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install the Node modules:
   ```bash
   npm install
   ```
3. Run the Vite development server:
   ```bash
   npm run dev
   ```
4. Open the displayed URL (usually `http://localhost:5173` or `http://127.0.0.1:5173`) in your browser.

---

## 📝 Database Migration (MySQL Integration)

If you connect a MySQL database:
1. Ensure your MySQL server is running and a database named `portfolio` (or your choosing) exists.
2. Edit `backend/.env` to configure `DATABASE_URL` with your credentials:
   ```env
   DATABASE_URL=mysql+mysqlconnector://db_username:db_password@localhost:3306/portfolio
   ```
3. Start `app.py`. Flask-SQLAlchemy will automatically detect the new MySQL schema and build the table structure.

## 📦 Production Deployment

For production web hosting:
* **Frontend**: Build the static bundles using `npm run build` inside the `frontend` folder. Host the resulting `dist/` directory on Netlify, Vercel, or AWS S3.
* **Backend**: Run the Flask app on a Python server (such as Render, Heroku, or digitalOcean) using a production WSGI server like `gunicorn`:
  ```bash
  pip install gunicorn
  gunicorn app:app
  ```
