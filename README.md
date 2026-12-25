# Kasane

[日本語](README.ja.md)

Kasane holds rows as tables of columns in memory, for programs that show, search and edit a large
set of rows on a device. Rows are kept in pages of typed arrays, read without an object per row, and
written in place.

- A reader gets columns as typed arrays. Rows are found by id, by their order and by a box
- A write is checked whole, then done whole or not at all, and returns what it changed
- Pages built elsewhere, in a Worker say, are taken in without a copy of their columns
- Rows are ordered by a key, and a group of rows moves as one
- Deleted rows can be kept for an undo, and put back where they were
- Points (lines, polygons and the like, of 2 to 4 dimensions) are a type of column

This repository holds the specification and a guide. The implementation is
[kasane-ts](https://github.com/sakuzu/kasane-ts), `@sakuzu/kasane` on npm.

## How it works

```text
             addPages                     read, scan, search
pages ─────────────────▶ ┌─────────────┐ ───────────────────▶ readers
(built in a Worker)      │   tables    │
             writeRows   │ pages+delta │ what changed since a mark
edits ─────────────────▶ └─────────────┘ ───────────────────▶ the side that draws
      ◀─────────────────        ▲
        what the write changed  │ rebuildPages, a few milliseconds at a time
```

A table is the rows under one parent. A row has an id, a key that orders it, and values in columns
you name. A column has one of four types.

- `shape`: points, as one point, a list, a list of lists, and so on
- `flag`: set or not
- `value`: one value per row
- `struct`: an object per row, held as a column per key

A value that fits where it is, is written in place. New rows, rows moved in the order and shapes
that do not fit go beside the pages, to the delta or, when many rows are new, apart from it, and are
read at once. The pages take them in when they are rebuilt, a little at a time, when your program
says so.

## When to use it

Kasane fits when:

- a program holds many thousands of rows and reads them again and again, to draw them or to search
  them by a box
- the rows are edited while they are shown, a few at a time or many at once
- the rows have an order that a person changes
- the rows carry shapes, and the drawing wants the coordinates as arrays

Something else fits better when:

- you hold a few thousand rows or fewer. An array of objects and a `Map` are simpler
- you query and aggregate rows. Use a database that runs where your program does, such as
  [SQLite](https://sqlite.org/) or [DuckDB](https://duckdb.org/)
- the columns do not change once made, or go to other tools. Use
  [Apache Arrow](https://arrow.apache.org/)
- the rows are to be kept or sent. Kasane is in memory only: write them in a format such as
  [Tabane](https://github.com/sakuzu/tabane), whose rows have the same columns and values, so that
  your program adds them to pages without converting them

Kasane does not say what the columns mean, does not draw, and does not merge the changes of several
writers.

## Where it stands

Kasane holds the rows in memory. [Tabane](https://github.com/sakuzu/tabane) is the format of rows
written as blocks of columns, with the same types of columns and the same values. Kasane uses the
package of Tabane for its values, and is installed with it; you need not write the format to use
Kasane.

Kasane does not sync. A program that receives the changes of other writers, by whatever protocol,
writes them into the tables as it writes its own.

## Documents

- [kasane-ts](https://github.com/sakuzu/kasane-ts#readme): how to install and use it. Start here to
  use Kasane in a program
- [GUIDE.md](GUIDE.md): Kasane explained, following one example, and the ideas behind it
- [SPEC.md](SPEC.md): the specification
- [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md): how to report a problem

## Versions

Kasane has one implementation, and is versioned by the semantic versions of its package. The changes
are in the [changelog of kasane-ts](https://github.com/sakuzu/kasane-ts/blob/main/CHANGELOG.md).

## License

Copyright 2026 SAKAIDA Atsushi. Licensed under the Apache License 2.0 ([LICENSE](LICENSE)).
