# HTML構造ガイド（Blue Ocean）

沖縄の海・信頼感を連想させる**ブルー／ティール系**を基調にする。本気AIブランド色は使わない。

## 基本テンプレート

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【図解タイトル】 - Blue Ocean</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bo-ocean: #0c4a6e;
      --bo-lagoon: #0d9488;
      --bo-sky: #0284c7;
      --bo-gradient: linear-gradient(120deg, #0c4a6e 0%, #0d9488 45%, #0369a1 100%);
    }
    body {
      font-family: 'Noto Sans JP', system-ui, sans-serif;
    }
    .header-gradient {
      background: var(--bo-gradient);
    }
    .section-card {
      background: white;
      border-radius: 1rem;
      box-shadow: 0 4px 6px -1px rgba(15, 23, 42, 0.08);
      padding: 2rem;
      margin-bottom: 2rem;
    }
    .term-explain {
      background: linear-gradient(135deg, #ecfeff 0%, #e0f2fe 100%);
      border-left: 4px solid var(--bo-lagoon);
      padding: 1.5rem;
      border-radius: 0.75rem;
      margin: 1.5rem 0;
    }
    .char-bubble {
      position: relative;
      padding: 1.5rem;
      border-radius: 1rem;
      margin-left: 0.5rem;
    }
    .char-bubble::before {
      content: '';
      position: absolute;
      left: -10px;
      top: 20px;
      border-width: 10px;
      border-style: solid;
    }
    .client-bubble {
      background: linear-gradient(135deg, #f0fdfa 0%, #ccfbf1 100%);
      border: 2px solid #14b8a6;
    }
    .client-bubble::before {
      border-color: transparent #14b8a6 transparent transparent;
    }
    .guide-bubble {
      background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 100%);
      border: 2px solid #0284c7;
    }
    .guide-bubble::before {
      border-color: transparent #0284c7 transparent transparent;
    }
    .next-action-card {
      background: linear-gradient(135deg, #0f766e 0%, #0c4a6e 100%);
      color: white;
      border-radius: 1rem;
      padding: 1.75rem;
      margin: 2rem 0;
      box-shadow: 0 10px 25px -5px rgba(12, 74, 110, 0.35);
    }
    .badge-essential {
      background: linear-gradient(135deg, #b91c1c 0%, #ef4444 100%);
      color: white;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.875rem;
      font-weight: 600;
    }
    .badge-recommended {
      background: linear-gradient(135deg, #0369a1 0%, #0ea5e9 100%);
      color: white;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.875rem;
      font-weight: 600;
    }
    .badge-optional {
      background: linear-gradient(135deg, #475569 0%, #94a3b8 100%);
      color: white;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.875rem;
      font-weight: 600;
    }
    .toc {
      position: fixed;
      right: 2rem;
      top: 50%;
      transform: translateY(-50%);
      background: white;
      padding: 1rem;
      border-radius: 0.75rem;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
      max-height: 80vh;
      overflow-y: auto;
      z-index: 50;
      font-size: 0.875rem;
    }
    @media (max-width: 1280px) {
      .toc { display: none; }
    }
  </style>
</head>
<body class="bg-slate-50">
  <header class="header-gradient text-white py-8">
    <div class="max-w-4xl mx-auto px-4">
      <h1 class="text-3xl md:text-4xl font-bold">【タイトル】</h1>
      <p class="mt-2 text-lg opacity-90">【1行サブタイトル：誰向けか＋得られること】</p>
    </div>
  </header>

  <main class="max-w-4xl mx-auto px-4 py-8">
    <!-- コンテンツ -->
  </main>

  <script>lucide.createIcons();</script>
</body>
</html>
```

---

## 「次にやること」カード（必須コンポーネント）

```html
<div class="next-action-card">
  <div class="flex items-start gap-3">
    <div class="bg-white/15 rounded-xl p-2">
      <i data-lucide="compass" class="w-8 h-8 text-white"></i>
    </div>
    <div>
      <h2 class="text-xl font-bold">次にやること（これだけ）</h2>
      <p class="mt-2 text-lg leading-relaxed opacity-95">
        例：公式LINEを開き、キーワード<strong>「参加」</strong>を送ってください。自動返信のフォームから申込み完了です。
      </p>
      <p class="mt-3 text-sm opacity-80">迷ったら：〇〇までにこのページのチェックリストを写真に撮って保存してください。</p>
    </div>
  </div>
</div>
```

---

## Lucide アイコン（よく使う）

| 用途 | アイコン名 |
|------|-----------|
| 期限 | `calendar-clock` |
| 場所 | `map-pin` |
| チェックリスト | `list-checks` |
| 注意 | `alert-circle` |
| 成功 | `check-circle` |
| 流れ | `git-branch` / `arrow-right` |
| グループ | `users` |
| 禁止 | `ban` |

```html
<i data-lucide="calendar-clock" class="w-6 h-6 text-sky-600"></i>
```

**絵文字は使わない。**

---

## 用語解説ボックス

```html
<div class="term-explain">
  <div class="flex items-start gap-4">
    <i data-lucide="info" class="w-8 h-8 text-teal-600 flex-shrink-0"></i>
    <div>
      <div class="text-xl font-bold text-teal-900">「〇〇」とは？</div>
      <p class="text-lg mt-2 text-slate-700">
        難しい名前ですが、要は<strong class="text-teal-800">△△</strong>のことです。<br>
        この図解では<strong>「□□」</strong>と呼びます。
      </p>
    </div>
  </div>
</div>
```

---

## イベント向け：タイムライン例

```html
<div class="space-y-4 my-6">
  <div class="flex gap-4 items-start">
    <div class="w-24 flex-shrink-0 text-sm font-bold text-sky-800">Day 0</div>
    <div class="flex-1 section-card py-4">
      <p class="font-bold text-slate-800">申込締切</p>
      <p class="text-slate-600 mt-1">23:59までにフォーム送信</p>
    </div>
  </div>
  <div class="flex gap-4 items-start">
    <div class="w-24 flex-shrink-0 text-sm font-bold text-sky-800">当日</div>
    <div class="flex-1 section-card py-4">
      <p class="font-bold text-slate-800">開場・開始</p>
      <p class="text-slate-600 mt-1">10分前入室、Zoomリンクはメール</p>
    </div>
  </div>
</div>
```
