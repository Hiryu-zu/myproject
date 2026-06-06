# JavaScript・TypeScript解説

[← 解説ガイドへ戻る](../README.md) | [ダッシュボード解説](01-dashboard.md)

## JavaScriptとTypeScriptの違い

| 技術 | 役割 |
|---|---|
| JavaScript | 舞台で実際に動く役者。ブラウザ上で処理を実行する |
| TypeScript | 台本と配役表。型情報を加え、取り違えを事前に見つける |

このシステムの`.ts`と`<script setup lang="ts">`はTypeScriptで書かれています。Buildという仕立て場を通ると、型情報は検査へ使われ、ブラウザが実行できるJavaScriptへ変換されます。舞台へ上がるのはJavaScriptですが、その所作はTypeScriptの稽古で整えられているのです。

## 型が守るもの

```ts
export type PunchAction =
  | 'clockIn'
  | 'breakStart'
  | 'breakEnd'
  | 'clockOut'
```

`PunchAction`には四つの文字列しか渡せません。四種類の印だけを受け付ける判子箱のようなもので、`'startWork'`という見覚えのない印が紛れれば、Type Checkが門前で気づきます。

### オブジェクトの型

```ts
export type AttendanceSummary = {
  status: AttendanceStatus
  workedHours: string
  breakDuration: string
}
```

この型は、サマリーが必ず三つの項目を持つという約束です。お膳には三つの器を必ず載せる、という配膳の決まりに似ています。一つ欠ければ、TypeScriptが静かに不足を知らせます。

## 非同期処理

API通信は、使いに出した手紙の返事を待つように時間がかかります。その待ち時間を扱うために、`async`と`await`を使用します。

```ts
const loadDashboard = async () => {
  try {
    const data = await fetchDashboardData(userId)
    // 成功時
  } finally {
    // 成功・失敗のどちらでも実行
  }
}
```

| 構文 | 役割 |
|---|---|
| `async` | この関数が返事を待つ仕事を含むと示す |
| `await` | 使者が戻るまで、その場の続きだけを待つ |
| `try` | 予定どおり進める本道 |
| `catch` | 転んだ便りを受け止める控え役 |
| `finally` | 成否にかかわらず、灯りを消し戸を閉める後始末 |

## 配列操作

### `map`

`map`は、並んだ材料を同じ手順で別の形へ仕立てます。名簿の各行から、画面に必要な名札だけを作るような操作です。

```ts
users.map((user) => ({
  userId: String(user.id),
  userName: user.userName,
}))
```

### `find`

`find`は、名簿へ指を滑らせ、条件に合う最初の一人を見つけます。

```ts
users.find((user) => user.id === userId)
```

### `reduce`

`reduce`は、散らばった値を一つの器へ集めます。休憩時間を小銭のように一枚ずつ数え、最後に合計する処理で使われています。

```ts
breaks.reduce((total, row) => {
  return total + breakMinutes
}, 0)
```

### Spread構文

Spread構文`...`は、元の巻物を傷つけずに写しを作ります。その写しを並べ替えるため、元の配列は保たれます。

```ts
const latest = [...records].sort((a, b) => b.id - a.id)[0]
```

## Nullの扱い

勤怠データには、まだ打刻されていない日時があります。

```ts
clockOutTime: string | null
```

`null`は「値がまだ存在しない」ことを明示します。空の器ではなく、**ここには現在、値を載せていない**と示す札です。

```ts
const value = record?.workEndDt ?? null
```

| 記号 | 意味 |
|---|---|
| `?.` | 戸の先が空なら、無理に踏み込まず静かに止まる |
| `??` | 器が空なら、あらかじめ用意した代わりを載せる |

## 日時と時間計算

```ts
const diffMs = new Date(end).getTime() - new Date(start).getTime()
const minutes = Math.floor(diffMs / 60000)
```

1. 日時文字列を`Date`という時計へ合わせます。
2. `getTime()`で時刻をミリ秒という細かな目盛りにします。
3. 二つの針の差を取り、60,000で割って分へ変換します。

> [!CAUTION]
> 日時文字列のTimezoneが不明確ですと、同じ鐘の音を別の刻限として受け取るようなずれが生じます。API仕様でISO 8601とTimezoneを明記すると安全です。

## API通信

共通処理[`apiClient.ts`](../../Environment%20setup/src/services/apiClient.ts)は、外へ出す便りを整える文机です。次の準備を一か所で行います。

- Base URLを宛先へ結びます。
- `Content-Type`で便りの形式を記します。
- `x-api-key`という通行証を添えます。
- BodyをJSONという共通書式へ整えます。
- HTTP Errorという返送理由を検めます。
- `{ data: ... }`の包みから中身を取り出します。

```ts
await apiRequest('/attendance/start', {
  method: 'POST',
  body: { userId },
})
```

## 型を読むときの順序

```text
画面に表示する値
    ↓
Composableの戻り値
    ↓
Serviceの戻り値
    ↓
APIレスポンス型
```

型は、処理の間を行き来する情報に結ばれた荷札です。指で紙の端を確かめるだけで、中に何があるべきか分かります。荷札が揃っているほど、値の行き先を見失いにくくなります。

## 注意点

- `any`は荷札を外した荷物のようなものです。使いすぎるとTypeScriptの検査が弱くなります。
- APIレスポンスは外から届く荷です。型だけで信用せず、必要ならRuntime Validationで中身を検めます。
- 状態文字列は複数の帳面へ直接書かず、定数またはEnumという一冊の辞書へ集約します。
- 日時計算ではTimezoneと未終了データを明示的に扱い、時計の読み違いを防ぎます。

## 言語設計の感触

JavaScriptが実際に動く所作なら、TypeScriptはその所作へ名前と約束を与える稽古です。自由に動ける柔らかさを残しながら、踏み外しやすい場所へ白い小石を置いてくれる関係と言えます。

## 関連リンク

- [Vue解説](02-vue.md)
- [SCSS解説](04-scss.md)
- [Element Plus解説](05-element-plus.md)
