Filters make managing Canvas Data easier by fixing or adjusting various issues and adding preferences to your workflow.

More plugins here https://plugins.embulk.org/#filter

## [___embulk-filter-column___](https://github.com/sonots/embulk-filter-column)

### Add Columns that don't exist
```yaml
filters:
  - type: column
    add_columns:
      - {name: pk, type: long, default: 1}
```
reference tables: assignment_override_user_rollup_fact

### Drop Columns
```yaml
filters:
  - type: column
    drop_columns:
      - {name: type}
```
reference tables: course_dim, course_section_dim, enrollment_dim, user_dim


## [___embulk-filter-row___](https://github.com/sonots/embulk-filter-row)

Allows you to ignore and filter rows with SQL like syntax.
Great for ignoring rows from last school year

```yaml
filters:
  - type: row
    where: workflow_state != 'unsubmitted'
```

LIKE and NOT LIKE
```yaml
where: course_name REGEXP 'Homeroom'
where: course_name REGEXP '^((?!Homeroom).)*$'
```

## [___embulk-filter-unique___](https://github.com/naota/embulk-filter-unique)

Useful anytime import has issues with duplicate rows.
Adding this to each config will slow down import.

```yaml
filters:
  - type: unique
    columns:
      - id
```