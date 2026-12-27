# 分析: otel-lens

- 更新日: 2026-12-27
- 対象: `a22dc52`
- 結論: 良い点は、受信から順位付けまで小さくまとまっていること。弱点は、テストが無く、時刻の精度落ちと順位の誤りが残ること。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードは動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 実装の有無は `cmd/` と `internal/` で確かめる。`README.md` は「Scaffold」「企画中」のままだが、受信・保存・`stats`・`timeseries`・`correlate`・デプロイの Webhook はコードがある。`docs/` も食い違う。`--signal` と `serve --port` は `cmd/otellens/main.go` に無く、`docs/tech-stack.md` の Collector SDK と Prometheus の受信は `go.mod` に無い。ADR-002 は ClickHouse の `corr()` を理由に挙げるが、計算は `internal/correlator/score.go` の `pearson` にある。
- 時刻の精度を直すときは、新しく書き始めず、open の PR #17 を使う。
- `internal/correlator` を直すときは、ClickHouse なしで試せるように、順位の計算を問い合わせから分け、`_test.go` を同じ PR で足す。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 正しさ | 悪い | 保存する時刻が秒に丸められる(#15 の実測。今回は再現していない。R1)。デプロイの加点は、関係の無い候補にも付く(`internal/correlator/score.go` の 244-258 行。R2) |
| テストと CI | 注意 | CI は vet・build・test と gitleaks を動かし、`master` の直近の実行(2026-11-23)はどちらも成功。だが追跡している `_test.go` は 0 本で、`coverage-threshold` は 0 |
| 進み方 | 注意 | 最後のコミットは 2026-11-23。open の Issue は #15、open の PR は #17 の 1 件ずつで、#17 は 2026-11-11 に作られたまま `master` より遅れている |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: Go のコードがあり、`docs/spec.md` の Phase 1〜6 に当たる機能が一通り書かれている。直す場所は `internal/` の数ファイルに絞れる。
- まとめる材料: Go と Markdown などを合わせて追跡 20 ファイルと小さい。まとめ先の候補と移す手間は未確認。
- archive の材料: 2026-11-23 の後にコミットが無い。テストは無く、README のロードマップの Phase 3・4(2027 年)に当たるアラートと画面は、コードに無い。
- 決めるのに要る事実: 実際の信号を流して使っているか、今後使うつもりがあるか。リポの中身からは分からない。

## 改善点

### R1 保存する時刻のサブ秒を残す

- 優先: 高
- 観点: 正しさ
- 状態: 未着手
- 根拠: `internal/store/clickhouse.go` の `InsertSpan`・`InsertMetric`・`InsertDeployEvent` は、`?` に `time.Time` を渡している。#15 は ClickHouse 25.8 で、120ms のスパンの開始と終了が同じ時刻で保存されたと記録している。直す PR #17 は未マージで、CI の `test` は成功、gitleaks の実行 43050328550 はジョブが 0 件のまま失敗している
- 直し方: PR #17(Go)を `master` に追いつかせ、CI と gitleaks を通し直してマージする。#17 の統合テストは環境変数が無いと skip するので、CI で動かすなら ClickHouse のコンテナを足す別の PR にする
- 完了条件: #17 の先頭コミットで CI と gitleaks が成功し、マージされている。ClickHouse を指定して `TestSubSecondPrecisionPreserved` が通る
- Issue: #15

### R2 相関の順位を誤らせる計算を直し、テストを付ける

- 優先: 高
- 観点: 正しさ
- 状態: 未着手
- 根拠: `internal/correlator/score.go` の 244-258 行は、候補の説明文にデプロイしたサービス名が無いと `svc` を空にする。`internal/webhook/handler.go` の `ProximityBoost` は、空なら全部のイベントを対象にするので、無関係な候補も最大 0.3 上がる。名前の照合は部分一致。`pearson` に点の数の下限は無く、1 分ごとの点が 2 個で両方の値が変わると、相関の絶対値は 1 になる
- 直し方: `Candidate` にサービス名を持たせ、同じ名前のデプロイだけで加点する。相関を出す点の数の下限を決め、足りないときは候補にしない。計算の部分を関数に分け、`score_test.go` を足す(Go)
- 完了条件: `go test ./internal/correlator/...` が ClickHouse なしで通る。「別サービスのデプロイでは点が変わらない」「点が 2 個では相関の候補が出ない」の 2 つのテストがある
- Issue: なし

### R3 属性とラベルを値の文字列で保存する

- 優先: 中
- 観点: 正しさ
- 状態: 未着手
- 根拠: `internal/receiver/trace.go` の `toSpan` と `internal/receiver/metrics.go` の `toSample` は、`fmt.Sprint(a.Value.Value)` で文字列にしている。`a.Value.Value` は型ごとの包み構造体へのポインタなので、コードを読む限り、`GET` が `&{GET}` の形で入る(実行しては確かめていない)
- 直し方: OTLP の `AnyValue` を型ごとに取り出す関数を 1 つ作り、2 か所から呼ぶ。配列と入れ子の扱いを決め、テストを足す(Go)
- 完了条件: 文字列・整数・小数・真偽値の属性を渡すテストで、保存する値が `GET`・`200` のように値だけになる
- Issue: なし
