# Vue解説

[← 解説ガイドへ戻る](../README.md) | [ダッシュボード解説](01-dashboard.md)

## Vueとは

Vueは、データの変化を画面へ映すためのJavaScriptフレームワークです。

水盤へ一滴落ちると波紋が広がるように、値が変わると必要な画面だけが静かに変化します。このシステムではVue 3の**Composition API**と、`.vue`形式の**Single File Component**を使用しています。

> Vueは画面を勝手に作る魔法ではありません。Reactiveなデータを見守り、その変化をDOMへ反映する仕組みです。この技術的な芯を見失わないことが大切です。

## `.vue`ファイルの三つの部屋

一つの`.vue`ファイルは、三間続きの小さな離れのようにできています。

```vue
<script setup lang="ts">
// 状態と処理
</script>

<template>
  <!-- 画面の構造 -->
</template>

<style scoped>
/* このComponentの見た目 */
</style>
```

| 領域 | 役割 |
|---|---|
| `script setup` | 台所。状態、関数、API呼び出しを準備する |
| `template` | 表の間。利用者の目に触れる画面構造を並べる |
| `style` | 設えの間。色、余白、配置、レスポンシブ表示を整える |

## ダッシュボードで使うVueの機能

### `ref`

`ref`は、一つの値をReactiveにする小さな硝子の器です。器の中身が変わったことをVueが見守り、必要な表示へ知らせます。

```ts
const hasAttendanceLoadError = ref(false)
```

値を変更するときは、TypeScript側では`.value`を使います。蓋を開けて中身へ触れる印、と覚えるとよろしいでしょう。

### `computed`

`computed`は、ほかの状態から導かれる値を作ります。材料が変わったときだけ作り直す、気の利いた献立表のような存在です。

```ts
const attendanceUsersForDisplay = computed(() =>
  hasAttendanceLoadError.value ? [] : dashboardStore.attendanceUsers,
)
```

元の値が変化すると自動的に再計算されます。材料が同じ間は前の結果を利用するため、毎回むやみに作り直すわけではありません。

### `onMounted`

`onMounted`は、ComponentがDOMへ取り付けられた直後に処理を実行します。襖が開き、客間の支度が整った瞬間に、時計を合わせて台帳を取り寄せるような所作です。

```ts
onMounted(async () => {
  setWorkDate()
  await loadDashboard()
})
```

ダッシュボードでは、日付設定と初期データ取得の入口です。画面が目を覚ます最初の呼吸、と捉えると流れを追いやすくなります。

## Templateの読み方

| Vue構文 | 技術的な意味 | 日常のイメージ |
|---|---|---|
| `{{ value }}` | 値を文字として表示 | 名札へ名前を書き映す |
| `v-if` | 条件が真のときだけ表示 | 招待状がある方だけ戸を開ける |
| `v-else` | 直前の条件が偽のとき表示 | もう一方の襖を開ける |
| `v-for` | 配列の要素を繰り返し表示 | 名簿の人数分だけ席札を並べる |
| `v-model` | 入力値や表示状態を双方向接続 | 表と控え帳を紐で結び、双方を揃える |
| `:disabled` | JavaScriptの値を属性へ渡す | 「ただいま使用中」の札を掛ける |
| `@click` | クリック時に関数を呼ぶ | 呼び鈴を押して係を呼ぶ |

### ダッシュボードの例

```vue
<el-button
  v-for="button in dashboardStore.punchButtons"
  :key="button.action"
  :disabled="button.disabled"
  @click="handlePunchClick(button.action)"
>
  {{ button.label }}
</el-button>
```

一つの定義配列という型紙から四つの打刻ボタンを仕立て、状態に応じて「ただいま使用不可」の札を掛けています。

## Component間の情報交換

### Props

Propsは親Componentから子Componentへ情報を渡します。母屋から離れへ届ける書付のように、流れは原則として一方向です。

```vue
<Snackbar
  v-model="snackbarVisible"
  :message="snackbarMessage"
  :type="snackbarType"
/>
```

### Emit

Emitは子Componentから親Componentへ、変更や出来事を知らせます。離れから母屋へ「用事が済みました」と返す小さな鈴の音のようなものです。

`Snackbar.vue`では`update:modelValue`をEmitし、親の表示状態を更新します。

## Composable

Composableは、Vueの状態や処理を再利用可能な関数へまとめたものです。よく使う所作を一巻の手順書へしたため、必要な部屋へ持ち運べるようにします。

```text
DashboardPage.vue
├─ useDashboardData()  データ取得
├─ usePunchAction()    打刻
└─ useFeedbackMessage() 通知
```

画面Componentがすべての処理を抱え込まないための、薄い障子のような仕切りと言えます。向こう側の気配は分かりますが、細かな道具までは表の間へ散らかりません。

## Pinia Store

PiniaはVue向けの状態管理ライブラリです。複数の部屋から同じ内容を確かめられる、屋敷共通の控え帳と考えると分かりやすいでしょう。

`useDashboardStore`には、次の状態があります。

- 勤怠サマリー
- 従業員勤怠一覧
- Loading状態
- 打刻中状態
- 打刻ボタンの有効条件

詳しい実装は[`dashboard.ts`](../../Environment%20setup/src/stores/dashboard.ts)を参照してください。

## Vue Router

Vue RouterはURLと画面Componentを結び付けます。行き先を告げると正しい部屋へ案内する、廊下の道標です。

| URL | 画面 |
|---|---|
| `/login` | ログイン |
| `/dashboard` | ダッシュボード |
| `/EmployeeList` | 従業員一覧 |
| `/attendanceDetails/:id` | 勤怠詳細 |

`RouterView`は、現在のURLに対応する画面を差し込む場所です。同じ額縁の中へ、行き先に応じた絵を掛け替えるような働きです。

## 読むときの順序

1. `template`で利用者に見えるものを確認します。
2. `@click`や`v-model`から処理の入口を探します。
3. `script setup`で関数の定義元を確認します。
4. Composable、Store、Serviceの順に奥へ進みます。
5. 最後に`style`で表示切り替えを確認します。

> [!TIP]
> Vueのコードは、表の間である`template`から入り、呼び鈴であるEventをたどり、Composable、Store、Serviceの奥へ進むと迷いにくくなります。

## Vueの設計の感触

Vueは、値の変化へ耳を澄ませ、必要な場所だけをそっと整える仕組みです。大声で画面全体を作り直すのではなく、水面の波紋のように変化を伝えるところに、このFrameworkの端正さがあります。

## 関連リンク

- [JavaScript・TypeScript解説](03-javascript-typescript.md)
- [SCSS解説](04-scss.md)
- [Element Plus解説](05-element-plus.md)
