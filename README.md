# Pokémon Soulgold 日本語版（非公式）

Rahtak さん作の ROM ハック **Pokémon Soulgold v1.2.1** を、日本語で遊べるようにする**非公式**のパッチです。作者の許可を得て公開しています。作者の公式の日本語版ではありません。

[English follows below](#english)

- 対象の版：Soulgold **v1.2.1**
- この日本語版の版：**p191t**（2027-01-02）
- 本家（公式の入手先）：https://www.hackdex.app/hack/soulgold

## ダウンロード

[Releases](../../releases) から、**どちらか 1 つ**を選んでください。

| ファイル | 当てる相手 | 向いている人 |
|---|---|---|
| `sg121-jp-p191t-J.bps` | 日本語版『ポケットモンスター エメラルド』の ROM | はじめての人 |
| `sg121-jp-p191t-E.bps` | 本家のパッチを当てた英語版 Soulgold **v1.2.1** の ROM | 本家をもう持っている人 |

ROM は配布していません。ご自身で正規にお持ちのソフトから用意してください。ROM の場所についての質問にはお答えできません。

## 当て方

1. ブラウザで [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) を開く
2. 「ROM file」に元の ROM、「Patch file」に `.bps` を入れる
3. 「Apply patch」を押し、出来たファイルを保存する

元の ROM が違うと、エラーになって当たりません。次の値を確かめてください。

| | MD5 |
|---|---|
| 日本語版エメラルド（J の元） | `92eecf93f1ab828bdf2a83daddacf3e5` |
| 英語版 Soulgold v1.2.1（E の元） | `e141b8f18af63246b79fd9e282607bae` |
| 出来上がり（J ・E とも同じ） | `ebd442ce121dad93139d217927a85711` |

## 遊ぶとき

- 本家が勧めているのは mGBA・Pizza Boy・Lemuroid です。**VBA と gpSP では正しく動きません**
- ゲームの中のレポートでセーブしてください。版を上げる前は、セーブファイルの控えを取ってください
- **はじめから遊んでください。** 英語版のセーブの引き継ぎは確かめていません

## 日本語訳について

- ポケモン・わざ・どうぐなどの名は、公式の日本語の名に合わせています
- 翻訳とプログラムの作業に AI（Claude）を使っています。作業の方針と判断、実際に遊んでの確認は制作者がしています
- すべての場面を確かめたわけではありません。訳の誤りや文字のはみ出しが残っているかもしれません

## 不具合の報告

[Issues](../../issues) へ、次を書いてください。**日本語版の不具合を、本家の作者や Discord へ送らないでください。**

- 使ったファイルの名 ／ 場所と、直前にしたこと ／ スクリーンショット
- ROM は付けないでください

## ソース

直したソースは、本家のソースに当てる差分 `sg121-jp-p191t-source.patch.gz` として、各リリースに付けています。

```
git clone https://github.com/Eemeliri/soulgold
cd soulgold
git checkout e73803309e78231142160b3e1029df884bc8b5f1
gzip -dc ../sg121-jp-p191t-source.patch.gz | git apply --whitespace=nowarn
make RELEASE=1
```

組むのに必要な道具は、本家の INSTALL.md を見てください。

## お願い

- 無料で配っています。販売や、有料での提供はしないでください。書き込んだカートリッジの販売もできません
- **収益化した動画や配信では使わないでください**。収益化しているチャンネルでの実況や配信もご遠慮ください（訳を使わせてもらっている CanuseJP の利用条件です。広告・メンバーシップ・投げ銭などを含みます）
- 当てた後の ROM を配らないでください
- ほかの場所に置き直さず、このページを案内してください
- 権利者や作者から求めがあれば、予告なく公開をやめます

## クレジット

本作の日本語化には、麹屋豪渓さんの [PokeEm-expansion-CanuseJP](https://github.com/koziyagoukei/PokeEm-expansion-CanuseJP) の訳を、許可を得て一部使っています。

ほかの方々のお名前は [CREDITS.md](CREDITS.md) を見てください。

パッチの使用で生じた損害について、制作者は責任を負いません。本作は非公式のファン作品で、任天堂・株式会社ポケモン・ゲームフリーク・クリーチャーズとは関係ありません。

---

<a id="english"></a>

# Pokémon Soulgold – Unofficial Japanese Translation

An **unofficial** Japanese translation patch for **Pokémon Soulgold v1.2.1** by Rahtak, released with the author's permission. It is not made or supported by the author.

**Official Soulgold page:** https://www.hackdex.app/hack/soulgold

- `-J.bps`: apply to a Japanese Pokémon Emerald ROM
- `-E.bps`: apply to the English Soulgold v1.2.1 ROM

Only patches are provided, never ROMs. The translation and code were made with the help of an AI tool (Claude); the maintainer directs the work and play-tests it, but not every scene has been checked. Please start a new game; carrying over an English save is untested. Please report translation bugs in [Issues](../../issues) here, not to the original author. Free of charge; please do not sell it, share patched ROMs, or use it in monetized videos or streams.

Parts of the Japanese text come from [PokeEm-expansion-CanuseJP](https://github.com/koziyagoukei/PokeEm-expansion-CanuseJP) by koziyagoukei, used with permission.

The source changes are attached to each release as a diff against [Eemeliri/soulgold](https://github.com/Eemeliri/soulgold) at commit `e73803309e78231142160b3e1029df884bc8b5f1`. See [CREDITS.md](CREDITS.md) for credits.

This is a fan project and is not affiliated with Nintendo, The Pokémon Company, Game Freak or Creatures Inc.
