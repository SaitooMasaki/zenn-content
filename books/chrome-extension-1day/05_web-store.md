---
title: "Chrome Web Store申請の全手順"
---

## 必要なもの一覧

| 素材 | 詳細 |
|---|---|
| アイコン | 16px・48px・128px のPNG |
| スクリーンショット | 1280×800px（最低1枚） |
| プライバシーポリシー | 公開URLが必要 |
| デベロッパーアカウント | $5（一回限り） |
| ZIPファイル | 拡張本体をまとめたもの |

## アイコンの作り方

デザインツールがなくてもCanvas APIで生成できる。

```html
<canvas id="c"></canvas>
<script>
function draw(size) {
  const c = document.getElementById('c');
  c.width = c.height = size;
  const ctx = c.getContext('2d');

  // 背景
  ctx.fillStyle = '#1a1a2e';
  ctx.beginPath();
  ctx.arc(size/2, size/2, size/2, 0, Math.PI * 2);
  ctx.fill();

  // 字幕バーを2本描く
  ctx.fillStyle = 'white';
  ctx.fillRect(size*0.17, size*0.38, size*0.65, size*0.12);
  ctx.fillStyle = '#e63946';
  ctx.fillRect(size*0.17, size*0.57, size*0.52, size*0.12);

  return c.toDataURL('image/png');
}
// [16, 48, 128].forEach(s => download(draw(s), `icon${s}.png`));
</script>
```

これをHTMLファイルとして保存してブラウザで開くと3サイズのアイコンが自動ダウンロードされる。

## プライバシーポリシーの公開

GitHub Pagesが無料で使える。

1. GitHubにリポジトリを作成（Public）
2. `privacy-policy.html`をアップロード
3. Settings → Pages → ブランチをmainに設定
4. `https://ユーザー名.github.io/リポジトリ名/privacy-policy.html` が発行される

### プライバシーポリシーの最低限の内容

```html
<h1>Privacy Policy</h1>
<p>We do not collect any personally identifiable information.</p>
<p>Subtitle text is sent to Google Translate solely to produce
   a translation. We do not store this data.</p>
<p>Your ON/OFF preference is saved using Chrome's storage API.</p>
```

## データ使用の申告

申請フォームで「どのユーザーデータを収集するか」を申告する必要がある。

DualSubtitleの場合：
- **チェックするもの**：ウェブサイトのコンテンツ（字幕テキストをGoogle Translateに送信するため）
- **チェックしないもの**：個人情報・位置情報・ウェブ履歴・その他すべて
- **3つの誓約すべてにチェック**：販売しない・目的外使用しない・融資目的で使わない

## ZIPの作り方

申請するのは拡張本体のみ。ドキュメント類は含めない。

```powershell
Compress-Archive -Path manifest.json, src, styles, icons `
  -DestinationPath release.zip
```

## 申請フォームの記入例

**単一用途（Single purpose）**
```
Display real-time Japanese translation beneath English subtitles
on YouTube to help language learners follow along in both languages.
```

**storage が必要な理由**
```
Saves the user's ON/OFF preference across browser sessions.
```

**ホスト権限（YouTube）が必要な理由**
```
Required to inject the content script that monitors subtitle text
on YouTube video pages.
```

**ホスト権限（Google Translate）が必要な理由**
```
Required for the background service worker to call Google Translate
and return translated subtitle text to the content script.
```

## 審査について

提出後、Googleのレビューが入る。通常**1〜3営業日**で結果が出る。

審査中にやること：
- SNSでの発信準備
- 次の機能の設計
- 2本目の拡張の申請
