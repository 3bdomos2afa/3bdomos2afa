[← Back to profile](https://github.com/3bdomos2afa) · [Project repository](https://github.com/3bdomos2afa/SU-student) · [Web preview](https://su-student-ivory.vercel.app/) · [V7 development branch](https://github.com/3bdomos2afa/SU-student/tree/V7)

# SU Student

Bilingual student tools, with a study planner at the center.

![Project cover featuring the web sign-in screen](../assets/work/case-su-student.jpg)

## The brief

Student portal information is useful at different times: during registration, when checking a result, and when planning the next semester. This independent app groups those tasks together in Arabic and English.

## What the project includes

- **Study plan:** The curriculum view groups courses and shows prerequisites, earned credits and what each course unlocks. The registration planner compares different credit loads.
- **GPA tools:** The tools screen brings together term and cumulative GPA calculations and target-GPA planning.
- **Mobile experience:** The app has light and dark themes, an optional device unlock, and a connectivity banner. Cached results can still be viewed offline; fetching fresh data requires a connection.

## A closer look at the implementation

**Why a separate planner?** The app keeps curriculum and prerequisite logic in data helpers so the course list and planner can use the same rules for completed credits and unlocked courses. [Read the source](https://github.com/3bdomos2afa/SU-student/blob/main/src/data/curriculum-helpers.ts).

## Languages and tools

| Technology | What it does here |
| :--- | :--- |
| TypeScript, Expo, React Native | Shared app and device UI |
| Expo Router | Tab, service and course routes |
| Expo SecureStore, AsyncStorage, NetInfo | Session storage, cached app data and connectivity signals |
| EAS Build | Internal Android APK build profile |

## Where to start in the code

- [Screens and routing](https://github.com/3bdomos2afa/SU-student/tree/main/src/app)
- [Curriculum data and helpers](https://github.com/3bdomos2afa/SU-student/tree/main/src/data)
- [App state](https://github.com/3bdomos2afa/SU-student/tree/main/src/context)
- [EAS profiles](https://github.com/3bdomos2afa/SU-student/blob/main/eas.json)

## Try or inspect it

Start with the [project setup and README](https://github.com/3bdomos2afa/SU-student#readme) or open the [web preview](https://su-student-ivory.vercel.app/).

> The linked preview is a web interface, not an official university service or a live sign-in verification. This study describes the default branch. V7 is linked separately because its build and setup differ.

**بالعربي:** تطبيق غير رسمي للطلاب بيجمع خدمات البوابة، الخطة الدراسية وحساب الـGPA، بواجهة عربي وإنجليزي.

---

[Next: Code Hub →](code-hub.md)
