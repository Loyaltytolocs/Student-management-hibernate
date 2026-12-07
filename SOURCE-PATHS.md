# SOURCE-PATHS.md — student-management-hibernate

Where every file in this repository came from, so the organized copy can be
checked against the original material. Original repository:
`Loyaltytolocs/LoyaltyToLocs`. Backup mirror:
`~/workspace/github-organization/backup/LoyaltyToLocs.git`.

## Sources

- **A. Nested SBA project** — branch `Loylaty-To-Locs-Ecommerce-Project`
  (PR #2, open/unmerged, HEAD `c593366`), path
  `SBA (2) (1)/SBA/java-hibernate-sba/`.
- **B. `ex_05` duplicate project** — same branch, path
  `ex_05_many_to_many_oneCourse/`.
- **C. Flat copies** — default branch `Loyaltytolocs-patch-1` (HEAD
  `0307552`), repository root.
- **D. `oneToManyReview.7z`** — repository root, default branch; backup copy
  in `~/workspace/github-organization/backup/archives/oneToManyReview.7z`
  (SHA-256 `ca7910517826…` — see `BACKUP-MANIFEST.md`).

## File mapping (repo path → source)

| Repo path | Source |
| --- | --- |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ1_GetAllStudents1.java` | A: `.../src/com/mycapstone/hibernate/demo/SbaQ1_GetAllStudents1.java` |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ1_GetAllStudents2_dao.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ2_GetAllCourses.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ3_registerStudentToCourse.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ4_getStudentCourses.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/SbaQ5_getStudentID.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/Impl_16_CreateOneCourse_And_Add_ManyStudents.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/Impl_17_Add_MoreCourses_To_MaryStudent.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/Impl_18_GetManyCourses_For_Mary.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/Impl_20_GetAllStudentsDao.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/Student.java` | A: `.../src/com/mycapstone/hibernate/demo/entity/Student.java` |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/Course.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/Instructor.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/InstructorDetail.java` | A: same folder |
| `java-hibernate-sba/src/com/mycapstone/hibernate/demo/entity/Review.java` | A: same folder |
| `java-hibernate-sba/src/com/capstone/hiberante/demo/entity/Student.java` | A: `.../src/com/capstone/hiberante/demo/entity/Student.java` (package typo as found) |
| `java-hibernate-sba/src/hibernate.cfg.xml` | A: `.../bin/hibernate.cfg.xml` — **password redacted** (see below). Moved from `bin/` to `src/` so it sits with the sources; the original location is recorded here. |
| `java-hibernate-sba/src/hibernate.cfg.xml.example` | Added during organization (copy of the redacted config) |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/Impl_16_CreateOneCourse_And_Add_ManyStudents.java` | B: `.../src/com/mycapstone/hibernate/demo/Impl_16_CreateOneCourse_And_Add_ManyStudents.java` |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/Impl_17ManyToMany.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/entity/Course.java` | B: `.../src/com/mycapstone/hibernate/demo/entity/` |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/entity/Instructor.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/entity/InstructorDetail.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/entity/Review.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/hibernate/demo/entity/Student.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/com/mycapstone/jdbc/TestJdbc.java` | B: `.../src/com/mycapstone/jdbc/TestJdbc.java` — **password redacted** |
| `ex_05_many_to_many_oneCourse/src/hibernate.cfg.xml` | B: `.../src/hibernate.cfg.xml` — **password redacted** |
| `ex_05_many_to_many_oneCourse/src/hibernate.cfg.xml.example` | Added during organization |
| `ex_05_many_to_many_oneCourse/src/jpa/dao/SbaQ1_GetAllStudents1.java` | B: `.../src/jpa/dao/SbaQ1_GetAllStudents1.java` |
| `ex_05_many_to_many_oneCourse/src/jpa/dao/SbaQ2_GetAllCourses.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/jpa/dao/SbaQ3_registerStudentToCourse.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/jpa/dao/SbaQ4_getStudentCourses.java` | B: same folder |
| `ex_05_many_to_many_oneCourse/src/jpa/dao/SbaQ5_getStudentID.java` | B: same folder |
| `oneToManyReview/demo/Impl_14_Create_OneCourse_And_Many_Reviews.java` | D: `oneToManyReview/demo/Impl_14_Create_OneCourse_And_Many_Reviews.java` |
| `oneToManyReview/demo/Impl_15_Get_OneCourse_And_Associated_Many_Reviews.java` | D: same folder |
| `oneToManyReview/demo/Impl_16_Delete_OneCourse_And_Also_Delete_AllAssociated_Reviews_Cascade_All.java` | D: same folder |
| `oneToManyReview/entity/Course.java` | D: `oneToManyReview/entity/Course.java` |
| `oneToManyReview/entity/Instructor.java` | D: same folder |
| `oneToManyReview/entity/InstructorDetail.java` | D: same folder |
| `oneToManyReview/entity/Review.java` | D: same folder |
| `oneToManyReview/entity/Student.java` | D: same folder |
| `flat-copies/Student3.java` | C: root `Student3.java` — JPA entity variant (differs from the SBA `Student.java`) |
| `flat-copies/SbaQ3_registerStudentToCourse_jpa_dao.java` | C: root `SbaQ3_registerStudentToCourse.java` — same program as the SBA copy except its `package` line reads `jpa.dao` |
| `flat-copies/Student_MyArrayofObjects.java` | C: root `Student.java` — basic POJO exercise, `package MyArrayofObjects`; **not** the JPA entity |
| `README.md` | Added during organization |
| `.gitignore` | Added during organization |
| `SOURCE-PATHS.md` | This file |

## Duplicates deliberately not copied twice

- Flat root copies `SbaQ1_GetAllStudents1`, `SbaQ2_GetAllCourses`,
  `SbaQ4_getStudentCourses`, `SbaQ5_getStudentID`, `Review.java` are
  byte-identical to the SBA `src/` copies (SHA-256 compared) and were not
  copied again. Flat `Student2.java` is byte-identical to the SBA entity
  `Student.java`; flat `Review2.java` is byte-identical to the SBA entity
  `Review.java`. Flat `StudentImpl.java` (`package MyArrayofObjects`) is a
  basic exercise file, not part of the SBA, and was not copied.

## Dropped from the originals

- `bin/` compiled `.class` files (17 in the SBA tree, 14 in `ex_05`) —
  build output, not source.
- `lib/` dependency JARs — 19 JARs in each of the SBA and `ex_05` trees
  (identical lists except the MySQL connector: 8.0.27 in the SBA,
  8.0.19 in `ex_05`): FastInfoset-1.2.15, antlr-2.7.7, byte-buddy-1.9.11,
  classmate-1.3.4, dom4j-2.1.3, hibernate-commons-annotations-5.0.4.Final,
  hibernate-core-5.3.21.Final, istack-commons-runtime-3.0.7,
  jandex-2.0.5.Final, javassist-3.23.2-GA, javax.activation-api-1.2.0,
  javax.persistence-api-2.2, jaxb-api-2.3.1, jaxb-runtime-2.3.1,
  jboss-logging-3.3.2.Final, jboss-transaction-api_1.2_spec-1.1.1.Final,
  mysql-connector-java (see above), stax-ex-1.8, txw2-2.3.1. They are
  needed to compile/run; take them from the original repository or a
  Maven setup.

## Credentials redacted

Password values were replaced with `<YOUR_MYSQL_PASSWORD>`; no values are
reproduced anywhere in this repository:

- `java-hibernate-sba/src/hibernate.cfg.xml` — `connection.password`
- `ex_05_many_to_many_oneCourse/src/hibernate.cfg.xml` —
  `connection.password`
- `ex_05_many_to_many_oneCourse/src/com/mycapstone/jdbc/TestJdbc.java` —
  the `pass` string

The database username and JDBC URL in those files were kept as found
(they are tutorial defaults, not secrets). Rotate the live database
user's password before use.

## Git history

No Git history was carried into this staging copy: the files were
extracted file-by-file from the verified backup mirror, and the SBA
material's own history in the original repository is a flat series of
"Add files via upload" commits with no feature history. The full original
history is preserved in the backup mirror
(`~/workspace/github-organization/backup/LoyaltyToLocs.git`). This
repository starts with a single organizing commit.
