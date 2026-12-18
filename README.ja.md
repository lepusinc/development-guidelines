# LEPUS 開発ガイドライン

[![version](https://img.shields.io/github/v/release/lepusinc/development-guidelines?label=version)](https://github.com/lepusinc/development-guidelines/releases/latest) [![CI](https://github.com/lepusinc/development-guidelines/actions/workflows/ci.yml/badge.svg)](https://github.com/lepusinc/development-guidelines/actions/workflows/ci.yml)

🇯🇵 **日本語** | 🇺🇸 [English](README.md)

このリポジトリには、**レプスグループ エンジニアリングチームの開発ガイドラインとベストプラクティス** が含まれています。  
コードレビュー、プルリクエスト、テスト、チームコラボレーションに関する原則を定義しています。

---

## 📖 利用可能なドキュメント

- [レビューポリシー](docs/ja/REVIEW_POLICY.md)
  - [PR 単位の原則](docs/ja/REVIEW_POLICY.md#pr単位の原則)
  - [レビューの心得](docs/ja/REVIEW_POLICY.md#-レビューの心得)
  - [簡易チェックリスト](docs/ja/REVIEW_POLICY.md#-簡易チェックリスト)
  - [レベル判定ガイド](docs/ja/REVIEW_POLICY.md#-レベル判定ガイド)
  - [RACI マトリクス](docs/ja/REVIEW_POLICY.md#-raciマトリクス)
- [課題ガイドライン](docs/ja/ISSUE.md)
- [プルリクエストガイドライン](docs/ja/PULL_REQUEST.md)
- [Gitワークフローガイドライン](docs/ja/GIT_WORKFLOW.md)
- [サードパーティパッケージ選定基準](docs/ja/DEPENDENCIES_GUIDELINES.md)
  - [目的](docs/ja/DEPENDENCIES_GUIDELINES.md#目的)
  - [信頼性](docs/ja/DEPENDENCIES_GUIDELINES.md#1-信頼性popularity--ecosystem-trust)
  - [セキュリティ](docs/ja/DEPENDENCIES_GUIDELINES.md#2-セキュリティsecurity--compliance)
  - [コード品質](docs/ja/DEPENDENCIES_GUIDELINES.md#3-コード品質code-quality)
  - [プロジェクト継続性](docs/ja/DEPENDENCIES_GUIDELINES.md#4-プロジェクト継続性project-sustainability)
  - [ライセンス](docs/ja/DEPENDENCIES_GUIDELINES.md#5-ライセンスlicense-compliance)
  - [選定プロセス](docs/ja/DEPENDENCIES_GUIDELINES.md#6-選定プロセスevaluation-process)
  - [継続的チェック](docs/ja/DEPENDENCIES_GUIDELINES.md#7-継続的チェックongoing-review)
  - [例外ルール](docs/ja/DEPENDENCIES_GUIDELINES.md#8-例外ルールexception-rules)
- [ドメインモデル（エンティティ）](docs/ja/DOMAIN_MODEL.md)
- [ドメインロジック（読み込み・処理・保存）](docs/ja/DOMAIN_LOGIC.md)
- [リポジトリ](docs/ja/REPOSITORY.md)
- [クラスの設計](docs/ja/CLASS_DESIGN.md)
- [排他制御](docs/ja/CONCURRENCY.md)
- [フロントエンドのスクリプト](docs/ja/FRONTEND_SCRIPT.md)

### プルリクエストテンプレート

プルリクエストテンプレートは全リポジトリで共通化するため lepusinc/.github にて管理しています。

- <https://github.com/lepusinc/.github/tree/main/.github/PULL_REQUEST_TEMPLATE>

### テストガイドライン

- [テストコードガイドライン](docs/ja/testing/README.md)
  - [ユニットテスト](docs/ja/testing/UNIT_TEST.md)
  - [フィーチャーテスト](docs/ja/testing/FEATURE_TEST.md)
  - [E2E テスト](docs/ja/testing/E2E_TEST.md)
  - [バリデーションのテスト](docs/ja/testing/VALIDATION.md)
  - [認可のテスト](docs/ja/testing/AUTHORIZATION.md)

### フレームワーク別ガイドライン

- [Laravel ガイドライン](docs/ja/laravel/README.md)
  - [マイグレーション](docs/ja/laravel/MIGRATION.md)
  - [例外ハンドリング / ロギング](docs/ja/laravel/EXCEPTION_HANDLING.md)
  - [Eloquent モデル](docs/ja/laravel/ELOQUENT.md)
  - [ルーティング](docs/ja/laravel/ROUTING.md)
  - [認可](docs/ja/laravel/AUTHORIZATION.md)
  - [サービス](docs/ja/laravel/SERVICE.md)
  - [ビュー（表示）](docs/ja/laravel/VIEW.md)
  - [パッケージの開発](docs/ja/laravel/PACKAGE.md)

---

## 🏗️ 対象範囲

このガイドラインには以下が含まれます：

- コードレビューの責務と原則
- プルリクエストのテンプレートとワークフロー
- テストと証跡に関する必須要件
- 効果的なコラボレーションのためのコミュニケーション心得

---

## 📂 ディレクトリ構成

```text
.
├── docs/
│   ├── en/               # 英語ドキュメント
│   └── ja/               # 日本語ドキュメント
├── LICENSE               # リポジトリのライセンス
├── README.md             # 英語版 README
└── README.ja.md          # このファイル (日本語版 README)
```

---

## 🤝 貢献について

改善提案はいつでも歓迎します。  
ただし、**レプスグループ 外部からのプルリクエストは受け付けていません**。

詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。  
社内メンバーは `main` ブランチに向けてプルリクエストを作成してください。

---

## 📜 ライセンス

このリポジトリは [MIT License](LICENSE) のもとで公開されています。

---

© レプスグループ – エンジニアリングチーム
