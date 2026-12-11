# AOTG 構造マップ

- 対象: uobnnisiuk/AOTG **main @ 3a5d85c08c230c6c123da87abc61d21f21dcd2e0**（2026-11-23, PR #37 merge）。Issue/PR の状態は 2026-12-02 取得
- 生成: 機械的抽出（extract_py.py、AST・import・文書参照）＋ FlashNext（EVO-X3, qwen3.8-flash-next-iq3_s）による意味整理。もちが実ファイルで検証済み
- 凡例: [事実]＝資料に直接記載・機械的に確認可能、[推測]＝名前・構造からの解釈
- 注意: 本マップは読み取り専用の整理であり、設計判断・変更提案は含まない

## 検証メモ（もち、2026-12-02）／修正メモ（AOTG-4、2026-12-04）
- 2026-12-06 修正（敵対レビュー AOTG-ADV-29、PR #40 コメント 7449029230。受け入れ応答 7450100109 の単一案による）: 依存抽出で `aotg` で始まる絶対 import と `from . import X` の X をリポジトリ内依存として扱い直し、誤りのあった12項目（Python 9項目＋tests／schema／docs の非 .py 3項目）を出し直した。あわせて任意の小さな残り3点（ホットスポット2の根拠行、Issue #7／#3 行の「未作成（提案）」注記と #7 への実在パス追加、field_evidence の (4) 根拠の関数一覧）を反映した。修正後にレビュアー提示の probe を再実行し、Python 項目の DIFF 0件を確認した（非 .py 3項目は probe 対象外のため grep／実在確認で照合）。
- 2026-12-04 修正（敵対レビュー AOTG-ADV-27 と ChatGPT 独立照合の受け入れ済み単一案による）: 第1部の依存一覧を base 3a5d85c の AST 再抽出（相対 import 解決つき）で全件訂正し、`field_evidence` の採否・kit 関数、`assemble_field_evidence` の主要関数、`quality.grade_source`、`core.validate_run` を追加。処理の流れに実機経路の節を追加し、途中で切れていた文を訂正。第2部は GitHub API の変更ファイル実績（PR）と Issue 本文の名指しパス（Issue）を [事実] として置き換え、従来の推測対応は別欄に分離した。Draft PR #26〜#31・#38 の行も実績つきで追加した。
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
(3) **他モジュールへの依存**: `aotg.adapters`、`aotg.artifacts`、`aotg.core`、`aotg.judge`、`aotg.kit`、`aotg.manifest`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, json, pathlib, sys [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/__main__.py :: classes=[] funcs=['_inspect', '_plan', '_bench', '_compare', '_build', '_verify', '_parser', 'main']` [事実]

### aotg/adapters.py
(1) **役割**: 実行環境（Linux, Windows）のハードウェアおよびOS情報を取得するためのアダプター機能を提供する。 [事実]
(2) **主要なクラス・関数**: `HardwareAdapter`, `LinuxAdapter`, `WindowsAdapter`, `adapter_for`, `_windows_inventory` [事実]
(3) **他モジュールへの依存**: `aotg.manifest`（相対 import を解決した実績）。標準ライブラリ等の import: ctypes, json, os, pathlib, re, subprocess, sys, typing [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/adapters.py :: classes=['HardwareAdapter', 'LinuxAdapter', 'WindowsAdapter'] ... imports=[]` および READMEの「ローカルOSの読み取り専用検出... --adapter linux」記述 [事実] ※この imports=[] は旧機械抽出の引用であり誤り。依存関係は (3) の訂正値（相対 import 解決つき AST 再抽出）を正とする。

### aotg/artifacts.py
(1) **役割**: アーティファクト（成果物）の読み書き、JSON正規化、ハッシュ計算などの共通ユーティリティを提供する。エラー処理も含まれる。 [推測] (関数名から判断)
(2) **主要なクラス・関数**: `ArtifactError`, `canonical_json`, `digest`, `read_artifact`, `publish_artifact` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: hashlib, json, os, pathlib, tempfile [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/artifacts.py :: classes=['ArtifactError'] funcs=['canonical_json', 'digest'... 'read_artifact', 'publish_artifact']` および複数の autodev モジュールがこれを import している点から共通基盤と推測 [事実/推測]

### aotg/core.py
(1) **役割**: 実験計画（plan）の生成・検証、および合成データによる試行実行（run_experiment）の中核ロジックを提供する。 [事実]
(2) **主要なクラス・関数**: `plan_experiment`, `validate_plan`, `run_experiment`, `_candidates`, `_mock_trial` [事実]、`validate_run` [事実]（改変された run の拒否。2026-12-04、base の AST で追加）
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.manifest`（相対 import を解決した実績）。標準ライブラリ等の import: hashlib, re, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/core.py :: funcs=['_candidates', '_plan', 'plan_experiment'... 'run_experiment']` および `tests/test_core.py ... imports=['aotg.artifacts', 'aotg.core', 'aotg.judge', 'aotg.kit', 'aotg.manifest']` [事実]

### aotg/field_bench.py
(1) **役割**: 実フィールド環境でのベンチマーク測定（チャット応答時間など）とリソーススナップショット取得を行う。 [推測] (関数名とファイル名から)
(2) **主要なクラス・関数**: `measure_chat`, `resource_snapshot`, `_positive` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: __future__, hashlib, http, ipaddress, json, math, pathlib, socket, threading, time, typing, urllib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_bench.py :: funcs=['_positive', 'measure_chat', 'resource_snapshot']` [事実]

### aotg/field_client.py
(1) **役割**: フィールド環境でのクライアント設定の検証、エンドポイント確認、およびクライアントコマンド生成を行う。 [推測]
(2) **主要なクラス・関数**: `validate_profile`, `client_command`, `_endpoint`, `_configuration` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: hashlib, ipaddress, json, math, os, pathlib, re, select, signal, subprocess, time, urllib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_client.py :: funcs=['validate_profile'... 'client_command']` および `tests/test_field_client.py ... imports=[..., 'aotg.field_sandbox']` [事実]

### aotg/field_evidence.py
(1) **役割**: 実機証拠の計画凍結・品質記録に加え、実機 run の採否比較（`compare_field_run`）、キットの生成（`build_field_kit`）と検証（`verify_field_kit`）を行う、実機の採否判定経路の中核。 [事実]（モジュール冒頭 docstring「Offline, fail-closed comparison of bounded real-machine evidence」と公開関数による。2026-12-04 訂正）
(2) **主要なクラス・関数**: `freeze_plan`, `validate_field_plan`, `quality_record`, `compare_field_run`, `build_field_kit`, `verify_field_kit` [事実]（公開関数6件全件。2026-12-04、base の AST で訂正）
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: hashlib, json, math, pathlib, re, statistics [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_evidence.py :: funcs=['freeze_plan', 'validate_field_plan', 'quality_record', 'compare_field_run', 'build_field_kit', 'verify_field_kit']` および `tests/test_field_evidence.py ... imports=[..., 'aotg.artifacts']` [事実]

### aotg/field_maintenance.py
(1) **役割**: システムメンテナンス計画の凍結・検証、および systemd バックエンドを通じたコマンドレンダリングやプレビューを行う。 [事実]
(2) **主要なクラス・関数**: `SystemdBackend`, `freeze_maintenance_plan`, `validate_maintenance_plan`, `render_commands` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: contextlib, fcntl, hashlib, json, math, os, pathlib, re, secrets, stat, subprocess, sys, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_maintenance.py :: classes=['SystemdBackend'] funcs=[... 'freeze_maintenance_plan'...]` [事実]

### aotg/field_proxy.py
(1) **役割**: 測定プロセスを中継するプロキシサーバー機能を提供する。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `MeasurementProxy`, `_Handler` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: hashlib, hmac, http, ipaddress, json, socket, threading, time, urllib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_proxy.py :: classes=['MeasurementProxy', '_Handler']` [事実]

### aotg/field_sandbox.py
(1) **役割**: ワークスペースの検証、サンドボックス環境での実行制限（バインドマウントなど）、および argv 検証を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `validate_workspace` (推測, 実際は `_validate_workspace`), `_bindings`, `_mount`, `_child` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: ctypes, json, math, os, pathlib, selectors, signal, subprocess, sys, tempfile, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_sandbox.py :: funcs=['_validate_workspace', '_bindings'... '_child']` [事実]

### aotg/field_selftest.py
(1) **役割**: パブリックな自己テスト（selftest）の実行および結果検証を行う。 [事実]
(2) **主要なクラス・関数**: `run_public_selftest`, `_toolchain`, `_require` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.field_sandbox`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, hashlib, json, math, os, pathlib, re, stat, sys, tempfile [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/field_selftest.py :: funcs=['run_public_selftest'...]` および `tests/test_field_selftest.py ... imports=[..., 'aotg.field_sandbox']` [事実]

### aotg/judge.py
(1) **役割**: 実験結果（run）の比較判定、ゲートチェック、およびサマリー生成を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `compare_run`, `_summarize`, `_gates` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.core`（相対 import を解決した実績）。標準ライブラリ等の import: statistics [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/judge.py :: funcs=['_summarize', '_gates', 'compare_run']` および `tests/test_core.py ... imports=[..., 'aotg.judge'...]` [事実]

### aotg/kit.py
(1) **役割**: 検証用キット（JSONメタデータ）の構築と検証を行う。 [事実] (README記述および関数名から)
(2) **主要なクラス・関数**: `build_kit`, `verify_kit` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.judge`（相対 import を解決した実績） [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/kit.py :: funcs=['_expected_kit', 'build_kit', 'verify_kit']` および README「`build-kit`／`verify-kit`」記述 [事実]

### aotg/manifest.py
(1) **役割**: マニフェストファイルの読み込み、スキーマ検証、および一意性チェックを行う。 [事実]
(2) **主要なクラス・関数**: `ManifestError`, `load_manifest`, `validate_manifest` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: json, pathlib, re [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/manifest.py :: classes=['ManifestError'] funcs=['load_manifest', 'validate_manifest'...]` および `tests/test_manifest.py ... imports=[..., 'aotg.adapters']` [事実]

### aotg/quality.py
(1) **役割**: 観測結果の格付け（grading）、レビューゲート、および環境検証を行う。 [推測] (関数名から)
(2) **主要なクラス・関数**: `grade_observations`, `grade_source`, `main`, `_review_gate` [事実]（`grade_source` は C++ ソースの採点。2026-12-04、base の AST で訂正）
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, contextlib, hashlib, json, math, os, pathlib, re, signal, subprocess, sys, tempfile, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/quality.py :: funcs=['grade_observations', '_review_gate'...]` [事実]

---

## 2. aotg/autodev/ サブパッケージ

### aotg/autodev/__main__.py
(1) **役割**: AutoDev サブコマンドのエントリポイント。shadow モードなどの制御を行う。 [推測] (関数名 `shadow` から)
(2) **主要なクラス・関数**: `main`, `shadow` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.github_read`、`aotg.autodev.github_runtime`、`aotg.autodev.ledger`、`aotg.autodev.linear_read`、`aotg.autodev.queue`、`aotg.autodev.runtime_config`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, datetime, json, pathlib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/__main__.py :: funcs=['shadow', 'main']` および `tests/test_autodev_runtime_config.py ... imports=[..., 'aotg.autodev.__main__'...]` [事実]

### aotg/autodev/auth_import.py
(1) **役割**: 認証情報のインポート処理（非公開引数の保存、プロンプト表示など）を行う。 [推測] (クラス名 `_PrivateArguments`, 関数名から)
(2) **主要なクラス・関数**: `main`, `_save`, `_prompt` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: argparse, getpass, os, pathlib, re, stat, sys, tempfile, warnings [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/auth_import.py :: funcs=['_save', '_prompt'... 'main']` [事実]

### aotg/autodev/auth_verify.py
(1) **役割**: GitHubおよびLinearの認証情報の検証を行う。 [事実] (クラス名から)
(2) **主要なクラス・関数**: `AuthVerification`, `verify_dedicated_auth`, `_github_token` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.auth_import`、`aotg.autodev.github_runtime`、`aotg.autodev.ledger`、`aotg.autodev.linear_read`、`aotg.autodev.pilot_installation`、`aotg.autodev.queue`、`aotg.autodev.receipt_transport`、`aotg.autodev.remote_results`、`aotg.autodev.runtime_config`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, dataclasses, http, json, os, pathlib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/auth_verify.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/candidate_git.py
(1) **役割**: 候補（Candidate）の Git 状態管理、スコープ確認、アーティファクト検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `build_candidate`, `_verify_artifact`, `CandidateGitError` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.coordinator`、`aotg.autodev.queue`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: dataclasses, os, pathlib, re, shlex, stat, subprocess, tempfile [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/candidate_git.py :: funcs=['build_candidate'...]` [事実]

### aotg/autodev/chatgpt_signin.py
(1) **役割**: ChatGPT サインインフローの処理（ループバックサーバー、認証リレーなど）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `SignInError`, `_LoopbackServer`, `_relay` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.isolated_process`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, codecs, contextlib, ctypes, fcntl, hashlib, ipaddress, os, pathlib, re, select, socket, socketserver, stat, struct, subprocess, sys, tempfile, threading, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/chatgpt_signin.py :: classes=['SignInError'... '_LoopbackServer']` [事実]

### aotg/autodev/coordinator.py
(1) **役割**: GitHub, Worker, ResultSlot などのポートを統合し、スナップショット管理や候補選択を行う調整役（Coordinator）。 [事実] (クラス名から)
(2) **主要なクラス・関数**: `Coordinator`, `Snapshot`, `Candidate` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.ledger`、`aotg.autodev.queue`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: collections, dataclasses, datetime, re, typing [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/coordinator.py :: classes=[... 'Coordinator']` [事実]

### aotg/autodev/github_read.py
(1) **役割**: GitHub API から公開情報（コミット、ブランチ、PRなど）を読み取り、インベントリを作成する。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PublicGitHubInventory`, `_get_json` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.queue`（相対 import を解決した実績）。標準ライブラリ等の import: datetime, http, json, re, urllib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/github_read.py :: classes=[... 'PublicGitHubInventory']` [事実]

### aotg/autodev/github_runtime.py
(1) **役割**: GitHub Issue, Runtime 操作、結果コメントの管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `GitHubRuntime`, `GitHubIssue`, `_run_gh` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.coordinator`、`aotg.autodev.github_read`、`aotg.autodev.queue`、`aotg.autodev.remote_results`（相対 import を解決した実績）。標準ライブラリ等の import: dataclasses, json, os, pathlib, re, subprocess, tempfile, threading, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/github_runtime.py :: classes=[... 'GitHubRuntime']` [事実]

### aotg/autodev/isolated_process.py
(1) **役割**: モデル実行のための隔離プロセス（bwrap利用、オフライン名前空間など）の管理と検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `IsolatedProcess`, `_offline_namespace` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.ledger`、`aotg.autodev.model_egress`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: dataclasses, datetime, hashlib, json, math, os, pathlib, re, secrets, stat, sys, tempfile, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/isolated_process.py :: classes=[... 'IsolatedProcess']` [事実]

### aotg/autodev/ledger.py
(1) **役割**: リソース予約（Reservation）やスナップショットの台帳管理、競合制御を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `Ledger`, `ReservationBlocked` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`（相対 import を解決した実績）。標準ライブラリ等の import: contextlib, dataclasses, datetime, json, os, pathlib, re, stat, tempfile [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/ledger.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/linear_read.py
(1) **役割**: Linear チケット（Issue）の読み取り、フィールド検証、依存関係確認を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `LinearIntake`, `_observe` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.queue`（相対 import を解決した実績）。標準ライブラリ等の import: hashlib, http, json, re, urllib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/linear_read.py :: classes=[... 'LinearIntake']` [事実]

### aotg/autodev/model_egress.py
(1) **役割**: モデル通信の出力制御（SNIマッチング、TLS Hello解析など）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `run_model_client`, `_matches_sni` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.chatgpt_signin`、`aotg.autodev.model_net_filter`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: ctypes, functools, json, os, pathlib, select, socket, subprocess, sys, tempfile, threading, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/model_egress.py :: funcs=[... 'run_model_client']` [事実]

### aotg/autodev/model_net_filter.py
(1) **役割**: モデル通信に対するネットワークフィルタリング（権限チェック、バインドなど）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `apply_model_network_filter` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: ctypes, errno, os, pathlib, socket, sys [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/model_net_filter.py :: funcs=['... 'apply_model_network_filter']` [事実]

### aotg/autodev/pilot_installation.py
(1) **役割**: パイロット環境のインストール実行、スロット検証、Linear/GitHub連携を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotInstallation`, `run_configured_pilot` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.candidate_git`、`aotg.autodev.coordinator`、`aotg.autodev.github_runtime`、`aotg.autodev.isolated_process`、`aotg.autodev.ledger`、`aotg.autodev.linear_read`、`aotg.autodev.pilot_runtime`、`aotg.autodev.pilot_worker`、`aotg.autodev.receipt_transport`、`aotg.autodev.remote_results`、`aotg.autodev.result_slot`、`aotg.autodev.runtime_config`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: dataclasses, datetime, functools, json, pathlib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/pilot_installation.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_launch.py
(1) **役割**: パイロットプロセスの起動、監視（supervised）、Windows観測などを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `main`, `_supervised` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.candidate_git`、`aotg.autodev.coordinator`、`aotg.autodev.isolated_process`、`aotg.autodev.ledger`、`aotg.autodev.pilot_installation`、`aotg.autodev.pilot_runtime`、`aotg.autodev.pilot_supervisor`、`aotg.autodev.pilot_worker`、`aotg.autodev.queue`、`aotg.autodev.runtime_config`、`aotg.autodev.task_definition`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, base64, datetime, hashlib, json, os, pathlib, re, subprocess, sys, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/pilot_launch.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_runtime.py
(1) **役割**: パイロット実行時のリリース管理、境界定義、承認済みパイロットの実行を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotPorts`, `run_approved_pilot` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.coordinator`、`aotg.autodev.queue`、`aotg.autodev.runtime_config`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: collections, dataclasses, datetime, functools, ipaddress, json, re, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/pilot_runtime.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/pilot_supervisor.py
(1) **役割**: パイロットプロセスのスーパーバイザー機能（システムプログラム検証、Gitバイト列確認など）を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `SupervisorResult`, `_trusted_supervisor` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: argparse, dataclasses, hashlib, os, pathlib, pwd, re, runpy, secrets, selectors, stat, subprocess, sys, time, typing [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/pilot_supervisor.py :: classes=['SupervisorResult']` [事実]

### aotg/autodev/pilot_worker.py
(1) **役割**: パイロットワークの契約実行、ルート分離、時間管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `PilotWorker`, `_separate_roots` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.candidate_git`、`aotg.autodev.coordinator`、`aotg.autodev.ledger`、`aotg.autodev.pilot_runtime`、`aotg.autodev.queue`、`aotg.autodev.worker`（相対 import を解決した実績）。標準ライブラリ等の import: math, os, pathlib, re, tempfile, time, typing [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/pilot_worker.py :: classes=[... 'PilotWorker']` [事実]

### aotg/autodev/queue.py
(1) **役割**: 承認済みスコープ、Issue快照、GitHub快照などのキュー管理および検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `ApprovedScope`, `QueueResult` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: dataclasses, hashlib, json, re [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/queue.py :: classes=['ApprovedScope'... 'QueueResult']` [事実]

### aotg/autodev/receipt_transport.py
(1) **役割**: Linear結果コメントの送信、レシート検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `ReceiptTransport`, `_linear_comment` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.github_runtime`、`aotg.autodev.linear_read`、`aotg.autodev.remote_results`、`aotg.autodev.result_slot`（相対 import を解決した実績） [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/receipt_transport.py :: classes=[... 'ReceiptTransport']` [事実]

### aotg/autodev/remote_results.py
(1) **役割**: リモート結果スロットの管理、コメントターゲット検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `RemoteResultSlot`, `_valid_target` [事実]
(3) **他モジュールへの依存**: `aotg.autodev.ledger`、`aotg.autodev.result_slot`（相対 import を解決した実績）。標準ライブラリ等の import: contextlib, dataclasses, os, typing, uuid [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/remote_results.py :: classes=[... 'RemoteResultSlot']` [事実]

### aotg/autodev/result_slot.py
(1) **役割**: ローカル結果スロットの管理、ペイロード検証を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `LocalResultSlot`, `ResultSlotError` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.ledger`（相対 import を解決した実績）。標準ライブラリ等の import: datetime, json, os, pathlib, re [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/result_slot.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/runtime_config.py
(1) **役割**: 承認情報の解析・読み込み、Linear認可のロードを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `load_approvals`, `parse_approvals` [事実]
(3) **他モジュールへの依存**: `aotg.artifacts`、`aotg.autodev.ledger`、`aotg.autodev.queue`（相対 import を解決した実績）。標準ライブラリ等の import: json, os, pathlib, re [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `aotg/autodev/runtime_config.py ... imports=['aotg.artifacts']` および `Module dependency edges` セクション [事実]

### aotg/autodev/task_definition.py
(1) **役割**: 無効なタスクXMLの生成を行う。 [事実] (関数名から)
(2) **主要なクラス・関数**: `disabled_task_xml` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: pathlib, subprocess, xml [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/task_definition.py :: funcs=['disabled_task_xml']` [事実]

### aotg/autodev/worker.py
(1) **役割**: コーディングエージェント（Codexなど）のチェックアウト準備、変更捕捉、実行結果管理を行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `WorkerError`, `prepare_checkout` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: collections, dataclasses, difflib, os, pathlib, re, signal, stat, subprocess, tempfile, threading, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `aotg/autodev/worker.py :: classes=[... 'WorkerError'...] funcs=['prepare_checkout'...]` [事実]

---

## 3. tests/ モジュール

### tests/ (全体)
(1) **役割**: aotg および aotg.autodev の各モジュールに対するユニットテスト、統合テスト、およびスキーマ検証を行う。 [事実]
(2) **主要なクラス・関数**: `CoreTests`, `CoordinatorTests`, `ManifestTests` (多数存在するため代表例) [事実]
(3) **他モジュールへの依存**: `aotg.adapters`、`aotg.artifacts`、`aotg.autodev.__main__`、`aotg.autodev.auth_import`、`aotg.autodev.auth_verify`、`aotg.autodev.candidate_git`、`aotg.autodev.chatgpt_signin`、`aotg.autodev.coordinator`、`aotg.autodev.github_read`、`aotg.autodev.github_runtime`、`aotg.autodev.isolated_process`、`aotg.autodev.ledger`、`aotg.autodev.linear_read`、`aotg.autodev.model_egress`、`aotg.autodev.model_net_filter`、`aotg.autodev.pilot_installation`、`aotg.autodev.pilot_launch`、`aotg.autodev.pilot_runtime`、`aotg.autodev.pilot_supervisor`、`aotg.autodev.pilot_worker`、`aotg.autodev.queue`、`aotg.autodev.receipt_transport`、`aotg.autodev.remote_results`、`aotg.autodev.result_slot`、`aotg.autodev.runtime_config`、`aotg.autodev.task_definition`、`aotg.autodev.worker`、`aotg.core`、`aotg.field_bench`、`aotg.field_client`、`aotg.field_evidence`、`aotg.field_maintenance`、`aotg.field_proxy`、`aotg.field_sandbox`、`aotg.field_selftest`、`aotg.judge`、`aotg.kit`、`aotg.manifest`、`aotg.quality`（tests/*.py 全体の集計。`from aotg.autodev import …` 形式は対象サブモジュール名で記載）。標準ライブラリ等の import: base64, contextlib, copy, ctypes, dataclasses, datetime, email, hashlib, http, importlib, io, json, jsonschema, multiprocessing, os, pathlib, re, shlex, shutil, socket, ssl, stat, subprocess, sys, tempfile, threading, time, types, unittest, urllib, xml, zlib（ほかに tests 内モジュール `test_quality` の import あり） [事実]（2026-12-06、AOTG-ADV-29 を受け base 3a5d85c の tests/*.py を grep／AST で再集計して訂正）
(4) **根拠**: `Module dependency edges` セクションの `tests.test_* -> aotg.*` エントリ群 [事実]

### tests/check_manifest_schema.py
(1) **役割**: マニフェストスキーマのチェックを実行するスクリプト。 [推測] (ファイル名から)
(2) **主要なクラス・関数**: `main` [事実]
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: json, jsonschema, pathlib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `tests/check_manifest_schema.py :: classes=[] funcs=['main'] imports=[]` [事実] ※この imports=[] は旧機械抽出の引用であり誤り。依存関係は (3) の訂正値（相対 import 解決つき AST 再抽出）を正とする。

---

## 4. tools/ モジュール

### tools/assemble_field_evidence.py
(1) **役割**: フィールド証拠のオフライン組立て（`assemble`）と、取得時のゲート判定（`jobs_gate`、`quality_gate`）を行う、実機経路の組立て側。 [事実]（公開関数による。2026-12-04 訂正）
(2) **主要なクラス・関数**: `EvidenceError`, `Reader`, `Authority`, `assemble`, `jobs_gate`, `quality_gate`, `isolation_gate`, `decode_quality`, `resource_window`, `public_selftest`, `io_diagnostics`, `load_libraries`, `main` ほか公開関数・クラス全25件 [事実]（2026-12-04、base の AST で訂正）
(3) **他モジュールへの依存**: リポジトリ内モジュールへの import はなし。標準ライブラリ等の import: argparse, ast, base64, datetime, hashlib, json, math, os, pathlib, re, stat, sys, types, zlib [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正）
(4) **根拠**: `tools/assemble_field_evidence.py :: classes=['EvidenceError', 'Reader', 'Authority'] ... imports=[]` および docs/field-notes/offline-assessment-assembly.md の参照 [事実] ※この imports=[] は旧機械抽出の引用であり誤り。依存関係は (3) の訂正値（相対 import 解決つき AST 再抽出）を正とする。

### tools/check_opencode_contract.py
(1) **役割**: OpenCode契約の検証、名前空間確認、セットアップを行う。 [推測] (クラス名から)
(2) **主要なクラス・関数**: `main`, `verify_namespaces` [事実]
(3) **他モジュールへの依存**: `aotg.field_client`（相対 import を解決した実績）。標準ライブラリ等の import: argparse, hashlib, http, json, os, pathlib, re, signal, socket, subprocess, sys, threading, time [事実]（2026-12-04、base 3a5d85c の AST 再抽出で訂正。2026-12-06、AOTG-ADV-29 を受け絶対 import の分類を再訂正）
(4) **根拠**: `tools/check_opencode_contract.py :: funcs=[... 'verify_namespaces'... 'main'] imports=[]` および docs/field-notes/opencode-1.1.53-compatibility.md の参照 [事実] ※この imports=[] は旧機械抽出の引用であり誤り。依存関係は (3) の訂正値（相対 import 解決つき AST 再抽出）を正とする。

---

## 5. schema/ モジュール

### schema/manifest.schema.json
(1) **役割**: マニフェストファイルの構造定義（JSON Schema）。 [事実] (ファイル名およびREADME記述から)
(2) **主要なクラス・関数**: N/A (データファイル) [事実]
(3) **他モジュールへの依存**: N/A（Python ファイルではないため、import 抽出の対象外） [事実]（2026-12-06、AOTG-ADV-29 を受け訂正。旧版の Python import 一覧は行ずれによる誤記）
(4) **根拠**: `schema/manifest.schema.json` の存在、README「[manifestスキーマ](schema/manifest.schema.json)...参照」 [事実]

---

## 6. docs/ モジュール

### docs/ (全体)
(1) **役割**: プロジェクトの設計思想（MVP）、ベンチマーク設計、AutoDev手順、フィールドノート（失敗例・知見）を記録するドキュメント群。 [事実]
(2) **主要なクラス・関数**: N/A (Markdownファイル) [事実]
(3) **他モジュールへの依存**: N/A（Python ファイルではないため、import 抽出の対象外） [事実]（2026-12-06、AOTG-ADV-29 を受け訂正。旧版の Python import 一覧は行ずれによる誤記）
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
    *   `aotg/core.py` の `run_experiment` が合成データで試行を実行する。実機環境では `field_bench.py` が測定を行い、採否判定は後段の実機経路（`field_evidence.py`／`tools/assemble_field_evidence.py`、次項）で行われる。AutoDev の `autodev/pilot_*` は開発パイロットの経路であり、実機の採否判定とは別の流れである。 [事実]（`docs/field-notes/evo-x3-first-implementation.md` L26 の「field_evidence.py は mock pipeline と別の実測証拠契約」の記述と base のコード所在による。2026-12-04、途中で切れていた文を訂正）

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

### 7. 実機経路（Field Evidence）— mock 経路とは別の採否判定 [事実]（2026-12-04 追加）
*   **担当モジュール**: `aotg/field_evidence.py`, `tools/assemble_field_evidence.py`, `aotg/quality.py`
*   **根拠**:
    *   `docs/field-notes/evo-x3-first-implementation.md` L26 に「`field_evidence.py` は mock pipeline と別の実測証拠契約」と明記されている。
    *   `field_evidence.py` の公開関数: `freeze_plan`（計画凍結）、`compare_field_run`（実機 run の採否比較）、`build_field_kit`／`verify_field_kit`（キット生成・検証）。
    *   `tools/assemble_field_evidence.py` の公開関数: `assemble`（証拠の組立て）、`jobs_gate`、`quality_gate`（取得時のゲート判定）。
    *   `quality.py` の `grade_source` が C++ ソースの採点を担う（PR #23 の変更対象）。
*   **処理内容**: 実機で測定した証拠を `assemble_field_evidence` がゲート判定つきで組み立て、`field_evidence.compare_field_run` が計画と照らして採否を判定し、採用分から `build_field_kit` でキットを作る。上記 4〜6 の `judge.py`／`kit.py` の経路は mock（合成データ）側であり、実機の採否判定とは分けて読むこと。

# 第2部 Issue・PR ↔ 仕様・実装・テスト対応（FlashNext A2）

**注意**: 提供された `issues_open.md` および `prs_merged.md` は要約リストであり、各 Issue/PR の詳細な本文や変更ファイル一覧が含まれていません。したがって、「関連する実装・テスト」は、Issue/PR タイトルに含まれる識別子（ADV-x, UOB-xx 等）やキーワードから、`mechanical/summary.md` に記載されたモジュール名・クラス名・ドキュメント見出しとの**名前一致または論理的な近さ**に基づいて推測しています。

---

### (1) OPEN Issue の対応関係（Issue 本文の名指しパス実績）

| Issue番号と題名 | Issue本文が名指しする仕様文書 | 名指しする実装ファイル | 名指しするテスト | 根拠 | [事実]/[推測] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#2**<br>AOTG AutoDev policy — bounded, independent, one-PR-at-a-time (AOTG-AUTODEV-V1) | なし | なし | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#3**<br>Infra: AOTG dedicated K8 AutoDev (bounded issue→Draft PR, isolated from Footprint) | `docs/autodev-daily.md`<br>`docs/autodev-hourly.md`<br>`docs/autodev-queue.md`（いずれも未作成（提案）。base に実在するのは `docs/autodev.md`） | なし | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする。未作成の注記は2026-12-06、AOTG-ADV-29 の任意項目として追加） | [事実] |
| **#4**<br>Infra: AOTG independent PR review, CI/head gate, bounded repair and next-issue handoff | なし | なし | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#7**<br>UOB-50: Define the first offline benchmark pilot scope | `docs/offline-bench.md`（未作成（提案）） | `aotg/offline_bench.py`（未作成（提案）） | `tests/test_offline_bench.py`（未作成（提案））<br>`tests/fixtures/benchmark/catalog.json`（base に実在） | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする）。仕様・実装・テストの3パスは本文の Proposed change paths で base 3a5d85c には存在しない（2026-12-06、AOTG-ADV-29 の任意項目として注記と実在パスの追加） | [事実] |
| **#24**<br>Harden ABBA adoption against measurement noise and metric regressions (ADV-8/9) | なし | `aotg/field_evidence.py` | `tests/test_field_evidence.py` | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#25**<br>Preserve observed trial failures and rejected proxy requests (ADV-10/11) | なし | `tools/assemble_field_evidence.py`<br>`aotg/field_proxy.py` | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#32**<br>Record swap-guard trigger evidence and diagnose before EVO optimization retry (UOB-50/UOB-52) | なし | なし | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#33**<br>AOTG-13: AIはチューニング段階のみ使用し、定型工程をツールキットで完結させる | なし | `tools/assemble_field_evidence.py` | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#34**<br>AOTG-14: Collect and classify upstream speedup mechanisms for reproducible tuning (UOB-80) | 外部リポジトリの文書リンクのみ（リポジトリ内 docs の名指しなし） | なし | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |
| **#39**<br>K8クライアント接続：64試行比較の前提（契約確認と不足分の実装） | なし | `field_evidence.py`、`field-worker-v2.py`、`owner-entry.py`（いずれも Draft PR #31 保管版 runtime 側の表記。本文のまま転記し、`aotg/field_evidence.py` と同一視しない） | なし | Issue 本文から機械抽出したパス（2026-12-04、本文を正本とする） | [事実] |

#### 推測候補（旧版の対応づけ。上の実績表とは分離し、参考情報としてのみ残す） [推測]

*   **#2**: 実装候補 `aotg/autodev/coordinator.py`、`aotg/autodev/queue.py`、`aotg/autodev/ledger.py`／テスト候補 `tests/test_autodev_coordinator.py`、`tests/test_autodev_queue.py`
*   **#3**: 実装候補 `aotg/autodev/pilot_runtime.py`、`aotg/autodev/isolated_process.py`、`aotg/autodev/github_runtime.py`／テスト候補 `tests/test_autodev_pilot_runtime.py`、`tests/test_autodev_isolated_process.py`
*   **#4**: 実装候補 `aotg/autodev/candidate_git.py`、`aotg/autodev/github_read.py`、`aotg/autodev/coordinator.py`／テスト候補 `tests/test_autodev_candidate_git.py`、`tests/test_autodev_github_read.py`
*   **#7**: 実装候補 `aotg/field_bench.py`、`aotg/core.py`、`aotg/judge.py`／テスト候補 `tests/test_field_bench.py`、`tests/test_core.py`
*   **#24**: 実装候補 `aotg/judge.py`、`aotg/core.py`、`aotg/artifacts.py`／テスト候補 `tests/test_core.py`、`tests/test_quality.py`
*   **#25**: 実装候補 `aotg/field_proxy.py`、`aotg/core.py`、`aotg/artifacts.py`／テスト候補 `tests/test_field_proxy.py`、`tests/test_core.py`
*   **#32**: 実装候補 `aotg/core.py`、`aotg/judge.py`、`aotg/artifacts.py`／テスト候補 `tests/test_core.py`、`tests/test_quality.py`
*   **#33**: 実装候補 `aotg/kit.py`、`aotg/core.py`／テスト候補 `tests/test_core.py`
*   **#34**: 実装候補 `aotg/judge.py`、`aotg/core.py`、`aotg/artifacts.py`／テスト候補 `tests/test_core.py`、`tests/test_quality.py`
*   **#39**: 実装候補 `aotg/field_client.py`、`aotg/autodev/model_net_filter.py`、`aotg/autodev/isolated_process.py`／テスト候補 `tests/test_field_client.py`、`tests/test_autodev_model_net_filter.py`

---

### (2) マージ済みPR・Draft PR の対応関係（変更ファイル実績）

| PR番号と題名 | 変更した仕様文書（docs）実績 | 変更した実装ファイル実績 | 変更したテスト実績 | 根拠 | [事実]/[推測] |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PR #37**<br>docs: READMEにAMDローカルLLM実測記事4件を追加 | `README.md` | なし | なし | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #23**<br>Fix AOTG-ADV-4: reject overflow-based C++ interval solutions | `docs/field-notes/failures-and-limitations.md` | `aotg/quality.py` | `tests/fixtures/benchmark/catalog.json`<br>`tests/test_field_assessment_assemble.py`<br>`tests/test_quality.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #36**<br>Fix AOTG-ADV-18: reject graders that ignore observation values | `docs/autodev.md` | `aotg/autodev/pilot_worker.py`<br>`aotg/quality.py` | `tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_pilot_worker.py`<br>`tests/test_quality.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #20**<br>Repair bounded OpenCode tool use and preserve offline contract verification | `docs/field-notes/deferred-dependency-preflight.md`<br>`docs/field-notes/opencode-1.1.53-compatibility.md` | `aotg/field_client.py`<br>`tools/check_opencode_contract.py` | `tests/test_field_client.py`<br>その他: `docs/field-notes/evidence/2026-11-15-offline-client-contract.json` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #19**<br>Record first real maintenance, restored API diagnostics and incomplete coding task | `docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/failures-and-limitations.md`<br>`docs/field-notes/optimization-findings.md` | なし | なし<br>その他: `docs/field-notes/evidence/2026-11-15-first-window.json` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #18**<br>Preserve offline field assessment assembly and evidence contracts | `docs/field-notes/offline-assessment-assembly.md`<br>`tests/fixtures/assessment/native-driver.md` | `tools/assemble_field_evidence.py` | `tests/fixtures/assessment/native-driver.md`<br>`tests/test_field_assessment_assemble.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #17**<br>Preserve I/O coverage and clock-resolution findings | `docs/field-notes/failures-and-limitations.md`<br>`docs/field-notes/generalization-backlog.md` | なし | なし | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #16**<br>Make first-token timing tests independent of clock resolution | なし | なし | `tests/test_field_bench.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #15**<br>Add bounded real-machine measurement and recovery tools for the EVO first kit | `docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/failures-and-limitations.md`<br>`docs/field-notes/generalization-backlog.md`<br>`docs/field-notes/optimization-findings.md` | `aotg/field_bench.py`<br>`aotg/field_client.py`<br>`aotg/field_evidence.py`<br>`aotg/field_maintenance.py`<br>`aotg/field_proxy.py`<br>`aotg/field_sandbox.py`<br>`aotg/field_selftest.py`<br>`aotg/quality.py` | `tests/test_field_bench.py`<br>`tests/test_field_client.py`<br>`tests/test_field_evidence.py`<br>`tests/test_field_maintenance.py`<br>`tests/test_field_proxy.py`<br>`tests/test_field_sandbox.py`<br>`tests/test_field_selftest.py`<br>`tests/test_quality.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #14**<br>UOB-58: Resolve remaining ADV-1 and Python 3.13 test failure | `docs/autodev.md` | `aotg/autodev/pilot_worker.py` | `tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_model_egress.py`<br>`tests/test_autodev_pilot_worker.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #13**<br>UOB-58: Constrain native Codex pilot client egress | `docs/autodev.md` | `aotg/autodev/chatgpt_signin.py`<br>`aotg/autodev/isolated_process.py`<br>`aotg/autodev/model_egress.py`<br>`aotg/autodev/model_net_filter.py`<br>`aotg/autodev/pilot_launch.py`<br>`aotg/autodev/worker.py` | `tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_model_egress.py`<br>`tests/test_autodev_model_net_filter.py`<br>`tests/test_autodev_pilot_launch.py`<br>`tests/test_autodev_worker.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #12**<br>fix(autodev): ADV-1 確定的な候補不合格を結果不明から分離 | `docs/autodev.md` | `aotg/autodev/coordinator.py`<br>`aotg/autodev/isolated_process.py`<br>`aotg/autodev/pilot_worker.py`<br>`aotg/autodev/worker.py` | `tests/test_autodev_coordinator.py`<br>`tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_pilot_runtime.py`<br>`tests/test_autodev_pilot_worker.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #11**<br>Prepare isolated AOTG credential enrollment and read-only verification | `docs/autodev.md` | `aotg/autodev/auth_import.py`<br>`aotg/autodev/auth_verify.py`<br>`aotg/autodev/chatgpt_signin.py`<br>`aotg/autodev/isolated_process.py`<br>`aotg/autodev/pilot_launch.py` | `tests/test_autodev_auth_import.py`<br>`tests/test_autodev_auth_verify.py`<br>`tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_pilot_launch.py`<br>`tests/test_chatgpt_signin.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #10**<br>Supervise the whole AOTG first pilot under a bounded launch | `docs/autodev.md` | `aotg/autodev/coordinator.py`<br>`aotg/autodev/pilot_installation.py`<br>`aotg/autodev/pilot_launch.py`<br>`aotg/autodev/pilot_runtime.py`<br>`aotg/autodev/pilot_supervisor.py`<br>`aotg/autodev/pilot_worker.py` | `tests/test_autodev_pilot_installation.py`<br>`tests/test_autodev_pilot_launch.py`<br>`tests/test_autodev_pilot_runtime.py`<br>`tests/test_autodev_pilot_supervisor.py`<br>`tests/test_autodev_pilot_worker.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #9**<br>Connect the isolated AOTG pilot to verified draft publication | `docs/autodev.md` | `aotg/autodev/candidate_git.py`<br>`aotg/autodev/isolated_process.py`<br>`aotg/autodev/pilot_installation.py`<br>`aotg/autodev/pilot_runtime.py`<br>`aotg/autodev/pilot_worker.py` | `tests/test_autodev_candidate_git.py`<br>`tests/test_autodev_isolated_process.py`<br>`tests/test_autodev_pilot_installation.py`<br>`tests/test_autodev_pilot_runtime.py`<br>`tests/test_autodev_pilot_worker.py` | GitHub API の変更ファイル実績（2026-12-04 取得） | [事実] |
| **PR #26**（Draft）<br>Record guard-stopped comparison and independently verified restored coding tasks | `docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/failures-and-limitations.md`<br>`docs/field-notes/optimization-findings.md` | なし | なし<br>その他: `docs/field-notes/evidence/2026-11-16-guard-stop-window.json` | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #27**（Draft）<br>Archive resource-observation patch and synthetic regression checks | `docs/field-notes/patches/resource-observation/README.md` | なし | なし<br>その他: `docs/field-notes/patches/resource-observation/resource-observation.patch`<br>`docs/field-notes/patches/resource-observation/test_resource_observation.py` | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #28**（Draft）<br>Record passive EVO memory observations and stronger C++ regrade | `docs/field-notes/evo-x3-followup-diagnostics.md` | なし | なし<br>その他: `docs/field-notes/evidence/2026-11-16-passive-and-grader-followup.json` | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #29**（Draft）<br>Preserve failed observations and strengthen finite field adoption gates | `docs/field-notes/adoption-gates-v2.md`<br>`docs/field-notes/offline-assessment-assembly.md` | `aotg/field_evidence.py`<br>`aotg/field_proxy.py`<br>`tools/assemble_field_evidence.py`<br>`tools/check_field_adoption_null.py` | `tests/test_field_adoption_power.py`<br>`tests/test_field_assessment_assemble.py`<br>`tests/test_field_evidence.py`<br>`tests/test_field_proxy.py`<br>その他: `docs/field-notes/adoption-balanced-null-plan.json`<br>`docs/field-notes/adoption-balanced-null-result.json`<br>`docs/field-notes/adoption-null-plan.json`<br>`docs/field-notes/adoption-null-result.json`<br>`docs/field-notes/adoption-power-plan.json`<br>`docs/field-notes/adoption-power-result.json` | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #30**（Draft）<br>Archive baseline startup diagnostic and observed restoration | `docs/field-notes/diagnostics/startup-diagnostic/README.md`<br>`docs/field-notes/diagnostics/startup-diagnostic/observed-outcome.md`<br>`docs/field-notes/powershell-child-environment.md` | なし | なし<br>その他: `docs/field-notes/diagnostics/startup-diagnostic/observed-outcome.json`<br>`docs/field-notes/diagnostics/startup-diagnostic/offline-tests.txt`<br>`docs/field-notes/diagnostics/startup-diagnostic/startup-diagnostic.patch`<br>`docs/field-notes/diagnostics/startup-diagnostic/test_startup_diagnostic.py` | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #31**（Draft）<br>Archive proposed comparison v2 runtime and offline evidence qualification | `docs/field-notes/comparison-v2-runtime/ADV12-QUALITY-BRIDGE.md`<br>`docs/field-notes/comparison-v2-runtime/CORE-RUNTIME.md`<br>`docs/field-notes/comparison-v2-runtime/README.md`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/README.md`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/tests/fixtures/assessment/native-driver.md`<br>`docs/field-notes/comparison-v2-runtime/integration-tests/README.md`<br>`docs/field-notes/comparison-v2-runtime/io-component/README.md`<br>`docs/field-notes/comparison-v2-runtime/metrics-component/IO-ASSOCIATION.md`<br>`docs/field-notes/comparison-v2-runtime/metrics-component/README.md` | なし | `tests/test_comparison_v2_deadline_assembly.py`<br>`tests/test_comparison_v2_quality_bridge.py`<br>`tests/test_comparison_v2_staged_closure.py`<br>その他: `docs/field-notes/comparison-v2-runtime/assessment-component/aotg/__init__.py`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/aotg/artifacts.py`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/aotg/field_client.py`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/aotg/field_evidence.py`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/aotg/field_proxy.py`<br>`docs/field-notes/comparison-v2-runtime/assessment-component/aotg/field_sandbox.py`<br>ほか51件（全件は準備記録に保存） | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |
| **PR #38**（Draft）<br>field: 比較中断の実測・復帰確認と有限な診断記録を保存 | `docs/field-notes/compact-journal-reader-candidate/README.md`<br>`docs/field-notes/comparison-auth-window/README.md`<br>`docs/field-notes/comparison-collector/README.md`<br>`docs/field-notes/comparison-collector/wire-audit.md`<br>`docs/field-notes/evo-x3-comparison-20261123.md`<br>`docs/field-notes/evo-x3-first-implementation.md`<br>`docs/field-notes/evo-x3-memory-observability-20261123.md`<br>`docs/field-notes/evo-x3-resume-20261123.md`<br>`docs/field-notes/evo-x3-startup-integration-findings-20261123.md`<br>`docs/field-notes/evo-x3-supervisor-entry-failure-20261123.md`<br>`docs/field-notes/evo-x3-unattended-preparation-20261123.md`<br>`docs/field-notes/memory-context-candidate/README.md` | なし | `tests/test_aotg_durable_journal_pipeline.py`<br>`tests/test_aotg_memory_context_contract.py`<br>`tests/test_aotg_observation_journal_reader.py`<br>`tests/test_aotg_private_input_preflight.py`<br>`tests/test_aotg_public_observation_suite.py`<br>その他: `docs/field-notes/compact-journal-reader-candidate/fixture-provenance.json`<br>`docs/field-notes/compact-journal-reader-candidate/source-index.json`<br>`docs/field-notes/compact-journal-reader-candidate/synthetic-writer-fixture.jsonl`<br>`docs/field-notes/compact-journal-reader-candidate/test_verify_compact_journal.py`<br>`docs/field-notes/compact-journal-reader-candidate/verify_compact_journal.py`<br>`docs/field-notes/comparison-auth-window/approved-comparison-window.ps1.in`<br>ほか40件（全件は準備記録に保存） | GitHub API の変更ファイル実績（2026-12-04 取得）。Draft PR のため未マージ | [事実] |

#### 推測候補（旧版の対応づけ。上の実績表とは分離し、参考情報としてのみ残す） [推測]

*   **#37**: 実装候補 なし（ドキュメントのみ）／テスト候補 なし
*   **#23**: 実装候補 `aotg/judge.py`、`aotg/core.py`／テスト候補 `tests/test_core.py`、`tests/fixtures/benchmark/...`
*   **#36**: 実装候補 `aotg/judge.py`、`aotg/core.py`／テスト候補 `tests/test_core.py`、`tests/test_quality.py`
*   **#20**: 実装候補 `aotg/kit.py`?、`tools/check_opencode_contract.py`／テスト候補 なし（ツールスクリプト）
*   **#19**: 実装候補 `aotg/artifacts.py`、`aotg/core.py`／テスト候補 `tests/test_core.py`
*   **#18**: 実装候補 `tools/assemble_field_evidence.py`、`aotg/artifacts.py`／テスト候補 なし（ツールスクリプト）
*   **#17**: 実装候補 `aotg/field_bench.py`、`aotg/core.py`／テスト候補 `tests/test_field_bench.py`
*   **#16**: 実装候補 `aotg/field_bench.py`?／テスト候補 `tests/test_field_bench.py`
*   **#15**: 実装候補 `aotg/kit.py`、`aotg/core.py`、`aotg/artifacts.py`／テスト候補 `tests/test_core.py`
*   **#14**: 実装候補 `aotg/autodev/candidate_git.py`?／テスト候補 `tests/test_autodev_candidate_git.py`
*   **#13**: 実装候補 `aotg/autodev/model_egress.py`、`aotg/autodev/pilot_worker.py`／テスト候補 `tests/test_autodev_model_egress.py`
*   **#12**: 実装候補 `aotg/autodev/candidate_git.py`、`aotg/autodev/coordinator.py`／テスト候補 `tests/test_autodev_candidate_git.py`、`tests/test_autodev_coordinator.py`
*   **#11**: 実装候補 `aotg/autodev/auth_import.py`、`aotg/autodev/auth_verify.py`／テスト候補 `tests/test_autodev_auth_import.py`、`tests/test_autodev_auth_verify.py`
*   **#10**: 実装候補 `aotg/autodev/pilot_supervisor.py`、`aotg/autodev/pilot_launch.py`／テスト候補 `tests/test_autodev_pilot_supervisor.py`、`tests/test_autodev_pilot_launch.py`
*   **#9**: 実装候補 `aotg/autodev/pilot_runtime.py`、`aotg/autodev/result_slot.py`、`aotg/autodev/github_runtime.py`／テスト候補 `tests/test_autodev_pilot_runtime.py`、`tests/test_autodev_result_slot.py`

---

### (3) 対応不明な Issue と ホットスポット

#### 対応不明・不明瞭な Issue
以下のIssueは、提供された資料（`mechanical/summary.md`のファイルリストやドキュメント見出し）から、具体的に対応する実装モジュールやテストファイルを明確に特定できない、または複数候補が絞り込めないものです。

*   **#24**: （2026-12-04 訂正）旧版の「所在不明」の記述は誤り。Issue #24 本文の第1段落が `aotg/field_evidence.py` と `tests/test_field_evidence.py` を名指ししており、ABBA は `field_evidence.py` の L75・L157・L295 と `docs/field-notes/optimization-findings.md` L15 にも現れる（敵対レビュー AOTG-ADV-27 の照合による）。対応先は上の (1) 実績表のとおり。
*   **#32**: 「swap-guard trigger」は特定のクラス名や関数名として`aotg/`以下に見当たりません。ドキュメント`optimization-findings.md`に関連する可能性が高いですが、コードレベルでの「ガード」実装の位置づけが不明です。
*   **#34**: 「upstream speedup mechanisms」の収集・分類機能に対応する専用モジュール（例: `mechanisms.py`など）はファイルリストに存在しません。既存の`judge.py`や`artifacts.py`への追加と推測されますが、確定できません。

#### 複数の Issue・PR が集中している実装領域（ホットスポット）

1.  **AutoDev パイロット実行制御 (`aotg/autodev/pilot_*.py`, `coordinator`, `queue`)**
    *   **関連Issue**: #2, #3, #4
    *   **関連PR**: #9, #10, #12, #13, #14 (一部)
    *   **根拠**: Issue #2-#4はAutoDevのポリシー・基盤に関するもので、PR #9-#10はパイロット実行と監督に関わる。`coordinator.py`, `pilot_runtime.py`, `pilot_supervisor.py`, `queue.py` が頻繁に参照される中心領域である。

2.  **実機の採否判定と採点ロジック (`aotg/field_evidence.py`, `aotg/quality.py`, `tools/assemble_field_evidence.py`)**（2026-12-04 訂正。旧版の `judge.py`/`core.py` は mock 側であり、実機の採否判定の所在としては誤り）
    *   **関連Issue**: #24, #25, #39（本文の名指し実績による）
    *   **関連PR**: #15, #23, #29, #36（変更ファイル実績に `field_evidence.py`／`quality.py`／`assemble_field_evidence.py` を含むもの）
    *   **根拠**: 「benchmark」「measurement noise」「grading」に関するIssue・PRが集中。`field_evidence.py`・`quality.py`・`tools/assemble_field_evidence.py` が関連PR（#15, #23, #29, #36）の変更ファイルに繰り返し現れる。特にADV-4, ADV-18などのIDが採点ロジックの修正を示唆している。（2026-12-06、AOTG-ADV-29 の任意項目として見出しに合わせて訂正）

3.  **認証・セキュリティ境界 (`aotg/autodev/auth_*.py`, `model_egress`, `isolated_process`)**
    *   **関連Issue**: #3 (K8 isolated), #39 (K8 client connection)
    *   **関連PR**: #11, #13
    *   **根拠**: 「credential enrollment」「egress constraint」「isolated」に関する変更が集中。`auth_import.py`, `auth_verify.py`, `model_egress.py`, `isolated_process.py` が該当する。

4.  **フィールド評価・証拠アセンブリ (`aotg/field_*.py`, `tools/assemble_*`)**
    *   **関連Issue**: #7, #25 (proxy/failures)
    *   **関連PR**: #18, #19, #20
    *   **根拠**: 「offline assessment」「evidence assembly」「field notes」に関するドキュメントとツール（`tools/assemble_field_evidence.py`, `aotg/field_client.py`）が対応している。
