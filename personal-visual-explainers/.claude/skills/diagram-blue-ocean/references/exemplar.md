# 作成例パターン（Blue Ocean）

## 成功する図解の構造

```
1. ヘッダー（Blue Ocean グラデーション）
   └─ タイトル + 「誰向けか／読了後に何がわかるか」

2. 導入（初心者ユーワード会員Aさん → ベテラン会員姫野さん）
   └─ 「文章だけだと不安なポイント」を代弁 → 図で整える約束

3. 次にやること（早めにも置いてよい）
   └─ 長文の前に「結論の行動」を1つ（オプションだがイベント系では推奨）

4. 用語解説ボックス
   └─ 初出の専門用語（プロンプト、LP、自動化など）

5. まず押さえる3つ
   └─ 必須 / 推奨 / 任意 などバッジで優先度

6. 本編（セクションカード）
   └─ イベントなら：日程・対象・持ち物・流れ・禁止事項
   └─ AI説明なら：Before/After、よくある誤解、チェックリスト

7. 図解パネル（たとえ話・フロー・表）

8. まとめ対話
   └─ Aさんが自分言葉で復唱 → 姫野さんが「次はこれだけ」

9. 次にやること（最終・必須）
   └─ 1アクションに限定。締切があれば同じブロック内に明記

10. 目次（フローティング・デスクトップのみ）
```

---

## 「まず押さえる3つ」の例（イベント）

```html
<div class="section-card">
  <div class="flex items-center gap-3 mb-6">
    <div class="w-12 h-12 bg-gradient-to-br from-teal-600 to-sky-600 rounded-xl flex items-center justify-center">
      <i data-lucide="list-checks" class="w-6 h-6 text-white"></i>
    </div>
    <div>
      <h2 class="text-2xl font-bold text-slate-800">まず押さえる3つ</h2>
      <p class="text-slate-500">ここだけ読めば参加判断できます</p>
    </div>
  </div>

  <div class="grid gap-4">
    <div class="flex items-start gap-4 p-4 bg-gradient-to-r from-red-50 to-orange-50 rounded-xl border-l-4 border-red-500">
      <div class="w-10 h-10 bg-red-600 text-white rounded-full flex items-center justify-center font-bold flex-shrink-0">1</div>
      <div>
        <div class="flex items-center gap-2 mb-1">
          <span class="font-bold text-lg text-slate-800">対象者</span>
          <span class="badge-essential">必須</span>
        </div>
        <p class="text-slate-600">個別相談済みの方のみ。未相談の方は別枠の説明会へ。</p>
      </div>
    </div>

    <div class="flex items-start gap-4 p-4 bg-gradient-to-r from-sky-50 to-cyan-50 rounded-xl border-l-4 border-sky-500">
      <div class="w-10 h-10 bg-sky-600 text-white rounded-full flex items-center justify-center font-bold flex-shrink-0">2</div>
      <div>
        <div class="flex items-center gap-2 mb-1">
          <span class="font-bold text-lg text-slate-800">締切</span>
          <span class="badge-recommended">重要</span>
        </div>
        <p class="text-slate-600">4/10（木）23:59 までにフォーム送信。翌日以降はキャンセル待ち。</p>
      </div>
    </div>

    <div class="flex items-start gap-4 p-4 bg-gradient-to-r from-slate-50 to-slate-100 rounded-xl border-l-4 border-slate-400">
      <div class="w-10 h-10 bg-slate-600 text-white rounded-full flex items-center justify-center font-bold flex-shrink-0">3</div>
      <div>
        <div class="flex items-center gap-2 mb-1">
          <span class="font-bold text-lg text-slate-800">持ち物</span>
          <span class="badge-optional">任意</span>
        </div>
        <p class="text-slate-600">メモ帳と現在の料金表（あれば）。なくても参加は可能です。</p>
      </div>
    </div>
  </div>
</div>
```

---

## 分岐（参加OK / NG）の例

```html
<div class="section-card">
  <h2 class="text-2xl font-bold text-slate-800 mb-4">参加できる？ 30秒チェック</h2>
  <div class="grid md:grid-cols-2 gap-4">
    <div class="rounded-xl border-2 border-teal-400 bg-teal-50 p-4">
      <div class="flex items-center gap-2 font-bold text-teal-900 mb-2">
        <i data-lucide="check-circle" class="w-6 h-6"></i> 参加OKの例
      </div>
      <ul class="list-disc list-inside text-slate-700 space-y-1">
        <li>事前に個別相談を受けている</li>
        <li>当日はカメラONで参加できる</li>
      </ul>
    </div>
    <div class="rounded-xl border-2 border-rose-300 bg-rose-50 p-4">
      <div class="flex items-center gap-2 font-bold text-rose-900 mb-2">
        <i data-lucide="ban" class="w-6 h-6"></i> 今回は見送り
      </div>
      <ul class="list-disc list-inside text-slate-700 space-y-1">
        <li>まだ相談を受けていない</li>
        <li>同業の取材・営業目的の参加</li>
      </ul>
    </div>
  </div>
</div>
```

---

## AI効率化トピック向け：Before / After

```html
<div class="section-card">
  <h2 class="text-2xl font-bold text-slate-800 mb-6">いまの悩み → このあとどう楽になるか</h2>
  <div class="flex flex-col md:flex-row items-stretch gap-4">
    <div class="flex-1 bg-slate-100 rounded-xl p-4">
      <p class="text-sm font-bold text-slate-500 mb-2">Before</p>
      <p class="text-slate-700">毎回ゼロから返信を考えて、夜に作業が残る</p>
    </div>
    <div class="flex items-center justify-center">
      <i data-lucide="arrow-right" class="w-8 h-8 text-sky-500 hidden md:block"></i>
      <i data-lucide="arrow-down" class="w-8 h-8 text-sky-500 md:hidden"></i>
    </div>
    <div class="flex-1 bg-sky-50 rounded-xl p-4 border border-sky-200">
      <p class="text-sm font-bold text-sky-700 mb-2">After</p>
      <p class="text-slate-700">よくある質問は「依頼文つき」で一発下書き。あなたは最終確認だけ。</p>
    </div>
  </div>
</div>
```

---

## 品質の最終確認（自己点検）

- スマホ幅で読んで、**スクロールwithout迷子**か（見出し・余白）
- 「次にやること」を**声に出して読んでも恥ずかしくない具体度**か
- スピリチュアル／療法の表現に触れる場合、**医療効果の断定**をしていないか（必要なら免責一文）
