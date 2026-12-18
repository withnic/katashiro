# CORE.md — katashiro

## 1. プロジェクト概要と参照ドキュメント（オンデマンド参照）

このリポジトリは **katashiro**（プリセット: `go-cli`）である。**実装・変更前にすべてのドキュメントを丸読みしないこと（Start-From-Target）**。以下から変更対象に関係するファイル・節だけをオンデマンドで読む。設計書が大きくなったら（目安 20 KB 超）領域別に分割し、先頭ファイルを目次にする。

* `docs/design/01_project_overview.md`: 目的・全体ワークフロー・MVP スコープ・非機能要件
* `docs/design/02_data_modeling.md`: ドメイン用語・データ構造（ファイル / DB）・バリデーション・状態遷移・終了コード（肥大化時は目次として分割）
* `docs/design/03_architecture.md`: アーキテクチャ・ディレクトリ構成・セキュリティ境界・テスト戦略・ハマりどころ・環境制約メモ
* `docs/design/04_architecture_rules.md`: 共通アーキテクチャ規約（言語標準レイアウト × 3 層。書き換えない）
* `docs/adr/`: 設計判断の記録（ADR。書き方・命名・テンプレートは `docs/adr/README.md`）
* `docs/specs/README.md` / `docs/specs/`: 機能追加ごとの仕様書兼タスクチェックリスト（関連仕様のみ参照）
* `docs/lessons/`: 過去のレビューから抽出した横断的な学び（`code_review.md` / `spec_review.md`）
* `docs/prompts/`: 段階的エスカレーション修復用プロンプト（`stage1_local.md` / `stage2_expand.md` / `stage3_pivot.md`）
* `prompts/phase0.md` / `prompts/add_feature.md` / `prompts/spec_review.md` / `prompts/review.md`: 初回設計・機能追加・仕様レビュー・コードレビュー用プロンプト

> **エージェント共通構成**: 共通規範は本ファイル `CORE.md` に置き、エージェント固有の指示は入口ファイル（Claude Code は `CLAUDE.md`、Codex CLI は `AGENTS.md`、Gemini CLI は `GEMINI.md`、Antigravity は `docs/agents/agy.md` から `reifu sync` で書き出す `.agents/rules/reifu-agent.md`）へ分ける。設定変更は `.reifu.jsonc` を編集して `reifu sync` で反映する。

## 2. プロジェクト完結・安全ルール

* **プロジェクト内完結**: ファイルの作成・編集・削除は必ず本リポジトリ配下に限定し、ホームディレクトリ設定（`~/.claude/` 等）や OS システム領域を書き換えないこと。
* **機密保護**: `.env` / `.env.*` や認証情報の読み書き・コミットを禁止する。コミットの前に `reifu hook verify` が秘密情報と個人情報（ホームのパス・メールアドレス・API キー）を探す。例には `C:\Users\me`・`you@example.com` のような例示用の値を使う。
* **破壊的操作の禁止**: `git push` / `git reset --hard` / `rm -rf` などの破壊的・外部影響コマンドを実行しないこと。
* **文字コード・改行**: 生成・編集するファイルは UTF-8（BOM なし）・LF（`\n`）に統一すること。

## 3. 自律実行における行動規範

- **仕様優先（YAGNI）**: `docs/design/` および `docs/specs/` に記載のない機能や過剰な抽象化を独断で追加しないこと。
- **知見の還元**: 実装・レビュー中に判明したドメイン仕様・環境制約は `docs/design/` へ、設計判断は `docs/adr/` へ簡潔に反映して正本を最新に保つこと。
- **3 層アーキテクチャ（厳守）**: 「言語標準のエントリーポイント」×「機能ごとの縦割り（`features/`）× 3 層」で作る。依存は Presentation → Core ← Infra（または Presentation → Core → Infra）の一方向。Core は UI・HTTP・CLI フレームワーク・標準出力・SQL・ファイルパス操作を直接書かず、import もしない。Presentation は入力を検証して Core を呼び、結果を整形するだけにする。Infra には業務判断を書かない。4 層以上に分けない。`shared/` には 2 つ以上の機能が使う基盤だけを置く。依存の向きは 04 §5 のテスト・リンターで検査し、落ちたら検査を緩めずにコードを直す。言語ごとの配置・迷ったときの基準・例外は `docs/design/04_architecture_rules.md` に従う。
- **起点探索（Start-From-Target）**: 全リポジトリの無差別な `grep` やディレクトリ走査を禁止する。Level 1 では指示された起点ファイルと対応テストのみを読み、呼び出し元・型定義・依存パッケージの調査は、コンパイルエラーやスタックトレースから辿る場合および Level 2 以降でのみ許可する。
- **段階的エスカレーション修復（各 Level 最大 3 回・計 3 段階）**:
  1. **Level 1（局所修正）**: 公開 I/F を変えず、該当関数・ロジック・型不整合の局所修正で完結させる。
  2. **Level 2（周辺・構造修正）**: 前回までの失敗履歴を踏まえ、呼び出し元・依存関係・OS 差異・環境依存を含めて構造修正する。
  3. **Level 3（代替設計ピボット）**: 設計書の受け入れ基準を満たすよりシンプルな代替設計へ切り替える。
  - **早期打ち切りと敗因出力**: 同一エラーで 3 回連続失敗（または前回と全く同じエラー出力）となった場合は即座にその Level の試行を終了し、最終行に `FAIL_REASON: <試した方針> | <失敗の直接原因>` を 1 行で出力すること。全 3 段階（計 9 回）で未解決の場合は `BLOCKED_REPORT.md` に試行結果と根本原因をまとめて終了する。
- **テスト改ざん禁止**: アサーションの緩和・削除・スキップによる見かけ上のグリーン化は厳禁とする。

## 4. テストの回し方（トークンと時間を節約する）

* **変更した範囲から**: まず変更モジュールの速いテストだけを回し、全体テストは仕上げの 1 回にする。`.reifu.jsonc` に `workflow.test_sizes` があれば、自分で回すテストもフェーズの大きさまでに留める（Development commands の「テストの大きさ」。全体はフェーズ計画の最後のフェーズで回る）。
* **詳細出力を付けない**: `-v`・`--verbose`・`--nocapture` は付けない（成功ログでトークンを消費するため）。失敗行だけ読む。
* **重い検査は必要なときだけ**: `-race` やサニタイザーは並行処理変更時の仕上げ確認のみ。
* **終わるまで待つ**: フォアグラウンドで終わるまで待ち、バックグラウンドのログを何度も見に行かない。
* **実時間を待たない**: 長いタイマー・`sleep`・タイムアウトは偽の時計・モック・短い値に差し替え、1 テストを数秒に収める。実時間でしか確かめられないことは自動テストにせず、未確認として理由とともに記録し人の手動確認に回す（エージェントの実機確認も短い設定で数分以内）。
* **独立・並列に保って速く回す**: テストごとに一時ディレクトリ（`t.TempDir()` / `tmp_path` 等）や動的ポートで隔離し、共有グローバル状態・固定パス・カレントディレクトリや環境変数の書き換えを避けて並列実行できるようにする。
* **プロジェクトのコマンドを使う**: Development commands のコマンドを使い、`make` / `just` 前提にしない。

## 5. コードのコメント

* **書きすぎない**: コードだけでは分からないことだけを書く。自明な説明・書き方の説明・変更前と変更後の説明は書かない（経緯はコミットメッセージへ）。
* **長さ・位置**: 関数・メソッド上のコメント（docstring 含む）は 2 行以内。処理途中の補足は直上に 1 行だけ。
* **判断は ADR へ**: なぜその関数・構成・通常と異なる処理を選んだかは `docs/adr/` へ書き、コードからは `ADR-001` のように番号で参照する。
* **保守・定数・対象外**: 古いコメントは同じ変更で直すか消す。意味のある数値は定数にし、マジックナンバーを使わない（0・1・-1 とテスト入出力は除く）。ライセンス表記・リンター・コンパイラへの指示・自動生成されたコードのコメントは対象外。

## 6. プロジェクト固有の情報（katashiro / 形代）

### 概要と仕様の正本

日本の Web サービス・業務システムのテスト向けに、最大 100 万件の重複のないダミー個人データを、ミリ秒単位で決定論的に生成・払い出しする Go 製シングルバイナリツール（CLI + HTTP API サーバー）。

`docs/design/` は reifu のテンプレートのままなので、移行が済むまでは以下の v2 仕様書を正本（Source of Truth）とする。

* `docs/01_system_overview_and_workflow_v2.md`: 全体要件・CLI / HTTP 仕様・アルゴリズム
* `docs/02_data_models_and_rules_v2.md`: データモデル・生成ルール・フラット列名

### 技術スタック・依存制約

| カテゴリ | 選定技術・制約方針 |
| :---- | :---- |
| **言語 / ビルド** | Go（`CGO_ENABLED=0` の Pure Go シングルバイナリ） |
| **CLI 引数解析** | 標準ライブラリ `flag.NewFlagSet` のみ使用（Cobra 等の外部フレームワークは導入しない） |
| **SQLite 出力** | `modernc.org/sqlite`（CGO 不要） |
| **ファイルロック** | `github.com/gofrs/flock`（Linux / macOS / WSL / Windows 透過対応） |
| **依存方針** | 標準ライブラリ優先。不要な外部依存を増やさない |

### ディレクトリ構成（現状）

§3 の `features/` × 3 層とは異なる既存のレイアウト。移行するかどうかは別途判断する（決めたら ADR に残す）。

```
cmd/
  katashiro/main.go       # CLI エントリポイント (next / export / reset / serve)
  genmaster/main.go       # go generate 用マスタ生成・バイナリ変換ツール（処理は internal/masterbuild）
internal/
  engine/                 # Cycle-Walking Feistel, SplitMix64, Luhn, モジュラス11
  master/                 # //go:embed ゼロパース辞書リーダー, 全銀協カナ, ヘボン式ローマ字
  masterbuild/            # 内蔵シード, ken_all・gimei の取得・クレンジング・検査（genmaster と master fetch が共用）
    data/                 # 生成済み addresses.bin, names.bin
  model/                  # Persona 構造体, スマートオーバーライド (--set)
  state/                  # cursor_<profile>.json 永続化・排他制御
  exporter/               # ストリーミング出力 (json / jsonl / csv / sqlite)
  server/                 # HTTP API サーバー (katashiro serve)
docs/                     # v2 仕様書
```

### コマンド（下の Development commands より優先）

エントリポイントが `./cmd/katashiro` なので `go run .` は使えない。Lint は `go vet` に加えて golangci-lint も回す。

```
# マスタバイナリ生成（オフラインシード生成対応）
go generate ./...        # make generate

# 実行
go run ./cmd/katashiro

# テスト
go test ./...            # make test

# lint（golangci-lint。バージョンは Makefile で固定）
make lint

# バイナリビルド（CGO 無効）
CGO_ENABLED=0 go build -ldflags="-w -s" -o katashiro ./cmd/katashiro   # make build
```

### 厳守すべき設計ルール（Non-Negotiables）

1. **起動 1ms 未満のゼロパース設計**
   * 起動時に巨大な JSON を `encoding/json` でパースしない。`internal/master/data/*.bin` のオフセットインデックス付きバイナリを `//go:embed` で埋め込み、`O(1)` で参照する。
   * `cmd/genmaster` には外部ソース取得モードに加え、ネットワークなしでも 47 都道府県（公安委員会コード `10`〜`97` 付き）の辞書バイナリを生成できる内蔵シードモードを必ず維持する。
   * 埋め込む辞書は内蔵シードだけにし、実データ（郵便番号データ・gimei）は埋め込まない。実データは利用者が `katashiro master fetch` で取得し、`--master-dir` / `KATASHIRO_MASTER_DIR` を明示したときだけ使う（自動では使わない）。外部辞書の `.bin` も読み込むだけでパースしない。
2. **100 万件重複ゼロの数学的保証**
   * 空間サイズ `N = 1,000,000` に対し、20bit（10bit × 10bit、4 ラウンド）の **Cycle-Walking Feistel** を使う（単純な `% 1000000` は衝突するため厳禁）。
   * 属性の選択は `SplitMix64` + 属性別ソルト `AttrSalt` で攪拌し、属性間の相関をなくす。
   * 一意性が必須の項目（メール、電話番号下 7 桁、クレカ中間桁、銀行口座番号 `1000000+seqID`、ダミー個人番号 8 桁枠、運転免許証交付番号 6 桁 = `seqID`、パスポート番号）には `seqID` を直接または全単射で埋め込む。
3. **日付・年齢・文字変換の厳密性**
   * 基準日（`--base-date`、デフォルト `2026-01-01`）とシード（`--seed`、デフォルト `1`）で完全な再現性を保つ。
   * 満年齢は `365.2425` などの浮動小数点除算を使わず、カレンダーの月日比較で厳密に算出する。
   * 全銀協カナは濁点・半濁点を分離し、小文字カナ（`ｧｨｩｪｫｯｬｭｮ`）を必ず大文字（`ｱｲｳｴｵﾂﾔﾕﾖ`）にして、最大 30 文字に収める。
   * クレジットカードの Amex は **15 桁・CVV 4 桁**（他ブランドは 16 桁・CVV 3 桁）とする。
4. **スマートオーバーライド（`--set key=value`）の 2 段階処理**
   * **上流連動キー**: `personal.age`, `personal.birthday`, `personal.gender`, `contact.prefecture`, `personal.last_name`, `personal.first_name`, `kyc.document_type`, `profile.is_married` は生成の上流で反映し、関連項目を整合させる（年齢⇔生年月日、性別⇔名前辞書、都道府県⇔住所・運転免許証公安委員会コード、18 歳未満は免許証 `null`、18 歳未満は未婚・扶養 0、姓名⇔読みから導出したカナ・全銀協カナ・ローマ字、提示書類⇔年齢、婚姻⇔扶養・年齢）。姓名は読み（`*_hiragana` か `*_katakana`）の併記を必須とし、名前から性別を推定しない。
   * **単純上書きキー**: 上記以外のキー（`personal.full_name` など）は生成後の最終ステップで対象フィールドだけを上書きする（形態素解析による読みの推定はしない）。
   * **`--set-raw`**: 異常系テスト用。すべてのキーを整合チェックなしで生成後に上書きする。既定の生成と `--set` は常に整合したデータを出す。
5. **OOM を避けるストリーミング出力**
   * `export 1000000` で全件をスライスに溜め込まない。`json` 配列出力も含め、`bufio.Writer` で 1 件ずつストリーミング出力する。SQLite は単一トランザクション + Prepared Statement で一括 INSERT する。
6. **Non-Goals（実装しないもの）**
   * 条件検索・フィルタリング機能、カスタムフィールド用の独自 DSL、網羅的な異常系データ生成機能は追加しない。

### テスト・実装時の行動指針

* 仕上げに必ず `go test ./...` と `make lint` を実行し、全テストと lint が通ることを確認する（途中は §4 に従い、変更範囲のテストから回す）。
* Feistel 置換の 100 万件全単射テスト（`0..999,999` の衝突ゼロ検証）と境界値テスト（17 歳・18 歳・20 歳・`contact.prefecture=福岡県`・並行リクエストで重複ゼロ）を壊さないこと。


## Development commands

初回は `prompts/phase0.md` を使って設計書と前提ファイル（`go.mod`）を整えた上で、以下の標準コマンドを使用する。

- Setup — `go mod download`
- Run — `go run .`
- Format — `gofmt -s -w .`
- Lint — `go vet ./...`
- Test — `go test ./...`
- Build — `go build ./...`

### テストの大きさ

テストは触れるもので 3 つの大きさに分ける（言語によらない）。

* **Small**: 1 プロセスの中で完結し、メモリか一時ディレクトリだけを使う。子プロセス（Git を含む）・ネットワーク・実際の時間を使わない。
* **Medium**: ローカルの別プロセス・実際のファイルシステムのツール・一時ディレクトリの Git リポジトリ・ローカルのサーバーやエミュレータを使う。外部のネットワークや費用のかかるサービスは使わない。
* **Large**: 実際の外部ツール・ネットワーク・実機・費用のかかるサービスを使う。

`reifu hook verify` は `workflow.verify_steps` のあとに、フェーズの大きさ（フェーズファイルの `* **テスト**:`。`reifu run` が環境変数 `REIFU_TEST_SIZE` で渡す）に合わせて `.reifu.jsonc` の `workflow.test_sizes` のコマンドを回す。各大きさのコマンドは、その大きさ以下のテストを全部回すものとして書く。全体のテスト（`medium` まで）はフェーズ計画の最後のフェーズで回る。Large は reifu が自動で回さず、人が `reifu hook verify --size large` で回す。`workflow.test_sizes` に書いたテストのコマンドは `workflow.verify_steps` に重ねて書かない（二重に回るため）。今の `workflow.test_sizes`（内蔵プリセットの値は例）:

- small — `go test -short ./...`
- medium — `go test ./...`
- large — `go test -tags large ./...`

ゲート（reifu がコミットの前にサンドボックスの外で回す。`reifu gate approve` の承認の対象）は、`workflow.gate_steps` のあとに `workflow.gate_test_sizes` のうちフェーズの大きさ以下で最も大きいもののコマンドを回す:

- small — `go test -short ./...`
- medium — `go test ./...`

* **分け方**: Medium のテストは先頭で `if testing.Short() { t.Skip("medium: starts processes") }` を呼ぶ（共通の補助関数の中で呼べば、それを使うテストがまとめて Medium になる）。Large のテストは `//go:build large` のファイルに置く。
* **並列実行**: 共有状態（`t.Setenv`・`os.Chdir`・パッケージ変数）を書き換えない独立テスト・サブテストには `t.Parallel()` を付ける。
* **置き場所**: 新しく書くテストは、触れるものに合わせて上の分け方で置く。迷ったら大きい方にする（Small に入れて Small のコマンドが重くなるより、Medium に入れて Small から外す方が害がない）。

