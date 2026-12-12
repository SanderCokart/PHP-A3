# PHP A3 — OOP in PHP coursework (Domein A Level 3)

Object-oriented PHP exercises (`studieblok1`–`5`), two final
assignments (`eindopdracht1` House class, `eindopdracht2` jQuery
memory game), and `index.html` as the entry page.

## What the assignment was

Module "Object Oriented Programming in PHP" (Domein A Level 3, 4 weeks;
reader in this folder; prerequisites A2 PHP, B2 databases, C1 HTML/CSS).
Goal: design and build a simple program with objects. Blocks cover
object-oriented thinking (class vs. object), visibility
(private/protected/public) and Zend naming conventions, constructors,
and further OOP rules; 11 regular assignments (counted in
`studieblok1`–`5`, incl. the `User` class) gate the two graded final
assignments: `eindopdracht1` (the `House` class with tax calculation)
and `eindopdracht2` (a jQuery memory game, `GameField`/`Button`).

## Stack after modernization

- PHP 8.2 (installed at `D:\PHP\8.2.11`) — all files lint-clean; the
  classes declare their properties properly (no PHP 8.2 dynamic-property
  deprecations)
- jQuery upgraded to **3.7.1** in `eindopdracht2` (was 3.3.1)
- HTML5 viewport metas and real titles added where missing

## Run

```powershell
php -S 127.0.0.1:8012 -t .
```

Then open <http://127.0.0.1:8012/index.html>,
<http://127.0.0.1:8012/eindopdracht2/index.php> (memory game) or
<http://127.0.0.1:8012/studieblok5/index.php> (User class demo).

## Verify

All entry pages return HTTP 200 under PHP 8.2.
