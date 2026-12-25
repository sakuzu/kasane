# A guide to Kasane

[日本語](GUIDE.ja.md)

This guide follows one building through Kasane, from a block of Tabane to a read, a change and a
deletion, then gives the ideas behind it. It restates [SPEC.md](SPEC.md) and adds no rule of its
own: where the two seem to differ, SPEC.md is right. For what Kasane is and when to use it, see
[README.md](README.md).

The code is TypeScript, for [kasane-ts](https://github.com/sakuzu/kasane-ts). The pieces, one after
the other, are one program that runs.

## One building, from a block to a read

The building, as a source gives it:

```json
{"type":"Feature","id":"b1","properties":{"name":"Building 1","height":12.5},"geometry":{"type":"Polygon","coordinates":[[[139.7671,35.6812],[139.7675,35.6812],[139.7675,35.6815],[139.7671,35.6815],[139.7671,35.6812]]]}}
```

### The tables

You name the columns you write, once for all the tables. A column has one of the four types of
Tabane: `shape` (points), `flag` (set or not), `value` (one value per row) and `struct` (an object
per row).

```ts
import { createPageBuilder, createRowValues, createTables } from '@sakuzu/kasane';
import { listPages } from '@sakuzu/kasane/render';
import { readBlock, readRows, writeBlocks } from '@sakuzu/tabane';

const columns = { geometry: 'shape', fid: 'value', properties: 'struct' } as const;
const { tables, writer } = createTables({
  columns,
  rowStateBitCount: 1, // a bit per row, of a meaning of ours: hidden on this device
  hiddenMask: 0b1, // the bits that leave a row out of the visible rows
  onRelease: (rows) => writer.forgetIds(rows), // deleted rows a token let go of
});
const pages = listPages(tables); // what the side that draws reads
```

`tables` is the reading side, and every reader may hold it. `writer` is the writing side, and one
part of the program holds it.

### The block read into the tables

Kasane reads no file. Here the building and its neighbor come from a block of Tabane, which the
program writes itself first:

```ts
const box = (x: number, y: number) => ({
  name: 'Polygon',
  depth: 2 as const,
  points: [[[x, y], [x + 0.0004, y], [x + 0.0004, y + 0.0003], [x, y + 0.0003], [x, y]]],
});
const [block] = writeBlocks({
  parent: 'buildings',
  stem: 'V',
  columns,
  rows: [
    {
      id: '1AAAAAAAAAAAA-1',
      values: {
        geometry: box(139.7671, 35.6812),
        fid: 'b1',
        properties: { name: 'Building 1', height: 12.5 },
      },
    },
    {
      id: '1AAAAAAAAAAAA-2',
      values: { geometry: box(139.7702, 35.6841), fid: 'b2', properties: { name: 'Building 2' } },
    },
  ],
});
```

A page builder puts rows in the order of their table and cuts them into pages, and the tables take
the pages without a copy. Here the rows of the block go to the table `buildings`:

```ts
pages.setWriteMark(1);
const builder = createPageBuilder({ columns });
for (const page of readBlock(block.content)) {
  for (const { id, key = '', values = {}, deleted } of readRows(page)) {
    builder.addRow({ id, key, values, deleted });
  }
}
const added = writer.addPages('buildings', builder.finish());
console.log(added.rows.tables.get('buildings')?.created.length); // 2
```

The first row has the key `V1111`: the stem `V`, then the suffix of the block and that of the row.
Keys order the rows of a table, compared byte by byte.

Each row gets a reference, a number that stays with it while the tables are open:

```ts
const b1 = tables.getRowRef('1AAAAAAAAAAAA-1') as number;
const b2 = tables.getRowRef('1AAAAAAAAAAAA-2') as number;
```

### A value written

The height of the building becomes 15. A key of a `struct` column is named `<column>:<key>`:

```ts
pages.setWriteMark(2);
const written = writer.writeRows(
  createRowValues({
    rows: Int32Array.of(b1),
    fields: new Map([['properties:height', [15]]]),
  }),
);
console.log(written.rows.tables.get('buildings')?.fields); // Set { 'properties:height' }
```

The value fits the row where it is, so it is written in place. What is given is written, and only
that: `[undefined]` would take the height off the building, and `[null]` would make null its height.

One write gives each row its own fields by selecting the rows of a field (`selected`):

```ts
writer.writeRows(
  createRowValues({
    rows: Int32Array.of(b1, b2),
    fields: new Map<string, unknown[]>([
      ['properties:height', [15, undefined]],
      ['geometry', [undefined, box(139.7703, 35.6842)]],
    ]),
    selected: new Map([
      ['properties:height', Uint8Array.of(1, 0)],
      ['geometry', Uint8Array.of(0, 1)],
    ]),
  }),
);
```

A field of a row not selected is not written, so the `undefined` there takes nothing off. The write
is checked whole before anything is written: it writes everything, or nothing.

### The mark and the change

The writer notifies no one. It returns what changed, and your program tells its own listeners in its
own words.

A side that draws keeps what it made of a page with the write mark of then. The page now holds the
mark 2, above the mark 1 the drawing made it at, so the drawing knows to make it again. The other
pages hold their marks of before, and what was made of them is kept.

### The row read

```ts
const read = tables.readValues(Int32Array.of(b1), ['fid', 'properties:height', 'geometry']);
console.log(read.fields.get('fid')); // ['b1']
console.log(read.fields.get('properties:height')); // [15]
console.log(tables.listKeys('properties', Int32Array.of(b1))); // 'name' and 'height'
```

What is read of a row that is there can be written back as it is. A field the row holds no value of
is read as `undefined`, and written back it takes the value off.

Many rows are read as columns instead, without a shape per row:

```ts
const before = tables.readValues(Int32Array.of(b1, b2), ['geometry'], { shapes: 'columns' });
const shapes = before.shapes?.get('geometry');
console.log(shapes?.forms.length); // 1: both are of the form Polygon, depth 2
console.log(shapes?.forms[0].points.length); // 20: x and y of 10 points
```

### The row hidden on this device

A state of a row is not a value: it is not part of what you would save or send. The program declared
one bit of state per row, and that it leaves a row out of the visible rows:

```ts
const everywhere = [-Infinity, -Infinity, Infinity, Infinity] as const;
writer.setRowStates(Int32Array.of(b1), 0b1, 0b1); // under the mask 0b1, the bits 0b1
console.log(tables.get('buildings')?.listVisibleRowRefs(everywhere).length); // 1
writer.setRowStates(Int32Array.of(b1), 0b1, 0);
```

### The row deleted and put back

A `RestoreToken` keeps the rows a write deletes:

```ts
const token = writer.createRestoreToken();
const deletion = (deleted: 0 | 1) =>
  createRowValues({
    rows: Int32Array.of(b1),
    fields: new Map(),
    deleted: Uint8Array.of(deleted),
  });

writer.writeRows(deletion(1), { restoreToken: token });
console.log(tables.getRowRef('1AAAAAAAAAAAA-1')); // undefined

writer.writeRows(deletion(0)); // as it was, where it was
console.log(tables.getRowRef('1AAAAAAAAAAAA-1') === b1); // true
writer.release(token);
```

When the undo is no longer needed, `release` lets go of what the token keeps. `onRelease` is then
called with the rows still deleted, whose ids may be forgotten. It is not called for rows deleted
without a token: forget their ids once they are deleted.

### The pages rebuilt

New rows, rows moved in the order and shapes that do not fit their place are kept beside the pages,
in the delta of their table or, when many rows are new, apart from it, and are read at once. The
pages take them in when they are rebuilt:

```ts
const rebuild = () => {
  if (writer.rebuildPages({ budgetMs: 8 })) setTimeout(rebuild);
};
rebuild();
```

The rows read the same before and after. A side that draws calls `rebuild` and `swap` of
`@sakuzu/kasane/render` in its frames instead.

## The ideas behind it

### Columns in pages

A page holds a few thousand rows as typed arrays, one or a few per column. A reader of one column
touches only its arrays, and no object is made per row. Pages also bound the work of a change: what
is rebuilt is a page and its neighbors, not the table.

### References

An id is a string, and is looked up once. After that the row is a number, which stays the same when
the row moves to another table and when its page is rebuilt. Values kept outside Kasane are kept by
that number.

### Written in place, or in the delta

Most edits change a value that fits where it is. They are written in place, so a drag of a row does
not rebuild its page. What does not fit goes to the delta, so that a write never waits for a
rebuild.

### Pages that follow from the rows

Where the rows are cut into pages follows from the ids and the sizes of the live rows, not from how
they came. The same rows end in the same pages after any edits, and a row put in moves only the cuts
near it.

### The user gives the meaning

Kasane reads only whether two values are the same. It does not know what a column means, what a bit
of state means, or what x and y measure. The boxes of rows are made on the plane unless you give
another `CoordinateSystem`.

## Three uses

The same Kasane serves features on a plane, a globe and a whiteboard.

- A library of features on a plane declares columns such as `type`, `style`, `geometry` and
  `properties`, and holds a layer as a table. It gives the boxes of the rows that draw more than
  their points (`rowBBoxes`)
- A globe holds a tree of rows, which `parent` and `key` place, and gives the dimensions of its rows
  from a value of each (`rowDimensions`)
- A whiteboard keeps the pressure of a pen as a third value of each point, and names the column that
  says so with `rowDimensions`

Each wraps the tables in its own words. Containers nest two deep today: a group in a table, and a
row in either.
