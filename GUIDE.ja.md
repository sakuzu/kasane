# Kasane のガイド

[English](GUIDE.md)

このガイドは、1 つの建物を例にして、Kasane の使い方を順に追います。Tabane のブロックを読み込み、値を
読み、変え、消すところまでを扱い、最後に元にある考え方を説明します。ここに新しい規則はありません。
[SPEC.md](SPEC.md) (英語) と食い違う所があれば、SPEC.md が正しいと考えてください。Kasane が何を
する物か、どんな用途に向くかは、[README.ja.md](README.ja.md) にあります。

コードは [kasane-ts](https://github.com/sakuzu/kasane-ts) を使う TypeScript です。上から順につなげると、
そのまま動く 1 つのプログラムになります。

## 1 つの建物を追う

元のデータでは、建物は次のように書かれています。

```json
{"type":"Feature","id":"b1","properties":{"name":"Building 1","height":12.5},"geometry":{"type":"Polygon","coordinates":[[[139.7671,35.6812],[139.7675,35.6812],[139.7675,35.6815],[139.7671,35.6815],[139.7671,35.6812]]]}}
```

### 表を作る

書く列に名前を付けます。宣言は、全部の表に対して 1 度だけです。列の型は Tabane と同じ 4 つで、
`shape` (点)、`flag` (立っているか、いないか)、`value` (行ごとに 1 つの値)、`struct` (行ごとに 1 つの
オブジェクト) です。

```ts
import { createPageBuilder, createRowValues, createTables } from '@sakuzu/kasane';
import { listPages } from '@sakuzu/kasane/render';
import { readBlock, readRows, writeBlocks } from '@sakuzu/tabane';

const columns = { geometry: 'shape', fid: 'value', properties: 'struct' } as const;
const { tables, writer } = createTables({
  columns,
  rowStateBitCount: 1, // 行ごとに 1 ビット。意味は自分で決める。ここでは「この端末で隠した」
  hiddenMask: 0b1, // 見える行から外すビット
  onRelease: (rows) => writer.forgetIds(rows), // トークンが手放した、消えた行
});
const pages = listPages(tables); // 描く側が読む物
```

`tables` は読む側で、読む人は誰でも持てます。`writer` は書く側で、プログラムの 1 か所だけが持ちます。

### ブロックを表に読み込む

Kasane はファイルを読みません。ここでは、建物とその隣の建物を Tabane のブロックから読み込みます。
ブロックは、まずこのプログラムが自分で書きます。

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

ページビルダーは、行を表の順に並べてページに切ります。表は、そのページをコピーせずに取り込みます。
ここでは、ブロックの行を `buildings` という表に入れます。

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

1 行目の key は `V1111` です。stem の `V` に、ブロックの接尾辞と行の接尾辞が続きます。表の行は、key を
バイトごとに比べた順に並びます。

行には、それぞれ参照が付きます。参照は番号で、表を開いている間は変わりません。

```ts
const b1 = tables.getRowRef('1AAAAAAAAAAAA-1') as number;
const b2 = tables.getRowRef('1AAAAAAAAAAAA-2') as number;
```

### 値を書く

建物の高さを 15 に変えます。`struct` の列の項目は `<列の名>:<項目名>` と書きます。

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

この値は元の場所に収まるので、その場で書き換わります。書かれるのは、渡した物だけです。`[undefined]`
を渡すと高さを外し、`[null]` を渡すと高さが null になります。

1 回の書き込みで、行ごとに違う欄を書く事もできます。欄ごとに、書く行を `selected` で選びます。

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

選んでいない行の欄は書かれないので、そこにある `undefined` は何も外しません。書き込みは、何かを書く
前に全部を確かめます。全部を書くか、何も書かないかのどちらかです。

### 印と変わった物

`writer` は誰にも知らせません。変わった物を返すので、プログラムが自分の形式で通知します。

描く側は、ページから作った物を、その時の書き込みの印と一緒に持っておきます。ここではページの印が 2 に
なり、作った時の印 1 より大きいので、描く側は作り直しが要ると分かります。ほかのページの印は前のまま
なので、そこから作った物はそのまま使えます。

### 行を読む

```ts
const read = tables.readValues(Int32Array.of(b1), ['fid', 'properties:height', 'geometry']);
console.log(read.fields.get('fid')); // ['b1']
console.log(read.fields.get('properties:height')); // [15]
console.log(tables.listKeys('properties', Int32Array.of(b1))); // 'name' と 'height'
```

今ある行から読んだ物は、そのまま書き戻せます。行が値を持たない欄は `undefined` と読めます。それを書き戻すと、値を
外します。

たくさんの行は、行ごとの形を作らずに、列で読めます。

```ts
const before = tables.readValues(Int32Array.of(b1, b2), ['geometry'], { shapes: 'columns' });
const shapes = before.shapes?.get('geometry');
console.log(shapes?.forms.length); // 1。どちらも Polygon で、深さは 2
console.log(shapes?.forms[0].points.length); // 20。10 個の点の x と y
```

### この端末でだけ隠す

行の状態は、値とは別の物です。保存したり送ったりする中身には入りません。このプログラムは、行ごとに
1 ビットの状態を宣言し、そのビットが立った行を見える行から外すと決めました。

```ts
const everywhere = [-Infinity, -Infinity, Infinity, Infinity] as const;
writer.setRowStates(Int32Array.of(b1), 0b1, 0b1); // mask 0b1 のビットを 0b1 にする
console.log(tables.get('buildings')?.listVisibleRowRefs(everywhere).length); // 1
writer.setRowStates(Int32Array.of(b1), 0b1, 0);
```

### 消して戻す

消す行を `RestoreToken` で残しておけます。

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

writer.writeRows(deletion(0)); // 元の場所に、元のとおり戻る
console.log(tables.getRowRef('1AAAAAAAAAAAA-1') === b1); // true
writer.release(token);
```

取り消しが要らなくなったら、`release` で手放します。まだ消えている行があれば、その行を渡して
`onRelease` が呼ばれます。その行の id は、忘れてかまいません。トークンを渡さずに消した行では呼ばれない
ので、消した後に自分で id を忘れてください。

### ページを作り直す

新しい行、並び順の中で動いた行、元の場所に収まらない形は、ページの横 (delta。新しい行が多ければ別の所) に置かれ、すぐに
読めます。ページを作り直すと、ページに取り込まれます。

```ts
const rebuild = () => {
  if (writer.rebuildPages({ budgetMs: 8 })) setTimeout(rebuild);
};
rebuild();
```

作り直す前も後も、同じ行が読めます。描く側があるプログラムは、代わりに `@sakuzu/kasane/render` の
`rebuild` と `swap` を、描くたびに呼びます。

## 元にある考え方

### 列をページに持つ

1 つのページは、数千の行を型付き配列で持ちます。配列は、列ごとに 1 つか数個です。1 つの列を読む時は、
その列の配列だけに触れ、行ごとのオブジェクトを作りません。変更の手間もページの大きさまでに収まり
ます。作り直すのはページとその隣だけで、表の全部ではありません。

### 参照

id は文字列で、調べるのは 1 度だけです。その後は、行を番号で扱います。番号は、行が別の表に移っても、
ページを作り直しても変わりません。Kasane の外に行ごとの値を持つ時は、この番号で引きます。

### その場で書くか、delta に置くか

編集の多くは、元の場所に収まる値を変えるだけです。その場で書き換えるので、行をドラッグしている間に
ページを作り直す事はありません。収まらない物は delta に置くので、書き込みは作り直しを待ちません。

### ページの切れ目は行で決まる

行をどこでページに切るかは、消していない行の id と大きさで決まります。どんな順で届いたかには依りま
せん。どんな編集をしても、行が同じならページも同じになります。行を 1 つ足しても、動くのは近くの
切れ目だけです。

### 意味は使う側が決める

Kasane が値について調べるのは、2 つの値が同じかどうかだけです。列の意味も、状態のビットの意味も、
x と y が何を測った物かも知りません。行の範囲は、別の `CoordinateSystem` を渡さなければ、平面の上で
計算します。

## 3 つの使い方

同じ Kasane を、平面の地物、地球儀、ホワイトボードに使えます。

- 平面の地物を扱うライブラリーは、`type`、`style`、`geometry`、`properties` のような列を宣言し、
  レイヤーを 1 つの表として持ちます。点より広く描く行の範囲は、`rowBBoxes` で渡します
- 地球儀は、行を木の形で持ちます。木の中の場所は `parent` と `key` で表します。行の次元は、行の値から
  決めて `rowDimensions` で渡します
- ホワイトボードは、ペンの筆圧を点の 3 つ目の値として持ちます。それを示す列を `rowDimensions` で
  名指します

どれも、それぞれの用語に合わせた API で表を包んで使います。入れ物の入れ子は、今は 2 段です。グループは表の中にあり、行は
表かグループの中にあります。
