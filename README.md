# Mod対応チェッカー

Forge / NeoForge / Fabric のmodを入れる前に、MCバージョンごとの対応状況と前提modを一目で確認できるWebツール。

**公開ページ:** https://setuyasora.github.io/mod-checker/

## できること

- **mod一覧を作る**：名前検索、まとめて貼り付け（`create 5, jei 3` のように優先度付きも可）、modsフォルダの読み込み、マイリスト
- **対応チェック**：MCバージョンとローダーを選ぶと、使える / 使えないが分かる。前提modも自動で追加し、前提が非対応のmodは使えない扱いにする
- **バージョン選び**：優先度（1〜5）からおすすめバージョンを出す。バージョン別の対応表と、移行したときの比較も見られる
- **modsフォルダ連携**：jarのハッシュでmodを特定し、更新があれば知らせる。Modrinthに無いmodは `mods.toml` から読み取って「ローカルmod」として扱う
- **出力**：ダウンロードリンクの一覧、`.mrpack`（Prism Launcher・Modrinth App など向け）、クライアント用とサーバー用の切り替え
- **共有**：共有リンク、マイリストの書き出しと読み込み

## しくみ

- `index.html` 1ファイルだけの静的サイト。サーバーは持たない
- データは [Modrinth API](https://docs.modrinth.com/api/) から、閲覧者のブラウザが直接取得する。リクエスト制限は閲覧者のIPごとにかかる
- 取得結果とマイリストは閲覧者のブラウザ（localStorage）にだけ保存する
- modsフォルダのjarはブラウザの中で読むだけで、外に送るのは各ファイルのハッシュ値だけ
- Modrinthに無いmod（CurseForge限定など）は検索に出ない（modsフォルダから読み込めば、jarの情報で「ローカルmod」として扱える）

## 注意

NOT AN OFFICIAL MINECRAFT SERVICE. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
Minecraft公式のサービスではありません。Mojang・Microsoftの承認を受けておらず、関係もありません。Modrinthの公式ツールでもありません。

不具合や要望は [Issues](https://github.com/SetuyaSora/mod-checker/issues) へ。

## ライセンス

MIT
