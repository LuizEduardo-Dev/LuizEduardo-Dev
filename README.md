**English** · [Português](README.pt-br.md)

# Luiz Eduardo

**Full-Stack Software Engineer** · Sorocaba, Brazil (Open to Remote & Global Roles)

Building scalable web applications, resilient REST APIs, and modern full-stack products with TypeScript, Node.js, React, and Java.

[LinkedIn](https://www.linkedin.com/in/luiz-eduardo01) · [Portfolio](https://portfolio-luiz-dev.vercel.app/) · [Email](mailto:luizeduardo252017@gmail.com)

---

## About

Full-Stack Developer focused on clean architecture, maintainable code, and end-to-end product delivery. Experienced across the stack from database design and backend services to responsive web interfaces.

- **Current focus:** Full-stack web engineering, API design, and AI-powered application workflows
- **Exploring:** Generative AI, System Design, and Cloud-Native architectures
- **Open to:** Mid-level / Full-Stack engineering opportunities and technical collaborations
- **Languages:** Portuguese (Native), English (Advanced)

---

## Technical Stack

### Production Experience
- **Languages:** TypeScript, JavaScript, Java, Python
- **Frontend:** React, Next.js, Angular, HTML5, CSS3, Tailwind CSS
- **Backend & Databases:** Node.js, Express, NestJS, Spring Boot, PostgreSQL, SQL Server, MongoDB, Redis
- **DevOps & Tooling:** Docker, Git, GitHub, GitHub Actions, Linux, Postman, Insomnia, VS Code, Figma

### Currently Studying / Expanding
- **Cloud & Orchestration:** Kubernetes, AWS, GCP
- **AI & Computer Vision:** PyTorch, TensorFlow, OpenCV, OpenAI API
- **Engineering Topics:** Distributed Systems, System Design, LLM Engineering

---

## Featured Projects

### [portfolio_Luiz-Dev](https://github.com/LuizEduardo-Dev/portfolio_Luiz-Dev)
Personal portfolio showcasing full-stack projects and frontend architecture.
- **Stack:** Next.js, React, TypeScript, Tailwind CSS
- **Highlights:**
  - Persistent 3D stage using pure Three.js and custom GLSL shaders (3D Simplex Noise + Fresnel) choreographed via GSAP + Lenis.
  - Raised Lighthouse Performance from **49 to 96** (96 Accessibility, 96 Best Practices, 91 SEO) by removing an SSR hydration blocker, code-splitting below-the-fold sections, deferring WebGL boot with `requestIdleCallback`, and calibrating geometry/DPR.
  - Mobile-first loading: WebGL/Three.js is completely skipped on mobile devices and when `prefers-reduced-motion` is enabled to protect 4G performance.
  - Static case study pages (`/projects/[slug]`) with dynamic OpenGraph images and View Transitions.

### [Sonin Links](https://github.com/LuizEduardo-Dev/achadosdosonin) 

Affiliate deal curation platform designed for fast browsing and mobile-first usage.
- **Stack:** Next.js, TypeScript, Tailwind CSS, Supabase
- **Highlights:**
  - **No separate backend & zero `service_role`:** Server logic runs on Next.js Server Actions while PostgreSQL enforces admin authorization directly via Row-Level Security (`app_metadata.role = 'admin'`).
  - **Client-side image pipeline:** Browser resizes images onto an 800×800 canvas and compresses them to WebP (under 150 KB) before uploading directly to Supabase Storage, avoiding serverless payload limits.
  - **In-app browser escape (`/grupo`):** Bridge route that intercepts Instagram/TikTok embedded browsers and triggers Android `intent:` redirection to Chrome (with quick guidance on iOS) so WhatsApp links don't break.
  - **Edge caching & PWA:** Short `s-maxage=30` edge caching absorbs traffic spikes while publishing new offers in under a minute; custom Service Worker (`sw.js`) caches static assets while bypassing `/admin` and `/grupo`.
