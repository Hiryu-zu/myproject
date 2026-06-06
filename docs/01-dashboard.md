# ダッシュボード画面解説

[← 解説ガイドへ戻る](../README.md)

## 1. この画面の役割

まず目に留まるのは、ダッシュボードが単なる一覧画面ではなく、**勤怠状況の確認と打刻操作を一つにまとめた入口**になっている点です。

朝、出勤した方が最初に立ち寄る表の間を思い浮かべてくださいませ。今日の日付、今の勤務状態、同僚の様子が一望でき、出勤ボタンを押せば、乾いた印が台帳へ一つ刻まれます。画面は静かですが、その奥ではAPIとの受け渡しが忙しく行われています。

利用者はこの画面で、次の情報と操作に触れます。

- ログイン中の利用者名と本日の日付
- 現在の勤怠状態
- 本日の勤務時間と休憩時間
- 出勤、休憩開始、休憩終了、退勤の打刻
- 全従業員の現在の勤怠状況

## 2. 関連ファイル

| 色 | 責務 | ファイル |
|---|---|---|
| <span style="color:#DE2583">●</span> | 表の間。画面表示とクリック受付 | [`DashboardPage.vue`](../../Environment%20setup/src/views/DashboardPage.vue) |
| <span style="color:#0D2B81">●</span> | 朝の支度役。初期データ取得 | [`useDashboardData.ts`](../../Environment%20setup/src/composables/useDashboardData.ts) |
| <span style="color:#0D2B81">●</span> | 打刻を運ぶ案内役 | [`usePunchAction.ts`](../../Environment%20setup/src/composables/usePunchAction.ts) |
| <span style="color:#2E9B4B">●</span> | 控えの帳面。画面状態とボタン制御 | [`dashboard.ts`](../../Environment%20setup/src/stores/dashboard.ts) |
| <span style="color:#C26A00">●</span> | 記録係。API通信と勤怠計算 | [`attendanceService.ts`](../../Environment%20setup/src/services/attendanceService.ts) |
| <span style="color:#C26A00">●</span> | 共通の受け渡し口。HTTP処理 | [`apiClient.ts`](../../Environment%20setup/src/services/apiClient.ts) |
| <span style="color:#7755AA">●</span> | 荷札。勤怠データの型 | [`attendance.ts`](../../Environment%20setup/src/types/attendance.ts) |
| <span style="color:#555555">●</span> | 室内の設え。色や余白 | [`ogata.scss`](../../Environment%20setup/src/styles/ogata.scss) |

## 3. 画面を構成する領域

```text
ダッシュボード
├─ ヘッダー
│  ├─ 利用者名
│  └─ 本日の日付
├─ 勤務サマリー
│  ├─ 現在の状態
│  ├─ 実働時間
│  └─ 休憩時間
├─ 打刻
│  ├─ 出勤
│  ├─ 休憩開始
│  ├─ 休憩終了
│  └─ 退勤
└─ 従業員勤怠一覧
   ├─ PC: Element Plusのテーブル
   └─ モバイル: カード一覧
```

## 4. 初期表示の流れ

```mermaid
sequenceDiagram
    participant U as 利用者
    participant V as DashboardPage.vue
    participant C as useDashboardData
    participant S as attendanceService
    participant A as 勤怠API
    participant P as Dashboard Store

    U->>V: /dashboardを表示
    V->>C: setWorkDate()
    V->>C: loadDashboard()
    C->>P: LoadingをON
    C->>S: fetchAttendanceUsers()
    S->>A: 従業員・勤怠データを要求
    A-->>S: データを返却
    S-->>C: 表示用勤怠一覧
    C->>P: 一覧を保存
    C->>S: fetchDashboardData(userId)
    S-->>C: サマリーと休憩状態
    C->>P: サマリーを保存
    C->>P: LoadingをOFF
```

`DashboardPage.vue` は画面の玄関口です。しかし、届いた用件をすべて畳の上へ広げることはせず、データ取得の細かな判断を`useDashboardData`へ静かに受け渡しています。

`attendanceService.ts` はAPIから届いた記録をそのまま見せるのではありません。書庫から届いた帳面をめくり、時刻や勤務状態、合計時間を読みやすい形へ仕立てる取りまとめ役です。情報がViewへ戻る頃には、散らばっていた記録が一枚の整った報告書になっています。

## 5. 打刻の流れ

打刻ボタンへ指を触れると、呼び鈴が一度鳴るように処理が始まります。その便りは次の順序で奥へ運ばれます。

1. `handlePunchClick(action)` が、すでに別の便りを運んでいないか確かめます。
2. ログイン中の`userId`という名札があるか確認します。
3. `executePunchAction()`が、用件に合うAPIの届け先を選びます。
4. APIへ`POST`し、封書の中身として`userId`を送ります。
5. 成功後に`loadDashboard()`を再実行し、最新の台帳を取り寄せます。
6. 新しい勤怠状態で画面とボタンを整え直します。
7. Snackbarが、鈴の音ほど短い通知で成功または失敗を伝えます。

### 操作とAPIの対応

| 操作 | `PunchAction` | API |
|---|---|---|
| 出勤 | `clockIn` | `POST /attendance/start` |
| 休憩開始 | `breakStart` | `POST /attendance/break/start` |
| 休憩終了 | `breakEnd` | `POST /attendance/break/end` |
| 退勤 | `clockOut` | `POST /attendance/end` |

## 6. ボタンの状態制御

打刻ボタンは、現在の状態に応じて有効・無効が切り替わります。

| 現在の状態 | 有効になる操作 |
|---|---|
| 出勤前 | 出勤 |
| 勤務中・休憩未終了 | 休憩開始 |
| 休憩中 | 休憩終了 |
| 勤務中・休憩終了済み | 退勤 |
| 通信中 | すべて無効 |

この判断は`dashboard.ts`の`punchButtons`という`computed`へ集められています。門番が「今お通ししてよい操作」を一か所で見定めるようなものです。画面のあちらこちらへ条件が散らばらず、役割の輪郭がはっきりしています。

> [!IMPORTANT]
> 現在の実装では、休憩を一度終了しなければ退勤できない条件になっています。休憩を取らずに退勤する方まで門前で引き留めてしまいますので、その勤務を認める仕様であれば条件の見直しが必要です。

## 7. 勤務時間の計算

勤務時間は、柱時計の針を読み比べるように、おおむね次の式で求められます。

```text
実働時間 = 勤務開始から勤務終了または現在時刻までの時間 - 休憩時間
```

`attendanceService.ts`では、いったん時間を細かな「分」という粒へほぐし、計算を終えてから`HH:mm`という読み慣れた器へ盛り直しています。

| 関数 | 役割 |
|---|---|
| `getDiffMinutes` | 二つの柱時計を見比べ、差を分で求める |
| `calculateBreakMinutes` | 休憩の小片を拾い、一つの合計へ束ねる |
| `calculateWorkedMinutes` | 在席時間から休憩を差し引き、実働を残す |
| `formatMinutes` | 分の粒を`HH:mm`の器へ盛り直す |

## 8. 表示の切り替え

PCでは`el-table`、画面幅が`768px`以下ではカード一覧を表示します。

```text
PC表示             モバイル表示
──────────         ──────────
横長の一覧表        従業員ごとのカード
複数人を比較しやすい  縦方向に読みやすい
```

同じ`attendanceUsersForDisplay`を使うため、卓上の長い名簿から手のひらサイズのカードへ姿が変わっても、参照する台帳は一つです。器だけを替え、中身は替えない設計になっています。

## 9. 使用している主な色

| 色 | コード | 用途 |
|---|---|---|
| <span style="color:#DE2583">■ ピンク</span> | `#DE2583` | 主操作、出勤前状態 |
| <span style="color:#0D2B81">■ ネイビー</span> | `#0D2B81` | 副操作、ブランド色 |
| <span style="color:#1729FF">■ ブルー</span> | `#1729FF` | 勤務中 |
| <span style="color:#12A521">■ グリーン</span> | `#12A521` | 休憩中 |
| <span style="color:#EF8A00">■ オレンジ</span> | `#EF8A00` | 退勤済み |
| <span style="color:#555555">■ グレー</span> | `#555555` | 補足文 |

色は視線を導く灯りです。ピンクは行動を促し、青や緑は現在地を知らせ、橙は一日の区切りを伝えます。詳しくは[SCSS解説](04-scss.md)をご覧くださいませ。

## 10. 良いところ

- View、Composable、Store、Serviceが、それぞれの持ち場を守っています。
- 打刻後に台帳を取り寄せ直すため、画面がAPI上の最新状態へ揃います。
- 通信中は門を閉じるようにボタンを無効にし、多重送信を防いでいます。
- PCでは広げた名簿、モバイルでは一人ずつのカードとして読みやすく見せています。
- 空データという静けさと、通信失敗という綻びを別の言葉で伝えています。

## 11. 少し気になるところ

- `loadDashboard()`内には、同じ台帳を二度取り寄せる経路があります。今は動いていても、通信量が増えると小さな重みになるかもしれません。
- Routerに認証Guardがなく、URLから直接ダッシュボードへ入れてしまいます。玄関での身元確認が一つ足りない状態です。
- `localStorage`から認証情報を復元する初期化処理が見当たりません。頁を閉じて開き直した際、名札を置き忘れる可能性があります。
- 勤怠状態の文字列が複数ファイルに分散し、同じ呼び名を別々の帳面へ書いています。
- API通信に`fetch`と`axios`が混在し、便りの出し方が二流儀あります。
- ソース内の日本語に文字化けがあり、墨が滲んだ記録のように、仕様確認と保守を難しくしています。

## 12. 改善するとよさそうなところ

1. 勤怠一覧と本人サマリーを一度の取得結果から組み立てれば、同じ使者を二度走らせずに済みます。
2. Router Guardを玄関番として追加し、未認証時は`/login`へ丁寧に案内します。
3. 勤怠状態を定数またはEnumという一冊の辞書へ集約します。
4. API Clientを一つに統一し、便りの書式を揃えます。
5. 文字コードをUTF-8へ揃え、表示文言を読みやすい定数へ整えます。
6. ボタン状態遷移と時間計算にUnit Testという所作の稽古を追加します。

## 13. 設計の感触

このダッシュボードは、画面を表の間、Composableを案内役、Storeを控えの帳面、Serviceを記録の取りまとめ役として配置した設計です。役割の分け方は素直であり、通信経路と状態定義を整えることで、さらに澄んだ流れへ育てられる構造と言えます。

## 関連文書

- [Vue解説](02-vue.md)
- [JavaScript・TypeScript解説](03-javascript-typescript.md)
- [SCSS解説](04-scss.md)
- [Element Plus解説](05-element-plus.md)
