# AOTG 構造マップ

- 対象: uobnnisiuk/AOTG **main @ 3a5d85c08c230c6c123da87abc61d21f21dcd2e0**（2026-11-23, PR #37 merge）。Issue/PR の状態は 2026-12-02 取得
- 生成: 機械的抽出（extract_py.py、AST・import・文書参照）＋ FlashNext（EVO-X3, qwen3.8-flash-next-iq3_s）による意味整理。もちが実ファイルで検証済み
- 凡例: [事実]＝資料に直接記載・機械的に確認可能、[推測]＝名前・構造からの解釈
- 注意: 本マップは読み取り専用の整理であり、設計判断・変更提案は含まない

## 検証メモ（もち、2026-12-02）
- 引用パスの実在: A1 は 54/54、A2 は 51件中50件が正確。残り1件は `docs/optimization-findings.md` と書かれた箇所で、正しくは `docs/field-notes/optimization-findings.md`（統合時に訂正済み。文書自体と内容の引用は実在）
- 採点まわりの混同に注意: PR #23 / #36 の実装として A2 は judge.py を挙げたが、実際の変更は **quality.py**（独立したコンパイル・実行採点器）。judge.py は「比較と品質ゲート」のモジュールで役割が異なる。PR の変更ファイルの正本は GitHub API の実績であり、対応表の [推測] 行より優先する
- モジュール役割（第1部）の引用と所在はスポット確認の範囲で正しい


# 第1部 モジュール役割マップ（FlashNext A1）

# AOTG リポジトリ モジュール役割マップ

以下は、提供された `mechanical/summary.md`（ファイル一覧・クラス・関数・インポート情報）および `README.md` の記載のみを根拠として整理したものです。

---

## 1. aotg/ 直下モジュール

### aotg/__main__.py
(1) **役割**: CLIのエントリポイントであり、サブコマンド（inspect, plan, bench, compare, build-kit, verify-kit）を処理する関数を定義している。 [事実]
(2) **主要なクラス・関数**: `main`, `_parser`, `_inspect`, `_plan`, `_bench` (他: `_compare`, `_build`, `_verify`) [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `aotg/__main__.py :: classes=[] funcs=['_inspect', '_plan', '_bench', '_compare', '_build', '_verify', '_parser', 'main']` [事実]

### aotg/adapters.py
(1) **役割**: 実行環境（Linux, Windows）のハードウェアおよびOS情報を取得するためのアダプター機能を提供する。 [事実]
(2) **主要なクラス・関数**: `HardwareAdapter`, `LinuxAdapter`, `WindowsAdapter`, `adapter_for`, `_windows_inventory` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `aotg/adapters.py :: classes=['HardwareAdapter', 'LinuxAdapter', 'WindowsAdapter'] ... imports=[]` および READMEの「ローカルOSの読み取り専用検出... --adapter linux」記述 [事実]

### aotg/artifacts.py
(1) **役割**: アーティファクト（成果物）の読み書き、JSON正規化、ハッシュ計算などの共通ユーティリティを提供する。エラー処理も含まれる。 [推測] (関数名から判断)
(2) **主要なクラス・関数**: `ArtifactError`, `canonical_json`, `digest`, `read_artifact`, `publish_artifact` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `aotg/artifacts.py :: classes=['ArtifactError'] funcs=['canonical_json', 'digest'... 'read_artifact', 'publish_artifact']` および複数の autodev モジュールがこれを import している点から共通基盤と推測 [事実/推測]

### aotg/core.py
(1) **役割**: 実験計画（plan）の生成・検証、および合成データによる試行実行（run_experiment）の中核ロジックを提供する。 [事実]
(2) **主要なクラス・関数**: `plan_experiment`, `validate_plan`, `run_experiment`, `_candidates`, `_mock_trial` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストコードから artifacts, judge, kit などと連携していることが示唆される。 [事実]
(4) **根拠**: `aotg/core.py :: funcs=['_candidates', '_plan', 'plan_experiment'... 'run_experiment']` および `tests/test_core.py ... imports=['aotg.artifacts', 'aotg.core', 'aotg.judge', 'aotg.kit', 'aotg.manifest']` [事実]

### aotg/field_bench.py
(1) **役割**: 実フィールド環境でのベンチマーク測定（チャット応答時間など）とリソーススナップショット取得を行う。 [推測] (関数名とファイル名から)
(2) **主要なクラス・関数**: `measure_chat`, `resource_snapshot`, `_positive` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `aotg/field_bench.py :: funcs=['_positive', 'measure_chat', 'resource_snapshot']` [事実]

### aotg/field_client.py
(1) **役割**: フィールド環境でのクライアント設定の検証、エンドポイント確認、およびクライアントコマンド生成を行う。 [推測]
(2) **主要なクラス・関数**: `validate_profile`, `client_command`, `_endpoint`, `_configuration` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで field_sandbox を import している。 [事実]
(4) **根拠**: `aotg/field_client.py :: funcs=['validate_profile'... 'client_command']` および `tests/test_field_client.py ... imports=[..., 'aotg.field_sandbox']` [事実]

### aotg/field_evidence.py
(1) **役割**: フィールド実験の計画凍結、品質記録の作成、および証拠（evidence）の検証を行う。 [推測]
(2) **主要なクラス・関数**: `freeze_plan`, `validate_field_plan`, `quality_record` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで artifacts を import している。 [事実]
(4) **根拠**: `aotg/field_evidence.py :: funcs=['freeze_plan', 'validate_field_plan', 'quality_record']` および `tests/test_field_evidence.py ... imports=[..., 'aotg.artifacts']` [事実]

### aotg/field_maintenance.py
(1) **役割**: システムメンテナンス計画の凍結・検証、および systemd バックエンドを通じたコマンドレンダリングやプレビューを行う。 [事実]
(2) **主要なクラス・関数**: `SystemdBackend`, `freeze_maintenance_plan`, `validate_maintenance_plan`, `render_commands` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで artifacts を import している。 [事実]
(4) **根拠**: `aotg/field_maintenance.py :: classes=['SystemdBackend'] funcs=[... 'freeze_maintenance_plan'...]` [事実]

### aotg/field_proxy.py
(1) **役割**: 測定プロセスを中継するプロキシサーバー機能を提供する。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `MeasurementProxy`, `_Handler` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `aotg/field_proxy.py :: classes=['MeasurementProxy', '_Handler']` [事実]

### aotg/field_sandbox.py
(1) **役割**: ワークスペースの検証、サンドボックス環境での実行制限（バインドマウントなど）、および argv 検証を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `validate_workspace` (推測, 実際は `_validate_workspace`), `_bindings`, `_mount`, `_child` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで artifacts を import している。 [事実]
(4) **根拠**: `aotg/field_sandbox.py :: funcs=['_validate_workspace', '_bindings'... '_child']` [事実]

### aotg/field_selftest.py
(1) **役割**: パブリックな自己テスト（selftest）の実行および結果検証を行う。 [事実]
(2) **主要なクラス・関数**: `run_public_selftest`, `_toolchain`, `_require` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで field_sandbox を import している。 [事実]
(4) **根拠**: `aotg/field_selftest.py :: funcs=['run_public_selftest'...]` および `tests/test_field_selftest.py ... imports=[..., 'aotg.field_sandbox']` [事実]

### aotg/judge.py
(1) **役割**: 実験結果（run）の比較判定、ゲートチェック、およびサマリー生成を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `compare_run`, `_summarize`, `_gates` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで core, kit, manifest と連携している。 [事実]
(4) **根拠**: `aotg/judge.py :: funcs=['_summarize', '_gates', 'compare_run']` および `tests/test_core.py ... imports=[..., 'aotg.judge'...]` [事実]

### aotg/kit.py
(1) **役割**: 検証用キット（JSONメタデータ）の構築と検証を行う。 [事実] (README記述および関数名から)
(2) **主要なクラス・関数**: `build_kit`, `verify_kit` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで core, judge と連携している。 [事実]
(4) **根拠**: `aotg/kit.py :: funcs=['_expected_kit', 'build_kit', 'verify_kit']` および README「`build-kit`／`verify-kit`」記述 [事実]

### aotg/manifest.py
(1) **役割**: マニフェストファイルの読み込み、スキーマ検証、および一意性チェックを行う。 [事実]
(2) **主要なクラス・関数**: `ManifestError`, `load_manifest`, `validate_manifest` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで adapters を import している。 [事実]
(4) **根拠**: `aotg/manifest.py :: classes=['ManifestError'] funcs=['load_manifest', 'validate_manifest'...]` および `tests/test_manifest.py ... imports=[..., 'aotg.adapters']` [事実]

### aotg/quality.py
(1) **役割**: 観測結果の格付け（grading）、レビューゲート、および環境検証を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `grade_observations`, `_review_gate` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで artifacts を import している。 [事実]
(4) **根拠**: `aotg/quality.py :: funcs=['grade_observations', '_review_gate'...]` [事実]

---

## 2. aotg/autodev/ サブパッケージ

### aotg/autodev/__main__.py
(1) **役割**: AutoDev サブコマンドのエントリポイント。shadow モードなどの制御を行う。 [推測] (関数名 `shadow` から)
(2) **主要なクラス・関数**: `main`, `shadow` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで runtime_config, queue を import している。 [事実]
(4) **根拠**: `aotg/autodev/__main__.py :: funcs=['shadow', 'main']` および `tests/test_autodev_runtime_config.py ... imports=[..., 'aotg.autodev.__main__'...]` [事実]

### aotg/autodev/auth_import.py
(1) **役割**: 認証情報のインポート処理（非公開引数の保存、プロンプト表示など）を行う。 [推測] (クラス名 `_PrivateArguments`, 関数名から)
(2) **主要なクラス・関数**: `main`, `_save`, `_prompt` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで auth_verify, queue を import している。 [事実]
(4) **根拠**: `aotg/autodev/auth_import.py :: funcs=['_save', '_prompt'... 'main']` [事実]

### aotg/autodev/auth_verify.py
(1) **役割**: GitHubおよびLinearの認証情報の検証を行う。 [事実] (クラス名から)
(2) **主要なクラス・関数**: `AuthVerification`, `verify_dedicated_auth`, `_github_token` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/auth_verify.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/candidate_git.py
(1) **役割**: 候補（Candidate）の Git 状態管理、スコープ確認、アーティファクト検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `build_candidate`, `_verify_artifact`, `CandidateGitError` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで queue, worker を import している。 [事実]
(4) **根拠**: `aotg/autodev/candidate_git.py :: funcs=['build_candidate'...]` [事実]

### aotg/autodev/chatgpt_signin.py
(1) **役割**: ChatGPT サインインフローの処理（ループバックサーバー、認証リレーなど）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `SignInError`, `_LoopbackServer`, `_relay` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで autodev パッケージ全体を import している。 [事実]
(4) **根拠**: `aotg/autodev/chatgpt_signin.py :: classes=['SignInError'... '_LoopbackServer']` [事実]

### aotg/autodev/coordinator.py
(1) **役割**: GitHub, Worker, ResultSlot などのポートを統合し、スナップショット管理や候補選択を行う調整役（Coordinator）。 [事実] (クラス名から)
(2) **主要なクラス・関数**: `Coordinator`, `Snapshot`, `Candidate` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで ledger, queue, result_slot を import している。 [事実]
(4) **根拠**: `aotg/autodev/coordinator.py :: classes=[... 'Coordinator']` [事実]

### aotg/autodev/github_read.py
(1) **役割**: GitHub API から公開情報（コミット、ブランチ、PRなど）を読み取り、インベントリを作成する。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PublicGitHubInventory`, `_get_json` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで自身のみ import。 [事実]
(4) **根拠**: `aotg/autodev/github_read.py :: classes=[... 'PublicGitHubInventory']` [事実]

### aotg/autodev/github_runtime.py
(1) **役割**: GitHub Issue, Runtime 操作、結果コメントの管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `GitHubRuntime`, `GitHubIssue`, `_run_gh` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで coordinator, queue を import している。 [事実]
(4) **根拠**: `aotg/autodev/github_runtime.py :: classes=[... 'GitHubRuntime']` [事実]

### aotg/autodev/isolated_process.py
(1) **役割**: モデル実行のための隔離プロセス（bwrap利用、オフライン名前空間など）の管理と検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `IsolatedProcess`, `_offline_namespace` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで pilot_worker, worker を import している。 [事実]
(4) **根拠**: `aotg/autodev/isolated_process.py :: classes=[... 'IsolatedProcess']` [事実]

### aotg/autodev/ledger.py
(1) **役割**: リソース予約（Reservation）やスナップショットの台帳管理、競合制御を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `Ledger`, `ReservationBlocked` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/ledger.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/linear_read.py
(1) **役割**: Linear チケット（Issue）の読み取り、フィールド検証、依存関係確認を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `LinearIntake`, `_observe` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで queue を import している。 [事実]
(4) **根拠**: `aotg/autodev/linear_read.py :: classes=[... 'LinearIntake']` [事実]

### aotg/autodev/model_egress.py
(1) **役割**: モデル通信の出力制御（SNIマッチング、TLS Hello解析など）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `run_model_client`, `_matches_sni` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで worker を import している。 [事実]
(4) **根拠**: `aotg/autodev/model_egress.py :: funcs=[... 'run_model_client']` [事実]

### aotg/autodev/model_net_filter.py
(1) **役割**: モデル通信に対するネットワークフィルタリング（権限チェック、バインドなど）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `apply_model_network_filter` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで autodev を import している。 [事実]
(4) **根拠**: `aotg/autodev/model_net_filter.py :: funcs=['... 'apply_model_network_filter']` [事実]

### aotg/autodev/pilot_installation.py
(1) **役割**: パイロット環境のインストール実行、スロット検証、Linear/GitHub連携を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotInstallation`, `run_configured_pilot` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/pilot_installation.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_launch.py
(1) **役割**: パイロットプロセスの起動、監視（supervised）、Windows観測などを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `main`, `_supervised` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/pilot_launch.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_runtime.py
(1) **役割**: パイロット実行時のリリース管理、境界定義、承認済みパイロットの実行を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotPorts`, `run_approved_pilot` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/pilot_runtime.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_supervisor.py
(1) **役割**: パイロットプロセスのスーパーバイザー機能（システムプログラム検証、Gitバイト列確認など）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `SupervisorResult`, `_trusted_supervisor` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで自身のみ import。 [事実]
(4) **根拠**: `aotg/autodev/pilot_supervisor.py :: classes=['SupervisorResult']` [事実]

### aotg/autodev/pilot_worker.py
(1) **役割**: パイロットワークの契約実行、ルート分離、時間管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotWorker`, `_separate_roots` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで candidate_git, coordinator を import している。 [事実]
(4) **根拠**: `aotg/autodev/pilot_worker.py :: classes=[... 'PilotWorker']` [事実]

### aotg/autodev/queue.py
(1) **役割**: 承認済みスコープ、Issue快照、GitHub快照などのキュー管理および検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `ApprovedScope`, `QueueResult` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、多くのテストで import されている。 [事実]
(4) **根拠**: `aotg/autodev/queue.py :: classes=['ApprovedScope'... 'QueueResult']` [事実]

### aotg/autodev/receipt_transport.py
(1) **役割**: Linear結果コメントの送信、レシート検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `ReceiptTransport`, `_linear_comment` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで remote_results, result_slot を import している。 [事実]
(4) **根拠**: `aotg/autodev/receipt_transport.py :: classes=[... 'ReceiptTransport']` [事実]

### aotg/autodev/remote_results.py
(1) **役割**: リモート結果スロットの管理、コメントターゲット検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `RemoteResultSlot`, `_valid_target` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで coordinator, result_slot を import している。 [事実]
(4) **根拠**: `aotg/autodev/remote_results.py :: classes=[... 'RemoteResultSlot']` [事実]

### aotg/autodev/result_slot.py
(1) **役割**: ローカル結果スロットの管理、ペイロード検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `LocalResultSlot`, `ResultSlotError` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/result_slot.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/runtime_config.py
(1) **役割**: 承認情報の解析・読み込み、Linear認可のロードを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `load_approvals`, `parse_approvals` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts` [事実]
(4) **根拠**: `aotg/autodev/runtime_config.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/task_definition.py
(1) **役割**: 無効なタスクXMLの生成を行う。 [事実] (関数名から)
(2) **主要なクラス・関数**: `disabled_task_xml` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで自身のみ import。 [事実]
(4) **根拠**: `aotg/autodev/task_definition.py :: funcs=['disabled_task_xml']` [事実]

### aotg/autodev/worker.py
(1) **役割**: コーディングエージェント（Codexなど）のチェックアウト準備、変更捕捉、実行結果管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `WorkerError`, `prepare_checkout` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]）だが、テストで candidate_git, coordinator を import している。 [事実]
(4) **根拠**: `aotg/autodev/worker.py :: classes=[... 'WorkerError'...] funcs=['prepare_checkout'...]` [事実]

---

## 3. tests/ モジュール

### tests/ (全体)
(1) **役割**: aotg および aotg.autodev の各モジュールに対するユニットテスト、統合テスト、およびスキーマ検証を行う。 [事実]
(2) **主要なクラス・関数**: `CoreTests`, `CoordinatorTests`, `ManifestTests` (多数存在するため代表例) [事実]
(3) **他モジュールへの依存**: ほぼすべての aotg / aotg.autodev モジュールを import している。 [事実]
(4) **根拠**: `Module dependency edges` セクションの `tests.test_* -> aotg.*` エントリ群 [事実]

### tests/check_manifest_schema.py
(1) **役割**: マニフェストスキーマのチェックを実行するスクリプト。 [推測] (ファイル名から)
(2) **主要なクラス・関数**: `main` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `tests/check_manifest_schema.py :: classes=[] funcs=['main'] imports=[]` [事実]

---

## 4. tools/ モジュール

### tools/assemble_field_evidence.py
(1) **役割**: フィールド証拠のオフラインアセンブリ、ハッシュ計算、重複チェックを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `EvidenceError`, `Reader`, `Authority` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `tools/assemble_field_evidence.py :: classes=['EvidenceError', 'Reader', 'Authority'] ... imports=[]` および docs/field-notes/offline-assessment-assembly.md の参照 [事実]

### tools/check_opencode_contract.py
(1) **役割**: OpenCode契約の検証、名前空間確認、セットアップを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `main`, `verify_namespaces` [事実]
(3) **他モジュールへの依存**: 記載なし（imports=[]） [事実]
(4) **根拠**: `tools/check_opencode_contract.py :: funcs=[... 'verify_namespaces'... 'main'] imports=[]` および docs/field-notes/opencode-1.1.53-compatibility.md の参照 [事実]

---

## 5. schema/ モジュール

### schema/manifest.schema.json
(1) **役割**: マニフェストファイルの構造定義（JSON Schema）。 [事実] (ファイル名およびREADME記述から)
(2) **主要なクラス・関数**: N/A (データファイル) [事実]
(3) **他モジュールへの依存**: N/A [事実]
(4) **根拠**: `schema/manifest.schema.json` の存在、README「[manifestスキーマ](schema/manifest.schema.json)...参照」 [事実]

---

## 6. docs/ モジュール

### docs/ (全体)
(1) **役割**: プロジェクトの設計思想（MVP）、ベンチマーク設計、AutoDev手順、フィールドノート（失敗例・知見）を記録するドキュメント群。 [事実]
(2) **主要なクラス・関数**: N/A (Markdownファイル) [事実]
(3) **他モジュールへの依存**: N/A [事実]
(4) **根拠**: `Documents` セクションのタイトル一覧（README.md, docs/autodev.md, docs/mvp.md など） [事実]

---

# プロジェクト全体の処理の流れ要約

提供された資料から読み取れる、検出から検証までの流れは以下の通りです。これは README の「想定する処理の流れ」および `__main__.py` のサブコマンド構成と一致します。

1.  **環境検出・マニフェスト作成**
    *   `aotg/adapters.py` が Linux/Windows のハードウェア情報を収集し、`schema/manifest.schema.json` に準拠したマニフェストを作成または検証する。 [事実] (README: 「環境manifest／検証... ローカル環境検出」, `adapters.py` クラス名)
    *   CLI: `python -m aotg inspect` [事実] (`__main__.py`)

2.  **計画（Plan）生成**
    *   `aotg/manifest.py` でマニフェストを検証後、`aotg/core.py` の `plan_experiment` などが最適化案や実験計画を生成・検証する。 [事実] (`core.py` 関数名, README: 「ベースライン計測...の特定」前の段階)
    *   CLI: `python -m aotg plan` [事実] (`__main__.py`)

3.  **測定（Bench/Run）**
    *   `aotg/core.py` の `run_experiment` が合成データで試行を実行する。実機環境では `field_bench.py` や `autodev/pilot_*` モ

## プロジェクト全体の処理の流れ（FlashNext A1b）

## プロジェクト全体の処理の流れ

以下は、`README.md` の「想定する処理の流れ」、`aotg/__main__.py` のサブコマンド構成、および各モジュールの関数・クラス名から推定される AOTG の主要なワークフローです。

### 1. 環境検出 (Inspect)
*   **担当モジュール**: `aotg/adapters.py`, `aotg/manifest.py` [事実]
*   **根拠**:
    *   CLI エントリポイント `aotg/__main__.py` に `_inspect` 関数が定義されている。 [事実]
    *   `adapters.py` は `HardwareAdapter`, `LinuxAdapter`, `WindowsAdapter` を持ち、OS やハードウェア情報を収集する役割を持つ。 [事実]
    *   `manifest.py` はマニフェストの読み込み (`load_manifest`) と検証 (`validate_manifest`) を行う。 [事実]
*   **処理内容**: ローカル環境（Linux/Windows）のハードウェア・ソフトウェア構成を検出し、スキーマ (`schema/manifest.schema.json`) に準拠したマニフェスト生成または検証を行う。

### 2. 計画 (Plan)
*   **担当モジュール**: `aotg/core.py` [事実]
*   **根拠**:
    *   CLI エントリポイントに `_plan` 関数が定義されている。 [事実]
    *   `core.py` に `plan_experiment`, `validate_plan` などの関数が存在する。 [事実]
*   **処理内容**: マニフェストや環境情報に基づき、実行すべき実験計画（パラメータセットなど）を生成し、その妥当性を検証する。

### 3. 測定・試行 (Bench / Run)
*   **担当モジュール**: `aotg/core.py`, `aotg/field_bench.py` [事実]
*   **根拠**:
    *   CLI エントリポイントに `_bench` 関数が定義されている。 [事実]
    *   `core.py` に `run_experiment` (合成データでの試行) が存在する。 [事実]
    *   `field_bench.py` に `measure_chat`, `resource_snapshot` があり、実環境での測定機能を示唆している。 [推測] (関数名およびファイル名から)
*   **処理内容**: 計画された実験を実行する。Mock 環境では `core.py` が合成データで試行し、フィールド環境では `field_bench.py` などがリソーススナップショットや応答時間を測定する可能性がある。

### 4. 比較・判定 (Compare)
*   **担当モジュール**: `aotg/judge.py`, `aotg/core.py` [事実]
*   **根拠**:
    *   CLI エントリポイントに `_compare` 関数が定義されている。 [事実]
    *   `judge.py` に `compare_run`, `_summarize`, `_gates` が存在し、結果の比較とゲートチェックを行う役割を持つ。 [推測] (関数名から)
*   **処理内容**: ベースラインと実験結果を比較し、品質ゲートを通過したかどうかを判定する。

### 5. キット生成 (Build Kit)
*   **担当モジュール**: `aotg/kit.py` [事実]
*   **根拠**:
    *   CLI エントリポイントに `_build` 関数が定義されている。 [事実]
    *   `kit.py` に `build_kit`, `verify_kit` が存在する。 [事実]
    *   README に「`build-kit`／`verify-kit`」の記述がある。 [事実]
*   **処理内容**: 検証結果や設定をまとめた「キット」（アーティファクト）を生成する。

### 6. 検証 (Verify)
*   **担当モジュール**: `aotg/kit.py`, `aotg/artifacts.py` [推測]
*   **根拠**:
    *   CLI エントリポイントに `_verify` 関数が定義されている。 [事実]
    *   `kit.py` に `verify_kit` が存在する。 [事実]
    *   `artifacts.py` はアーティファクトの読み書き・ハッシュ計算 (`digest`) を行う共通基盤であり、キットの整合性検証に使用されると推測される。 [推測] (関数名と依存関係から)
*   **処理内容**: 生成されたキットが正しく、改ざんされていないかを検証する。

# 第2部 Issue・PR ↔ 仕様・実装・テスト対応（FlashNext A2）

**注意**: 提供された `issues_open.md` および `prs_merged.md` は要約リストであり、各 Issue/PR の詳細な本文や変更ファイル一覧が含まれていません。したがって、「関連する実装・テスト」は、Issue/PR タイトルに含まれる識別子（ADV-x, UOB-xx 等）やキーワードから、`mechanical/summary.md` に記載されたモジュール名・クラス名・ドキュメント見出しとの**名前一致または論理的な近さ**に基づいて推測しています。

---

### (1) OPEN Issue の対応関係

| Issue番号と題名 | 関連する仕様文書（docs） | 関連する実装ファイル（aotg/） | 関連するテスト（tests/） | 根拠 | [事実]/[推測] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#2**<br>AOTG AutoDev policy — bounded, independent, one-PR-at-a-time (AOTG-AUTODEV-V1) | `docs/autodev.md` | `aotg/autodev/coordinator.py`<br>`aotg/autodev/queue.py`<br>`aotg/autodev/ledger.py` | `tests/test_autodev_coordinator.py`<br>`tests/test_autodev_queue.py` | Issueタイトルに「AutoDev policy」「one-PR-at-a-time」があり、`docs/autodev.md`の「実行順序」や`coordinator`（調整役）、`queue`（待機列管理）が該当する。 | [推測] |
| **#3**<br>Infra: AOTG dedicated K8 AutoDev (bounded issue→Draft PR, isolated from Footprint) | `docs/autodev.md` | `aotg/autodev/pilot_runtime.py`<br>`aotg/autodev/isolated_process.py`<br>`aotg/autodev/github_runtime.py` | `tests/test_autodev_pilot_runtime.py`<br>`tests/test_autodev_isolated_process.py` | Issueタイトルに「K8」「Draft PR」「isolated」があり、`pilot_runtime`（パイロット実行）、`isolated_process`（隔離プロセス）、`github_runtime`（PR生成）が該当する。`docs/autodev.md`はAutoDev全体の仕様書。 | [推測] |
| **#4**<br>Infra: AOTG independent PR review, CI/head gate, bounded repair and next-issue handoff | `docs/autodev.md` | `aotg/autodev/candidate_git.py`<br>`aotg/autodev/github_read.py`<br>`aotg/autodev/coordinator.py` | `tests/test_autodev_candidate_git.py`<br>`tests/test_autodev_github_read.py` | Issueタイトルに「PR review」「CI/head gate」があり、`candidate_git`（候補のGit検証）、`github_read`（GitHub情報読み取り）が該当する。 | [推測] |
| **#7**<br>UOB-50: Define the first offline benchmark pilot scope | `docs/benchmark.md` | `aotg/field_bench.py`<br>`aotg/core.py`<br>`aotg/judge.py` | `tests/test_field_bench.py`<br>`tests/test_core.py` | Issueタイトルに「offline benchmark」があり、`docs/benchmark.md`（基準ベンチのfixtureと測定設計）および`field_bench.py`（フィールド計測）、`core.py`（実験計画・実行）が該当する。Issue番号#7は`docs/autodev.md`内にも参照されているが、内容はベンチマーク定義。 | [事実] (Issue#7の言及)<br>[推測] (実装対応) |
| **#24**<br>Harden ABBA adoption against measurement noise and metric regressions (ADV-8/9) | `docs/benchmark.md`<br>`docs/mvp.md` | `aotg/judge.py`<br>`aotg/core.py`<br>`aotg/artifacts.py` | `tests/test_core.py`<br>`tests/test_quality.py` | 「ABBA adoption」「measurement noise」は比較実験の統計的堅牢性に関わる。`judge.py`（比較・採点）や`core.py`（実験実行）が該当する可能性が高い。「ADV-8/9」はAutoDev関連だが、文脈上ベンチマーク評価の強化と思われる。 | [推測] |
| **#25**<br>Preserve observed trial failures and rejected proxy requests (ADV-10/11) | `docs/field-notes/failures-and-limitations.md` | `aotg/field_proxy.py`<br>`aotg/core.py`<br>`aotg/artifacts.py` | `tests/test_field_proxy.py`<br>`tests/test_core.py` | 「proxy requests」は`field_proxy.py`に直接対応する。「observed trial failures」は実験結果の保存であり、`artifacts.py`や`core.py`が関与する。`failures-and-limitations.md`にはF-003（stdout採点偽装）等の失敗事例があり関連性が高い。 | [推測] |
| **#32**<br>Record swap-guard trigger evidence and diagnose before EVO optimization retry (UOB-50/UOB-52) | `docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/optimization-findings.md` | `aotg/core.py`<br>`aotg/judge.py`<br>`aotg/artifacts.py` | `tests/test_core.py`<br>`tests/test_quality.py` | 「EVO optimization」「swap-guard」は最適化プロセスに関するもの。`evo-x3-first-implementation.md`や`optimization-findings.md`に関連する記録・診断機能が該当する。実装としては実験制御（core）と証拠保存（artifacts）が中心と考えられる。 | [推測] |
| **#33**<br>AOTG-13: AIはチューニング段階のみ使用し、定型工程をツールキットで完結させる | `docs/mvp.md` | `aotg/kit.py`<br>`aotg/core.py` | `tests/test_core.py` | 「ツールキット」は`kit.py`（build_kit, verify_kit）に直接対応する。MVP設計文書`mvp.md`に方針が記載されている可能性が高い。 | [推測] |
| **#34**<br>AOTG-14: Collect and classify upstream speedup mechanisms for reproducible tuning (UOB-80) | `docs/field-notes/optimization-findings.md` | `aotg/judge.py`<br>`aotg/core.py`<br>`aotg/artifacts.py` | `tests/test_core.py`<br>`tests/test_quality.py` | 「upstream speedup mechanisms」は最適化手法の収集・分類であり、ベンチマーク結果の分析（judge）と保存（artifacts）に関わる。`optimization-findings.md`に「O-001: decode速度...」等の知見が記載されている。 | [推測] |
| **#39**<br>K8クライアント接続：64試行比較の前提（契約確認と不足分の実装） | `docs/mvp.md` (または `docs/autodev.md`) | `aotg/field_client.py`<br>`aotg/autodev/model_net_filter.py`<br>`aotg/autodev/isolated_process.py` | `tests/test_field_client.py`<br>`tests/test_autodev_model_net_filter.py` | 「K8クライアント接続」はフィールド環境からのアクセスであり、`field_client.py`（プロファイル検証・コマンド生成）が該当する。「64試行比較の前提」はベンチマーク実行準備であり、ネットワークフィルタリング（`model_net_filter.py`）や隔離プロセス設定が関わる可能性が高い。 | [推測] |

---

### (2) マージ済みPR の対応関係

| PR番号と題名 | 関連する仕様文書（docs） | 関連する実装ファイル（aotg/） | 関連するテスト（tests/） | 根拠 | [事実]/[推測] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PR #37**<br>docs: READMEにAMDローカルLLM実測記事4件を追加 | `README.md` | なし（ドキュメントのみ） | なし | PRタイトル「docs:...」およびファイルパス`README.md`。`mechanical/summary.md`のDocumentsセクションで`README.md`が確認できる。 | [事実] |
| **PR #23**<br>Fix AOTG-ADV-4: reject overflow-based C++ interval solutions | `docs/benchmark.md` | `aotg/judge.py`<br>`aotg/core.py` | `tests/test_core.py`<br>`tests/fixtures/benchmark/...` | 「C++ interval solutions」はベンチマーク課題（`intervals.cpp`等）に関する採点ロジックの変更。`judge.py`が採点を担当する。ADV-4というIDからAutoDev関連のバグ修正だが、内容は評価ロジック。 | [推測] |
| **PR #36**<br>Fix AOTG-ADV-18: reject graders that ignore observation values | `docs/autodev.md` | `aotg/judge.py`<br>`aotg/core.py` | `tests/test_core.py`<br>`tests/test_quality.py` | PRタイトルに「ADV-18」があり、`docs/autodev.md`の見出し「ADV-18：観測の値を無視する採点器の拒否」と一致。実装は採点ロジック（judge）に関わる。 | [事実] (Issue/Doc ID一致)<br>[推測] (実装ファイル) |
| **PR #20**<br>Repair bounded OpenCode tool use and preserve offline contract verification | `docs/field-notes/opencode-1.1.53-compatibility.md` | `aotg/kit.py`?<br>`tools/check_opencode_contract.py` | なし（ツールスクリプト） | PRタイトルに「OpenCode」「offline contract verification」があり、専用ツール`tools/check_opencode_contract.py`および関連ドキュメントが該当する。 | [推測] |
| **PR #19**<br>Record first real maintenance, restored API diagnostics and incomplete coding task | `docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/failures-and-limitations.md` | `aotg/artifacts.py`<br>`aotg/core.py` | `tests/test_core.py` | 「Record ...」は実験結果・状態の記録であり、`artifacts.py`（証拠保存）が中心となる。ドキュメントに「実装と検証の境界」「失敗と制限」が記載されている。 | [推測] |
| **PR #18**<br>Preserve offline field assessment assembly and evidence contracts | `docs/field-notes/offline-assessment-assembly.md` | `tools/assemble_field_evidence.py`<br>`aotg/artifacts.py` | なし（ツールスクリプト） | PRタイトルに「offline field assessment assembly」があり、専用ドキュメントおよびツール`tools/assemble_field_evidence.py`が該当する。 | [事実] (パス・見出し一致)<br>[推測] (実装) |
| **PR #17**<br>Preserve I/O coverage and clock-resolution findings | `docs/benchmark.md`<br>`docs/mvp.md` | `aotg/field_bench.py`<br>`aotg/core.py` | `tests/test_field_bench.py` | 「I/O coverage」「clock-resolution」は計測精度に関する知見であり、`field_bench.py`（リソーススナップショット・Chat測定）やコア実験ロジックに関わる。PR#16と関連が深い。 | [推測] |
| **PR #16**<br>Make first-token timing tests independent of clock resolution | `docs/benchmark.md` | `aotg/field_bench.py`? | `tests/test_field_bench.py` | 「first-token timing」はLLM応答の初回トークン時間測定であり、`field_bench.py`の`measure_chat`が該当する可能性が高い。テスト依存性の修正。 | [推測] |
| **PR #15**<br>Add bounded real-machine measurement and recovery tools for the EVO first kit | `docs/field-notes/evo-x3-first-implementation.md` | `aotg/kit.py`<br>`aotg/core.py`<br>`aotg/artifacts.py` | `tests/test_core.py` | 「EVO first kit」「real-machine measurement」はキット構築（`kit.py`）と実機計測・復旧ツールに関わる。ドキュメントに「開始点と作業経路」等が記載されている。 | [推測] |
| **PR #14**<br>UOB-58: Resolve remaining ADV-1 and Python 3.13 test failure | `docs/autodev.md` | `aotg/autodev/candidate_git.py`? | `tests/test_autodev_candidate_git.py` | 「ADV-1」は`docs/autodev.md`の「ADV-1：候補の確定不合格と結果不明の区別」に対応する。Python 3.13互換性修正のため、各モジュールの可能性が高いが、ADV-1関連のテストファイルが該当する可能性が高い。 | [事実] (Doc ID一致)<br>[推測] (実装) |
| **PR #13**<br>UOB-58: Constrain native Codex pilot client egress | `docs/autodev.md` | `aotg/autodev/model_egress.py`<br>`aotg/autodev/pilot_worker.py` | `tests/test_autodev_model_egress.py` | 「Codex pilot client egress」はモデルクライアントの通信制限であり、`model_egress.py`（TLS Hello検証等）が直接該当する。テストも同名ファイルが存在。 | [事実] (モジュール名一致)<br>[推測] (PR対応) |
| **PR #12**<br>fix(autodev): ADV-1 確定的な候補不合格を結果不明から分離 | `docs/autodev.md` | `aotg/autodev/candidate_git.py`<br>`aotg/autodev/coordinator.py` | `tests/test_autodev_candidate_git.py`<br>`tests/test_autodev_coordinator.py` | PRタイトルに「ADV-1」「候補不合格を結果不明から分離」があり、`docs/autodev.md`のADV-1定義と一致。実装は候補検証（candidate_git）や状態管理（coordinator）に関わる。 | [事実] (Doc ID・内容一致)<br>[推測] (実装) |
| **PR #11**<br>Prepare isolated AOTG credential enrollment and read-only verification | `docs/autodev.md` | `aotg/autodev/auth_import.py`<br>`aotg/autodev/auth_verify.py` | `tests/test_autodev_auth_import.py`<br>`tests/test_autodev_auth_verify.py` | 「credential enrollment」「read-only verification」は認証情報のインポート（auth_import）と検証（auth_verify）に直接対応する。テストファイルも同名で存在。 | [事実] (モジュール名・機能一致) |
| **PR #10**<br>Supervise the whole AOTG first pilot under a bounded launch | `docs/autodev.md` | `aotg/autodev/pilot_supervisor.py`<br>`aotg/autodev/pilot_launch.py` | `tests/test_autodev_pilot_supervisor.py`<br>`tests/test_autodev_pilot_launch.py` | 「Supervise」「first pilot」はパイロット実行の監督（supervisor）と起動（launch）に直接対応する。テストファイルも同名で存在。 | [事実] (モジュール名一致) |
| **PR #9**<br>Connect the isolated AOTG pilot to verified draft publication | `docs/autodev.md` | `aotg/autodev/pilot_runtime.py`<br>`aotg/autodev/result_slot.py`<br>`aotg/autodev/github_runtime.py` | `tests/test_autodev_pilot_runtime.py`<br>`tests/test_autodev_result_slot.py` | 「draft publication」は結果の公開（result slot, github runtime）に関わる。「isolated AOTG pilot」の実行と接続はpilot_runtimeが担う。 | [推測] |

---

### (3) 対応不明な Issue と ホットスポット

#### 対応不明・不明瞭な Issue
以下のIssueは、提供された資料（`mechanical/summary.md`のファイルリストやドキュメント見出し）から、具体的に対応する実装モジュールやテストファイルを明確に特定できない、または複数候補が絞り込めないものです。

*   **#24**: 「ABBA adoption」や「ADV-8/9」という用語が、既存の実装ファイル名（`judge.py`など）やドキュメント見出しに直接現れておらず、具体的な変更箇所（例えばどの統計関数か）が不明確です。
*   **#32**: 「swap-guard trigger」は特定のクラス名や関数名として`aotg/`以下に見当たりません。ドキュメント`optimization-findings.md`に関連する可能性が高いですが、コードレベルでの「ガード」実装の位置づけが不明です。
*   **#34**: 「upstream speedup mechanisms」の収集・分類機能に対応する専用モジュール（例: `mechanisms.py`など）はファイルリストに存在しません。既存の`judge.py`や`artifacts.py`への追加と推測されますが、確定できません。

#### 複数の Issue・PR が集中している実装領域（ホットスポット）

1.  **AutoDev パイロット実行制御 (`aotg/autodev/pilot_*.py`, `coordinator`, `queue`)**
    *   **関連Issue**: #2, #3, #4
    *   **関連PR**: #9, #10, #12, #13, #14 (一部)
    *   **根拠**: Issue #2-#4はAutoDevのポリシー・基盤に関するもので、PR #9-#10はパイロット実行と監督に関わる。`coordinator.py`, `pilot_runtime.py`, `pilot_supervisor.py`, `queue.py` が頻繁に参照される中心領域である。

2.  **ベンチマーク評価と採点ロジック (`aotg/judge.py`, `core.py`)**
    *   **関連Issue**: #7, #24, #32, #34
    *   **関連PR**: #16, #17, #23, #36
    *   **根拠**: 「benchmark」「measurement noise」「grading」に関するIssue・PRが集中。`judge.py`（比較）と`core.py`（実験実行）が共通の依存先となっている。特にADV-4, ADV-18などのIDが採点ロジックの修正を示唆している。

3.  **認証・セキュリティ境界 (`aotg/autodev/auth_*.py`, `model_egress`, `isolated_process`)**
    *   **関連Issue**: #3 (K8 isolated), #39 (K8 client connection)
    *   **関連PR**: #11, #13
    *   **根拠**: 「credential enrollment」「egress constraint」「isolated」に関する変更が集中。`auth_import.py`, `auth_verify.py`, `model_egress.py`, `isolated_process.py` が該当する。

4.  **フィールド評価・証拠アセンブリ (`aotg/field_*.py`, `tools/assemble_*`)**
    *   **関連Issue**: #7, #25 (proxy/failures)
    *   **関連PR**: #18, #19, #20
    *   **根拠**: 「offline assessment」「evidence assembly」「field notes」に関するドキュメントとツール（`tools/assemble_field_evidence.py`, `aotg/field_client.py`）が対応している。
