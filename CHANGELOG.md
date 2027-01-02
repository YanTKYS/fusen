# 変更履歴

iFusen の主要な変更を記録します。軽微な修正やコメント・文書の細かな整理は省略しています。

- 現時点でバージョン番号の付与、Git タグ、GitHub Releases はありません。そのため、各記録はバージョンではなく日付（コミット履歴上の日付）で区分しています。
- 日付は `main` へのマージまたはコミットの日付で、PR 番号は参考として付けています。
- 主要な変更に合わせてこの文書を更新します。新しい変更は先頭に追記してください。

## 保存形式・互換性について

履歴上、保存形式を変える変更は確認できませんでした（2026-11-29 時点の `main` を調査）。

- ブラウザの自動保存（`localStorage` のキー `ifusen.whiteboard.v1`）は、最初のコミット以降変更されていません。
- `.ifusen` ファイル（`formatVersion: 1`）は 2026-08-10 の導入時から変更されていません。
- 付箋の前後関係は `notes` 配列の順序で表現されており、この仕組みも履歴上は変わっていません（2026-08-22 の変更は、その順序を保存するタイミングの修正です）。

## 2027-01-02

### 修正

- 「すべて消去」やファイルからの復元の確認ダイアログを開いている間に別のタブで保存すると、OK を押したときにその内容が上書きされる問題を修正。ダイアログを閉じた後に保存内容を確かめ直し、変わっていれば画面も保存内容も変えずに中止します。自動保存の失敗などを知らせるダイアログの直後の保存でも、同様に確かめるようにしました。ほぼ同時の保存などの限界は変わりません（Issue [#26](https://github.com/YanTKYS/fusen/issues/26)）。
- 自動保存が停止しているタブでは、「すべて消去」とファイルからの復元を実行しないようにしました（Issue [#26](https://github.com/YanTKYS/fusen/issues/26)）。
- 複数のタブで開いているとき、古いタブを見たり閉じたりするだけで、別のタブで保存した内容が巻き戻る問題を修正。変更があるときだけ保存し、保存内容が別のタブなどで変わっていれば自動保存を停止して、書き出しと再読み込みを案内する警告を表示し続けます。完全な競合防止ではなく、限界は README に記載しています（Issue [#24](https://github.com/YanTKYS/fusen/issues/24)）。
- 本文の編集中にタブやウィンドウを切り替えたり、色ボタンやツールバーの保存ボタンなどを押したりした後に Backspace / Delete を押すと、付箋全体が削除される問題を修正。これらの操作の後も編集が続くようにし、Tab でボタン等を操作している間の Backspace / Delete では付箋を削除しないようにしました（Issue [#24](https://github.com/YanTKYS/fusen/issues/24)）。
- 自動保存の失敗（容量不足など）が一度解消した後に再発しても、警告が表示されない問題を修正（Issue [#24](https://github.com/YanTKYS/fusen/issues/24)）。

保存形式（`localStorage` のキーと内容、`.ifusen`）の変更はありません。

## 2026-12-27

### 追加

- ブラウザのタブ・ブックマークで識別しやすいよう、付箋モチーフの favicon を追加しました。`iFusen.html` の `head` に SVG の data URI として埋め込んでおり、別ファイルや外部通信は増えません。画面・操作・保存形式の変更はありません（Issue [#22](https://github.com/YanTKYS/fusen/issues/22)）。

## 2026-12-06

### 変更

- 付箋の色変更を標準の `button` に変更し、Tab で移動して Enter / Space で色を変えられるようにしました（色名のラベルとフォーカス表示を追加）。キーボードで操作中のボタン等では Space を標準動作に任せ、マウス操作後の Space によるパンは従来どおりです。色の配色・保存形式の変更はありません（Issue [#16](https://github.com/YanTKYS/fusen/issues/16)）。

## 2026-11-27

### 追加

- MIT License を追加。`LICENSE` を新設し、`iFusen.html` 冒頭にも全文を HTML コメントとして記載し、README に適用範囲を明記（[#13](https://github.com/YanTKYS/fusen/pull/13)、Issue [#12](https://github.com/YanTKYS/fusen/issues/12)）。画面・操作・保存形式の変更はありません。

## 2026-08-25

### 変更

- README を現行の挙動のみの記述に整理。操作一覧に不足していたショートカットを追加し、自動保存の注意点（ブラウザ間で共有されない、データ消去で失われる、Undo なし）を明記。`iFusen.html` のソースコメントも整理し、動作の変更はありません（[#11](https://github.com/YanTKYS/fusen/pull/11)）。

## 2026-08-22

### 修正

- 付箋をクリックして最前面に移動しただけの変更が保存されず、再読み込みで元の重なり順に戻る問題を修正（[#10](https://github.com/YanTKYS/fusen/pull/10)）。
- ウィンドウのフォーカス喪失などでポインターキャプチャーが失われた際に、付箋・キャンバスの操作が終了せずに残る問題を修正（[#10](https://github.com/YanTKYS/fusen/pull/10)）。

## 2026-08-18

### 修正

- ウィンドウを切り替えて戻った後に、パン・描画・付箋移動が終わらず、マウスを動かすだけで操作が続く問題を修正（[#9](https://github.com/YanTKYS/fusen/pull/9)）。
- 既存の付箋の途中をクリックしたとき、カーソルが末尾に移動していた問題を修正し、クリック位置から編集できるように変更（[#9](https://github.com/YanTKYS/fusen/pull/9)）。
- ページを開いた時点でポインターがキャンバス上にあると、ペン・消しゴムのカーソル表示が出ない問題を修正（[#9](https://github.com/YanTKYS/fusen/pull/9)）。
- 付箋上のタッチ操作がブラウザ標準のジェスチャーに奪われる問題を修正（[#9](https://github.com/YanTKYS/fusen/pull/9)）。

## 2026-08-11

### 修正

- 複数のポインター（複数の指など）が同時に操作したときに、進行中のパン・描画・付箋移動が妨害される問題を修正（[#8](https://github.com/YanTKYS/fusen/pull/8)）。

## 2026-08-10

### 追加

- `.ifusen` ファイルへの書き出し・読み込みを追加。ツールバーから、付箋・描画・表示位置を JSON ファイルで保存・復元できます。読み込み前に形式を検証し、現在の内容を置き換える際は確認ダイアログを表示します。失敗時や取り消し時は現在の内容を変更しません。ブラウザの自動保存はそのまま維持されます（[#6](https://github.com/YanTKYS/fusen/pull/6)）。
- 自動保存に失敗した場合（容量不足など）に警告を表示し、ファイルへの書き出しを案内するようにしました（[#7](https://github.com/YanTKYS/fusen/pull/7)）。

### 修正

- 付箋の本文が入力のたびにモデルへ反映されず、タブを閉じる・再読み込みすると失われる問題を修正。改行も保持されるようになりました。貼り付けはプレーンテキストとして挿入されます（[#5](https://github.com/YanTKYS/fusen/pull/5)）。
- 長い本文でも付箋が内容に合わせて大きくなるように変更（[#5](https://github.com/YanTKYS/fusen/pull/5)）。
- 素早く描いた線を消しゴムで消し損ねる問題を修正（[#5](https://github.com/YanTKYS/fusen/pull/5)）。
- Ctrl/Cmd/Alt を併用したキー操作で、ツール切り替えのショートカットが誤作動する問題を修正（[#5](https://github.com/YanTKYS/fusen/pull/5)）。
- 右クリックでパン・ドラッグが開始され、終了しなくなる問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。
- Firefox でホイールによるズームがほとんど効かない問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。
- Space 押下中にウィンドウを切り替えるとパンモードのままになる問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。
- ペン描画中にツールを切り替えると、描いていた線が失われる問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。
- IME の変換中に Escape を押すと付箋の編集が終了してしまう問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。
- 付箋ツール選択中にドラッグでキャンバスをパンできない問題を修正（[#7](https://github.com/YanTKYS/fusen/pull/7)）。

## 2026-08-09

### 追加

- 初期版（プロトタイプ）を公開。単一ファイル `iFusen.html` の自由配置ホワイトボードで、パン・ズーム、付箋の作成・移動・編集・色変更・削除、ペンによる手書きと消しゴム、上部ツールバー、ブラウザ（`localStorage`）への自動保存と復元を備えます（[#1](https://github.com/YanTKYS/fusen/pull/1)）。
- GitHub Pages への自動デプロイ（`iFusen.html` を `index.html` として公開）を追加（[#1](https://github.com/YanTKYS/fusen/pull/1)）。
- README を追加（[#2](https://github.com/YanTKYS/fusen/pull/2)）。

### 変更

- 付箋の編集をダブルクリックからシングルクリックに変更。付箋のミニツールバーに編集ボタンを追加（[#3](https://github.com/YanTKYS/fusen/pull/3)）。
- 編集中の付箋が分かりやすいよう、テキストカーソルの色と編集中の強調表示を追加（[#4](https://github.com/YanTKYS/fusen/pull/4)）。
