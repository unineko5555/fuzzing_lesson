# 推奨コマンド

## ビルド
```bash
# プロジェクトのビルド
forge build
```

## Solcバージョン設定（Echidna/Medusa用）
```bash
# solc-selectのインストールと設定
solc-select install 0.8.23
solc-select use 0.8.23
```

## Foundryファジング
```bash
# 特定のコントラクトをテスト
forge test --match-contract NaiveReceiverBasicFoundry

# すべてのテスト実行
forge test

# 詳細出力
forge test -vvvv

# ガスレポート
forge test --gas-report
```

## カバレッジ
```bash
# Foundryカバレッジレポート生成
forge coverage --report lcov --report-file test/01-naive-receiver/coverage-foundry-basic.lcov --match-contract NaiveReceiverBasicFoundry

# HTMLレポート生成 (genhtmlが必要)
genhtml test/01-naive-receiver/coverage-foundry-basic.lcov -o test/01-naive-receiver/coverage-foundry-basic
```

## Echidnaファジング
```bash
# プロジェクトルートから実行
echidna --config test/01-naive-receiver/NaiveReceiverBasicEchidna.yaml ./ --contract NaiveReceiverBasicEchidna
echidna --config test/01-naive-receiver/NaiveReceiverAdvancedEchidna.yaml ./ --contract NaiveReceiverAdvancedEchidna
```

## Medusaファジング
```bash
# プロジェクトルートから実行
medusa --config test/01-naive-receiver/NaiveReceiverBasicMedusa.json fuzz
medusa --config test/01-naive-receiver/NaiveReceiverAdvancedMedusa.json fuzz
```

## Git
```bash
git status
git add .
git commit -m "message"
git push
```

## ファイル操作 (Darwin/macOS)
```bash
ls -la              # ファイル一覧
find . -name "*.sol" # Solidityファイル検索
grep -r "pattern" .  # パターン検索
```
