# Student Management with Hibernate

A Hibernate/JPA student-and-course management project: JPA entities for
students, courses, instructors and reviews, plus the Per Scholas Hibernate
Skills-Based Assessment (SBA) queries — list students, list courses, register
a student to a course, get a student's courses, get a student by ID — backed
by MySQL.

## Origin — please read first

This is **coursework**, assembled from Ranae's Per Scholas Hibernate SBA and
related Hibernate demo exercises. It is **not** a production application and
**not** the Loyalty To Locs capstone — it is the student-management work she
did during training, kept here so it can be seen in one place instead of
buried inside a mixed repository.

**Ranae's own part:** she completed the SBA query programs (SbaQ1–SbaQ5),
ran them against her own local MySQL database, and demonstrated the code in
her capstone video (Slide 8: Eclipse code scrolling with a Hibernate console
query). The student/course data she worked with was her own local data.

**Tutorial / course foundations:** the entity model and demo structure
follow the standard Hibernate course pattern (`com.mycapstone.hibernate.demo`,
`@Entity` classes with `@ManyToMany` / `@OneToMany` mappings, `SessionFactory`
via `hibernate.cfg.xml`). The SBA itself is a Per Scholas assessment. Keep
the credit with the material — see "Coursework origins" below.

## What it does

- `SbaQ1_GetAllStudents1` / `SbaQ1_GetAllStudents2_dao` — list all students
- `SbaQ2_GetAllCourses` — list all courses
- `SbaQ3_registerStudentToCourse` — creates a new course and a new student
  each run, then links them (it does not enrol an existing student)
- `SbaQ4_getStudentCourses` — list the courses one student is taking
- `SbaQ5_getStudentID` — same program as SbaQ4: loads hardcoded student id 1
  and lists its courses; there is no separate get-by-ID logic
- `Impl_16` / `Impl_17` / `Impl_18` / `Impl_20` — create a course and add
  many students, add more courses to a student, get many courses for a
  student, get all students via a DAO
- `oneToManyReview/` — one-course-and-many-reviews demos (`Impl_14/15/16`:
  create, get, and cascade-delete a course with its reviews)
- Entities: `Student` (`@ManyToMany` to `Course` via join table
  `course_student`), `Course`, `Instructor`, `InstructorDetail`, `Review`

## Tech

- Java, Hibernate ORM 5.3.21 / JPA 2.2, MySQL Connector/J 8.0.27
  (SBA `lib/`) and 8.0.19 (`ex_05` `lib/`)
- MySQL databases: `java-hibernate-sba` (the SBA) and `hb-05-many-to-many`
  (the `ex_05` duplicate project)
- No build file ships with this project — there is no `pom.xml` or
  `build.gradle` in the materials reviewed. Dependencies were the JARs in
  the original `lib/` folders (listed in `SOURCE-PATHS.md`, not committed
  here — see "What was left out").

## Project layout

| Path | What it is |
| --- | --- |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/` | SBA query programs `SbaQ1`–`SbaQ5`, `Impl_16/17/18/20` |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/` | JPA entities `Student`, `Course`, `Instructor`, `InstructorDetail`, `Review` |
| `java-hibernate-sba/src/com/capstone/hiberante/demo/entity/Student.java` | A second `Student` entity copy, kept as found (note the `hiberante` typo in its package name — that is how it was in the original) |
| `java-hibernate-sba/src/hibernate.cfg.xml` | Hibernate config — database URL, dialect, credentials (**password redacted**, see below); original lived in `bin/` |
| `java-hibernate-sba/src/hibernate.cfg.xml.example` | Same file, kept as the template for your own credentials |
| `ex_05_many_to_many_oneCourse/src/` | Near-duplicate of the same material as a second exercise project (`Impl_17ManyToMany`, `TestJdbc`, its own `hibernate.cfg.xml` for `hb-05-many-to-many`) |
| `oneToManyReview/` | One-to-many review exercises from `oneToManyReview.7z` (entities + `Impl_14/15/16`) |
| `flat-copies/` | Variants found loose at the repository root: `Student3.java` (a different entity variant), `SbaQ3_registerStudentToCourse_jpa_dao.java` (same program, `package jpa.dao`), `Student_MyArrayofObjects.java` (a basic POJO exercise — **not** the JPA entity) |

## Setup

1. Install **Java 8** and **MySQL**. (MySQL for this project lives on
   Ranae's Vegas laptop only; it is not installed on the machine used to
   organize this repository.)
2. Create the schema and user in MySQL:
   - Database `java-hibernate-sba` (and `hb-05-many-to-many` for the
     `ex_05` copy). No SQL creation script ships with this project in the
     materials reviewed — how the tables were created is not found in the
     materials reviewed (the config has no `hbm2ddl.auto`). Prefer a
     `mysqldump --no-data` export from the Las Vegas laptop; writing table
     definitions from the entity classes would be labeled NEW IMPLEMENTATION.
   - Create a MySQL user of your own and set its password in
     `java-hibernate-sba/src/hibernate.cfg.xml`. The committed file ships
     with a placeholder password. **Do not reuse the tutorial default
     password** that was in the original file.
3. Put the Hibernate + MySQL JARs on the classpath. The original `lib/`
   folders held 19 JARs each (Hibernate Core 5.3.21, JPA API, MySQL
   Connector/J, dom4j, javassist, and the rest — full list in
   `SOURCE-PATHS.md`). They are not committed here; take them from the
   original repository or a Maven setup of your own.
4. Compile the sources and run a query program, e.g. `SbaQ1_GetAllStudents1`.

> **MySQL lockout note (Ranae's report, Dec 5, 2026):** Ranae says she is
> locked out of the `java-hibernate-sba` schema on the Vegas laptop — she
> could not find the code to get into the schema, which is why this project
> was never loaded up / pushed in full. The login details for the SBA live
> in `hibernate.cfg.xml` (database URL, username, password). The MySQL
> **root** password she set when installing MySQL on that laptop is **not**
> in this repository and is not recorded anywhere in the materials
> reviewed. If the root password is lost, MySQL on that machine will need
> a password reset (or a fresh install with a new root password) — the
> tutorial database user alone cannot recreate the schema.

## Working vs. planned

**Working (demonstrated):** the SBA query programs and entity mappings, as
shown running in the capstone video (Eclipse + Hibernate console output).
The code was run locally by Ranae against her own MySQL during the course.

**Not present / planned only:** there is no build file, no tests, no web
layer, and no seed SQL in the materials reviewed. The database schema,
the local data, and the MySQL server itself are not in this repository.
Adding a build file, tests, or a service layer would be new work.

## Known limitations

- No `pom.xml` / `build.gradle`; dependencies are loose JARs (not committed).
- Compiled `.class` files from the original `bin/` folders were dropped
  (they are build output, not source).
- The `ex_05` folder is a near-duplicate of the SBA material — kept because
  it was a separate exercise in the original, not merged, so nothing is
  silently lost.
- The `flat-copies/` files are variants found loose at the repository root;
  the structured `java-hibernate-sba/src/` copies are the canonical ones.
  The flat `SbaQ3` differs from the SBA copy only in its `package` line.
  Fixed December 6, 2026: that package line was missing its semicolon and
  would not compile; the semicolon was added.
- No automated tests ship with this project.

## Credentials redacted

The password value was removed from these files (names/lines only — no
values are reproduced anywhere in this repository):

- `java-hibernate-sba/src/hibernate.cfg.xml` — `connection.password`
  property → placeholder `YOUR_MYSQL_PASSWORD` (no angle brackets, so the
  XML parses). Rotate the live
  database user's password; do not reuse the tutorial default.
- `ex_05_many_to_many_oneCourse/src/hibernate.cfg.xml` —
  `connection.password` → placeholder.
- `ex_05_many_to_many_oneCourse/src/com/mycapstone/jdbc/TestJdbc.java` —
  the `pass` string → placeholder.

## Privacy note — third-party emails swapped, December 6, 2026

The SBA programs originally contained real-looking third-party email
addresses (one Gmail address in 3 files, another Gmail address in 1 file).
Those were swapped in this staging copy for sample addresses on the
`example.com` domain. The names were swapped too, December 6, 2026: the
two classmate records are now the sample records "Alex Sample"
(`alex.sample@example.com`) and "Jordan Sample"
(`jordan.sample@example.com`). The original names and addresses are not
reproduced anywhere in this repository. No other code was changed for
this swap.

## Source

Organized from the backup of `Loyaltytolocs/LoyaltyToLocs` — the nested SBA
project on branch `Loylaty-To-Locs-Ecommerce-Project` (PR #2, open/unmerged),
the flat copies on the default branch `Loyaltytolocs-patch-1`, and
`oneToManyReview.7z` from the repository root. See `SOURCE-PATHS.md` for
the file-by-file source mapping, the JARs that were left out, and the
history note. No original Git history was carried into this staging copy
(the files were extracted file-by-file from the backup); the full original
history is preserved in the backup mirror.
