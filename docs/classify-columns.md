# Classify your columns

Every column in a policy needs a role, which tells Identigon what to do with its values. This page
helps you to choose one. To create the policy file first, see
[Getting started](/getting-started#scaffold).

A wrong choice can copy personal data into the test database. If you are not sure about a column,
choose a role that replaces or removes its values, or ask someone who knows the data.

## Choose a role {#choose-a-role}

Look at what the column really holds, not only at its name. Then take the first answer that fits:

1. **Is it the table's own key, or a link to another table?** Use a [key role](#keys).
2. **Could it hold anything a person typed, such as notes or comments?** Use
   [`SENSITIVE`, and remove it](#sensitive).
3. **Does it identify a person on its own?** Use [`DIRECT_ID`](#direct-id), or
   [`UNIQUE_CANDIDATE_KEY`](#unique) if no two rows may share a value.
4. **Would it help to identify a person when combined with other columns?** Use
   [`QUASI_ID`](#quasi-id).
5. **Is it private, but not an identifier?** Use [`SENSITIVE`](#sensitive).
6. **Does it say nothing about who a person is?** Use [`PAYLOAD`](#payload), which keeps the real
   value.

## Common columns {#common-columns}

| Column                                         | Usual choice                                                          |
| :--------------------------------------------- | :-------------------------------------------------------------------- |
| Name, email address, phone number              | `DIRECT_ID`                                                           |
| National Insurance, NHS or passport number     | `DIRECT_ID`                                                           |
| Bank account number                            | `DIRECT_ID` with `SHAPE_PRESERVING`                                   |
| Username or account number that must be unique | `UNIQUE_CANDIDATE_KEY`                                                |
| Date of birth                                  | `QUASI_ID`                                                            |
| Postcode or town                               | `QUASI_ID` with `POSTCODE` or `CITY`                                  |
| Date something happened to a person            | `QUASI_ID` with a `JITTER` setting                                    |
| Salary                                         | `SENSITIVE`, removed                                                  |
| Yes or no health flag                          | `SENSITIVE`, kept if many people share each value                     |
| Notes, comments, messages                      | `SENSITIVE`, removed                                                  |
| JSON, images, files                            | `SENSITIVE`, removed, unless you know that they hold nothing personal |
| Order status, product code, price              | `PAYLOAD`                                                             |

These are starting points. A job title is ordinary data in a large company, but can identify the
only person who holds it in a small one.

## `DIRECT_ID`: identifies a person on its own {#direct-id}

The value is replaced with a fictional one. Say which kind with `directIdStrategy`:

```yaml
email:
  role: DIRECT_ID
  directIdStrategy: EMAIL
```

| Kind of value | `directIdStrategy`                                                                     |
| :------------ | :------------------------------------------------------------------------------------- |
| Names         | `NAME`, `FIRST_NAME`, `LAST_NAME`, `ORGANISATION`                                      |
| Places        | `STREET_ADDRESS`, `CITY`, `POSTCODE`                                                   |
| Contact       | `EMAIL`, `PHONE`, `DOMAIN`, `URL`                                                      |
| UK numbers    | `NINO` (National Insurance), `NHS_NUMBER`, `PASSPORT_NUMBER`, `DRIVING_LICENCE_NUMBER` |
| Anything else | `SHAPE_PRESERVING`                                                                     |

Places, phone numbers and official numbers are in UK formats.

`SHAPE_PRESERVING` swaps each letter and digit for a random one, so `AC-1042` could become
`YR-0406`. Use it for codes and numbers. The result may look real, or by chance match a real value.
Do not use it for names or addresses, because their length and spacing can give the original away.

A new value can be longer than the original. If it does not fit the column, `run` stops with an
error and `validate` does not warn you. For a very short column, use `SHAPE_PRESERVING`, which keeps
the length.

## `UNIQUE_CANDIDATE_KEY`: must stay unique {#unique}

Use this for an identifier that no two rows may share, such as an account number or a username. Each
value is replaced with one that is also unique.

```yaml
account_number:
  role: UNIQUE_CANDIDATE_KEY
```

It uses `SHAPE_PRESERVING` unless you add a `directIdStrategy`, such as `EMAIL` for a login address.

## `QUASI_ID`: identifies a person in combination {#quasi-id}

A birth date or a postcode is shared by many people, but the two together can point to one. These
values are always replaced.

**Text or a number** needs a `directIdStrategy`, from the same list as `DIRECT_ID`:

```yaml
postcode:
  role: QUASI_ID
  directIdStrategy: POSTCODE
```

**A date** is moved. `quasiIdStrategy` sets how far:

| `quasiIdStrategy`      | The date moves                        | Use it for                                 |
| :--------------------- | :------------------------------------ | :----------------------------------------- |
| `SYNTHESISE` (default) | By up to five years                   | Dates of birth                             |
| `JITTER_WITHIN_YEAR`   | Within its own year                   | Keeping yearly totals; not a date of birth |
| `JITTER_WITHIN_MONTH`  | Within its own month                  | Keeping monthly totals                     |
| `JITTER_DAYS`          | By up to `jitterDays`, 14 if left out | Dates that must stay close to the original |

None of these settings changes the time of day.

### Keep related dates in order {#related-dates}

Dates move separately unless you link them, so an order could be shipped before it was placed. To
move dates in a row by the same amount, use `JITTER_DAYS` and give them the same `coherenceGroup`
and `jitterDays`. The group can have any name.

```yaml
ordered_on:
  role: QUASI_ID
  quasiIdStrategy: JITTER_DAYS
  jitterDays: 10
  coherenceGroup: order_dates
shipped_on:
  role: QUASI_ID
  quasiIdStrategy: JITTER_DAYS
  jitterDays: 10
  coherenceGroup: order_dates
```

`validate` and `run` refuse a `coherenceGroup` on a column that does not use `JITTER_DAYS`, and
different `jitterDays` within one group in a table, because the dates would not move together.

## `SENSITIVE`: private, but not an identifier {#sensitive}

Decide whether the value alone could point to one person, and write the answer as `distinguishing`.

If **no**, because many people share each value, the real value is kept:

```yaml
marketing_opt_in:
  role: SENSITIVE
  distinguishing: false
```

If **yes**, also say how to remove it. Free text is always a yes, because it can contain a name:

```yaml
notes:
  role: SENSITIVE
  distinguishing: true
  redactionStrategy: CLEAR
```

| `redactionStrategy` | Text                                        | Numbers and dates      |
| :------------------ | :------------------------------------------ | :--------------------- |
| `CLEAR`             | Emptied                                     | Emptied                |
| `CONSTANT`          | `REDACTED`, or your own `redactionConstant` | `0`, or 1 January 1970 |
| `MASK`              | Each character becomes `*`                  | `0`, or 1 January 1970 |

You can instead replace the value, as for `QUASI_ID`, by giving a `quasiIdStrategy`. With
`SYNTHESISE`, text or a number also needs a `directIdStrategy`.

`CLEAR` needs a column that allows nulls. If the column does not, `validate` and `run` refuse the
policy, so use `CONSTANT` instead. For a type with no placeholder, such as `bytea`, `CONSTANT` and
`MASK` also empty the column, so they are refused too. `MASK` shows how long the original text was.

After a run, the report lists any column marked `distinguishing: false` that has more than 64
different values. Check those again, because they may not be shared as widely as you thought.

## `PAYLOAD`: ordinary data {#payload}

**The real value is copied.** Use it only for data that says nothing about who a person is, such as
an order status or a price:

```yaml
status:
  role: PAYLOAD
```

## Keys {#keys}

`scaffold` finds primary and foreign keys from the database and suggests these roles:

```yaml
id:
  role: PRIMARY_KEY
customer_id:
  role: FOREIGN_KEY
  references: { table: customers, column: id }
```

A primary key gets new numbers, or new random UUIDs if you add `surrogateStrategy: UUID_V4`. Foreign
keys are rewritten to match, so linked rows stay linked. `PASSTHROUGH_SURROGATE` keeps the real key.
Use it only when the key identifies nobody, such as a currency code.

A foreign key made of several columns does not need `references`.

## Copies of a value in another table {#copies}

Some databases repeat a value, such as a customer's name on each invoice. Use `INHERITED_ATTRIBUTE`
to give the copy the same replacement as the original:

```yaml
customer_name:
  role: INHERITED_ATTRIBUTE
  derivedFrom: { table: customers, column: full_name }
```

The two tables must be linked by foreign keys.

## Leave a table out {#leave-a-table-out}

To copy none of a table's rows, delete the whole table from the policy. `validate` lists the tables
that are left out. You cannot leave out a table that a copied row links to.

## A complete example {#example}

```yaml
schema: public

tables:
  customers:
    columns:
      id:
        role: PRIMARY_KEY
      account_number:
        role: UNIQUE_CANDIDATE_KEY
      full_name:
        role: DIRECT_ID
        directIdStrategy: NAME
      email:
        role: DIRECT_ID
        directIdStrategy: EMAIL
      date_of_birth:
        role: QUASI_ID
      postcode:
        role: QUASI_ID
        directIdStrategy: POSTCODE
      marketing_opt_in:
        role: SENSITIVE
        distinguishing: false
      notes:
        role: SENSITIVE
        distinguishing: true
        redactionStrategy: CLEAR
  orders:
    columns:
      id:
        role: PRIMARY_KEY
      customer_id:
        role: FOREIGN_KEY
        references: { table: customers, column: id }
      customer_name:
        role: INHERITED_ATTRIBUTE
        derivedFrom: { table: customers, column: full_name }
      ordered_on:
        role: QUASI_ID
        quasiIdStrategy: JITTER_DAYS
        jitterDays: 10
        coherenceGroup: order_dates
      shipped_on:
        role: QUASI_ID
        quasiIdStrategy: JITTER_DAYS
        jitterDays: 10
        coherenceGroup: order_dates
      status:
        role: PAYLOAD
```

Next, [check the policy](/getting-started#validate-the-policy) with `validate`.
