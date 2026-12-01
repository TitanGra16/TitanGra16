<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/TitanGra16/TitanGra16/Main/profile/header-compact.svg">
  <img src="./profile/header.svg" width="100%" alt="Giuseppe Maglione — Backend development and relational databases">
</picture>

I'm a **Computer Science student at the University of L'Aquila**, interested in backend development and relational databases. I like working on the rules behind an application: how a payment is recorded, and how a database keeps an order's history accurate over time.

**Open to internships and junior software development roles** in L'Aquila or remotely.

[Portfolio](https://titangra16.github.io/) · [LinkedIn](https://www.linkedin.com/in/giuseppe-maglione-cs)

## Tech

- **Languages:** PHP, Java, JavaScript, SQL
- **Data and testing:** MySQL, relational modelling (ER diagrams), PHPUnit
- **Practices:** Agile team projects, Git and GitHub

## Selected projects
### [HAR Privacy Check](https://github.com/TitanGra16/har-privacy-check) · Application security

I built a TypeScript CLI and a reusable GitHub Action to detect sensitive fields
in HTTP recordings used by Playwright tests. The local Git hook checks the
staged version of each fixture, and regression tests verify that detected
values stay out of the report.

[See a failing check and its fix](https://github.com/TitanGra16/har-privacy-check-demo/pull/1)

### [FitSlot](https://github.com/TitanGra16/Progetto_Agile) · Sports centre management
`PHP` `MySQL` `JavaScript` `PHPUnit` `GitHub Actions` · University Agile team project (in progress)

A web application for managing a sports centre, built by a four-member Agile team. I worked on the initial project architecture, member registration with duplicate checks, protected storage of medical certificates, the membership catalogue, payment recording, the interface restyling and the CI pipeline. My PHPUnit tests cover business rules such as rejecting a second payment for the same membership. Membership purchases and renewals are currently in review.

[Payment service](https://github.com/TitanGra16/Progetto_Agile/blob/Main/src/Service/PagamentoService.php) · [Duplicate-payment test](https://github.com/TitanGra16/Progetto_Agile/blob/Main/tests/Integration/PagamentoServiceIntegrationTest.php) · [My pull requests](https://github.com/TitanGra16/Progetto_Agile/pulls?q=is%3Apr+author%3ATitanGra16)

### [Delivery Database](https://github.com/TitanGra16/delivery-database-project) · Relational design
`MySQL` `ER modelling` · University team project

How do you keep a restaurant's past orders accurate when menu prices change? Our team stored the price charged on each order line. I worked on the ER model, the MySQL schema and the queries for order totals and preparation times.

[Entity–relationship diagrams](https://github.com/TitanGra16/delivery-database-project#diagrammi) · [SQL schema](https://github.com/TitanGra16/delivery-database-project/blob/Main/sql/01_schema/create_tables.sql)

### [Simplex Tutor](https://github.com/TitanGra16/simplex-tutor) · Operations research
`JavaScript` · Live demo

After solving linear programs by hand in class, I built a JavaScript tool that shows each pivot using exact fractions. With two variables, you can follow the same steps on a graph.

[Try Simplex Tutor](https://titangra16.github.io/simplex-tutor/)

## Other coursework and practice

- [Thompson construction](https://github.com/TitanGra16/NFA_Thompson) — Turn a regular expression into an ε-NFA and inspect each step.
- [Tic-Tac-Toe in Java](https://github.com/TitanGra16/Tic-Tac-Toe-Java) — A console game and a Swing interface that share the same game rules.
