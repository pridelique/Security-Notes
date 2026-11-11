# SQL Basics

## ที่มา
- [SQLBolt](https://sqlbolt.com) — Lesson 1–6

## SELECT
### Select query for a specific columns
```sql
SELECT column, another_column
FROM tablename;
```
### Select all columns
```sql
SELECT *
FROM tablename;
```

## WHERE
### Select query with constraints
```sql
SELECT column, another_column
FROM tablename
WHERE condition
    AND/OR another_condition;
```
### Useful operators
- =, !=, <, <=, >, >= (case sensitive)
- LIKE, NOT LIKE (case insensitive)
- IN, NOT IN
- % (match a sequence of at least zero character, used only whith LIKE and NOT LIKE)
- _ (match a single character)

## DISTINCT
### Select query with unique results
```sql
SELECT DISTINCT column, another_column, …
```

## ORDER BY
### Select query with ordered results
```sql
SELECT column, another_column, …
FROM tablename
ORDER BY column ASC/DESC, another_column ASC/DESC;
```

## LIMIT and OFFSET
- Limit n ; เอาแค่ n แถว
- Offset m ; ข้าม m แถวแรกไป
### Select query with limited rows
```sql
SELECT column, another_column
FROM tablename
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

## INNER JOIN
### Select query with INNER JOIN on multiple tables
```sql
SELECT column, another_table_column
FROM tablename
INNER JOIN another_table 
    ON mytable.id = another_table.id
WHERE condition(s);
```