---
title: "AIPrompter：スラッシュコマンドでプロンプト挿入"
---

## 何を作るか

ChatGPT・Claude・GeminiのテキストボックスでTyping `/` すると、保存済みプロンプトテンプレートの候補が浮かび上がり、選ぶと本文に展開される。

```
/sum とタイプ
  ↓
「Summarize」が候補として出る
  ↓
Enter で展開
  ↓
「Please summarize the following in 3 bullet points:」が挿入される
```

## DualSubtitleとの違い

DualSubtitleは特定のサイト（YouTube）に依存していた。AIPrompterは**どのサイトのどんな入力欄でも動く**設計にした。

## スラッシュコマンドの仕組み

**① inputイベントを監視**

```javascript
document.addEventListener('input', handleInput, true);

function handleInput(e) {
  const target = e.target;
  if (!isAIInput(target)) return;

  // カーソル前のテキストを取得
  const text = getTextBeforeCursor(target);
  const slashIdx = text.lastIndexOf('/');
  if (slashIdx === -1) { hideDropdown(); return; }

  // "/" の直前が文字ならURL等とみなして無視
  const before = text[slashIdx - 1];
  if (before && !/[\s\n]/.test(before)) { hideDropdown(); return; }

  const filter = text.slice(slashIdx + 1);
  showDropdown(target, filter);
}
```

**② ドロップダウンを表示してフィルタリング**

```javascript
function getFiltered() {
  if (!filterText) return prompts;
  const q = filterText.toLowerCase();
  return prompts.filter(p =>
    p.title.toLowerCase().includes(q)
  );
}
```

**③ 選択したプロンプトを挿入**

```javascript
function insertPrompt(p) {
  activeInput.focus();
  // "/" とフィルター文字を削除
  const deleteCount = 1 + filterText.length;
  for (let i = 0; i < deleteCount; i++) {
    document.execCommand('delete', false);
  }
  // プロンプトを挿入
  document.execCommand('insertText', false, p.content);
}
```

## contenteditable vs textarea の違い

ChatGPT・ClaudeはReact製の`contenteditable`を使用。
カーソル位置の取得にはSelection APIを使う。

```javascript
function getTextBeforeCursor(el) {
  if (el.tagName === 'TEXTAREA') {
    return el.value.slice(0, el.selectionStart);
  }
  // contenteditable
  const sel = window.getSelection();
  const range = sel.getRangeAt(0).cloneRange();
  const pre = document.createRange();
  pre.selectNodeContents(el);
  pre.setEnd(range.startContainer, range.startOffset);
  return pre.toString();
}
```

## 詰まったポイント：Copilotで動かない

Microsoft Copilotを追加したが動かなかった。

デバッグした結果：
- content scriptは正常ロード ✅
- 要素はTEXTAREA ✅
- inputイベントも発火 ✅

**原因**：textareaでは`window.getSelection()`が使えない。カーソル位置の座標取得に失敗し、ドロップダウンが画面外（見えない場所）に表示されていた。

修正を試みたが、Copilotは独自のスラッシュコマンドシステムを持っており干渉するため対応を断念。ChatGPT・Claude・Geminiの3つに絞った。

**教訓**：全プラットフォーム対応を最初から目指さない。動くところから公開する。

## プロンプトの保存先

`chrome.storage.local`を使用。ブラウザのローカルに保存され、拡張を削除しない限り永続する。

```javascript
// 保存
chrome.storage.local.set({ prompts });

// 読み込み
chrome.storage.local.get(['prompts'], result => {
  prompts = result.prompts || DEFAULT_PROMPTS;
});
```
