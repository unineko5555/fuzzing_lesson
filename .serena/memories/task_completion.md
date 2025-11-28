# タスク完了時のチェックリスト

## コード変更後

### 1. ビルド確認
```bash
forge build
```

### 2. テスト実行
```bash
# 変更したチャレンジのFoundryテスト
forge test --match-contract <ContractName>

# 全テスト
forge test
```

### 3. Echidna/Medusaテスト（該当する場合）
```bash
# solcバージョン確認
solc-select use 0.8.23

# Echidna
echidna --config test/<challenge>/<config>.yaml ./ --contract <ContractName>

# Medusa
medusa --config test/<challenge>/<config>.json fuzz
```

### 4. フォーマット（オプション）
```bash
forge fmt
```

## コミット前チェック
- [ ] `forge build` が成功する
- [ ] `forge test` が成功する
- [ ] 不変条件が正しく定義されている
- [ ] Echidna/Medusa設定ファイルが更新されている（必要な場合）
- [ ] コメントにコマンド実行方法が記載されている

## 新しいチャレンジ追加時
1. `src/XX-challenge-name/` にソースコントラクト作成
2. `test/XX-challenge-name/` にテストファイル作成
3. README.mdの結果セクションを更新
