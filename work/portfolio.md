[← Back to profile](https://github.com/3bdomos2afa) · [Project repository](https://github.com/3bdomos2afa/3bdomos2afa.github.io) · [Live site](https://3bdomos2afa.github.io/)

# Personal Portfolio

A single-page showcase with motion and a GitHub Pages pipeline.

![Project cover featuring the current portfolio landing screen](../assets/work/case-portfolio.jpg)

## The brief

The current portfolio brings an introduction, skills, projects and contact into one scrolling page. The design uses a dark backdrop with blue-purple light effects and animation.

## What the project includes

- **Page composition:** The page stitches together the hero, about, skills, projects and contact sections.
- **Motion as a separate layer:** The loading screen, cursor, particles, glowing backgrounds and transitions live in separate components rather than a single page file.
- **Deployment:** The GitHub Actions workflow builds the Vite app and deploys its output to GitHub Pages.

## A closer look at the implementation

**Why isolate visual effects?** The page composes its sections and effects as components. Project content can be changed without reworking the loading screen, cursor or background. [Read the source](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/src/pages/Index.tsx).

## Languages and tools

| Technology | What it does here |
| :--- | :--- |
| TypeScript, React, Vite | Page components and production build |
| Tailwind CSS, shadcn/ui | Styles and reusable UI |
| Framer Motion | Transitions and animations |
| Vitest, GitHub Actions | Tests and deployment |

## Where to start in the code

- [Page composition](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/src/pages/Index.tsx)
- [Reusable sections](https://github.com/3bdomos2afa/3bdomos2afa.github.io/tree/main/src/components)
- [Pages deployment](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/.github/workflows/pages.yml)
- [Test config](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/vitest.config.ts)

## Try or inspect it

Start with the [project setup and README](https://github.com/3bdomos2afa/3bdomos2afa.github.io#readme) or open the [live site](https://3bdomos2afa.github.io/).

> This is the current public site. The earlier Next.js portfolio is a separate project.

**بالعربي:** موقعي الشخصي الحالي؛ بيعرض المشاريع والمهارات وبيتحدّث عبر GitHub Pages.

---

[Next: SQL Server Coursework →](sql-server.md)
