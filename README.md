# humanizer-ja

AI が生成した日本語テキストに共通する不自然なパターンを検出・削除し、自然な人間らしい文体に書き直す Claude Code スキル。

英語版 [softaworks/agent-toolkit@humanizer](https://github.com/softaworks/agent-toolkit)（オリジナルコンセプト: [@blader](https://github.com/blader/humanizer)）を日本語向けに移植・拡張したものです。

---

## インストール

```bash
npx skills add <your-github-username>/humanizer-ja
```

グローバルインストール（全プロジェクトで使用）：

```bash
npx skills add <your-github-username>/humanizer-ja -g
```

---

## 使い方

Claude Code で以下のように指示する：

```
このテキストを humanizer-ja でチェックして。
```

```
以下の文章をヒューマナイズして。
[AI が書いたと思われるテキスト]
```

スキルは自動的に 24 種のパターンを検出し、Before/After を提示する。

---

## 検出するパターン（24 種）

### コンテンツパターン
1. 冒頭の定型挨拶
2. 定型的な締めくくり
3. 過度な重要性強調
4. 曖昧な根拠付け（ウィーゼルワード）
5. 網羅的・総括的な三段テンプレート
6. 過剰な免責事項

### 語彙・文法パターン
7. AI 頻出語彙（包括的・多角的・シームレス など）
8. 「させていただく」の過多
9. 断定回避の曖昧語尾
10. 書き言葉的助詞・表現の多用
11. 説明的語尾の連発
12. 接続詞の多用

### 構造パターン
13. 箇条書き・番号リストへの過剰依存
14. 三段構成の多用
15. 過度な見出し・セクション分け
16. 体言止めの連発
17. 語末の単調さ
18. 同義語ローテーション

### コミュニケーションパターン
19. 過剰な丁寧確認
20. AI 協調的作成物
21. 感情・個性の欠如

### 冗長・曖昧表現
22. フィラーフレーズ
23. 過剰な修飾語
24. ポジティブな総括の定型化

---

## クレジット

このスキルは以下をベースに日本語向けに移植・拡張しました：

- **英語版オリジナル**: [softaworks/agent-toolkit@humanizer](https://github.com/softaworks/agent-toolkit)
- **オリジナルコンセプト**: [@blader/humanizer](https://github.com/blader/humanizer)
- **参考資料**: [Wikipedia - Signs of AI writing](https://en.wikipedia.org/wiki/Signs_of_AI_writing)

日本語特有のパターン（パターン 7〜24 の一部）は、日本語 AI 生成テキストの言語学的特徴に関する公開研究・資料を参考に独自に設計しました。

---

## ライセンス

MIT License — 詳細は [LICENSE](LICENSE) を参照。
