# Development Notes

## Branch Strategy

1. `main` は基点専用とする
2. 作業は毎回 `main` から `codex/<topic>` を切る
3. 作業途中でも意味のある単位で必ずコミットする

## Port Policy

ローカル利用時は 5 桁ポートを固定して使う。

- `38080`: application server
- `38173`: frontend dev server
- `38999`: temporary preview or mock server

別のサービスを増やす場合も、同様に 5 桁ポートを割り当てる。
