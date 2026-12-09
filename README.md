# Muhamed Shahid P — Developer Portfolio

A responsive single-page portfolio website built with React, Vite and Tailwind CSS. It introduces me as a full stack (MERN) web developer and presents my skills, projects, education and contact details in one place.

**Live site:** https://personal-portfolio-red-one-79.vercel.app/

![Portfolio preview](public/portfolio-img.png)

## Features

- **Single-page layout** with Home, About, Skills, Projects, Education and Contact sections.
- **Smooth-scrolling navigation** with active-section highlighting (`react-scroll`).
- **Responsive design** with a collapsible mobile menu.
- **Scroll animations** using Framer Motion.
- **Project showcase** with category filters (All, MERN, React) and links to each project's live demo and source code.
- **Resume link** in the navigation bar to view or download my CV.
- **Contact form** that sends messages through [Web3Forms](https://web3forms.com/) (setup steps below).

## Tech Stack

| Area | Tools |
| --- | --- |
| Framework | React 19 |
| Build tool | Vite 8 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Animation | Framer Motion |
| Navigation | react-scroll |
| Icons | lucide-react, react-icons |
| Linting | ESLint 9 |
| Hosting | Vercel |

## Featured Projects

| Project | Description | Links |
| --- | --- | --- |
| CERTIFY – Certificate Verification System | MERN system for universities to issue certificates and companies to verify them, with role-based dashboards. | [Live](https://certify-project-nu.vercel.app/) · [Code](https://github.com/muhamed-shahid/certify-project) |
| Job Tracker | MERN app to track job applications, with JWT authentication and status tracking. | [Live](https://job-tracker-q33anwyy8-muhamed-shahids-projects.vercel.app) · [Code](https://github.com/muhamed-shahid/job-tracker) |
| Personal Portfolio | This website. | [Live](https://personal-portfolio-red-one-79.vercel.app/) · [Code](https://github.com/muhamed-shahid/personal-portfolio) |

## Project Structure

```
├── public/                 # Static files served as-is (images, resume PDF, favicon)
├── src/
│   ├── assets/             # Bundled assets
│   ├── components/         # Page sections
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Skills.jsx
│   │   ├── Projects.jsx
│   │   ├── Education.jsx
│   │   ├── Contact.jsx
│   │   └── Footer.jsx
│   ├── App.jsx             # Assembles the sections
│   ├── main.jsx            # React entry point
│   └── index.css           # Tailwind directives and global styles
├── index.html
├── tailwind.config.js
├── postcss.config.js
├── eslint.config.js
└── vite.config.js
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20.19+ or 22.12+ (required by Vite 8)
- npm

### Installation

```bash
git clone https://github.com/muhamed-shahid/personal-portfolio.git
cd personal-portfolio
npm install
npm run dev
```

The development server prints a local URL (by default http://localhost:5173).

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with hot reload. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm run lint` | Run ESLint on the project. |

## Contact Form Setup (Web3Forms)

The contact form posts to the Web3Forms API. It needs a Web3Forms access key to deliver messages. The repository ships with a placeholder, so the form will show an error until you add your own key.

1. Go to https://web3forms.com/, enter the email address that should receive messages, and copy the access key they send you.
2. Open `src/components/Contact.jsx` and replace the placeholder:

   ```js
   formPayload.append("access_key", "YOUR_ACCESS_KEY_HERE");
   ```

3. Restart the dev server or rebuild, then send a test message.

Web3Forms access keys are meant for client-side use, so the key will be visible in the built site. It only allows sending messages to your inbox, but don't reuse it for anything else.

## Deployment

The live site is hosted on Vercel. Any static host that supports Vite works: the build command is `npm run build` and the output directory is `dist`.

## Author

**Muhamed Shahid P**

- GitHub: [@muhamed-shahid](https://github.com/muhamed-shahid)
- LinkedIn: [muhamed-shahid-p](https://www.linkedin.com/in/muhamed-shahid-p/)
- Email: [muhamedshahid7860@gmail.com](mailto:muhamedshahid7860@gmail.com)
