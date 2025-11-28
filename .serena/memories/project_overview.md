# Solidity Fuzzing Comparison Project

## 概要
Solidityファジングツール（Foundry, Echidna, Medusa）および形式検証ツール（Halmos, Certora）の比較プロジェクト。セキュリティ監査人向けの実践的なベンチマークとして設計されている。

## 目的
1. Foundry, Echidna, Medusaのファジング性能を「アウトオブボックス」で比較
2. 開発者がプロトコルセキュリティ向上のためにファズテストを書く方法を示す
3. 実際の監査で発見された脆弱性を再現するチャレンジセット

## 技術スタック
- **言語**: Solidity 0.8.23
- **ビルドツール**: Foundry (forge)
- **ファジングツール**:
  - Foundry (組み込みファザー)
  - Echidna (Haskellベース)
  - Medusa (Goベース)
- **形式検証ツール**:
  - Halmos (シンボリック実行)
  - Certora (形式検証プラットフォーム)
- **ライブラリ**:
  - OpenZeppelin Contracts
  - OpenZeppelin Contracts Upgradeable
  - forge-std
  - Chimera (ファジング用)

## プロジェクト構造
```
.
├── src/                      # ソースコントラクト
│   ├── 01-naive-receiver/    # チャレンジ1: Flash Loan脆弱性
│   ├── 02-unstoppable/       # チャレンジ2: 停止不能レンダー
│   ├── 03-proposal/          # チャレンジ3: プロポーザル
│   ├── 04-voting-nft/        # チャレンジ4: 投票NFT
│   ├── 05-token-sale/        # チャレンジ5: トークンセール
│   ├── 06-rarely-false/      # チャレンジ6: 稀に偽
│   ├── 07-byte-battle/       # チャレンジ7: バイトバトル
│   ├── 08-omni-protocol/     # チャレンジ8: Omniプロトコル
│   ├── 09-vesting/           # チャレンジ9: ベスティング
│   ├── 10-vesting-ext/       # チャレンジ10: ベスティング拡張
│   ├── 11-op-reg/            # チャレンジ11: オペレーターレジストリ
│   ├── 12-liquidate-dos/     # チャレンジ12: 清算DoS
│   ├── 13-stability-pool/    # チャレンジ13: 安定プール
│   └── 14-priority/          # チャレンジ14: 優先順位
├── test/                     # テストファイル
│   └── [各チャレンジ]/
│       ├── *Foundry.t.sol    # Foundryテスト
│       ├── *Echidna.t.sol    # Echidnaテスト
│       ├── *Echidna.yaml     # Echidna設定
│       └── *Medusa.json      # Medusa設定
├── lib/                      # 外部ライブラリ (gitサブモジュール)
└── foundry.toml              # Foundry設定
```

## テストの種類
各チャレンジには2種類の設定がある:
1. **Basic**: ファザーにガイダンスなし、シナリオ設定のみ
2. **Advanced**: ファザーを特定の関数に誘導、無効な入力を排除
