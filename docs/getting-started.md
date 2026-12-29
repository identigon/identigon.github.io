# Getting started

Identigon makes a test copy of a PostgreSQL database with the personal data replaced by fictional
data. This page takes you from an existing database to a finished copy, using the `identigon.jar`
command-line tool.

To try it first on a small sample database, use the
[quickstart](https://github.com/identigon/identigon/tree/main/quickstart). One script runs every
step below.

## Before you start

You need:

- Java 25.
- `identigon.jar`, from the
  [latest release](https://github.com/identigon/identigon/releases/latest/download/identigon.jar).
- A PostgreSQL database to copy. Identigon does not support any other kind of database.
- An empty target database with the same tables and foreign keys.

To create the target, copy the structure of the source without its rows:

```sh
pg_dump --schema-only --no-owner --no-privileges -d source_db > schema.sql
psql -d target_db -f schema.sql
```

::: warning

Do not leave out `--schema-only`. Without it, `pg_dump` also copies the real rows, personal data
included, into the target.

:::

Identigon reads database passwords from environment variables, so that they never appear in a file
or on the command line:

```sh
export IDENTIGON_SOURCE_PASSWORD="..."
export IDENTIGON_TARGET_PASSWORD="..."   # only needed for the run command
```

## 1. See what is in the source {#discover}

`discover` lists the tables and columns Identigon can see. It reads no rows and writes no file.

```sh
java -jar identigon.jar discover \
  --source-url "jdbc:postgresql://localhost/source_db" --source-user "admin"
```

For a database with two tables, it prints:

```text
Schema: public

Table: customer
  id (type: BIGINT, pk)
  first_name (type: VARCHAR)
  email (type: VARCHAR)
  postcode (type: VARCHAR)

Table: orders
  id (type: BIGINT, pk)
  customer_id (type: BIGINT, fk -> customer)
  total (type: NUMERIC)
  created_at (type: TIMESTAMP)
```

Identigon copies one database schema at a time. It uses the connection's default, usually `public`,
and lists the tables it finds in other schemas. To use a different one, add `--schema <name>` to
`discover` and `scaffold`.

## 2. Draft a policy {#scaffold}

The policy is a file that says what happens to each column. `scaffold` writes a draft:

```sh
java -jar identigon.jar scaffold \
  --source-url "jdbc:postgresql://localhost/source_db" --source-user "admin" \
  --out policy.yaml
```

The notes at the top of the file explain every role and setting. Below them is an entry for each
column. This is part of the draft for the tables above:

```yaml
schema: public

tables:
  customer:
    columns:
      email:            # type: VARCHAR
        role: # suggested: DIRECT_ID - the name looks like an email address
        directIdStrategy: # suggested: EMAIL - other kinds are listed under DIRECT_ID
  orders:
    columns:
      total:            # type: NUMERIC
        role: # needs your decision: DIRECT_ID | QUASI_ID | SENSITIVE | PAYLOAD (see Roles above)
```

Suggestions come from key constraints and column names, not from your data. They are only comments:
every setting is left blank for you to fill in.

## 3. Decide what happens to each column {#_3-author-the-policy}

Give every column a role. These are the ones you choose between:

| Role        | Use it for                                                                 | What happens                                |
| :---------- | :------------------------------------------------------------------------- | :------------------------------------------ |
| `DIRECT_ID` | A value that identifies a person on its own, such as a name or email.      | Replaced with a fictional value.            |
| `QUASI_ID`  | A value that helps to identify a person, such as a birth date or postcode. | Replaced, or for a date, moved.             |
| `SENSITIVE` | A private value that is not an identifier, such as a health flag or notes. | Kept or removed, depending on your answers. |
| `PAYLOAD`   | Ordinary data that says nothing about who a person is.                     | **The real value is kept.**                 |

[Classify your columns](/classify-columns) helps you to choose, with examples for common columns.

Primary and foreign keys have roles of their own, which `scaffold` suggests. The finished policy for
the two tables is:

```yaml
schema: public

tables:
  customer:
    columns:
      id:
        role: PRIMARY_KEY
      first_name:
        role: DIRECT_ID
        directIdStrategy: FIRST_NAME
      email:
        role: DIRECT_ID
        directIdStrategy: EMAIL
      postcode:
        role: QUASI_ID
        directIdStrategy: POSTCODE
  orders:
    columns:
      id:
        role: PRIMARY_KEY
      customer_id:
        role: FOREIGN_KEY
        references: { table: customer, column: id }
      total:
        role: PAYLOAD
      created_at:
        role: PAYLOAD
```

`directIdStrategy` is the kind of value to generate. If none of the kinds fits, `SHAPE_PRESERVING`
swaps each letter and digit for a random one, but the result may look like a real value.

An AI coding assistant can help. The
[`identigon-policy-author` skill](https://github.com/identigon/identigon/tree/main/.agents/skills/identigon-policy-author)
makes it ask you about related columns together and wait for your confirmation.

However the policy was drafted, review the finished file yourself, above all the columns that keep
their real values: `PAYLOAD`, and `SENSITIVE` with `distinguishing: false`. You are responsible for
each decision, because a wrong role can copy personal data. The next step finds a column with no
role, but it cannot tell that a role is wrong.

## 4. Check the policy {#validate-the-policy}

`validate` compares the policy with the source database. It copies nothing and does not need the
target. It reads `policy.yaml` in the current directory unless you add `--policy <file>`.

```sh
java -jar identigon.jar validate \
  --source-url "jdbc:postgresql://localhost/source_db" --source-user "admin"
```

If anything is missing or wrong, it lists every problem at once and exits with status `1`. For
example, if `email` has no `directIdStrategy`:

```text
Error: Fail-closed: 1 issue(s) found - fix all at once, not one run at a time:
  - DIRECT_ID column 'email' in table 'customer' needs a directIdStrategy, the kind of value to
    replace it with: NAME, FIRST_NAME, LAST_NAME, ORGANISATION, CITY, ...
```

When the policy is complete, it prints:

```text
Policy is valid: it covers 2 of 2 discovered table(s).
```

It also warns about any table that the policy leaves out, because its rows will not be copied. Run
`validate` again whenever the source database's structure changes, for example as a check in your
build pipeline.

## 5. Make the copy {#run}

```sh
java -jar identigon.jar run \
  --source-url "jdbc:postgresql://localhost/source_db" --source-user "admin" \
  --target-url "jdbc:postgresql://localhost/target_db" --target-user "admin"
```

```text
Starting anonymisation pipeline (Salt Mode: ephemeral)...
Pipeline completed successfully.
Tables transformed: 2
Rows processed: 1245
DPIA artefact written to ./dpia-report.html, ./dpia-report.json and ./dpia-report.md
```

`run` refuses to start if a table it would load already has rows. This protects a database you did
not mean to use, because a run that fails deletes all the rows in the tables it was loading. To
repeat a run, empty the target tables first. `--force` turns the check off, but does not empty the
tables for you.

For a large database, give Java more memory by adding `-Xmx` before `-jar`, such as
`java -Xmx4g -jar identigon.jar run`. Allow 1 GB for every 5 million rows, or 2 GB if the policy
uses `INHERITED_ATTRIBUTE`. By default, Java uses up to a quarter of the computer's memory.

After loading, `run` checks the copy. If a check fails, it prints the reason and exits with status
`1`. Do not use that copy. Its rows stay in the target so that you can find out what went wrong.

A run that is interrupted cannot be resumed. Empty the target and start again. If `run` then says
that the target has no foreign key, create the target again from `schema.sql`.

## 6. Review the report {#report}

Each completed run writes the same report in three formats: HTML to read, JSON for other programs,
and Markdown to compare between runs. Use it to check your decisions, because a run can succeed with
a column in the wrong role. No check flags real personal data in an ordinary column marked
`PAYLOAD`, so look at those columns in particular. It records:

- what was done to each column, with made-up sample values
- whether real values from the source were found in the copy
- columns you marked as shared by many people that hold more distinct values than expected
- tables in other schemas, which were not copied.

`run` renames any earlier report to `dpia-report.previous.*` when it starts. If there is no
`dpia-report.html` afterwards, the run did not finish.

`Fictionality Verified` is `yes` for a column whose new values were checked against a range that is
never issued to real people, such as reserved email domains. A dash means there is no such check for
that kind of value.

The report supports a data protection impact assessment (DPIA). It does not replace one.

## Repeatable copies {#salt-modes}

Identigon generates values from a secret called a salt. The `saltMode` setting at the top of the
policy controls whether two runs give the same values:

| `saltMode`            | Result                                                                                                                        |
| :-------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| `ephemeral` (default) | A new random salt for each run, destroyed at the end. Two copies cannot be linked to each other.                              |
| `persistent`          | You supply the salt. The same source value gives the same fictional value each time, so copies can be linked.                 |
| `reproducible`        | You supply the salt and, optionally, a number called the seed. The same source, policy, salt and seed give an identical copy. |

For the last two, create a salt once with `openssl rand -hex 32`. Set `IDENTIGON_SALT` to `hex:`
followed by the result, and use the same value for every run. `base64:` followed by base64 text also
works. The salt must be at least 16 bytes long once decoded.

Protect the salt like a password: anyone who has it can test whether a guessed real value matches
one in the copy. Do not use a phrase you made up, because someone with the copy could find it by
trial.

A salt with no prefix is read as plain text and still works, with a warning. If you already use one,
adding a prefix changes the generated values. `reproducible` also reads the seed from
`IDENTIGON_SEED`, a whole number that defaults to `0`.
