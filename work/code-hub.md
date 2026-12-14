[← Back to profile](https://github.com/3bdomos2afa) · [Project repository](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub)

# Code Hub

Find a challenge, practice in the browser, and keep learning.

![Project cover featuring the Code Hub home page](../assets/work/case-code-hub.jpg)

## The brief

A learning hub that puts practice, courses and reference material in one place. A learner can open a coding challenge, switch to the playground, and use the course and book sections without leaving the app.

## What the project includes

- **Learning paths:** Challenge and course routes organize lists, detail pages, and course lessons. Books and resources are available as separate sections.
- **Browser playground:** The playground is its own route, so practice is easy to find without starting in a course.
- **Accounts and content management:** The source has authentication, profiles, a leaderboard, and an admin area for managing content. Those routes are separate from the public learning pages.

## A closer look at the implementation

**Why give each activity a route?** Challenges, course lessons, book details and the playground are separate routes. The route map makes it easy to find the implementation for each area. [Read the source](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub/blob/main/src/App.tsx).

## Languages and tools

| Technology | What it does here |
| :--- | :--- |
| TypeScript, React, Vite | Front-end application and production build |
| React Router | Route map for courses, lessons, challenges and profiles |
| Tailwind CSS, shadcn/ui | Reusable interface components |
| Supabase, TanStack Query | Authentication and data access |

## Where to start in the code

- [Route map](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub/blob/main/src/App.tsx)
- [Page components](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub/tree/main/src/pages)
- [Supabase integration](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub/tree/main/src/integrations/supabase)
- [Build workflow](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub/blob/main/.github/workflows/build.yml)

## Try or inspect it

Start with the [project setup and README](https://github.com/3bdomos2afa/Code-Hub-Learn-Code-Challenge-Hub#readme).

> The screenshot is from the repository's local production preview. A successful front-end build doesn't establish that the Supabase backend, sign-in or deployed permissions are currently working.

**بالعربي:** منصة للتدريب على البرمجة فيها تحديات ودروس وكتب وبيئة تجربة كود من المتصفح.

---

[Next: Real Estate Website →](real-estate.md)
