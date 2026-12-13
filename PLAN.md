# BABOKで挑むアラジン — 全体制作計画
策定日: 2026-12-13 / v0.2 / 詳細設計登録済・承認前

## 1. 企画概要
「馬木まきの物語で学ぶラボ」第4シリーズ。
副題：～馬木まき、その願いは本当の要求ですか？～
BABOK Guide v3 と The Business Analysis Standard を基礎に、現行ECBAを主対象とする非公式独立教材。CCBA/CBAP固有の高度な判断は発展コラムとし、合格を保証しない。
本編70話、原則3000〜6000字、目標4000〜5000字。Blogger HTML、1日1記事、将来の同人誌再編集を想定。第069話の模試は長さの例外。
参考制作方式：[PMBOK](https://github.com/kotadymo/pmbok-zine/blob/main/PLAN.md)、[QC検定](https://github.com/kotadymo/qc-zine/blob/main/PLAN.md)、[ITIL](https://github.com/kotadymo/itilv5-zine)。

## 2. 根拠と範囲
- [BABOK Tasks](https://www.iiba.org/knowledgehub/business-analysis-body-of-knowledge-babok-guide/tasks/): 6知識エリア30タスク（5/5/5/4/6/5）。
- [Techniques](https://www.iiba.org/knowledgehub/business-analysis-body-of-knowledge-babok-guide/techniques/): 50技法。
- [Perspectives](https://www.iiba.org/knowledgehub/business-analysis-body-of-knowledge-babok-guide/perspectives/): Agile、BI、IT、Business Architecture、BPM。
- [ECBA Blueprint v1.1](https://www.iiba.org/globalassets/certification/ecba/files/ecba-exam-blueprint.pdf): 75分50問、9領域（BA理解20%、マインドセット14%、実践6%、Change/Need/Solution/Stakeholder/Value/Context各10%）、36活動記述、指定20技法、29基礎コンピテンシー。
- [ECBA Reference Map](https://production.iiba.org/knowledgehub/certification/ecba-certification/about-ecba-certification/roadmap-to-ecba-certification/study-and-prepare/exam-blueprint-and-reference-map/)
- [The Business Analysis Standard](https://www.iiba.org/knowledgehub/the-business-analysis-standard/)
執筆前に最新の日本語試験の適用版・用語を確認。旧試験の配点を混用しない。各細目の対応表を作成し、主説明・適用例・演習・出典・検証状態を記録する。現時点では詳細網羅性未検証。

## 3. 物語設計
1992年版映画を基本とする案。馬木まきは王国のBA担当、白ひげの青いランプの精は解説・助言担当（AIではない）。アラジンの願い、ジャスミンの自律、ジーニーの制約、王国の制度を分析の入口とする。サルタンや市民、商人など多様な利害を扱い、ジャファーの利益相反を例にする。願いをかなえることと真のニーズ・価値を満たすことを区別する。映画の場面は最小限に要約し、王国改善プロジェクトは架空と明示する。ランプの精に承認権限を与えない。映画台詞、公式問題、公式図表を転載しない。画像はオリジナルの馬木まき中心で映画固有の造形・ロゴを避け、公開前に権利確認する。

## 4. 全70話目次案

### 第1部 基礎

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 001 | 馬木まき、魔法の王国に赴任する！ | BA/BABOK概要 | 001-babok-introduction.html |
| 002 | 願いをかなえれば問題解決ですか？ | BAの目的・役割 | 002-babok-ba-purpose.html |
| 003 | 魔法のランプで学ぶ6つの基本概念 | BACCM | 003-babok-baccm.html |
| 004 | 王子になりたい本当の理由は？ | ニーズ・要求 | 004-babok-need.html |
| 005 | 王国を変えるとはどういうこと？ | チェンジ | 005-babok-change.html |
| 006 | 魔法だけが解決策ではありません！ | ソリューション | 006-babok-solution.html |
| 007 | 誰のために願いをかなえるの？ | ステークホルダー | 007-babok-stakeholder.html |
| 008 | 黄金より大切なものは何ですか？ | 価値 | 008-babok-value.html |
| 009 | 王国によって常識が違う！ | コンテキスト | 009-babok-context.html |
| 010 | 優秀な分析担当者になるには？ | 原則・マインドセット | 010-babok-mindset.html |

### 第2部 計画とモニタリング

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 011 | まずは王国の分析計画を立てよう！ | 3.1 BAアプローチ計画 | 011-babok-plan-approach.html |
| 012 | 王様だけに聞けばいいんですか？ | 3.2 関与計画 | 012-babok-plan-engagement.html |
| 013 | 誰が願いを承認するの？ | 3.3 ガバナンス計画 | 013-babok-plan-governance.html |
| 014 | 願い事の記録が見つかりません！ | 3.4 情報管理計画 | 014-babok-plan-information.html |
| 015 | まきの分析活動を改善しよう | 3.5 BA活動改善特定 | 015-babok-ba-improvement.html |
| 016 | 王国の分析チームを結成します！ | 役割・組織モデル | 016-babok-organization.html |

### 第3部 引き出しとコラボレーション

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 017 | ジャスミンに何を聞けばいい？ | 4.1 引き出し準備 | 017-babok-prepare-elicitation.html |
| 018 | 本音を聞き出すにはどうする？ | 4.2 引き出し実施・インタビュー | 018-babok-conduct-elicitation.html |
| 019 | 市場を歩いて問題を探そう！ | 観察・文書分析・調査 | 019-babok-observation.html |
| 020 | みんなの願いを集めよう | ワークショップ・発想法 | 020-babok-workshop.html |
| 021 | 聞いた話は本当に正しい？ | 4.3 結果確認 | 021-babok-confirm-elicitation.html |
| 022 | 王様と市民では説明が違う？ | 4.4 情報伝達 | 022-babok-communicate.html |
| 023 | 意見が対立してしまいました！ | 4.5 協働管理 | 023-babok-collaboration.html |
| 024 | 言葉にならない願いを見つけよう | 協働ゲーム・ペルソナ | 024-babok-personas.html |

### 第4部 要求ライフサイクル管理

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 025 | 最初の願いはどこへ消えた？ | 5.1 要求トレース | 025-babok-trace.html |
| 026 | 願い事の一覧を管理しよう | 5.2 要求維持 | 026-babok-maintain.html |
| 027 | 3つしか願えないなら何を選ぶ？ | 5.3 優先順位 | 027-babok-prioritize.html |
| 028 | 昨日と願いが違います！ | 5.4 変更評価 | 028-babok-assess-change.html |
| 029 | その願い、誰が認めたんですか？ | 5.5 要求承認 | 029-babok-approve.html |
| 030 | かなえてほしいことが多すぎる！ | バックログ管理 | 030-babok-backlog.html |
| 031 | 願いから結果まで追跡しよう | 追跡総合演習 | 031-babok-trace-case.html |

### 第5部 戦略アナリシス

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 032 | 王国にはどんな問題がある？ | 6.1 現状分析 | 032-babok-current-state.html |
| 033 | 王国の強みと弱みを調べよう | SWOT | 033-babok-swot.html |
| 034 | 貧困の本当の原因を探せ！ | 根本原因分析 | 034-babok-root-cause.html |
| 035 | どんな王国を目指すのですか？ | 6.2 将来状態定義 | 035-babok-future-state.html |
| 036 | 王国には何ができるんですか？ | 能力分析 | 036-babok-capability.html |
| 037 | 魔法には危険が潜んでいます！ | 6.3 リスク評価 | 037-babok-risk.html |
| 038 | 王国を変える作戦を立てよう | 6.4 チェンジ戦略 | 038-babok-change-strategy.html |
| 039 | その変革に価値はありますか？ | ビジネスケース・財務分析 | 039-babok-business-case.html |

### 第6部 要求アナリシスとデザイン定義

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 040 | 願いを正確な要求に書き換えよう！ | 7.1 仕様化・モデリング | 040-babok-specify-model.html |
| 041 | その要求は何種類ありますか？ | 要求分類・機能/非機能 | 041-babok-requirement-types.html |
| 042 | 王国の仕組みを図にしよう | プロセスモデル・分析 | 042-babok-process-model.html |
| 043 | 市民の情報を整理したい！ | データモデル | 043-babok-data-model.html |
| 044 | 王国の法律は変えられますか？ | ルール分析 | 044-babok-business-rules.html |
| 045 | どこまでが魔法の対象ですか？ | スコープモデル | 045-babok-scope-model.html |
| 046 | 市民の立場から要求を書こう | ユーザーストーリー・ユースケース | 046-babok-user-stories.html |
| 047 | 願いの書き方に問題があります！ | 7.2 要求検証 | 047-babok-verify.html |
| 048 | それは本当に必要な願いですか？ | 7.3 要求妥当性確認 | 048-babok-validate.html |
| 049 | 願い同士のつながりを整理しよう | 7.4 要求アーキテクチャ | 049-babok-architecture.html |
| 050 | 魔法を使わない方法も考えよう！ | 7.5 デザインオプション | 050-babok-design-options.html |
| 051 | 小さな魔法で試してみよう | プロトタイプ | 051-babok-prototype.html |
| 052 | どの方法が一番価値を生む？ | 7.6 潜在価値・提案 | 052-babok-recommend.html |
| 053 | ついに王国の改善案が完成！ | 総合演習 | 053-babok-design-case.html |

### 第7部 ソリューション評価

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 054 | 願いは本当にかなったの？ | 8.1 性能測定・KPI | 054-babok-measure.html |
| 055 | 数字は良いのに不満が多い！ | 8.2 性能測定分析 | 055-babok-performance.html |
| 056 | 魔法にも限界があります！ | 8.3 ソリューション限界 | 056-babok-solution-limitations.html |
| 057 | 王国の仕組みが改善を妨げる？ | 8.4 エンタープライズ限界 | 057-babok-enterprise-limitations.html |
| 058 | もっと価値を生み出すために | 8.5 価値向上行動提案 | 058-babok-increase-value.html |
| 059 | 魔法の効果を検証しよう！ | 評価総合演習 | 059-babok-evaluation-case.html |

### 第8部 基礎コンピテンシー・専門視点

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 060 | 魔法よりも考える力が必要です！ | 分析的思考・問題解決 | 060-babok-thinking.html |
| 061 | 信頼される分析担当者になろう | 行動特性・ビジネス知識 | 061-babok-behavior.html |
| 062 | 王国のみんなを味方にしよう | コミュニケーション・対人・ツール | 062-babok-skills.html |
| 063 | 少しずつ王国を変えてみよう | アジャイル視点 | 063-babok-agile.html |
| 064 | 王国のデータから未来を考える | BI視点 | 064-babok-bi.html |
| 065 | 王国のITシステムを設計しよう | IT視点 | 065-babok-it.html |
| 066 | 王国全体の仕組みを改善したい！ | ビジネスアーキテクチャ・BPM | 066-babok-bpm.html |

### 第9部 総合演習

| No. | 物語風タイトル | 学習テーマ | ファイル名 |
|---|---|---|---|
| 067 | 馬木まき、最後の願いを分析する！ | 6エリア総合演習 | 067-babok-integrated-case.html |
| 068 | ECBAの状況判断問題に挑戦！ | 9領域・BACCM | 068-babok-ecba-scenarios.html |
| 069 | ECBA模擬試験に挑戦！ | 独自50問 | 069-babok-ecba-mock.html |
| 070 | 魔法がなくても問題は解決できる！ | 総復習・実務・資格 | 070-babok-summary.html |

## 5. 共通ケースと成果物
王国の行政・市場サービス改善を架空の共通ケースとする。NEED-01ニーズ一覧、SH-01関係者マップ、ASIS-01現状図、TOBE-01将来像、REQ-01要求台帳、RTM-01追跡表、OPT-01選択肢比較、BC-01ビジネスケース、KPI-01指標、DEC-01判断記録を版管理する。承認前後、変更理由、責任者、測定期間・単位を記録。具体数値とキャラ設定は承認後に確定。
## 6. 記事テンプレート
HTML先頭コメント：番号、【BABOK】タイトル、ファイル名、パーマリンク、検索説明、ラベル、状態、アイキャッチ案。導入と学習目標→映画の場面または架空の状況→馬木まきとランプの精の吹き出し会話→BABOKの定義・目的・使い方・判断理由・誤解→独自の成果物/図表/例題→実務応用→ECBAポイント→独自4択2〜3問と全選択肢の解説→まとめ、次回、参考資料。単独でも理解でき、通読時は成果物が連続する。用語は初出に英語併記。タスクごとに目的、入力、活動、出力、技法・関係者の例を独自に説明。技法は目的、適用条件、手順、限界、他技法との比較を含める。コンピテンシーは行動例と有効性の確認を含める。
## 7. リポジトリ構成（予定）
```
PLAN.md
README.md
blog/posts/001-babok-introduction.html ... 070-babok-summary.html
blog/pages/index.html
blog/css/blogger-dialogue.css
docs/article-outline.md
docs/syllabus-mapping.md
docs/editorial-guidelines.md
docs/story-design.md
docs/case-baseline.md
docs/babok-glossary.md
docs/review-log.md
data/
scripts/validate_posts.py
```
既存の dialogue / dialogue-line--maki / dialogue-line--ai / dialogue-avatar / dialogue-bubble / dialogue-message を踏襲。アイキャッチは1話1枚独立生成、blog-img/babok/ 配下に別管理（正確なパスと拡張子は画像登録時に確定）。最初のh2直前にseparator形式で挿入。架空のURLを本文へ入れない。固定目次はBloggerの投稿URLを公開時に対応付ける。
## 8. 予備対応表・網羅性ゲート
30タスクは目次の3.1〜8.5に対応。ECBA指定20技法の主候補: 10.2=030, 10.5=020, 10.6=036, 10.9=044, 10.10=024, 10.15=043, 10.18=019, 10.25=018, 10.27=015/070, 10.28=054, 10.32=016, 10.34=042, 10.35=042, 10.38=037, 10.40=034, 10.41=045, 10.43=012/024, 10.46=033, 10.48=046, 10.50=020。残り30技法、29コンピテンシー、36活動記述、Standardの原則・基礎内容は詳細表で個別に割当。見出しへの記載だけで網羅済みとしない。各行に出典と記事・説明・演習・検証状況を付ける。
## 9. 制作工程と完了条件
1. 本計画承認、公式細目対応表・キャラクター・共通ケース・用語表を確定。
2. 第001話試作、分量、物語と会話、専門説明、Blogger表示のレビュー。
3. 002〜070を順次執筆。区切りごとに技術校閲、物語・成果物整合、重複・説明不足・用語・数値・正答と誤答理由の検証。
4. 全話の網羅性と技術的正確性を独立再校閲。HTML構文、番号欠番、slug一意性、メタ情報、リンク、画像alt、モバイル表示を確認。
5. アイキャッチと固定目次、全記事の最終確認。GitHub登録とBlogger公開は別工程。
## 10. 未決事項
70話構成、1992年版、ランプの精、王国改善ケースは提案。細目対応表・記事・画像・スクリプトは未作成。公式日本語用語と試験適用版、権利、実際のBlogger表示は未確認。計画承認後に着手。

## 11. v0.2 学習範囲照合・全70話詳細設計（2026-12-13）
- [学習範囲対応表](docs/syllabus-mapping.md)：30タスク、50技法（新ECBA指定20を含む）、29能力、36活動記述、5視点、7原則を主担当話に割当。公式列挙単位で設計上の欠落なし。本文・公式下位要素・Reference Map全参照先の検証は未完。
- [全70話詳細執筆仕様](docs/article-outline.md)：各話の物語、学習目標、必須項目、技法・能力・ECBA活動、成果物、演習、前後接続を指定。番号・タイトル・ファイル名は維持。
- [執筆・校閲仕様](docs/editorial-guidelines.md)：本文と演習の必須要件、技術校閲・HTML品質基準。
- [共通ケース設計](docs/case-baseline.md)：市場営業許可・相談窓口改善の架空データと要求・成果物の版管理。数値は承認前の提案。
- IIBA公式翻訳版案内によると新ECBAは英語のみ、日本語版は従来方式。両方に対応し、配点・試験形式を混用しない。069は新方式50問、従来日本語版50問は独立補足として設計する。公開時に適用版を再確認。
- 本文・画像・模試・Blogger表示は未作成/未検証。次工程はキャラクター設定と第001話試作。公式日本語用語、各タスク下位要素、Standardの詳細は執筆時に照合。

## 12. 執筆開始・キャラクター確定
第001話はユーザー確認済み。解説役はAIではなく年老いた青いランプの精。アイコンは https://raw.githubusercontent.com/kotadymo/blog-img/main/babok/icon/icon-maki.webp と https://raw.githubusercontent.com/kotadymo/blog-img/main/babok/icon/icon-genie.webp を用いる。既存CSSの dialogue-line--ai は互換性維持のためのクラス名でありキャラクター設定ではない。002〜070は順次登録し、本文の技術校閲・網羅性・公開確認を別工程とする。
