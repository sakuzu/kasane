# Kasane 1.0

This document is the specification of Kasane. [README.md](README.md) says what Kasane is for, and
[GUIDE.md](GUIDE.md) explains it with an example. The specification is in English only.

## The version

Kasane has one implementation, [kasane-ts](https://github.com/sakuzu/kasane-ts), and is versioned by
the semantic versions of its package, `@sakuzu/kasane`. This document describes the versions
`1.0.x`. What it says of the main entry is kept until the next major version;
`@sakuzu/kasane/render` may change in a minor one ([section 13](#13-the-main-entry-and-render)).

Where this document says what kasane-ts does, the rule is of kasane-ts alone: another implementation
may do otherwise and still be Kasane.

## 1. Overview

Kasane does these:

- It keeps the rows of tables in pages: an array per column, so that a reader reads a column
  without making an object per row. kasane-ts builds pages around target sizes of 4,096 rows or
  40,000 coordinates. A page taken in that fits between the pages of its table is read as it is,
  without a copy, and is rebuilt later when it is not cut as the rows of its table are
  ([section 5](#5-pages-the-delta-and-the-rebuilt-pages))
- It takes in pages its user built (in a Worker, or from the rows of the blocks of Tabane)
  without copying their columns. It has no reader of the blocks of Tabane: the user reads them
- It writes values of rows in place, keeps a row whose place or dimensions change in a delta
  beside its page, and rebuilds the page over the frames
- It gives each row a reference (`RowRef`) that stays while the tables are open
- It tells what a write changed (`RowsChange`), keeps deleted rows for an undo (a
  `RestoreToken`), stamps the rows written with a write mark, and keeps a state of 16 bits per
  row for the drawing
- It finds the rows whose boxes meet a box, by a spatial index of x and y

Kasane does not do these:

- It does not know what its rows stand for, what their points mean, or what it runs in. The
  names of the columns and the meaning of their values are the user's
- It does not sync. It does not know the protocol that keeps a document the same between
  writers, nor which writer wrote a row. A server that keeps the document does not use Kasane
- It does not notify in the words of the user. It returns what a write changed, and the user
  makes its own notification of it
- It does not draw. It gives the drawing side what it reads (`@sakuzu/kasane/render`), and the
  drawing is the user's
- It does not keep a history. A `RestoreToken` keeps deleted rows until it is let go of, and
  the undo itself is the user's
- It does not make ids. The ids of the rows come with the rows

Kasane depends on [Tabane](https://github.com/sakuzu/tabane) (`@sakuzu/tabane`), for the types of
the columns and the canonical bytes of values, and on rbush, and on nothing else.

In this document, the user is the program or library that uses Kasane, and the drawing side is the
part of it that draws the rows.

## 2. References

A reference of a row (`RowRef`) is a number the tables give a row the first time they see its
id. It stays the same while the tables are open, whatever group, table or place the row moves
to, and when its page is built again. A user that keeps a value per row outside the row keys it
by the reference. The id of a deleted row stays known until the user forgets it
(`writer.forgetIds`); then the reference may be given again once the row is gone. The tables
give the references of the rows of ids with `writer.allocateRowRefs`, and list the rows of a
table with `listRowRefs`.

A group has a reference too (`GroupRef`, `tables.getGroupRef(id)`), and so does a page. The user
gives a new group its reference as it writes it: a number not used before, counted up from 1. A
rebuilt page is a new page, another object for the drawing side, which tells by the object that a
page was built again. Its reference may be the one of the page whose place it takes. The items of a
table, its rows outside a group and its groups, are listed as `ItemRefs`: the type of each item (a
row or a group) in `types`, and its reference in `refs`.

## 3. Named columns

The user names the columns of the rows (`columns`) and of the groups (`groupColumns`), once for
all its tables, so a row that moves to another table keeps its columns. The types are those of
Tabane: `shape` (points nested 0 to 3 deep, with a name), `flag`, `value` (one value per row)
and `struct` (an object per row, held as a column per key). A column is declared by its type,
or a `value` column as `{ type: 'value', dictionary }`; a column of another type is refused. A
column is not named by an empty name, nor by a name that holds a `:`, nor by a fixed field:
`parent`, `key` or `deleted` for a column of the rows, `id`, `parent`, `key` or `deleted` for a
group column.

In kasane-ts, the rows have at most one `shape` column, one `struct` column, seven `flag` columns
and one `value` column of `'tables'`; more are refused as `invalidInput`.

- Kasane reads only whether two values of a column are the same. It never reads a name of a
  column, or a value, as having a meaning. Two values are the same when their canonical bytes
  (Tabane) are: the order of the keys of an object does not count
- A `value` column keeps its values in a dictionary (`ValueDictionary`), for all the tables
  (`'tables'`) or for each page (`'page'`, when only the type is given), as the user declares
  per column. A dictionary holds each different value once, as its canonical bytes, as many as
  there are: a page holds as many different values of a column as it has rows. A row holds the
  number of its value, counted from 1, and 0 when it holds no value, in either dictionary. The
  number of a row of a page takes one byte while the dictionary of the page holds 255 values or
  fewer, two up to 65,535, and four past that, as the `whole` column of Tabane holds them
  (`addPages` refuses a page whose dictionary is not a column of canonical bytes, holds a value
  twice, or misses a value a row names; `mergePages` refuses a source whose column is not a
  column of bytes with a number per row, or whose rows name a value it does not hold, and folds a
  value held twice into one, as its sources are pages the tables checked)
- The flags of a row and the deleted mark are packed into one byte per row
- A column no row of a page holds a value of has no array in that page, so a column declared
  and not used costs nothing, with one exception: every page holds the numbers of the rows of a
  `value` column of `'tables'`, all 0 when no row holds a value. The numbers of the tables are the
  same in every page, so any value of such a column is written to any row in place, which is what
  the dictionary of the tables is for; the dictionary of a page is kept small, and a value the
  page does not hold goes to the delta. Which of the two a column is follows its declaration, not
  which rows hold values. `addPages` and `mergePages` refuse a page without those numbers
- The names are turned into readers of the columns once, when the tables are created; drawing,
  hit testing and scanning never look up a name

Values of rows (`RowValues`) carry rows by their references (`rows`) and a list of values per field:
the fixed fields `parent` and `key`, the names of the columns, a key of a `struct` column as
`<column>:<key>`, the deletion of each row (`deleted`), and, written, the rows each field is written
to (`selected`). `createRowValues` checks only their shape; the writer checks the names against the
columns declared. `tables.readValues(rows, fields)` reads the fields named for the rows given, and
only them: no other value of a row is made. `deleted` among the names reads the deletion of the rows
into `deleted` of the values, a row that is not there counting as deleted. A `struct` column is read
as a whole by its name. Any other name is refused as `invalidInput`. The values it gives are made
for the read and kept by no one: an object read is the reader's own, and `null` held in a `value`
column is read as `null`. With `{ objects: 'shared' }` the rows of a page that hold the same value
of a `value` column are given one object, frozen with everything in it, so a read of many rows of a
few values makes a few.

A row holds a value of a column, or none, and a write says which by one rule for every column:

- A field given is written. `undefined` takes the value off, whatever the column. `null` takes
  it off in a `shape` and a `flag` column, and is a value, null, in a `value` column (of either
  dictionary) and of a key of a `struct` column. A flag is raised by `true` only
- A `struct` column is given as a whole value only to a row added to a page (`RowInput`), and
  read so only by `readValues` naming the column; values written (`RowValues`) give it by its
  keys, `<column>:<key>`. A whole value holds no keys for `undefined`, `null` and `{}`, and a row
  of no key reads `{}`. A key given as `<column>:<key>` is taken off by `undefined`, and holds
  null for `null`
- A field not given, a row not given, and a field of a row the write does not select are not
  written: a write names the rows and the fields it writes, and only them. A write selects the
  rows of a field with one byte per row (`selected`, a `Uint8Array` by the name of the field,
  non-zero for a row the field is written to); a field without one is written to every row
  given. A field of a row not selected is neither read nor checked, so its value may be anything.
  Any field given may be selected, in `fields` or in `shapes`, the fixed fields among them; the
  deletion is not, as a write gives it to every row or to none
  ([section 10](#10-restoretoken)). So one write gives each row its own fields,
  checked as one ([section 14](#14-errors))
- The fixed fields `parent` and `key` are not taken off: a `parent` written is a non-empty
  string, the id of a table or of a group, and a `key` written is a string, `undefined` and `null`
  being refused for both. A new row needs them, and a row there keeps them when the write does not
  give them, or does not select them
- A row read gives `undefined` for a column it holds no value of (a shape, a value, a key of a
  `struct` column) and `false` for a flag, so what is read of a row there, written back, holds the
  same

The values of a `shape` column can be carried as columns instead (`RowValues.shapes`, by the
name of the column), in `ShapeValues`: the forms (`forms`, a name and a depth each, with the
points and the offsets of their rows, as a `shape` column of Tabane has them), the form of each
row (`formIndex`, -1 for a row without a shape, read or written: a row written -1 has its shape
taken off) and its row there (`formRow`), the dimensions of the points (`dimensions`), and the
bytes of the typed arrays (`byteLength`). A field is given in `fields` or in `shapes`, not in
both.
`createShapeValues` checks them: the offsets start at 0, never decrease and have an entry per
entry of the level above and one more, the points are those the offsets count, and each row names
a form and a row there that are. `tables.readValues(rows, fields, { shapes: 'columns' })` reads
a `shape` column so; a shape per row is the default. The arrays are made per form, not per row.
Written back, a shape of the form and of the numbers of lists and points of its row is written over
its points. A row not selected keeps its shape, whatever its entry of `formIndex`.

`tables.listKeys(column, rows)` lists the keys the rows hold in a `struct` column, each once and in
no particular order, without reading their values; without `rows`, those of every row of every table
that is not deleted. A row holds a key when it has a value for it; a row deleted or not there holds
none, so a key no row holds any more is not listed. A deleted row named in `rows` gives the keys it
had while the tables hold it, as `readValues` reads it. A column that is not a `struct` column is
refused as `invalidInput`.

## 4. Tables, groups, parent and key

Each row has a place, as a row of Tabane has: a `parent` (the id of a table or of a group)
and a `key`, the key of its order, compared byte by byte. A group has an id, a `parent` (its
table), a `key`, a deleted mark and the group columns declared. A table is the rows under one
parent at the top. The depth is two now: a row is in a table or in a group, and a group is in a
table. A deeper nesting is added when a user needs it.

A group stands at one place among the items of its table, and its members follow each other
there. The key of a group is read on the reading side of the tables, with
`Tables.getGroupKey(group)`. A group has no name in Kasane: a name is a value the user keeps.
The groups are written with `TableGroupPatch` (the groups by their references in `groups`), of
the fields `id`, `parent`, `key` and the group columns declared; it selects the groups of a field
as values of rows select their rows (`selected`), and names a group once. A deleted group is found
by its id and its reference while Kasane holds a row that names it (the copy of a row deleted or
moved) and while a token keeps it, and a group of the same id is written meanwhile by the
reference `getGroupRef` returns.

The items of a table are its rows outside a group and its groups, in their order; the members of
a group are its rows, in their order. Deleted rows are in neither. Besides these, a table gives two
listed orders, which leave out what holds a bit the user declares with `unlistedMask`
([section 9](#9-the-state-of-the-rows)):

- The listed items. A row outside a group is left out by the state of its row. A group is left
  out by the bits it gives its members (its group columns of `valueStates.groupFlags`, and
  `setGroupStates`), never by the states of its members: a group whose members are all left out
  stays an item, while the group itself is not left out. The state of a row holds the bits its
  group gives it as well, so a group is judged by the bits of the group, not by those of its rows
- The listed members of a group. A member is left out by the state of its row, the bits its group
  gives it included. A group whose members are all left out has no listed member

A group being there and a group of no member mean different things, and that is why the two orders
leave things out by different rules. A place in a listed order counts what is left in it.

The fields of a group follow the rule of the rows ([section 3](#3-named-columns)): a flag is
raised by `true` only, and `undefined` and `null` lower it. The fixed fields `id`, `parent` and
`key` are not taken off: each written is a string, and a `parent` a non-empty one, the id of a
table, as the `parent` of a row is; `undefined` and `null` are refused. A new group needs all
three, and a group there keeps them when the write does not give them, or does not select them. The
`id` of a group does not change, and no two groups the tables know have the same one.

A group is an item of its table while it has a member that is not deleted. A group deleted lets go
of nothing: its members stay in it until they are written another `parent` or deleted, and it is an
item until then.

The `key` of a row of a block of Tabane comes from the block: its head, then the suffixes of
the number of the block and of the number of the row (`V1111` for the first row of the first
block after the head `V`), or the key of its own the block gives it.

## 5. Pages, the delta and the rebuilt pages

A page never changes its shape. A value written that fits the row is written in place, and so
is a value taken off. These go to the delta of the table:

- A write that moves a row in the order (its `parent`, its `key`, or a field the user declares
  with `orderFields`)
- A new row, and a deleted row made again as a new row
- A row written with a shape of a dimension its page does not hold
- A shape given to a row without one, or taken off a row with one; a shape taken off a row
  without one changes nothing
- A value of a `value` column of `'page'` that the dictionary of its page does not hold (a value
  of a column of `'tables'` is written in place to any page: [section 3](#3-named-columns))

A new row needs its `parent` and its `key`, and nothing else: a column it is not given holds no
value. The rows of the delta are read and drawn from there at once, and the rebuilt page takes them
in. New rows are read at once as well, but an implementation may gather many of them outside the
delta until their pages are built: they are drawn from then on. The drawing side rebuilds the pages
(`rebuild(budget)`) and swaps them in (`swap()`) over the frames; until then the pages of before are
read and drawn. A user that draws nothing calls `writer.rebuildPages({ budgetMs })` instead, of the
main entry: it rebuilds and swaps in the pages for about that time (when it is omitted, until no
work is left but what a Worker or a drawing side has not finished), and gives whether work is left.
No page is rebuilt unless one of the two is called.

A deleted row stays in its page until the rebuilt page drops it. A few deleted rows alone do not
make a page due to be rebuilt; forgetting their ids (`forgetIds`) does. A user does not count on
putting back a row that no `RestoreToken` keeps. A row kept by a `RestoreToken` stays until the
token is let go of.

The tables are settled when the work that follows the writes is done: every row is in a page, but
for the deleted rows a `RestoreToken` keeps, and no page is left to rebuild. The pages of settled
tables keep two rules, in every implementation:

- The pages of a table follow from its live rows alone: their order, their ids and the numbers of
  their coordinates. How the rows came does not change them: in how many writes and `addPages`, in
  what order, over how many frames, and by what edits. Rows deleted and put back leave the pages of
  before
- No page is below half of a target, but the last page of a table

A live row is a row of the table that is not deleted. A deleted row still in a page, and the copy a
page still holds of a row moved elsewhere, are not live. Pages are the same when they are as many,
and each holds the same live rows in the same order. A table with no live row has no page, or one
page that holds only rows that are not live. A page is below half of a target when it holds
fewer than half of the target rows and fewer than half of the target coordinates. The targets are
the sizes an implementation builds its pages around; their values, and where it cuts the rows, are
its own, as long as it keeps the two rules.

kasane-ts cuts the rows into pages in one way, the same where it builds pages of new rows, where
it rebuilds them and where a Worker builds or merges them ([section 16](#16-workers)). This
way is kasane-ts's own, not a rule of Kasane. It cuts the live rows of a table in the order of the
table, from its head:

- The size of a page is the larger of its rows over the target rows (4,096) and its coordinates
  over the target coordinates (40,000). A page holds at most 1.25 times the target rows and at
  most the target coordinates, but for the pages past a limit the bullets below say
- The weight of a row is the larger of 1 over the target rows and its coordinates over the
  target coordinates. The hash of its id (that of `Page`) is mixed by the finalizer of
  MurmurHash3 (fmix32) before it is compared: ids that differ in their last character only have
  hashes that differ a little in their top bits, and compared as they are, rows next to each other
  would be candidates together. A row is a candidate for a cut when its mixed hash, over 2^32, is
  below its weight times a rate. The rate is 0.75 while the page with the row holds less than 0.85
  of the target rows and less than 0.85 of the target coordinates, and 6 once it holds 0.85 of
  either: a target's worth of weight holds that many candidates on the average. With few
  candidates before a page is near its target and many after, few pages reach a limit without a
  candidate, as in the normalized chunking of FastCDC. The rate changes below the target because a
  page holds at most the target coordinates, and a page cut by its coordinates has no room after
  the target. The weights only choose the candidates; the size and the limits of a page are as
  the bullet above says
- A page is cut after a candidate once it is half of a target or more, and before a row that
  would take it past a limit once it is half of a target or more. A page below half of a target
  takes the next row, even past a limit
- The rows after the last cut are the last page of the table, whatever their size: the last page
  may be below half of a target
- So a page past a limit holds a row of more than half of the target coordinates: a page below
  half of a target that took it
- A row that is not live weighs nothing, is no candidate, and is in the page of the live row
  before it (the first page at the head). When no row is live, all of them are one page

As the cuts come from the ids, a row put in or taken out moves the cuts near it only: once a cut
after a candidate falls where it fell before, every cut after it is where it was. A cut before a
row past a limit falls where the cut before it falls, and moves with it; the rates above keep such
cuts few.

kasane-ts also cuts rows that it does not know to end the table, when more rows may come after
them in the order of the table. It cuts them as above, but leaves the rows after the last cut in no
page: their page may take the rows that come. The end of the table moves no cut: when the table
ends with no more rows, the rows after the last cut are its last page. So the ready cuts are the
cuts given, less the one at the end of the rows cut, if any (their last row a candidate): that cut
stays whatever rows come, but is left out so that rows are left after the last ready cut. When
rows are added that all come after the rows cut in the order of the table, and the rows are cut
again, the ready cuts stay where they are: each cut follows from the rows from the head of the
table up to the row after it, and the end of the table moves no cut. A row added before the end of
the rows cut is put in as any row, and moves the cuts near it.

## 6. The dimensions of rows and of pages

The dimensions of a row are those of its points: `xy`, `xyz`, `xym` or `xyzm`.

- The dimensions of a row come from one place the user declares, `rowDimensions`, given to
  `createTables` beside `columns`: a `value` column (`column`), and a function (`getDimensions`)
  that gives the dimensions of a value of it. Kasane never takes the dimensions of a row from its
  points. Without `rowDimensions`, every row is `xy`
- `getDimensions` is asked once per value, not once per row, and once for the rows without a value,
  with `undefined`. It gives the same dimensions for the same value every time: Kasane keeps what it
  gave, and may ask again about a value when the values it met are thousands
- Values carry the points of a row with exactly the dimensions of the row, and NaN for a value
  the point does not have. A point of another number of values is refused. A row reads the same
  way: its points have the values of its dimensions, NaN among them, whatever its page holds
- A write that gives a row that has a shape other dimensions gives it a shape too; without one it
  is refused, as the points of the row would not be those of its dimensions. Another value of the
  same dimensions is written alone. A row without a shape is given any dimensions
- Rows of any dimensions are in one table, and a row moves to any table with its dimensions
- The dimensions of a page are those of its rows that have a shape together (deleted rows
  included), set when the page is built, and kept until it is rebuilt. A page of rows of `xy` only
  holds two values per point, whatever the other pages hold
- A row written with a shape of a dimension its page does not hold goes to the delta, and the page
  is rebuilt. A row of fewer dimensions than its page is written in place, NaN at the others
- Values held as columns (`ShapeValues`) carry the points of all their rows in one set of
  dimensions. Read, they are the dimensions of the rows read together, with NaN for a value a
  row does not have. Written, each point is written in the dimensions of its row: NaN for a
  dimension of the row the values do not have; a value of a dimension the row does not have is
  refused, and NaN there is left out
- When a page holds a `z` and none of the rows that will stay in the rebuilt page has one, the page
  is due to be rebuilt, with fewer dimensions; and so with an `m`. A row a `RestoreToken` keeps
  stays

## 7. Two writers and one owner

Writing goes through two writers:

- The writer of Kasane (`TablesWriter`) writes the tables: `writeRows`, `writeGroups`, `addPages`,
  `getRowRefWithDeleted` (the row of an id, deleted or not), `allocateRowRefs`, `forgetIds`,
  `createRestoreToken`, `release`, `clear`, `setRowStates`, `setGroupStates`, `rebuildPages` and
  `refreshBBoxes`. The reading side, given to every reader, changes nothing. Its options are those
  of Kasane (a `RestoreToken` as a number)
- The user wraps it in a writer of its own words, which opens its transaction, reads the values
  before the write, reads what the write moves in the order, keeps what Kasane does not (the names
  of groups), gives the write mark, and makes its notification from what Kasane returns

There is one owner of the writing in every setup: the writer of Kasane is called only by the
user's wrapper, and the wrapper only by the one part of the user that applies the changes of
the document (the edits of this device, and the changes a sync brings).

## 8. The write mark

The write mark is a number that only goes up. The user keeps it and gives it to Kasane at the
start of each frame that writes values (`setWriteMark(mark)` of `@sakuzu/kasane/render`). The
writer of Kasane stamps it, in its one place that writes values, on every row it writes and on
the pages whose content changed. Kasane does not know frames or transactions: it refuses a
mark below the one before (`invalidState`).

- A mark is 32 bits per row: 0.4 MB for 100,000 rows
- A change of the state of rows (`setRowStates`, `setGroupStates`) raises the state version, not
  the write mark
- A page made outside a write (a rebuilt page swapped in) is a new page, another object,
  which may have the reference and the mark of the page whose place it takes

What the drawing keeps of a row, with the mark it was made at, is still good while the mark there is
the same. What it keeps of a page, it keeps by the page itself (the object, not the reference) with
the mark, and that is good while the page is there and its mark is the same.

## 9. The state of the rows

Each page keeps a copy of 16 bits per row, made from four sources:

- The bits of Kasane: deleted, read from the delta, waiting for a rebuilt page. They are
  constants of `@sakuzu/kasane/render`
- Bits per row the user declares (`rowStateBitCount`; up to 8 of them take one byte per row, and
  there are 13 at most, with those of the groups and of `valueStates`), set with
  `setRowStates(rows, mask, bits)`. They are the lowest bits
- Bits per group, above those, set with `setGroupStates(groups, mask, bits)`: Kasane sets them on
  the runs of the members of the groups
- Bits from values the user declares: a `flag` column of the rows and a bit, a `flag` column of
  the groups and a bit of their members, a set of values of a `value` column each page keeps and
  a bit (`valueStates`: `rowFlags`, `groupFlags`, `columnValues`). The values of a set are
  compared by their canonical bytes, once per value of the dictionary of a page, not once per
  row; `undefined` in a set stands for the rows that hold no value

The user gives the bits their meaning. `hiddenMask` (a mask) declares the bits that leave a row out
of the visible rows (`listVisibleRowRefs`, whose version `getVisibleRowsVersion` gives).
`unlistedMask` (a mask) declares the bits that leave a row or a group out of the listed orders
([section 4](#4-tables-groups-parent-and-key)). The two are declared apart: a row may be left
out of the visible rows and stay listed (a row the user hides on this device only is not drawn but
still listed), and the other way round. Both take bits the user declares, not the bits of Kasane;
Kasane only compares the bits, and their meaning is the user's. A change of the bits of
`unlistedMask` moves the listed orders as a write moves the order: the next read gives the new
order. The copy is made from the sources, never the other way round, so a page built again makes
its copy again and the state stays with the rows.

## 10. RestoreToken

`writer.createRestoreToken()` gives a token, a number, to pass with a write
(`{ restoreToken: token }`). The rows and the groups that write deletes stay as they were, so that
writing them not deleted puts them back where they were. `writer.release(token)` lets go of them;
`onRelease` is called only then, with the references of the rows let go of. The rows deleted without
a token are in what the write returns, and the user forgets their ids. Kasane holds no limit of
tokens or of bytes: when to let go is the user's choice.

A deleted row stays in its page, with its reference and its key. A write of the row says what
becomes of it:

- Written not deleted (`deleted` of 0), it comes back where it was, as it was, with the fields
  written over it
- Written deleted (`deleted` of 1), it stays deleted and takes the fields written; it has them when
  it comes back
- Written without `deleted`, it is made again as a new row by its reference, of the fields written
  alone ([section 5](#5-pages-the-delta-and-the-rebuilt-pages)): it needs its `parent` and its
  `key`, and is refused without them. It leaves the token, which lets go of it without calling
  `onRelease` for it

## 11. The change of rows

Every call of the writer that writes rows returns a `RowsChange`: per table, a `TableRowsChange`
of the references of the rows created, written and deleted, the fields written to them (a field
selected is among the fields of a table when the write selects it for a row of that table), and,
per `value` column of objects, the keys whose values changed (`changedKeys`). `clear` returns that
the tables were emptied.

A row is in the change when the write writes something to it: a field given without a selection,
a field selected for the row, or the deletion. A row given whose fields are all not selected for
it is not written, so it is in no table of the change.

Kasane has no `onChange`. Gathering the changes of a frame or a transaction, and notifying them,
is the user's.

## 12. The gate before a read

`beforeRead` is a function of the user that Kasane calls before each read through the reading
side: each read of `Tables` itself (`readValues`, `getRowRef` and the others), each read of a view
of a table, a view kept from before included, and each batch of a scan. A scan
(`tables.scan(options)`) is read once with `for...of`; a scan read again is a new call. A user that
writes over several tasks finishes the write there, so that what is read is what the write leaves.

## 13. The main entry and `/render`

`@sakuzu/kasane` is the main entry, kept by semantic versioning. It has the tables
(`createTables`, `Tables`, `TableView`, `TablesWriter`), the values (`RowValues`,
`createRowValues`, `ShapeValues`, `createShapeValues`, `ReadValuesOptions`, `RowsChange`,
`TableRowsChange`), the building of pages in a Worker
(`createPageBuilder`, `mergePages`, `transferList`, `Page`), the box `BBox`
(`[minX, minY, maxX, maxY]`), the coordinate system `CoordinateSystem`, and `KasaneError`. Its
`Page` shows only the length, the references of the rows (`rows`), their ids, the hashes of the
ids, and their groups (`groups`). Its types never name those of `/render`.

A `TableView` reads the items of its table in their order (`itemCount`, `listItems`) and the
members of a group in their order (`countGroupMembers`, `listGroupMembers`), by their places.
`TableView.listed` has reads of the same names and arguments over the listed orders
([section 4](#4-tables-groups-parent-and-key)), and its places are the places in the listed
orders. Without `unlistedMask`, they read as the orders of the table.

The items are read by the keys last written: a group given a new key is read at its new place at
once, as `Tables.getGroupKey` reads the key, in the listed orders too. The rows of its members are
drawn, and read by `listRowRefs`, where they were until the pages are rebuilt in the new order.

`@sakuzu/kasane/render` is for the side that draws. It is experimental, and may change in a
minor release, so a user of it depends on one minor version (`~1.0.0`). `listPages(tables)`
gives `Pages`:

- The columns of the pages, read without a copy (`PageData`), and the value of a row of a
  `value` column each page keeps as the drawing reads it again and again (`pageValue`): made
  once per value of the page, shared and frozen
- Where the row of a reference is read
- The groups, the dictionaries, and the keys of groups written and not yet in the order
- `setWriteMark`, and the marks of the rows and of the pages
- The rebuilt pages: `rebuild(budget)`, `swap()`, and whether work is left
- The rows by a box, `refreshBBoxes()`, and `walkItems(tableId)` over the items in their order
- The numbers of a diagnosis (the rows of the delta, the rebuilt pages, the bytes written in
  place)
- The constants of the bits of Kasane, and the reader of the shape columns

## 14. Errors

For what its types allow, Kasane throws only `KasaneError`, of one of the codes `invalidInput`,
`notFound`, `alreadyExists`, `invalidState` and `unsupportedFormat`. An error of Tabane thrown
inside Kasane is wrapped with the code of the same reason, keeping it as the cause.

A write that throws changes nothing. `writeRows`, `writeGroups`, `allocateRowRefs`, `addPages`
and the `addRow` of a page builder check every value they write before they change anything (a field
of a row a write does not select is not checked, as it is not written): when they throw,
the rows, their values, the ids, the dictionaries and their uses are as they were, and the
drawing side is told nothing. A write that does not throw leaves no value a read throws on
later. They refuse as `invalidInput`:

- A string with a lone surrogate: an id (bytes that are not well-formed UTF-8 for
  `allocateRowRefs`), a `parent`, a `key`, a key of a `struct` column, and every string and every
  key of an object in a value. Such a string has no UTF-8, and a U+FFFD in its place would change
  it unseen
- A value of arrays and objects nested deeper than 32 levels
- A value of a `shape` column that is not a shape of the column. `undefined` and `null` are not
  refused: they take the shape off ([section 3](#3-named-columns))
- A shape whose points do not have the dimensions of their row, a row that has a shape given other
  dimensions without a shape, a value of the column of `rowDimensions` for which `getDimensions`
  does not give `xy`, `xyz`, `xym` or `xyzm`, and a page whose points are not of the dimensions of
  its rows ([section 6](#6-the-dimensions-of-rows-and-of-pages))
- A new row without its `parent` or its `key`, a deleted row written without its deletion among
  them, as it is made again as a new row; and a new group without its `id`, `parent` or `key`
- A `parent` written that is not a non-empty string, a `key` written that is not a string, and of
  a group a `parent` written that is not a non-empty string and an `id` or a `key` written that is
  not a string: `undefined` and `null` keep nothing, as what is not written is kept
- Values that name a row twice, and a patch of groups that names a group twice: a write gives
  each row its fields at once
- A group whose reference is negative, and an `id` written to a group that has another one
- A selection (`selected`) that is not a `Uint8Array` of one entry per row or group, or that
  selects a field the write does not give, or the deletion

An `id` written to a group that is the id of another group is refused as `alreadyExists`.

`createTables` refuses as `invalidInput` a `rowDimensions` whose `column` is not a `value` column of
the tables.

An id with a lone surrogate is the id of no row: `getRowRef` and `getRowRefWithDeleted` give
undefined for it.

What a function of the user throws is the user's, and Kasane lets it through as it is: the
listeners, `onRelease`, `beforeRead`, the `CoordinateSystem` (`writeBBox`, `getSortKey`),
`rowBBoxes`, `rowDimensions.getDimensions`, and the work given to `scheduleIdleWork`.

A user wraps `KasaneError` into its own error type at the edge of its own entry, keeping the
code and the cause.

## 15. Boxes and the coordinate system

- The box of a row is `[minX, minY, maxX, maxY]` of its points by default. The spatial index
  and the ranges use x and y only
- The `CoordinateSystem` says how the box and the key of the spatial index are made; the
  default is the plane
- A row without a shape has no box: it meets no range and is in no spatial index, whatever the
  user gives, and nothing the user gives is asked for its box
- A row whose box comes from more than its points gives its box with `rowBBoxes`, an option of
  `createTables` (`RowBBoxes`). The user names a `value` column (`column`) that tells such rows
  apart; Kasane reads no other meaning in it, and refuses as `invalidInput` a name that is not one
  of a `value` column. `hasBBox(value)` says whether the rows that hold a value of the column
  (`undefined`: those that hold none) give their box; the other rows keep the box of their points.
  `writeBBox(row, out)` writes the box of a row that gives it to `out` as
  `[minX, minY, maxX, maxY]`, and gives false for a row that has no box (it meets no range). The
  row is read as a `RowRead`: `getValue(field)` gives the value of a column, or of a key of a
  `struct` column as `<column>:<key>`, and `getShape()` the form of its shape (a `ShapeForm` of
  Tabane), its row there and the dimensions. Both functions are asked each time the box of a row is
  made, and their answers are not kept. When what such boxes depend on changes, what `hasBBox`
  answers included, the user calls `refreshBBoxes()` of the writer (`TablesWriter`)
- `scheduleIdleWork` says when Kasane runs its work; the work is Kasane's

## 16. Workers

A Worker builds pages (`createPageBuilder`: `addRow` takes a `RowInput`, the id, the `key`, the
group (`group`, a reference a `GroupEntry` gives), the values of the columns by the rule of a
write ([section 3](#3-named-columns): a column not named, or named `undefined`, holds no
value) and whether the row is deleted, and `finish` gives the pages; a `GroupEntry` is the
reference, the id and the `key` of a group) and merges them (`mergePages`), then sends them
without a copy
(`transferList(pages)`, every typed array of the pages, whatever their columns). The `parent` of
a row comes from where the pages are added: the table, or its group. A page built in a Worker
holds -1 as the references of its rows until the tables give them. A `TablesWorker` runs the
large merges and the rebuilds off the main thread.

A builder also gives pages as its rows come (`finishReady`), for a user that adds the rows of a
table in runs of its order, as the blocks of a table it opens, without knowing how large a page is.
Every page `finishReady` gives ends where the end stays as long as every row added afterwards comes
after the rows the builder holds in the order of the table. The rows after the last page given stay
in the builder, and a call may give no page. `listHeldRowIds` gives the ids of the rows added that
no page given holds yet. `finish` gives the pages of the rows the builder still holds, the end of
its rows taken as the end of the table. So the runs of a table each given in `finishReady`, and the
last in `finish`, are given in the pages of the rows built at once. Rows may still be added after
pages are given, an id once whether its row was given or not. A row added that comes before the
rows of a page given is not lost: it is given in a later page, whose rows then overlap those of the
page given in the order of the table, and the tables take that page in too, its rows through the
delta. Where the pages given end is the builder's own work, not a rule: the tables count the pages
they take in and cut again those that are not cut as the rows of their table, so that pages given
otherwise, the overlapping ones among them, cost the tables more work and leave the same pages once
it is done. kasane-ts ends the pages it gives so at the ready cuts ([section
5](#5-pages-the-delta-and-the-rebuilt-pages)).

A merge (`PageMerge`) names the pages it takes rows from (`sources`), the rows (`sourceRows`,
two numbers each: the source and the row there), and the columns the pages were built with
(`columns`, the declaration `createPageBuilder` takes): the declaration, not the shape of a
page, says what each column of a page is: every page built or merged holds the numbers of a
column of `'tables'`, and a page holds no array of a column of `'page'` none of its rows holds
a value of ([section 3](#3-named-columns)). The columns are a plain object of strings and
objects, which `structuredClone` copies, so a merge is posted to a Worker as it is. The tables
put their own columns into every merge they make. What the drawing makes of a page to read it
(`pageValue`) is not part of the page: a page posted carries its arrays only.

The dimensions of the rows are declared to a builder as to the tables: a Worker that builds pages
gives `createPageBuilder` the same `rowDimensions`, a function of its own code, as a function is
not posted. It gives the same `coordinateSystem` too, or the boxes of the rows are made on the
plane. A merge carries the dimensions of the rows it takes instead (`rowDimensionMasks`, a
`Uint8Array` of a number per row taken: 0 for `xy`, 1 for `xyz`, 2 for `xym`, 3 for `xyzm`), so
that a page merged holds the dimensions of its rows and no other. Without them, a page merged holds
the dimensions of the pages its rows come from.

A merge may say where its rows are cut into pages (`ends`, an `Int32Array`): the end of each
page (the row after its last), as a place among the rows in the order they are merged in (that
of the table, or the order given when `isSorted` is true). Every end is above 0 and above the one
before it, and the last is the number of rows; ends that are not so are refused as
`invalidInput`. Without them, the merge cuts the rows as the builder does: in the way of
kasane-ts ([section 5](#5-pages-the-delta-and-the-rebuilt-pages)), the end of the rows being
the end of the table, and a deleted row not live. `targetRows` and `targetVertices` (of the
builder and of a merge) are the target sizes of that way, not the largest pages. A
`TablesWorker` builds and merges with `createPageBuilder` and `mergePages` of the same version of
kasane-ts as its tables, so that the pages of the Worker are cut as the tables cut theirs: a page
of another version may be cut otherwise.

What a `TablesWorker` is given is still read by the tables: it is copied to the Worker, not moved.
Every call answers, with the pages of exactly the rows given or with a refusal: a rejection, a
throw, or anything else than pages of as many rows, with the columns of the tables and an entry of
each for every row. The rows refused are not lost. The refusal is written to the console, and the
tables merge or build those rows on the main thread, a merge or a build a step of the budget of the
frames, as tables without a `TablesWorker` do; the work after it is handed to the Worker again. So
the work ends though the Worker refuses every time. The contents of the pages are not checked: a
Worker that answers other rows or values than those of the rows given is outside of this promise.
The tables wait for a call that does not answer: the user answers for a Worker that stopped, with a
rejection.
