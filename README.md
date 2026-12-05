# Verification-Constrained Latent Path Marginalization (v4)

A working note: a notation for verifier-filtered LLM generation (constrained decoding plus formal verification such as Lean 4), with a conditional guarantee and open questions. The PDF in this repository contains English and Japanese versions.

## What this is
- A single probabilistic notation for the standard pipeline "sample, verify, accept".
- Conditional guarantee: if the verifier is sound, the formal specification is faithful, and the acceptance probability p_acc > 0, every accepted output satisfies the specification, and the expected number of i.i.d. samples is 1 / p_acc.
- Three open questions (scaling of p_acc, stability of attention routing, sample efficiency of error-guided retries).

## What this is not
- No new theorem. The contribution is notational. Analogies to statistical mechanics are structural only (classical partition functions, not quantum path integrals).

## Version notice
v4 supersedes v1-v3 (released under CC0). Errors in earlier versions are corrected here.

## How to cite
Jodoi, M. (2026). Verification-Constrained Latent Path Marginalization: A Notation for Neuro-Symbolic Rejection Sampling in Large Language Models (v4). https://github.com/Masaki-Jodoi/verification-constrained-latent-path-marginalization

## License and notes
CC BY 4.0 (see LICENSE). Drafted and revised with AI assistance (Claude, by Anthropic); the author is responsible for the content. Feedback and corrections are welcome via Issues.

---

# 検証制約付き潜在経路周辺化（v4）

検証器でフィルタされたLLM生成（制約付きデコーディングと、Lean 4 などの形式検証）の記法をまとめたワーキングノートです。条件付きの保証と未解決課題を含みます。PDFに英語版と日本語版が入っています。

## 内容
- 「生成して、検証して、受理する」という標準的な手順を、単一の確率記法で書いたもの。
- 条件付きの保証：検証器が健全で、形式仕様が忠実で、受理確率 p_acc > 0 であれば、受理された出力は必ず仕様を満たし、必要な試行回数の期待値は 1 / p_acc。
- 未解決課題3つ（p_acc のスケーリング、アテンション・ルーティングの安定性、誤差誘導型再試行のサンプル効率）。

## 内容ではないもの
- 新しい定理ではありません。貢献は記法の整理です。統計力学との対応は構造的な類推にとどまります（古典的な分配関数であり、量子的な経路積分ではありません）。

## バージョンについて
v4は v1〜v3（CC0で公開）を置き換えます。旧版の誤りは本版で修正しています。

## 引用の書き方
上土井真樹 (2026). Verification-Constrained Latent Path Marginalization (v4). https://github.com/Masaki-Jodoi/verification-constrained-latent-path-marginalization

## ライセンスと注記
CC BY 4.0（LICENSEを参照）。AI（Anthropic社のClaude）の支援を受けて作成・推敲しました。内容の責任は著者が負います。意見や訂正は Issues でお寄せください。
