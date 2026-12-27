# Hexagon 投稿準備メモ

[英語論文](../paper/main.pdf) ・ [原稿](../paper/main.tex) ・ [投稿欄用の要旨](../paper/abstract.txt) ・ [Lean 検証記録](../VERIFICATION.md) ・ [Hexagon 公式案内](https://hexagonmath.org/about)

この版はローカルで作成した原稿と検証資料です。リポジトリの公開、Hexagon への投稿、配布ライセンスの指定は含みません。

## 1. 何をアップロードするか

Hexagon の原稿には **`hexagon-source.zip` 一つ**を使います。ZIP の直下にあるのは `main.tex` だけです。図は TikZ、参考文献は本文内の `thebibliography` で完結しており、pdfLaTeX で組版できます。

| 手元にあるもの | 用途 |
|---|---|
| `hexagon-source.zip` | 英語論文の投稿用ソース |
| `paper/main.pdf` | 組版結果の照合 |
| `docs/guide-ja.pdf` | 日本語で発想を追うための別資料 |
| `examples/triangle.html` | 図2のラベルを変えて各分岐を試せる日英の補助資料 |
| `deltamatroid-intersection-git.zip` | 履歴を含むローカル Git リポジトリ |
| `delta-lean-kernel.zip` | Lean の証明項を検査するための別添資料 |

2026年12月26日に確認した[公式案内](https://hexagonmath.org/about)では、論文のソースは pdfLaTeX 形式に限られ、Lean などのコードは投稿物に含められません。ZIP は100 MiB までで、ZIP と展開後のファイルの合計は250 MiB までです。配布された Git 一式や検証用 ZIP を原稿欄に入れないでください。

## 2. 書誌情報

| 項目 | 入力案 |
|---|---|
| Title | Fast Witness Recovery for Weighted Linear Delta-Matroid Intersection |
| Contributor | Kazuki Matoya |
| Abstract | [`paper/abstract.txt`](../paper/abstract.txt) の1段落。数式はインライン TeX を使用 |
| Keywords | linear delta-matroids, weighted intersection, witness recovery, polynomial matrices, randomized algorithms, Lean 4 |
| 分野の候補 | Data Structures and Algorithms (cs.DS)、Combinatorics (math.CO) |
| MSC 2020 の候補 | 05B35、68W20、68W30、90C27 |
| 版の日付 | 26 December 2026 |

分類は入力欄がある場合の候補です。原稿に所属や連絡先は記載していません。著者の同定には投稿者の ORCID iD を使います。AI システムは寄稿者欄に追加しません。

## 3. AI 利用について

第11節末に以下を記載しています。投稿時には、実際の作業内容と本人の確認範囲に合わせて設問に回答してください。

> OpenAI Codex assisted with mathematical development, the Lean formalization, verification runs, and drafting this manuscript. The formal checks cover the Lean statements. The exposition and the comparisons with prior work require separate scholarly assessment.

Lean の検査対象は、定義した計算モデルの上での定理です。文献の解釈、研究上の位置づけ、自然言語の記述に対する人間の確認は別に必要です。公式案内では AI 利用に関する追加資料の提出は任意です。

## 4. 公開前に確認する箇所

- **先行研究との比較**　[Koana–Wahlström, STACS 2025](https://doi.org/10.4230/LIPIcs.STACS.2025.62) の p. 62:8、Corollary 4、Theorem 5、Corollary 6 と、本稿の表1を照合します。任意の解・最適値・最適解の区別、体のサイズの条件、演算モデルの違いが重要です。
- **同著者の別稿**　[決定的な強多項式時間アルゴリズムの論文](https://hexagonmath.org/2612.04675v2)とは、対象となる表現、重み、乱択、計算量の依存先が異なります。今回は小さな平均絶対重みでの高速な解の復元に焦点を当てています。
- **定理の範囲**　第1節の主定理、第6節の非一様な計算モデル、第10節の有限のしきい値、第11節の Lean 宣言名を確認します。射影付きでは両方の補助次元を数えます。
- **外部リンク**　第11節では、公開前の [`tomabou/deltamatroid-intersection`](https://github.com/tomabou/deltamatroid-intersection) をプロジェクト名として表示し、PDF のリンクは無効にしています。ローカル Git の `origin` だけでは読者はアクセスできません。将来リポジトリを公開した場合は、読者から開けることを確認してから `paper/main.tex` 冒頭の `\repositoryonlinefalse` を `\repositoryonlinetrue` に変更し、`python3 scripts/build-paper.py --update` で再生成すればリンクが有効になります。
- **権利と配布条件**　原稿と資料を配布する権限を確認し、投稿時にライセンスを選びます。Git リポジトリのライセンスは別の選択です。Hexagon では公開された版ごとに記録が残り、取り下げ後も版履歴や引用情報は原則公開されます。

## 5. ローカル Git と原稿を確認する

Git 用 ZIP を、隠しディレクトリ `.git` も含めて新しい場所に展開します。

```sh
unzip deltamatroid-intersection-git.zip
cd deltamatroid-intersection
git status --short --branch
git log -1 --oneline
git remote -v
git fsck --full
python3 scripts/check-source.py
```

作業ブランチは `main`、`origin` は `https://github.com/tomabou/deltamatroid-intersection.git` です。以上のコマンドはローカルの内容を調べるだけです。Lean のビルドと検査は [検証手順](../VERIFICATION.md) に従って実行できます。

英語論文の再生成には Python 3.10 以降と pdfLaTeX を使います。

```sh
python3 scripts/build-paper.py
unzip -l dist/hexagon-source.zip
```

スクリプトは ZIP 内のファイルを空のディレクトリに取り出し、シェル実行を無効にして3回組版します。`dist/deltamatroid-intersection.pdf` が確認用 PDF です。原稿を変更して追跡対象の PDF も更新するときは `--update`、同一 TeX 環境で既存の PDF とバイト単位で照合するときは `--compare` を使います。要旨や書誌情報を修正した場合は [要旨テキスト](../paper/abstract.txt) と [CITATION.cff](../CITATION.cff) も確認してください。

和文解説は XeLaTeX、Noto Serif CJK JP、Noto Sans CJK JP、Latin Modern Mono を使います。次の操作は任意です。

```sh
mkdir -p build/guide
xelatex -no-shell-escape -halt-on-error -output-directory=build/guide docs/guide-ja.tex
xelatex -no-shell-escape -halt-on-error -output-directory=build/guide docs/guide-ja.tex
```

最後に Hexagon 上で生成されたプレビューをローカル PDF と照合します。表1、図2・3、主定理の式、参考文献のリンクを重点的に確認してください。
