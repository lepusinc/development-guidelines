# パッケージの開発

このドキュメントでは、Orchestra Testbench で開発する Laravel のパッケージ（`workbench/` ディレクトリを持つもの）に関するガイドラインを定めます。

## factory

- **[要修正]** パッケージ自身のテストで使うモデルの factory は、Testbench の置き場所である `workbench/database/factories/`（名前空間 `Workbench\Database\Factories`、`composer.json` の `autoload-dev` に登録する）に置く。factory の置き場所を、ほかに作らない（`tests/Factories/` など）。パッケージを使うアプリケーションのテストに提供する factory は対象外（`autoload-dev` は、使う側では読み込まれない）。
