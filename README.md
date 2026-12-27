# otel-lens

Release type: `service`

OpenTelemetry signal correlation engine for distributed tracing analysis and root-cause diagnosis (Go + ClickHouse).

分散トレーシング分析・根本原因診断のための OpenTelemetry シグナル相関エンジン。

> 🟡 **Scaffold Phase** — 基本設計と MVP 実装準備中

## Status / ステータス

| Item | State | 状態 |
|------|------|------|
| Phase / フェーズ | Scaffold | Scaffold |
| MVP Start / 実装予定 | Q3 2026 | 2026-Q3 MVP開始 |
| Tests / テスト | Not yet | 未実装 |
| Docs / ドキュメント | Planned | 企画中 |

## Analysis / 分析

- [Analysis](docs/analysis.md) (Japanese): guidelines for changes, assessment, and improvements / 改修の指針・観点別の評価・改善点
- [Metrics](docs/metrics.csv): weekly commits, pull requests, and issues / 週ごとのコミット・PR・Issue など

## Tech Stack / 技術スタック

- **Language / 言語:** Go
- **Signals / シグナル:** OpenTelemetry traces / metrics / logs
- **Backend:** ClickHouse

## Roadmap / 実装ロードマップ

1. **Phase 1 (Q3 2026)** — OTLP ingestion + storage / OTLP 取込み + ストレージ
2. **Phase 2 (Q4 2026)** — Cross-signal correlation engine / クロスシグナル相関エンジン
3. **Phase 3 (Q1 2027)** — Root-cause scoring + alerting / 根本原因スコアリング + アラート
4. **Phase 4 (Q2 2027)** — Dashboard + production deployment / ダッシュボード + 本番デプロイ

## Notes / 注意事項

- **In Development / 開発中**: API/design may change without notice / API・設計は予告なく変更される可能性があります
- **No tests yet / テスト未実装**: Quality not guaranteed until Phase 2 / 本格実装まで品質保証していません

## CI

- `go vet` / `go build` / `go test` run via the reusable workflow `flipslidersand-labs/qa-workflows` `go-test.yml` (`.github/workflows/ci.yml`), plus gitleaks.
  CI は qa-workflows の reusable workflow `go-test.yml` で vet/build/test を実行し、gitleaks も走ります。
- **Required setting / 必須設定:** the runner is selected by the Actions variable `GATE_RUNNER` (set at org level). Forks must define `GATE_RUNNER` themselves.
  runner は Actions 変数 `GATE_RUNNER`(org で設定)で選びます。fork では各自 `GATE_RUNNER` を設定してください。

---

Track progress in [GitHub Issues](https://github.com/flipslidersand/otel-lens/issues).
