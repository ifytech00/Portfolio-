// Portfolio Website — Full project (React + Vite + Tailwind) // ------------------------------------------------------------- // This single document contains a full, ready-to-run portfolio project: // - UI/UX guide (colors, typography, wireframes) // - Project file tree + code snippets you can paste into files // - Setup & deployment instructions (Vercel / Netlify / GitHub Pages) // // HOW TO USE: // 1. Create a new Vite React project (instructions in README below). // 2. Copy the files below into the corresponding files in your project. // 3. Run npm run dev to preview locally. // // ----------------------------- // UI / UX DESIGN NOTES // ----------------------------- // Purpose: Clean single-page portfolio with clear sections and strong emphasis on projects. // Layout: Hero (center) > About (split) > Projects (cards grid) > Contact (form) > Footer // Interactions: Smooth scrolling, hover lift on project cards, clear CTA buttons. // Accessibility: semantic HTML, form labels, keyboard-focusable elements.

// Color palette // - Primary: #0f172a (deep navy) // - Accent:  #06b6d4 (teal/cyan) // - Muted:   #64748b (slate gray) // - Surface: #f8fafc (very light)

// Typography // - Headline: Inter (600/700) // - Body: Inter (400) // Use Google Font: Inter

// Wireframe (vertical stacking): // [Navbar] // [Hero] // [About] // [Projects grid] // [Contact / Footer]

// ----------------------------- // FILE: package.json (important scripts) // ----------------------------- /* { "name": "my-portfolio", "version": "0.0.0", "private": true, "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview" }, "dependencies": { "react": "^18.2.0", "react-dom": "^18.2.0" }, "devDependencies": { "@tailwindcss/forms": "^0.5.3", "autoprefixer": "^10.4.14", "postcss": "^8.4.21", "tailwindcss": "^3.4.2", "vite": "^5.0.0" } } */

// ----------------------------- // FILE: index.html // ----------------------------- /* <!doctype html>

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Your Name — Portfolio</title>
    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
*/// ----------------------------- // FILE: tailwind.config.cjs // ----------------------------- /* module.exports = { content: ["./index.html", "./src/**/*.{js,jsx,ts,tsx}"], theme: { extend: { colors: { primary: '#0f172a', accent: '#06b6d4', muted: '#64748b', surface: '#f8fafc' }, fontFamily: { sans: ['Inter', 'ui-sans-serif', 'system-ui'] } } }, plugins: [require('@tailwindcss/forms')] } */

// ----------------------------- // FILE: postcss.config.cjs // ----------------------------- /* module.exports = { plugins: { tailwindcss: {}, autoprefixer: {}, }, } */

// ----------------------------- // FILE: src/main.jsx // ----------------------------- import React from 'react' import { createRoot } from 'react-dom/client' import App from './App' import './index.css'

createRoot(document.getElementById('root')).render( <React.StrictMode> <App /> </React.StrictMode> )

// ----------------------------- // FILE: src/index.css // ----------------------------- /* Tailwind base + custom globals / / paste this into src/index.css / / @tailwind base; @tailwind components; @tailwind utilities;

html, body, #root { height: 100%; }

body { @apply bg-surface text-primary font-sans; /* uses tailwind extension */ }

a:focus, button:focus, input:focus, textarea:focus { @apply outline-none ring-2 ring-accent ring-offset-2; } */

// ----------------------------- // FILE: src/App.jsx // ----------------------------- import React from 'react'

// Sample data — replace with your real projects and links const PROJECTS = [ { id: 1, title: 'Project Atlas', description: 'A data-visualization dashboard showing city metrics and trends.', tags: ['React', 'D3', 'API'], image: 'https://source.unsplash.com/collection/190727/800x600', live: '#', repo: '#' }, { id: 2, title: 'Brand Site', description: 'Marketing website with CMS integration and performance optimizations.', tags: ['Next.js', 'SEO', 'Vercel'], image: 'https://source.unsplash.com/collection/190727/801x600', live: '#', repo: '#' }, { id: 3, title: 'Mobile App UI', description: 'Cross-platform prototype for order management and notifications.', tags: ['Figma', 'React Native'], image: 'https://source.unsplash.com/collection/190727/802x600', live: '#', repo: '#' } ]

export default function App() { return ( <div className="min-h-screen"> <Navbar /> <main className="max-w-5xl mx-auto px-6 py-16"> <Hero /> <About /> <Projects /> <Contact /> </main> <Footer /> </div> ) }

function Navbar() { return ( <header className="fixed w-full z-30 bg-white/60 backdrop-blur-md"> <div className="max-w-5xl mx-auto px-6 py-4 flex items-center justify-between"> <a href="#" className="font-bold text-lg">Your Name</a> <nav className="hidden md:flex gap-6 text-sm text-muted"> <a href="#about" className="hover:text-accent">About</a> <a href="#projects" className="hover:text-accent">Projects</a> <a href="#contact" className="hover:text-accent">Contact</a> </nav> <div className="md:hidden">{/* mobile menu placeholder */}</div> </div> </header> ) }

function Hero() { return ( <section className="pt-24 pb-16"> <div className="text-center"> <h1 className="text-4xl md:text-5xl font-extrabold mb-4">Hi — I’m Your Name</h1> <p className="text-muted max-w-2xl mx-auto mb-6">I build clean, usable interfaces and delightful product experiences. I’m a frontend developer who loves design and performance.</p> <div className="flex items-center justify-center gap-4"> <a href="#projects" className="px-6 py-3 rounded-full bg-accent text-white font-medium hover:opacity-90">View Projects</a> <a href="#contact" className="px-6 py-3 rounded-full border border-muted text-muted hover:text-accent">Contact Me</a> </div> </div> </section> ) }

function About() { return ( <section id="about" className="py-12"> <div className="grid md:grid-cols-3 gap-8 items-center"> <div className="md:col-span-1"> <img src="https://source.unsplash.com/collection/888146/600x600" alt="avatar" className="rounded-2xl shadow-lg w-full object-cover" /> </div> <div className="md:col-span-2"> <h2 className="text-2xl font-semibold mb-3">About Me</h2> <p className="text-muted mb-4">I’m a product-minded developer with experience building responsive web apps. I love turning complex problems into simple, intuitive experiences. When I’m not coding I enjoy photography and design exploration.</p>

<h3 className="font-medium mb-2">Skills</h3>
      <div className="flex flex-wrap gap-2 mb-4">
        {['React', 'JavaScript', 'TypeScript', 'Tailwind', 'Accessibility'].map(skill => (
          <span key={skill} className="px-3 py-1 bg-white border rounded-full text-sm">{skill}</span>
        ))}
      </div>

      <div className="flex gap-3">
        <a href="/resume.pdf" className="px-4 py-2 border rounded hover:bg-accent hover:text-white">Download Resume</a>
        <a href="#projects" className="px-4 py-2 rounded bg-accent text-white">See Work</a>
      </div>
    </div>
  </div>
</section>

) }

function Projects() { return ( <section id="projects" className="py-12"> <h2 className="text-2xl font-semibold mb-6">Selected Projects</h2> <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"> {PROJECTS.map(p => ( <article key={p.id} className="group bg-white rounded-2xl shadow hover:shadow-lg transform hover:-translate-y-1 transition p-4"> <div className="rounded-lg overflow-hidden mb-3"> <img src={p.image} alt={p.title} className="w-full h-40 object-cover" /> </div> <h3 className="font-semibold mb-1">{p.title}</h3> <p className="text-sm text-muted mb-3">{p.description}</p> <div className="flex flex-wrap gap-2 mb-4"> {p.tags.map(t => <span key={t} className="text-xs px-2 py-1 border rounded">{t}</span>)} </div> <div className="flex gap-2"> <a href={p.live} className="text-sm px-3 py-2 border rounded hover:bg-accent hover:text-white">Live</a> <a href={p.repo} className="text-sm px-3 py-2 border rounded">Code</a> </div> </article> ))} </div> </section> ) }

function Contact() { return ( <section id="contact" className="py-12"> <h2 className="text-2xl font-semibold mb-4">Contact</h2> <p className="text-muted mb-6">Want to work together or just want to say hi? Fill the form or email me directly.</p>

<div className="max-w-2xl">
    {/* Simple form using Formspree (replace action with your Formspree endpoint) */}
    <form action="https://formspree.io/f/{your-id}" method="POST" className="grid gap-3">
      <label className="flex flex-col">
        <span className="text-sm mb-1">Name</span>
        <input name="name" required className="px-3 py-2 border rounded" />
      </label>
      <label className="flex flex-col">
        <span className="text-sm mb-1">Email</span>
        <input type="email" name="email" required className="px-3 py-2 border rounded" />
      </label>
      <label className="flex flex-col">
        <span className="text-sm mb-1">Message</span>
        <textarea name="message" rows="5" required className="px-3 py-2 border rounded"></textarea>
      </label>
      <div>
        <button type="submit" className="px-5 py-2 rounded bg-accent text-white">Send Message</button>
      </div>
    </form>

    <p className="text-sm text-muted mt-4">Or email: <a className="text-accent" href="mailto:you@example.com">you@example.com</a></p>
  </div>
</section>

) }

function Footer() { return ( <footer className="border-t mt-12 py-6 bg-white/60"> <div className="max-w-5xl mx-auto px-6 text-sm text-muted flex justify-between items-center"> <div>© {new Date().getFullYear()} Your Name</div> <div className="flex gap-4"> <a href="#" aria-label="Twitter">Twitter</a> <a href="#" aria-label="GitHub">GitHub</a> <a href="#" aria-label="LinkedIn">LinkedIn</a> </div> </div> </footer> ) }

// ----------------------------- // README: Setup & Deployment // ----------------------------- /*

Quick setup (Vite + React + Tailwind)

1. Create project with Vite:

npm create vite@latest my-portfolio --template react cd my-portfolio


2. Install dependencies:

npm install npm install -D tailwindcss postcss autoprefixer @tailwindcss/forms npx tailwindcss init -p


3. Replace generated files with the files from this document:

index.html

tailwind.config.cjs

postcss.config.cjs

src/main.jsx

src/index.css

src/App.jsx



4. Start dev server:

npm run dev


5. Build for production:

npm run build npm run preview



Deploying

Vercel (recommended)

1. Push repo to GitHub


2. Go to vercel.com -> New Project -> Import from GitHub -> select the repo


3. Build command: npm run build, Output directory: dist (Vite will set up automatically)



Netlify

1. Push to GitHub


2. Connect repo on netlify.com -> New site from Git -> build command: npm run build -> publish: dist



GitHub Pages (simple)

1. Use a static build and push dist/ to gh-pages branch (use gh-pages package).



Form handling

Use Formspree (https://formspree.io) or Netlify Forms. Replace the form action in contact with your endpoint.


Customization checklist

Replace "Your Name" with your name

Replace hero description and avatar image

Update PROJECTS array with your real projects, images, links

Add resume.pdf to public/ or root

Replace contact email and/or Formspree endpoint

Update colors in tailwind.config.cjs if desired


*/

// ----------------------------- // END OF DOCUMENT // -----------------------------

