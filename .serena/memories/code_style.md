# コードスタイルと規約

## Solidityスタイル

### ライセンスとPragma
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.23;
```

### インポート
- OpenZeppelinのリマッピング: `@openzeppelin/`
- 相対パスインポート: `../../src/...`
- forge-stdのTest基底クラス: `import "forge-std/Test.sol";`

### 命名規約
- **定数**: `SCREAMING_SNAKE_CASE` (例: `INIT_ETH_POOL`, `FIXED_FEE`)
- **変数**: `camelCase` (例: `borrowAmount`, `balanceBefore`)
- **関数**: `camelCase` (例: `flashLoan`, `fixedFee`)
- **コントラクト**: `PascalCase` (例: `NaiveReceiverLenderPool`)
- **インターフェース**: `I` + `PascalCase` (例: `IOmniPool`)

### テスト規約
- **Foundryテスト**: `*Foundry.t.sol`
- **Echidnaテスト**: `*Echidna.t.sol` + `*Echidna.yaml`
- **Medusaテスト**: `*Echidna.t.sol`を共用 + `*Medusa.json`
- **不変条件関数**: `invariant_` プレフィックス
- **セットアップ関数**: `setUp()`

### コメントスタイル
```solidity
// 単行コメント: 実装の説明

/**
 * @title コントラクトタイトル
 * @author 作者情報
 */
contract Example {}

// configure solc-select to use compiler version:
// solc-select use 0.8.23 
//
// run from base project directory with:
// echidna --config test/... ./ --contract ContractName
```

### テスト構造
1. 定数定義 (初期バランス等)
2. コントラクト変数宣言
3. コンストラクタまたはsetUp()でセットアップ
4. 不変条件関数
5. ヘルパー/ラッパー関数

### Echidna/Medusa固有
- Echidna用コンストラクタは`balanceContract > 0`の場合`payable`必須
- 不変条件は`bool`を返す関数として定義
- Foundryの不変条件は`assert()`を使用

## ファイル構成
```
test/XX-challenge-name/
├── ChallengeBasicFoundry.t.sol    # Foundry Basic版
├── ChallengeAdvancedFoundry.t.sol # Foundry Advanced版
├── ChallengeBasicEchidna.t.sol    # Echidna/Medusa Basic版
├── ChallengeAdvancedEchidna.t.sol # Echidna/Medusa Advanced版
├── ChallengeBasicEchidna.yaml     # Echidna Basic設定
├── ChallengeAdvancedEchidna.yaml  # Echidna Advanced設定
├── ChallengeBasicMedusa.json      # Medusa Basic設定
└── ChallengeAdvancedMedusa.json   # Medusa Advanced設定
```
