[English](README.md) · **Português**

# Luiz Eduardo

**Engenheiro de Software Full-Stack** · Sorocaba, SP (Aberto a vagas remotas e internacionais)

Desenvolvendo aplicações web escaláveis, APIs REST resilientes e produtos full-stack modernos com TypeScript, Node.js, React e Java.

[LinkedIn](https://www.linkedin.com/in/luiz-eduardo01) · [Portfólio](https://portfolio-luiz-dev.vercel.app/) · [Email](mailto:luizeduardo252017@gmail.com)

---

## Sobre

Desenvolvedor Full-Stack com foco em arquitetura limpa, código manutenível e entrega de ponta a ponta. Experiência em toda a stack, da modelagem de banco de dados e serviços backend até interfaces web responsivas.

- **Foco atual:** Engenharia web full-stack, design de APIs e fluxos com IA
- **Explorando:** IA Generativa, System Design e arquiteturas Cloud-Native
- **Aberto a:** Oportunidades como Full-Stack / Pleno e colaborações técnicas
- **Idiomas:** Português (Nativo), Inglês (Avançado)

---

## Stack Técnica

### Experiência em Produção
- **Linguagens:** TypeScript, JavaScript, Java, Python
- **Frontend:** React, Next.js, Angular, HTML5, CSS3, Tailwind CSS
- **Backend & Bancos de Dados:** Node.js, Express, NestJS, Spring Boot, PostgreSQL, SQL Server, MongoDB, Redis
- **DevOps & Ferramentas:** Docker, Git, GitHub, GitHub Actions, Linux, Postman, Insomnia, VS Code, Figma

### Estudando / Aprofundando
- **Cloud & Orquestração:** Kubernetes, AWS, GCP
- **IA & Visão Computacional:** PyTorch, TensorFlow, OpenCV, OpenAI API
- **Tópicos de Engenharia:** Sistemas Distribuídos, System Design, Engenharia de LLMs

---

## Projetos em Destaque

### [portfolio_Luiz-Dev](https://github.com/LuizEduardo-Dev/portfolio_Luiz-Dev)
Portfólio pessoal apresentando projetos full-stack e arquitetura frontend.
- **Stack:** Next.js, React, TypeScript, Tailwind CSS
- **Destaques:**
  - Stage 3D persistente em Three.js puro com shaders GLSL próprios (3D Simplex Noise + Fresnel) controlado por GSAP + Lenis.
  - Evolução no Lighthouse de **49 para 96 em Performance** (96 Acessibilidade, 96 Best Practices, 91 SEO) removendo bloqueio de hidratação no SSR, aplicando code-splitting abaixo da dobra, adiando o boot do WebGL com `requestIdleCallback` e calibrando geometria/DPR.
  - Carregamento focado em mobile: o Three.js nem é baixado no celular nem com `prefers-reduced-motion` ativo, evitando travamentos no 4G.
  - Páginas de case study em SSG (`/projects/[slug]`) com OpenGraph dinâmico e View Transitions.
    
### [Sonin Links](https://github.com/LuizEduardo-Dev/achadosdosonin) 
<!-- Adicione o link de produção ou repositório quando estiver pronto -->
Plataforma de curadoria de ofertas afiliadas projetada para navegação rápida e uso mobile-first.
- **Stack:** Next.js, TypeScript, Tailwind CSS, Supabase
- **Destaques:**
  - **Zero backend separado e zero `service_role`:** lógica de servidor em Server Actions no Next.js e permissão validada no próprio PostgreSQL via RLS (`app_metadata.role = 'admin'`).
  - **Pipeline de imagem no navegador:** o browser redimensiona para um canvas 800×800 e comprime para WebP (abaixo de 150 KB) antes do upload direto pro Supabase Storage, evitando limites de serverless.
  - **Saída de navegador embutido (`/grupo`):** rota ponte que intercepta o browser interno do Instagram/TikTok e força a abertura no Chrome via `intent:` no Android (com instrução rápida no iOS) para links do WhatsApp não quebrarem.
  - **Cache de borda e PWA:** cache curto (`s-maxage=30`) absorvendo picos de tráfego enquanto novas ofertas entram no ar em menos de 1 minuto; Service Worker (`sw.js`) cacheando assets estáticos e ignorando `/admin` e `/grupo`.
