# キャラクター利用ガイド（Blue Ocean）

本スキルでは**オリジナルキャラ**で対話を構成する。画像は `output/images/beginner-a.png`（Aさん）・`output/images/hime-san.png`（姫野さん）を標準とする。未配置時は **イニシャルフォールバック**（`onerror`）で表示する。

## キャラクターの役割

| キャラクター | 役割 | 読者との関係 |
|------------|------|-------------|
| **初心者ユーワード会員Aさん** | クライアントの不安・誤解・素朴な疑問を代弁 | 「自分ごと」として読める |
| **ベテラン会員姫野さん** | 本質を整理し、**次の一歩**まで言語化 | 上から目線にしない |

---

## 表情・トーン（画像なし版）

画像が読み込めない場合は、**イニシャル（A／姫）**が表示される。トーンは変わらない。

| シーン | Aさん | 姫野さん |
|--------|-------|---------|
| 導入の疑問 | 不安そうに、でも丁寧語 | 落ち着き、共感から入る |
| 中盤の発見 | 「なるほど…でも〇〇は？」 | たとえ＋図で答える |
| まとめ | 自分の言葉で復唱 | 「では次はこれだけ」と1アクションに絞る |

---

## 対話パターン（HTML）

### 1. 画像アバター＋フォールバック（標準）

```html
<!-- 初心者ユーワード会員Aさん -->
<div class="flex items-start gap-4 mb-6">
  <div class="relative w-20 h-20 flex-shrink-0 shadow-sm">
    <img src="images/beginner-a.png" alt="初心者ユーワード会員Aさん" class="w-20 h-20 rounded-2xl object-cover border-2 border-teal-300 bg-teal-100" width="80" height="80" loading="lazy" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
    <div class="hidden absolute inset-0 w-20 h-20 rounded-2xl bg-teal-100 border-2 border-teal-300 flex items-center justify-center" aria-hidden="true">
      <span class="text-2xl font-bold text-teal-800">A</span>
    </div>
  </div>
  <div class="char-bubble client-bubble flex-1">
    <p class="text-lg">
      <span class="font-bold text-teal-800">初心者ユーワード会員Aさん:</span><br>
      文章だけだと、参加していいのかどうかがわからなくて…。誰向けなんですか？
    </p>
  </div>
</div>

<!-- ベテラン会員姫野さん -->
<div class="flex items-start gap-4 mb-6">
  <div class="relative w-20 h-20 flex-shrink-0 shadow-sm">
    <img src="images/hime-san.png" alt="ベテラン会員姫野さん" class="w-20 h-20 rounded-2xl object-cover border-2 border-sky-400 bg-sky-100" width="80" height="80" loading="lazy" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
    <div class="hidden absolute inset-0 w-20 h-20 rounded-2xl bg-sky-100 border-2 border-sky-400 flex items-center justify-center" aria-hidden="true">
      <span class="text-xl font-bold text-sky-900">姫</span>
    </div>
  </div>
  <div class="char-bubble guide-bubble flex-1">
    <p class="text-lg">
      <span class="font-bold text-sky-900">ベテラン会員姫野さん:</span><br>
      いい質問ですね。今日の会は「すでに個別相談を受けた方だけ」が対象です。受付はこの図の下のチェックリストで確認できます。
    </p>
  </div>
</div>
```

### 2. 納得・ひらめき（Aさん）

```html
<div class="flex items-start gap-4 mb-6">
  <div class="relative w-20 h-20 flex-shrink-0 shadow-sm">
    <img src="images/beginner-a.png" alt="初心者ユーワード会員Aさん" class="w-20 h-20 rounded-2xl object-cover border-2 border-teal-300 bg-teal-100" width="80" height="80" loading="lazy" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
    <div class="hidden absolute inset-0 w-20 h-20 rounded-2xl bg-teal-100 border-2 border-teal-300 flex items-center justify-center" aria-hidden="true">
      <span class="text-2xl font-bold text-teal-800">A</span>
    </div>
  </div>
  <div class="char-bubble client-bubble flex-1">
    <p class="text-lg">
      <span class="font-bold text-teal-800">初心者ユーワード会員Aさん:</span><br>
      つまり、締切までにフォームを送れば大丈夫なんですね。やることが一つに決まりました。
    </p>
  </div>
</div>
```

---

## セリフの書き方

### 初心者ユーワード会員Aさん

- **一人称**: 「私」
- **口調**: 丁寧語。感情を隠さないが、煽らない
- **NG**: 専門家ぶる、キラキラした空論

```
❌ 「APIを叩けばOKです」
✅ 「『API』って言われても、何をすればいいのかがわからないんです…」
```

### ベテラン会員姫野さん

- **一人称**: 「私」
- **口調**: 丁寧・落ち着き。断定は「今回のルールでは〜」のように根拠とセット
- **必須**: 説明の最後に**読者の次の一歩**を短く接続する

```
❌ 「簡単ですよ」
✅ 「一度だけ、ここを確認してください。それがクリアなら、次は〇〇だけで大丈夫です」
```

---

## 配置ルール

1. 対話は**上から順**（左右固定しない）
2. アバターは `w-20 h-20`、角丸 `rounded-2xl` で統一
3. 吹き出しのCSSクラスは [html-structure.md](html-structure.md) の `.client-bubble` / `.guide-bubble` を使う

---

## 画像ファイル

| ファイル | キャラ |
|----------|--------|
| `output/images/beginner-a.png` | 初心者ユーワード会員Aさん |
| `output/images/hime-san.png` | ベテラン会員姫野さん |

HTML と同じ階層に `images/` フォルダを置き、デプロイ時はフォルダごとアップロードする。
