# SCSS解説

[← 解説ガイドへ戻る](../README.md) | [ダッシュボード解説](01-dashboard.md)

## SCSSとは

SCSSはCSSを拡張し、変数、入れ子、Mixinなどを使えるようにした記法です。画面という部屋へ、色、余白、線、並び方を設える役目があります。

選んだ色には温度があり、余白には呼吸があります。けれどSCSSそのものがブラウザで直接動くわけではありません。Build時に通常のCSSへ仕立て直され、ブラウザへ渡されます。

## このシステムのスタイル構成

| ファイル | 主な役割 |
|---|---|
| [`reset.css`](../../Environment%20setup/src/styles/reset.css) | 部屋を空にしてから整える下支度。ブラウザ差をならす |
| [`ogata.scss`](../../Environment%20setup/src/styles/ogata.scss) | ダッシュボード用の色見本とCSS Custom Properties |
| [`kanda.scss`](../../Environment%20setup/src/styles/kanda.scss) | 共通色、文字サイズ、Mixinを納める道具箱 |
| [`ijichi.scss`](../../Environment%20setup/src/styles/ijichi.scss) | ヘッダー高さなど、建具の寸法 |
| [`DashboardPage.vue`](../../Environment%20setup/src/views/DashboardPage.vue) | ダッシュボード固有の設え |

## 二種類の変数

### SCSS変数

```scss
$accent-color: #DE2583;
$text-color: #0D2B81;
```

SCSS変数は、仕立て前に参照する染料の配合表です。Build時に実際の値へ置き換えられ、完成したCSSには変数名が残りません。

### CSS Custom Properties

```scss
:root {
  --dashboard-pink: #DE2583;
  --dashboard-navy: #0D2B81;
}
```

CSS Custom Propertiesは、部屋へ置いたまま使える色札です。ブラウザ上にも名前が残り、`var()`で参照されます。

```scss
.punch-button--pink {
  background: var(--dashboard-pink);
}
```

## カラーパレット

<table>
  <tr><th>表示</th><th>変数</th><th>値</th><th>目的</th></tr>
  <tr><td style="background:#FFF9F4">背景</td><td><code>--dashboard-page-bg</code></td><td><code>#FFF9F4</code></td><td>ページ背景</td></tr>
  <tr><td style="background:#DE2583;color:white">Pink</td><td><code>--dashboard-pink</code></td><td><code>#DE2583</code></td><td>主操作</td></tr>
  <tr><td style="background:#0D2B81;color:white">Navy</td><td><code>--dashboard-navy</code></td><td><code>#0D2B81</code></td><td>副操作</td></tr>
  <tr><td style="background:#252525;color:white">Line</td><td><code>--dashboard-line</code></td><td><code>#252525</code></td><td>枠線</td></tr>
  <tr><td style="background:#555;color:white">Muted</td><td><code>--dashboard-muted</code></td><td><code>#555555</code></td><td>補足文</td></tr>
</table>

## 入れ子

SCSSでは親子関係をまとめて書けます。大きな箪笥の中へ小箱を収めるように、所属するSelectorを近くへ並べられます。

```scss
.summary-item {
  span {
    font-weight: 700;
  }

  strong {
    font-size: 1.08rem;
  }
}
```

ただし、箱の中へ箱を重ねすぎると、奥の品を取り出しにくくなります。Selectorの入れ子は2〜3段程度に留めると読みやすくなります。

## Mixin

Mixinは、繰り返すスタイルを一枚の型紙として定義します。同じ袖を何度も寸法から測り直さず、必要な場所で型紙を広げる考え方です。

```scss
@mixin sp {
  @media screen and (max-width: 480px) {
    @content;
  }
}
```

利用側では次のように書きます。

```scss
.login-container {
  @include sp {
    flex-direction: column;
  }
}
```

## Responsive Design

Responsive Designは、同じ品々を広間と小さな茶室へ、それぞれ収まりよく並べ替える工夫です。ダッシュボードは`@media (max-width: 768px)`で表示を切り替えます。

| PC | モバイル |
|---|---|
| サマリーを3列表示 | 1列表示 |
| 打刻ボタンを2列表示 | 1列表示 |
| 従業員をTable表示 | Card表示 |
| 横方向の比較を重視 | 縦方向の読みやすさを重視 |

## `scoped`と`:deep`

`<style scoped>`を付けると、原則としてそのComponentだけにスタイルが適用されます。隣室へ香りが流れすぎないよう、薄い仕切りを置く働きです。

Element Plus内部の要素へスタイルを当てる場合は`:deep()`を使います。仕切りの向こうへ手を伸ばし、借り物の調度へも色を添える指定です。

```scss
:deep(.el-input__wrapper) {
  border-radius: 0;
}
```

> [!WARNING]
> `:deep()`はElement Plus内部のClass名に依存します。借りた調度の形が変われば仕立てが合わなくなるため、Library更新時には表示確認が必要です。

## 命名の読み方

```scss
.punch-button--pink
.employee-card__status
```

| 記号 | 意味 |
|---|---|
| `__` | Blockの内側にあるElement |
| `--` | 色や状態などのModifier |

この形式はBEMに近く、家名と役目を名乗るように、要素の所属と違いを名前から読み取れます。

## 改善するとよさそうなところ

- Breakpointを`480px`と`768px`のどちらにするか整理し、建具の寸法を揃えます。
- 色定義を一つのThemeファイルへ集約し、染料の配合表を一冊にまとめます。
- 全体へ作用する`button`スタイルは、隣室のButtonまで染めないよう影響範囲を狭めます。
- Dashboard固有SCSSをVueファイルから専用ファイルへ分け、設えの帳面を独立させる選択肢があります。
- 色だけで状態を伝えず、文字やIconも併用し、色の見え方が異なる方にも意味を届けます。

## 設えの感触

SCSSは、機能そのものを動かす仕組みではありません。それでも、余白が呼吸を作り、色が視線を導き、線が情報の境をそっと示します。よいStyleは前へ出すぎず、利用者の指先が迷わないよう床の間の灯りのように働きます。

## 関連リンク

- [Vue解説](02-vue.md)
- [Element Plus解説](05-element-plus.md)
