[← Back to profile](https://github.com/3bdomos2afa) · [Project repository](https://github.com/3bdomos2afa/FullStack-Tasks)

# SQL Server Coursework

An ER diagram, a relational schema and query exercises in T-SQL.

![Project cover featuring the company database ER diagram](../assets/work/case-sql-server.jpg)

## The brief

These database exercises move from an ER diagram to SQL Server tables, then use a separate sample store to practice queries.

## What the project includes

- **Company data model:** Departments, employees, projects and dependents appear in the relational schema.
- **Relationships and constraints:** A supervisor is a self-referencing employee relationship. Works_On resolves the many-to-many relationship between employees and projects; Dependents uses a composite key.
- **Store queries:** Exercises cover filtering, sorting, grouping, aggregates and HAVING on products, orders, customers and staff.

## A closer look at the implementation

**Why a junction table?** An employee can join multiple projects and a project can have multiple employees. Works_On models that relationship using both IDs as its key instead of storing lists inside a field. [Read the source](https://github.com/3bdomos2afa/FullStack-Tasks/blob/main/task2-3.sql).

## Languages and tools

| Technology | What it does here |
| :--- | :--- |
| T-SQL, SQL Server | Schema, keys, relationship constraints and query practice |

## Where to start in the code

- [ER diagram](https://github.com/3bdomos2afa/FullStack-Tasks/blob/main/task2-1)
- [Company schema](https://github.com/3bdomos2afa/FullStack-Tasks/blob/main/task2-3.sql)
- [Store queries](https://github.com/3bdomos2afa/FullStack-Tasks/blob/main/task3-1.sql)
- [Constraints exercise](https://github.com/3bdomos2afa/FullStack-Tasks/blob/main/task3-2.sql)

## Try or inspect it

Start with the [project setup and README](https://github.com/3bdomos2afa/FullStack-Tasks#readme).

> These scripts are separate exercises, not a deployment or migration. Review the USE statements and run against a disposable course database.

**بالعربي:** تمارين قواعد بيانات بتحوّل رسم العلاقات لجداول، مع استعلامات على بيانات تجريبية.

---

[Next: First Portfolio →](first-portfolio.md)
