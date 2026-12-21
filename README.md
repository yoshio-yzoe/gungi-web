# 軍儀 (Gungi) — ブラウザ版

**▶ 遊ぶ / Play: https://yoshio-yzoe.github.io/gungi-web/**

HUNTER×HUNTER に登場する盤上遊戯「軍儀」を、ブラウザで AI と対局できるようにした非公式のファン実装です。インストールは要らず、スマホでもパソコンでも遊べます。

- 2022 年に発売された実物の軍儀の公式ルールに従っています。入門・初級・中級・上級の 4 編を選べます。
- 駒を 3 段まで積むツケ、手駒を打つ新、謀の寝返り、砲・筒・弓の飛び越え、自由配置、千日手まで入っています。
- AI はブラウザの中で動きます（Rust で書いたエンジンを WebAssembly にしたもの）。強さは「やさしい」から「最強」まで 5 段階から選べます。
- 人どうしの対局、AI どうしの観戦もできます。待った・投了・棋譜・積んだ駒の中身・AI の読み筋の表示があります。

## 遊び方

1. 「新しい対局」を押し、編（ルールの難しさ）と AI の強さを選んで「この設定で始める」を押します。はじめてなら入門編がおすすめです。ルールは「ルール」タブで読めます。
2. 自分の駒を押すと、動ける所に印が出ます。点は空いたマス、輪は駒のあるマス（取る・ツケる）です。
3. 取るかツケるかを選べる手では、どちらにするかを聞かれます。
4. 相手の帥を取るか、詰ませた方の勝ちです。

細かいルールは、ページの「遊び方」を開くと読めます。

## このリポジトリについて

ここに置いているのは、組み上がったページ（`index.html` 1 ファイル）だけです。GitHub Pages でそのまま配信しています。

---

## English

**Play: https://yoshio-yzoe.github.io/gungi-web/**

An unofficial fan-made browser version of Gungi, the stacking board game from HUNTER×HUNTER. Play against an AI on your phone or computer, with nothing to install.

- Follows the official rules of the 2022 physical edition, with all four modes (Intro, Beginner, Intermediate, Advanced).
- Stacking up to 3 tiers, drops, betrayal, jumping pieces, free setup and draw by repetition are all in.
- The AI runs in your browser: an alpha-beta search engine written in Rust and compiled to WebAssembly. Pick one of five strength levels, from easy to strongest.
- Human vs human and AI vs AI also work. Undo, resign, move record, stack contents and the AI's principal variation are shown.

This repository holds only the built page (`index.html`), served as is by GitHub Pages. The interface is in Japanese.

---

HUNTER×HUNTER と軍儀の権利は、それぞれの権利者にあります。本ページは原作・公式商品の権利者とは関係がなく、承認も受けていません。
HUNTER×HUNTER and Gungi belong to their rights holders. This page is not affiliated with or endorsed by them.
