# social-change

社会課題に取り組む人のための Claude スキル `social-change-and-enterprise` のリポジトリ。

社会課題解決のプロジェクト、ソーシャルエンタープライズ（社会的企業・ソーシャルビジネス）、NPO、アドボカシー・キャンペーン、社会ムーブメントを、立ち上げから事業モデル・資金調達、仲間の巻き込み、システム変革、スケールと持続まで、段階ごとの成果物と判断基準つきで設計・診断・レビューする。

## できること

- **行動理論の選択**：サービス提供、ソーシャルエンタープライズ、アドボカシー、オーガナイジング、協働・カタリストの5つから、変化の起こし方の主軸と補助を選ぶ。
- **ステージゲート**：課題の発見（ステージ0）から持続・継承（ステージ5）まで、段階ごとにやること、作るもの、次へ進む基準を示す。最初の90日プランつき。
- **ソーシャルエンタープライズの設計**：事業モデルの型、二重の顧客問題、単位経済性と損益分岐、相互補助の必要比率、日本の法人格の比較、資金調達の組み合わせ（休眠預金、PFS/SIB など）、ミッション・ロック、インパクト測定。
- **キャンペーンと組織化の実務**：パワーマップ、同盟のスペクトラム、戦略チャート、1対1の対話、戦術のエスカレーション、日本の政策提言の窓口、集会の法令と安全。
- **研究知見と事例**：SSIR・HBR・政治学・ネットワーク科学の知見と、国内外の事例（TAC、CIW、フローレンス、マザーハウスなど）。
- **テンプレート15種**：課題空間の診断、逆算ToC、MVP実験、パブリック・ナラティブ、ビジネスモデル・キャンバス、資金スタック計画など。

## 構成

```
skills/
└── social-change-and-enterprise/
    ├── SKILL.md                      # 最初の3問、行動理論の選択、ステージゲート、注意点
    └── references/
        ├── 00-playbook.md            # ステージごとの手順・質問・通過基準、最初の90日プラン
        ├── 01-launch-design.md       # 課題空間の診断、ToC、リーン・インパクト、当事者リーダー、ガバナンス
        ├── 02-engagement.md          # パブリック・ナラティブ、動員×組織化、ネットワーク科学、ニューパワー
        ├── 03-systems-change.md      # システム変革、コレクティブ・インパクト、フィールド・カタリスト、非暴力抵抗
        ├── 04-scale-sustain.md       # エンドゲーム、ツイン・エンジン、政府採用、MEL、バーンアウト
        ├── 05-social-enterprise.md   # 事業モデル、単位経済性、法人格、資金調達、ミッション・ロック、インパクト測定
        ├── 06-campaign-tools.md      # パワーマップ、同盟のスペクトラム、戦略チャート、1対1対話、政策提言の窓口、集会の安全
        ├── case-library.md           # 事例索引と詳細（ムーブメント4、ソーシャルエンタープライズ3）
        └── templates.md              # 診断、ToC、MVP、ナラティブ、ビジネスモデル、単位経済性、資金計画など15種
```

元資料の分析と改善の経緯は [ANALYSIS.md](ANALYSIS.md) を参照。

## インストール

### Claude Code（個人の全プロジェクトで使う）

```bash
git clone https://github.com/xuoz/social-change.git ~/social-change
```

```bash
mkdir -p ~/.claude/skills && cp -r ~/social-change/skills/social-change-and-enterprise ~/.claude/skills/
```

以前 `xuoz/claude` から旧版（`social-change-movement` または `social-change-and-enterprise`）をコピーしている場合は、古いフォルダを削除してからコピーする。

```bash
rm -rf ~/.claude/skills/social-change-movement
```

### Claude Code（特定のプロジェクトだけで使う）

プロジェクトのルートで：

```bash
mkdir -p .claude/skills && cp -r ~/social-change/skills/social-change-and-enterprise .claude/skills/
```

### Claude.ai

`skills/social-change-and-enterprise/` フォルダをZIPにして、設定の「Skills」からアップロードする。

## 関連スキル

シンポジウムや学術大会、公開討論会の企画・運営には、[`xuoz/claude`](https://github.com/xuoz/claude) の `academic-event-organizer` スキルを併用できる。

## 注意

- references の数値・事例は元資料に基づく。対外的な資料に引用する前に一次情報で確認すること。
- 法人制度、休眠預金、PFS、税制などの日本の制度情報は、2026年12月時点の確認に基づく。使う前に最新の情報を確認すること。
