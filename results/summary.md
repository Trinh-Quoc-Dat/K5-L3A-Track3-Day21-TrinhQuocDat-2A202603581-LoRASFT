# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.18 | 0.15 | 1.00 | 946 | 9399 | live |
| base-tool-few | tool | few | 0.40 | 0.40 | 1.00 | 1920 | 10069 | live |
| base-sql-few | sql | few | 0.28 | 0.10 | 0.67 | 471 | 1781 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1038 | 3052 | live |
| adapted-sql-few | sql | few | 0.43 | 0.40 | 0.98 | 471 | 1177 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.4,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 10069,
  "adapted": 3052
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.4,
  "delta": 0.3
 }
}
```
