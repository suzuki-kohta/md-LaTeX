# MdToLaTeX (Markdown to LaTeX & PDF Editor)

VS Code 風の操作感を備えた、**Markdown と LaTeX のリアルタイム双方向編集が可能なブラウザ完結型 PDF エディター**です。

理系文書・教材・論文・指導案などの作成に特化し、数式パレット、Mafs / TikZ によるグラフ・図形描画、Word 風テーブル挿入、コールアウト枠（定理・定義・命題など）の自動変換、Cloud LaTeX / Overleaf 互換の LaTeX コード出力をサポートしています。

---

## 1. プロジェクト概要

### 1.1 これがどのようなものなのか
Markdown の「手軽で素早い執筆体験」と、LaTeX の「美しく厳密な組版・数式表現」をシームレスに融合させた Web アプリケーションです。

- **ブラウザ完結（サーバーレス）**: すべての変換処理・状態管理はブラウザ上で動作。編集データはブラウザ内の IndexedDB に自動永続化されます。
- **3ペイン UI**:
  1. **左ペイン**: ワークスペース（ファイルツリー管理、新規作成/削除/リネーム/複製、テンプレート選択）
  2. **中央ペイン**: Markdown エディター（左）と LaTeX エディター（右）の 2 分割（比率変更可、Monaco Editor 搭載）
  3. **右ペイン**: リアルタイム プレビュー（KaTeX / Mafs ベースの高速描画、ページめくり、目次ジャンプ、全画面/別ウィンドウ表示、PDF エクスポート）
- **Cloud LaTeX / Overleaf 互換重視**: 生成された LaTeX コードをコピー＆ペーストするだけで、Cloud LaTeX や Overleaf（LuaLaTeX / upLaTeX / pdfLaTeX）でもエラーやレイアウト崩れなく即座にコンパイル可能です。

### 1.2 主な機能
- **Markdown ⇔ LaTeX 双方向リアルタイム同期**: 片方を編集すると他方が自動更新（ソース・オブ・トゥルース管理）。
- **理系文書向け拡張記法**:
  - 定理・定義・命題・証明などのコールアウト（`> [!定理 (1.1)]` ⇔ `\begin{定理}[定理 (1.1)]`）
  - 数式参照（`\label{eq:1}` / `\eqref{eq:1}`）
  - 複数行数式、cases、aligned、subequations 等のスマート相互変換
- **数式入力パレット (Math Palette)**:
  - 大学数学・物理・工学レベル（微積分、線形代数、集合論、ギリシャ文字、極限、矢印など）をワンクリックで挿入。カーソル位置追従機能付き。
- **数学グラフ・図形描画機能 (Mafs & TikZ)**:
  - 単位円、1次・2次・3次関数、三角関数（$\tan$ 含む不連続関数の漸近線分割出力対応）、平面ベクトル、幾何図形を GUI で設定・プレビューし、TikZ / PGFPlots コードとして出力。
- **Word 風テーブル作成 (Table Grid Picker)**:
  - 10×10 のグリッドをホバーして直感的に行・列を指定。
  - 学術論文向け（`booktabs`: toprule / midrule / bottomrule）や指導案向け（`tabularx` 全枠線）のスタイルに対応。
- **仮想ターミナル**:
  - `ls`, `cd`, `mkdir`, `mv`, `cp`, `rm`, `history` などの Linux コマンドでファイル操作が可能。
- **ダークモード / ライトモード対応**:
  - エディター・UI は好みのテーマを選択可能（PDF プレビューは LaTeX の指定カラーを忠実に出力）。

### 1.3 技術スタック
| 分類 | 採用技術 |
| :--- | :--- |
| **フレームワーク** | React 19, TypeScript, Vite |
| **スタイリング** | Tailwind CSS v4, Lucide React (アイコン) |
| **エディター** | Monaco Editor (`@monaco-editor/react`, `monaco-editor`) |
| **数式・レンダリング** | KaTeX (`katex`, `@types/katex`) |
| **グラフ・図形描画** | Mafs (`mafs`), TikZ / PGFPlots 生成ロジック |
| **データ永続化** | IndexedDB (`idb`) |
| **PDF 出力** | jsPDF, html2canvas |
| **設定・メタ構文** | YAML (`yaml`) |
| **リンター** | Oxlint (`oxlint`) |
