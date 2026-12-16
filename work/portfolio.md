[← Back to profile](https://github.com/3bdomos2afa) · [Project repository](https://github.com/3bdomos2afa/3bdomos2afa.github.io) · [Live site](https://3bdomos2afa.github.io/)

# Personal Portfolio

A single scrolling site for my introduction, skills, selected projects and contact details.

## What runs on the live site

The published page uses **HTML, CSS and vanilla JavaScript**. Its sections, responsive styles and animation logic are in the root [`index.html`](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/index.html). Plain JavaScript handles the typed headline, scroll progress and canvas particle background. Vite builds the static output, and GitHub Actions deploys it to GitHub Pages.

| Layer | Technology | Where to look |
| :--- | :--- | :--- |
| Page structure | HTML | [Sections and project cards](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/index.html#L175) |
| Layout and motion | Inline CSS and JavaScript | [Styles and script](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/index.html) |
| Build and publishing | Vite, GitHub Actions, GitHub Pages | [Pages workflow](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/.github/workflows/pages.yml) |

## Separate React implementation

The repository also contains a [React and TypeScript implementation](https://github.com/3bdomos2afa/3bdomos2afa.github.io/blob/main/src/pages/Index.tsx) with Tailwind CSS, reusable components and Framer Motion. That code is not mounted by the published page. This is separate from the older [Next.js portfolio](first-portfolio.md).

## Try or inspect it

Open the [published site](https://3bdomos2afa.github.io/) or follow the [repository setup](https://github.com/3bdomos2afa/3bdomos2afa.github.io#readme).

**بالعربي:** الموقع المنشور معمول بـ HTML وCSS وJavaScript، وVite بيجهّز ملفات النشر على GitHub Pages. الريبو فيه كمان نسخة React وTypeScript، بس مش هي اللي بتشتغل على الموقع المنشور.

---

[Next: SQL Server Coursework →](sql-server.md)
