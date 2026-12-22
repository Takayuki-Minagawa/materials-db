# 構造材料特性データベース / Structural Materials Properties Database

構造解析で参照できる材料特性データを閲覧するための静的 Web アプリケーションです。
GitHub Pages でホストされており、ブラウザからすぐに利用できます。

## 収録データ

931 件の材料を 11 カテゴリに分類して収録しています。

| カテゴリ | 件数 |
|---|---|
| 木質 (Wood) | 250 |
| 金属 (Metal) | 144 |
| 高分子 (Polymer) | 88 |
| エラストマー (Elastomer) | 86 |
| 地盤・土質 (Soil) | 80 |
| コンクリート・グラウト (Concrete and Grout) | 56 |
| 複合材料 (Composite) | 49 |
| 接着剤 (Adhesive) | 48 |
| フォーム (Foam) | 48 |
| セラミックス (Ceramics) | 45 |
| ガラス (Glass) | 37 |

各材料について、以下の情報を含みます。

- 線形弾性定数 (ヤング率、ポアソン比、密度など)
- 強度データ (降伏強度、引張強度、圧縮強度など)
- 非線形構成則パラメータ (J2 塑性、超弾性など)
- 直交異方性弾性定数 (木質材料・複合材料)
- ソルバー別パラメータマッピング (ANSYS, Abaqus, DOLFINx, LS-DYNA)

主な構造解析向け系列は次のとおりです。

- 金属: 構造用鋼 (ASTM A36 / A572 / A992 / A500 / A53 / A106 / A516 / A588 / A615、EN 10025-2 S235〜S355、JIS SS400 / SM490 / SN400B / SN490B / STKR400 / STKR490 / SD295 / SD345 / SD390 / SD490)、ASTM A240 ステンレス (304 / 304L / 316 / 347)、ASTM A536 ダクタイル鋳鉄、ASTM A48 ねずみ鋳鉄 (Class 30 / 40)、アルミ 2024-T3 / 5052-H32 / 5083-H116 / 3003-H14、チタン ASTM B265 Grade 2、黄銅 C36000、SSAB Domex / Strenx、Outokumpu Forta / Ultra、Hydro 6005A / 6060 / 6063 / 6082
- コンクリート・組積造: 日本建築学会 RC 規準強度クラス (Fc21〜Fc60、式による導出値)、ACI 318 強度クラス (f'c 3000〜8000 psi、式による導出値)、Eurocode 2 強度クラス (C12/15〜C90/105、軽量 LC20/22〜LC40/44)、Rapid Set / QUIKRETE 補修材・グラウト、CMU・れんが組積体
- 木質: EN 338 強度クラス、EN 14080 集成材 (GL24h〜GL32h)、Kerto-S LVL、WWPA 構造用製材等級
- 地盤・岩石: FHWA / USACE インタクトロック、カララ大理石 (Carrara Marble)、FHWA 深層混合処理土
- 複合材料: WWFE-I 3次元直交異方性一方向ラミナ (Silenka E-Glass/MY750, Toray T300/BSL914C)、Toray 炭素繊維、NASA / Toray / Hexcel / Gurit のラミナ参照値、Sika CarboDur 補強用 CFRP プレート
- 高分子・エラストマー: 汎用熱可塑性樹脂 (ABS Terluran GP-22 / 硬質 PVC-U Trovidur EC-N / PE100 BorSafe HE3490-LS / PP-H Polystone P)、BASF エンジニアリングプラスチック、DuPont Delrin 500P / Zytel 101L、AASHTO M 251 橋梁支承用ゴム (クロロプレン / 天然ゴム)、Momentive / WACKER / Smooth-On シリコーン
- フォーム・接着剤: DIAB / Gurit / Evonik / Airex / Vespel 構造用フォーム、ASTM D6817 EPS ジオフォーム (EPS15〜EPS46)、DuPont Styrofoam Highload XPS、3M / Sika / Plexus / Huntsman Araldite 構造用接着剤、Kuraray SentryGlas Xtra (SGX) 合わせガラス構造中間膜、構造用シリコーンシーラント
- ガラス・セラミックス: SCHOTT (SF11 / F2 含む) / Corning (PYREX 7740 / Gorilla Glass 3 / Victus 2 含む) / OHARA / NEG / EuroKera / Heraeus、CoorsTek / CeramTec (ZTA 25 HIP / HTZ 500 HIP / Rocar S1・S2 含む) / Materion BeO (Thermalox 995 / BW 1000) / Morgan / Saint-Gobain / Kyocera / Surmet、等方性黒鉛

標準強度クラスや製品系列のカードでは、値の成熟度を `validation_tier` で示しています。構成則の同定に必要な試験データが不足する場合は、既知の強度点や推奨モデル、未確定パラメータを明示し、不完全なソルバーカードを生成しない構成にしています。

## 機能

### 閲覧・検索
- **大分類・中分類フィルタ** — サイドバーでカテゴリを選択して絞り込み
- **テキスト検索** — 材料名・ID・カテゴリ・出典などを横断検索
- **ソルバーフィルタ** — ANSYS / Abaqus / DOLFINx / LS-DYNA のマッピングを持つ材料に絞り込み
- **数値範囲フィルタ** — ヤング率・密度・降伏強度を上下限で絞り込み (SI / US 両対応)
- **範囲値の代表表示** — 強度が範囲・最小/最大で与えられる場合、一覧・比較・CSV では保守側の最小値を使い、詳細画面では元の範囲を保持
- **並び替え** — 名称順、分類順、ヤング率・密度・降伏強度の降順、最近閲覧順
- **グリッド / テーブル表示切替** — カード表示と一覧テーブルを切替
- **詳細表示** — カードをクリックすると全特性・ソルバーマッピング・出典をリンク付きで表示

### 分析・可視化
- **Ashby 散布図** — 任意の 2 物性を軸に選択し、カテゴリ別に色分けして表示 (対数スケール対応)
- **ヒストグラム** — 選択した物性の分布をカテゴリ別に表示
- **統計ダッシュボード** — カテゴリ別の材料数・平均値・範囲を一覧表示
- **レーダーチャート** — 材料比較時に主要物性を多角形チャートで可視化
- **板厚別物性チャート** — 板厚依存の強度データをライン表示
- **類似材料検索** — 物性空間での距離に基づき類似材料を推薦

### ソルバー連携
- **ソルバー入力・参照のコピー** — ANSYS / Abaqus / DOLFINx / LS-DYNA の実行可能入力と、未校正の partial / reference マッピングを区別してコピー
- **直交異方性対応** — 木質・複合材料の直交異方性弾性定数を各ソルバーの形式で出力
- **部分データの安全な処理** — 不足パラメータがある材料では 0 埋めや別モデルへの置換をせず、既知定数・未出力セクション・不足分を警告コメントで表示

### エクスポート
- **CSV ダウンロード** — 現在のフィルタ結果を CSV ファイルとしてエクスポート
- **JSON ダウンロード** — フィルタ結果を JSON 形式でエクスポート

### 比較・共有
- **材料比較** — 最大 4 件を選択し、主要物性を横並びで比較
- **お気に入り** — ブラウザの localStorage に保存、コレクションとして絞り込み可能
- **最近見た材料** — 閲覧履歴を自動記録
- **URL 共有** — 検索条件・フィルタ・選択材料の状態を URL クエリパラメータに反映し、共有やブックマークが可能

### 表示
- **SI / US 単位系切替** — ヘッダーのボタンで Pa ↔ psi、kg/m³ ↔ lb/ft³ を切替
- **日本語 / 英語切替** — ヘッダーのボタンでカテゴリ名・UI ラベルを切替
- **ダークモード / ライトモード** — OS 設定を自動検出、手動切替も可能
- **レスポンシブデザイン** — デスクトップ・モバイル対応

## 技術構成

```
index.html          メインページ
css/style.css       スタイルシート
js/app.js           アプリケーションロジック
js/features.js      物性定義・ソルバーカード生成・フィルタ補助
js/charts.js        SVG チャート描画 (散布図・レーダー・ヒストグラム・折れ線・棒)
materials_db.json   材料特性データ (JSON)
scripts/validate-materials.mjs  JSON・単位範囲・出典参照の整合性検査
scripts/test-url-range-security.mjs  URL 範囲フィルタのセキュリティ回帰テスト
```

- 外部ライブラリ・CDN への依存なし (HTML / CSS / JavaScript のみ)
- `fetch` による JSON 読み込み (GitHub Pages で動作)
- URL クエリパラメータによるビュー状態の永続化
- localStorage によるお気に入り・閲覧履歴の保持

## ローカルでの確認方法

```bash
# リポジトリをクローン
git clone https://github.com/Takayuki-Minagawa/materials-db.git
cd materials-db

# 材料データを検証
node scripts/validate-materials.mjs

# URL 範囲フィルタのセキュリティ回帰テスト
node scripts/test-url-range-security.mjs

# ローカルサーバーを起動 (Python 3)
python3 -m http.server 8080

# ブラウザで http://localhost:8080 を開く
```

`file://` プロトコルでは `fetch` が動作しないため、HTTP サーバー経由でアクセスしてください。

## データの利用に関する注意

- 本データベースは構造解析の**初期検討や学習を目的とした参考値の集約**であり、認証済みの試験データやミルシートの代替ではありません。
- 各材料の特性値は、製造元のデータシート、技術文献、および公的規格から取得しています。出典情報は各材料の詳細画面および JSON データ内に記載しています。
- 大ひずみ塑性、損傷、クリープ、疲労などの高度な解析には、実測による構成則データの使用を推奨します。
- 金属材料の非線形データの多くは、保守的な弾性完全塑性 (elastic-perfectly-plastic) モデルに基づいています。
- コンクリート損傷塑性、木材の完全直交異方性、岩石破壊、複合材損傷、フォーム圧潰、超弾性、接着界面のモデルは、製品・配合・方向・温度・ひずみ速度に対応した試験で校正してください。
- 木質材料、土質材料、接着剤の一部パラメータには、文献から推定した参考値を含みます。
- 本データベースの利用によって生じた損害について、作成者は一切の責任を負いません。

## ライセンス

本リポジトリのソースコード (HTML / CSS / JavaScript) は自由にご利用いただけます。
材料特性データの出典と利用条件については、各材料の出典情報を参照してください。
