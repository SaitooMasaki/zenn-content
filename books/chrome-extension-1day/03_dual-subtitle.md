---
title: "DualSubtitle：YouTube字幕リアルタイム翻訳"
---

## 何を作るか

YouTubeの英語字幕の下に、日本語訳をリアルタイムで表示するChrome拡張。

競合に「Language Reactor」という100万ユーザー超のツールがある。が、これは**市場の存在証明**でもある。「英語字幕を見ながら日本語訳も確認したい」というニーズは確実にある。

## ファイル構成

```
dual-subtitle/
├── manifest.json        ← 拡張の設定（権限・対象ページ等）
├── src/
│   ├── content.js       ← YouTubeに注入・字幕を監視
│   ├── background.js    ← 翻訳APIを呼び出す
│   ├── popup.html       ← ON/OFFスイッチUI
│   └── popup.js
└── styles/
    └── content.css      ← 翻訳字幕のスタイル
```

## Chrome拡張の基本概念

Chrome拡張は3つのレイヤーで動く。

**Content Script**：特定のウェブページに注入されるJS。YouTubeのDOMを読んだり書いたりする。

**Background Service Worker**：バックグラウンドで動くJS。外部APIへのリクエストはここで行う。

**Popup**：拡張アイコンをクリックしたときに表示されるUI。

## 翻訳の仕組み

```javascript
// content.js：字幕テキストの変化を監視
const observer = new MutationObserver(() => {
  const segments = document.querySelectorAll('.ytp-caption-segment');
  const text = [...segments].map(s => s.textContent).join('');
  onCaptionText(text);
});

// background.js：Google Translateで翻訳
const url = 'https://translate.googleapis.com/translate_a/single'
  + '?client=gtx&sl=auto&tl=ja&dt=t'
  + '&q=' + encodeURIComponent(text);
const data = await fetch(url).then(r => r.json());
const translation = data[0].map(part => part[0]).join('');
```

翻訳APIはGoogle Translateの非公式エンドポイントを使用。**キー不要・制限緩め・品質も良好**。

## 詰まったポイント①：字幕が動画の外に出た

最初のバージョンで日本語訳が動画の外（ページのコンテンツ領域）に表示された。

**原因**：`.ytp-caption-window-container`（字幕コンテナ）は動画全体サイズのオーバーレイ。その`rect.bottom`はプレイヤーの底辺と一致するため、+4pxすると動画の外になる。

**修正**：字幕テキスト要素（`.ytp-caption-segment`）の実際の座標を使う。

```javascript
const segments = document.querySelectorAll('.ytp-caption-segment');
let maxBottom = 0;

segments.forEach(seg => {
  const r = seg.getBoundingClientRect();
  if (r.bottom > maxBottom) maxBottom = r.bottom;
});

overlay.style.top = (maxBottom + 4) + 'px';
```

## 詰まったポイント②：拡張を読み込んでも動かない

Chrome拡張は**すでに開いているタブには自動で注入されない**。拡張を読み込んだ後、必ずタブをリロードする必要がある。

これを知らずに30分悩んだ。

## 詰まったポイント③：翻訳APIの無料枠を使い切った

最初MyMemory（無料・キー不要）を使ったが、1日1000語の制限があり動作確認中に使い切った。APIのエラーメッセージがそのまま字幕として表示されるという事態に。

**解決**：Google Translateの非公式エンドポイントに切り替え。キー不要で制限が大幅に緩い。

## 翻訳ラグの改善：キャッシュ

同じ字幕テキストが来るたびにAPIを呼んでいると毎回遅延が発生する。キャッシュを導入して解決。

```javascript
const translationCache = new Map();

function onCaptionText(text) {
  // キャッシュヒット → 即表示（0ms）
  if (translationCache.has(text)) {
    showTranslation(translationCache.get(text));
    return;
  }
  // キャッシュミス → 100ms待ってAPI呼び出し
  setTimeout(async () => {
    const translation = await translate(text);
    translationCache.set(text, translation);
    showTranslation(translation);
  }, 100);
}
```

ポッドキャストなど繰り返しフレーズが多い動画で特に効果大。
