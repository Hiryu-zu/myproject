# Element Plus解説

[← 解説ガイドへ戻る](../README.md) | [ダッシュボード解説](01-dashboard.md)

## Element Plusとは

Element Plusは、Vue 3向けのUI Component Libraryです。

Button、Table、Input、Dialog、Loadingなど、画面で繰り返し使う部品を提供します。一から木を削って椅子を作る代わりに、よく整えられた調度品を借り、必要な色や寸法だけを仕立て直す考え方です。このシステムでは`main.ts`でアプリ全体へ登録されています。

```ts
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

app.use(ElementPlus)
```

## ダッシュボードで使うComponent

### `el-button`

`el-button`は、利用者の指先から処理へ意図を渡す押しボタンです。ダッシュボードでは四つの打刻操作に使用します。押したときのわずかな沈み込みや色の変化は、「確かに触れた」と伝える手触りの代わりになります。

```vue
<el-button
  :disabled="button.disabled"
  @click="handlePunchClick(button.action)"
>
  {{ button.label }}
</el-button>
```

| 属性 | 役割 |
|---|---|
| `size="large"` | 指で触れやすいButtonの基本寸法 |
| `:disabled` | 使用できないとき、戸へ札を掛ける |
| `class` | 借りた調度へシステム固有の色や形を添える |
| `@click` | 押された合図を受け、打刻処理を呼び出す |

### `el-table`

`el-table`は、記録を縦横へ整然と並べる帳面です。紙を指で横へなぞるように、同じ列の情報を見比べられます。PC版の従業員勤怠一覧に使用します。

```vue
<el-table
  :data="attendanceUsersForDisplay"
  table-layout="fixed"
  v-loading="dashboardStore.isAttendanceLoading"
>
```

### `el-table-column`

`el-table-column`は、帳面へ引く縦の罫線です。「名前」「状態」「出勤時刻」のように、各列へ役目を与えます。

```vue
<el-table-column prop="userName" label="名前" />
```

表示を加工する場合はSlotを使います。既製の棚へ、用途に合わせた小箱を差し込むように、列の中身だけを独自に仕立てられます。

```vue
<el-table-column label="状態">
  <template #default="{ row }">
    <span :class="getStatusClass(row.status)">
      {{ row.status }}
    </span>
  </template>
</el-table-column>
```

### `v-loading`

`v-loading`は、API通信中であることを薄いOverlayで知らせます。白い紗がふわりと掛かり、処理の返事を待っている最中だと視覚的に伝えます。

```vue
v-loading="dashboardStore.isAttendanceLoading"
```

利用者に「処理が止まった」のではなく「ただいま待機中」であることを伝える、小さな案内役です。

## システム全体で使うElement Plus

| Component | 使用例 |
|---|---|
| `el-input` | 言葉を受け取る投書口。ログインフォーム |
| `el-button` | 処理を呼ぶ呼び鈴。打刻、検索、確認 |
| `el-table` | 記録を揃える帳面。従業員勤怠一覧 |
| `el-dialog` | 一時的に注意を向ける小座敷。エラーや確認 |
| `el-icon` | 意味を一目で示す紋。メール、鍵、前月・翌月 |
| Loading Directive | 返事を待つ間に掛ける薄い紗 |

## `v-model`によるDialog制御

```vue
<el-dialog v-model="dialogVisible">
```

`dialogVisible`が`true`なら襖が開き、`false`なら閉じます。実際にはBoolean値によってDialogの表示・非表示を制御しています。

独自の`Modal.vue`では、親から受け取った`modelValue`と、子から返す`update:modelValue`を`computed`で橋渡ししています。母屋と小座敷の間で、「開いているか」という一つの状態を食い違いなく伝える仕組みです。

## 見た目の上書き

Element Plusの標準デザインへ、システム固有の色を薄く重ねています。借りた白木の調度へ、屋敷の紋色を差すような調整です。

```scss
.punch-button--pink.el-button {
  background: var(--dashboard-pink);
}
```

内部要素を上書きする場合は`:deep()`を使います。

```scss
:deep(.custom-dialog .el-dialog__title) {
  color: #000;
}
```

## 標準Componentを使う利点

- Keyboard操作やFocus処理という細かな金具を、一から作らずに済みます。
- Component間の見た目が、同じ職人の調度のように揃います。
- Loading、Empty、Disabledなど、画面の沈黙にも名前と姿を与えられます。
- PropsとEventの形が統一され、扱い方を覚えやすくなります。

## 注意点

- 標準CSSを強く上書きすると、借りた調度の寸法変更に仕立てが合わず、Library更新時に崩れる可能性があります。
- Element PlusのComponentと通常の`button`が混在すると、押したときの硬さが違うように操作感へ差が出ます。
- PCでは`el-table`、モバイルでは独自Cardのため、広間と茶室の両方で表示確認が必要です。
- `disabled`は戸へ札を掛ける見た目だけでなく、処理側でも多重実行を防ぐ必要があります。

## 調度としての感触

Element Plusは、完成済みのUIをただ並べるためだけのものではありません。標準Componentが持つ操作性を土台にし、その上へシステムらしい色と余白を重ねるための道具です。借り物の良さを残しつつ、屋敷全体の設えへ馴染ませる加減が大切です。

## 公式資料

- [Element Plus公式サイト](https://element-plus.org/)
- [Button](https://element-plus.org/en-US/component/button.html)
- [Table](https://element-plus.org/en-US/component/table.html)
- [Dialog](https://element-plus.org/en-US/component/dialog.html)
- [Loading](https://element-plus.org/en-US/component/loading.html)

## 関連リンク

- [Vue解説](02-vue.md)
- [SCSS解説](04-scss.md)
- [JavaScript・TypeScript解説](03-javascript-typescript.md)
