# Eloquent モデル

このドキュメントでは、Laravel アプリケーションにおける Eloquent モデルとクエリの設計・実装に関するガイドラインを定めます。

## 1. 型安全性

- **[厳守]** `type` や `status` のような、DB カラムに特定の文字列が保存される値は、専用の Enum を作成しキャストを設定する。モデルは、その値を Enum で保持する（文字列のまま比較したり、受け渡したりしない）。

## 2. クエリ

クエリの組み立てと実行は、次の場所に置く。

| 置くもの | 置き場所 |
| --- | --- |
| 1つのテーブルへの条件、並び順、集計 | そのテーブルのモデルの Builder |
| ほかのテーブルにまたがる条件 | 依存する側の Builder（依存される側の Builder に委譲する） |
| Builder のメソッドをつないだクエリ | 意味のある名前の Builder のメソッドか、呼び出し側 |
| ほかの機能の型で条件を選ぶ処理 | その機能の読み込みのクラス |
| クエリの実行（`get()`、`lazy()` など） | 呼び出し側（[サービス](./SERVICE.md) のつなぐ役など）。読み込みのクラスは、自分で実行する |
| ページネーション（`paginate()`） | コントローラー |

- **[要修正]** Laravel では、Eloquent のモデルと Builder が DAO の役割を持つ。通常は、モデルと Builder を直接使う。リポジトリを作るのは、[リポジトリ](../REPOSITORY.md) の条件に当たるときだけとする。その実装の中でも、条件や並び順は Builder のメソッドを使う。
- **[要修正]** すでにある、`Builder` を返すリポジトリは、抽象化層に当たらない。そのまま使ってよいが、新しいメソッドは足さず、Builder に書く。
- **[厳守]** Builder（およびスコープ）は担当するテーブルのクエリビルドのみに限定する。リレーションしているテーブルへのクエリが必要な場合は、そのテーブルの Builder に委譲する。
- **[要修正]** モデルクラスにスコープは定義せず、専用の Builder クラスを作成し Builder に定義する。
- **[厳守]** クエリの組み立て（条件・集計・並び順など）は、モデルのメソッドに書かず、Builder に置く。スコープに限らず、モデルの普通のメソッドの中でもクエリを組み立てない。ただし、すでにスコープを採用しているモデルでは、そのモデルのテーブルへの条件・並び順をスコープとして定義してよい（下の「条件や並び順は、原則として、…Builder にメソッドとして定義して使う」ルールを参照）。
- **[厳守]** 条件は、その条件をかけるテーブルのモデルの Builder（すでにスコープを採用しているモデルでは、そのモデルのスコープでもよい）に置く。親のモデルに、子のテーブルへの条件を書かない（例：子の `children` テーブルへの条件は、親の `ParentModel` ではなく、子の `ChildModel` の Builder に置く）。
- **[要修正]** 親から子を絞り込むときは、リレーション越しにメソッドチェーンで呼ぶ。条件の組み合わせは、意味のある名前の Builder のメソッド（すでにスコープを採用しているモデルでは、スコープでもよい）にまとめる。

```php
// 悪い例：親のモデルのメソッドで、子のテーブルへの条件を組み立てている
class ParentModel extends Model
{
    public function activeChildren(): HasMany
    {
        return $this->children()
            ->where('status', ChildStatus::Active)
            ->whereNull('archived_at');
    }
}

// 良い例：子のテーブルへの条件は、子のモデルの Builder にまとめる
class ChildModelBuilder extends Builder
{
    public function active(): static
    {
        return $this->where('status', ChildStatus::Active)
            ->whereNull('archived_at');
    }
}

// 子のモデルは、newEloquentBuilder() でその Builder を返す
class ChildModel extends Model
{
    public function newEloquentBuilder($query): ChildModelBuilder
    {
        return new ChildModelBuilder($query);
    }
}

// 呼び出し側：リレーション越しにメソッドチェーンで呼ぶ
$children = $parent->children()->active()->get();
```

- **[要修正]** 条件や並び順は、原則として、その条件をかけるテーブルのモデルの Builder にメソッドとして定義して使う。ただし、そのモデルがすでにスコープを採用している場合は、「モデルクラスにスコープは定義しない」ルールの例外として、すでにあるスコープを使い、新しい条件もスコープとして定義してよい。カスタムビルダーへの移行は、リファクタリングとして検討する。どちらの場合も、すでにある条件（Builder のメソッドやスコープ）と同じ意味の条件を、`where()` や `orderBy()` で書き直したり、別の場所に定義し直したりしない。`whereHas()` などのクロージャの中でも同じで、関係先のモデルの Builder のメソッド（またはスコープ）を使う。

```php
// 悪い例：スコープや Builder のメソッドがある条件を、where() で書き直している
ParentModel::query()
    ->where('status', ParentStatus::Active)
    ->whereHas('children', fn ($query) => $query
        ->where('status', ChildStatus::Active)
        ->whereNull('archived_at'));

// 良い例：ParentModel にすでに定義されているスコープ（scopeActive()）と、
// ChildModel の Builder のメソッド（active()）を使う
ParentModel::query()
    ->active()
    ->whereHas('children', fn ($query) => $query->active());
```

- **[要修正]** Builder のメソッドやスコープで、カラムにテーブル名を付ける必要があるとき（同じ名前のカラムを持つテーブルを join しているときなど）は、`qualifyColumn()` で付ける（独自の Builder では `$this->qualifyColumn()`、スコープでは `$query->qualifyColumn()`）。テーブル名を文字列で書かない（`'histories.created_at'`）。モデルとは別の場所に、もう1か所テーブル名を持つことになるため。
- **[要修正]** リレーションしているテーブルで絞り込んだり集計したりするために、そのテーブルを join しない。リレーションを通し（`whereHas()`、`withSum()`、`withCount()`、`withExists()` など）、クロージャの中では、関連するモデルの Builder のメソッド（またはスコープ）を使う。join では、テーブル名と結合の条件を、リレーションとは別の場所に持つことになり、関連するテーブルへの条件を、そのモデルの Builder に置けない。
- **[条件付き]** join は、リレーションを通しては書けないとき、または、測った性能の問題がそれを求めるときにだけ使ってよい。理由をコメントに書く。

```php
// 悪い例：文字列のテーブル名で join し、両方のテーブルへの条件を文字列で書いている。
// join した側のモデルのグローバルスコープ（SoftDeletes など）も効かない
History::query()
    ->join('accounts', 'accounts.id', '=', 'histories.account_id')
    ->whereIn('accounts.owner_id', $ownerIds)
    ->where('histories.type', HistoryType::Cashback)
    ->groupBy('histories.account_id')
    ->selectRaw('histories.account_id, sum(histories.amount) as total');

// 良い例：欲しい行のモデルから組み立て、リレーションを通して集計し、
// それぞれのモデルの Builder のメソッドを使う
Account::query()
    ->ownerIdIn($ownerIds)
    ->whereHas('histories', fn (HistoryBuilder $query) => $query->cashback())
    ->withSum(['histories as cashback_total' => fn (HistoryBuilder $query) => $query->cashback()], 'amount');

// 良い例：テーブル名は、モデルから取る
public function createdBetween(CarbonInterface $start, CarbonInterface $end): static
{
    return $this->where($this->qualifyColumn('created_at'), '>=', $start)
        ->where($this->qualifyColumn('created_at'), '<', $end);
}
```

- **[要修正]** Builder のメソッドは、ほかのネームスペースの型（Enum など）を引数に取らない。Builder を、そのネームスペースの機能に依存させないため。受け取ってよいのは、同じネームスペースの型と、その Builder の機能が依存しているネームスペースの型だけとする。ほかの機能の型で条件を選ぶ処理は、その機能の読み込みのクラスに置く。このクラスは、Builder のメソッドを選んで呼び、クエリを実行して、データを返す。条件そのものは、Builder のメソッドに置く。
- **[要修正]** Builder のほかに、クエリを組み立てるだけのクラスは作らない。Builder は、1つのテーブルに1つとする。ほかのテーブルにまたがる条件は、依存する側（ほかの機能を使う側）の Builder が、依存される側の Builder に委譲する。
- **[厳守]** クエリを組み立てるメソッドは、`Builder` のまま返す（`Collection` や `LengthAwarePaginator` に確定させない）。ページネーションするときは、コントローラーが、受け取った `Builder` の `paginate()` を呼ぶ。同じクエリに、`get()` する版と `paginate()` する版のメソッドを、別々に作らない。読み込みのクラスは、クエリを実行してデータを返すので、この規則の対象ではない。

  理由：2つの版は、クエリを組み立てた後に何を呼ぶかだけが違い、組み立ては同じである。別のメソッドにすると、条件を変えるたびに両方を直すことになり、片方の直し忘れが起きる。ページネーションをコントローラーで行う理由は、[ドメインロジック](../DOMAIN_LOGIC.md) の「1. 入出力とロジックを分ける」にある。

```php
// 悪い例：get() する版と paginate() する版を、別のメソッドにしている
class HistoryBuilder extends Builder
{
    public function getByParams(array $params): Collection
    {
        return $this->matching($params)->get();
    }

    public function paginateByParams(array $params, int $perPage): LengthAwarePaginator
    {
        return $this->matching($params)->paginate($perPage);
    }
}

// 良い例：クエリの組み立てだけを持ち、Builder のまま返す
class HistoryBuilder extends Builder
{
    public function matching(array $params): static
    {
        // ...
    }
}

// コントローラー：ページネーションする
$histories = History::query()->matching($params)->paginate($perPage);

// つなぐ役：同じクエリを、全件で使う
$histories = History::query()->matching($params)->get();
```

## 3. コレクション

- **[要修正]** 複数のモデルを使う独自処理を実装する場合、独自コレクションを作成し独自コレクションに実装する。ただし、コレクション内のモデルだけで完結する処理領域に限る（他のサービスクラスなどへの委譲は含めてはいけない。リレーション定義しているモデルや Eloquent コレクションへの委譲は可）。

## 4. 責務と設計

- **[厳守]** モデルおよび独自コレクションでサービスクラスを use することは絶対に禁止する。ORM の領域を逸脱するため。
- **[厳守]** モデルの stateful な値は外部から直接値を設定できないようにし、状態変更の専用メソッドを定義する。汎用の考え方は [ドメインモデル（エンティティ）](../DOMAIN_MODEL.md) にある。Eloquent では、次のようにする。
  - 状態に関わる属性（`status` などのステータス、結果、有効フラグ、状態の変更に付随する日時など）は `$fillable` に含めない。`create()` / `fill()` / `update()` で設定させない。
  - `$fillable` から外しても `$model->status = ...` の代入は防げない。モデルの外（サービス、コントローラーなど）から、状態に関わる属性へ代入しない。
  - 状態の変更に付随する値（例：`requested_at`）は、状態を変える専用メソッドの引数で受け取る。
  - `forceFill()`、`unguard()`、クエリビルダーの `insert()` などで、この保護を回避して状態に関わる属性を書かない。データ移行やテストデータの作成のように、最初から途中の状態のレコードを作る場合も、作成した後に専用メソッドを順に呼んで、その状態にする。
  - いまの前提条件では、過去の遷移を通せない場合（データ移行で、当時は満たしていた条件を、いまは満たさないなど）は、過去の状態を復元するための専用メソッドを、モデルに置いてよい。そのメソッドの中で、受け取った状態と値を確かめる。この場合も、`forceFill()` などで外から書くことは認めない。
  - データ移行で、モデルの作成や状態の変更に伴う副作用（Observer やイベントによる通知、メールなど）を起こしたくない場合は、移行の側でそれを止める（`Model::withoutEvents()` など）。止める範囲は、移行の設計に書く。モデルのイベントで行っている必要な処理（UUID の採番など）も一緒に止まらないかを確かめる。
  - クエリビルダーでの一括更新（`update()`）で状態に関わる列を変える場合も、モデル・独自コレクション・Builder の専用メソッドの中に閉じ込める。一括更新ではモデルイベント（`updating` / `updated` など）が発火しないため、Observer の副作用（[7. モデルイベント](#7-モデルイベント)）や監査ログは実行されない。これらが必要な状態の変更では一括更新を使わず、モデルごとに専用メソッドで変更する。

```php
// 悪い例：サービスから状態と付随する値を直接設定している
$batch->status = BatchStatus::InProgress;
$batch->requested_at = now();
$batch->save();

// 良い例：モデルの専用メソッドが、移れるかの確認と付随する値の記録を行う
$batch->markRequested(now());
```

## 5. セキュリティ

- **[厳守]** `$guarded = []` は使用禁止。`$fillable` でマスアサインメントの対象属性をホワイトリストで明示する。
- **[要修正]** `$fillable` は、本番のコードが一括代入（`create()`、`fill()`、`update()`）で書き換える属性に合わせて決める。テストで配列からモデルを作りやすくするためだけに、属性を足さない（ルートキーに使う UUID、外部キー、タイムスタンプなど）。テストでは、factory を使うか、プロパティに直接入れてモデルを作る（`forceFill()` でもよい。ただし、状態に関わる属性は「4. 責務と設計」に従う）。

  理由：`$fillable` は、一括代入で書き換えてよい属性を決める仕組みである。ルートキーや外部キーが入っていると、のちに入力をそのまま `fill()` に渡す変更が入ったときに、それらまで書き換えられてしまう。

- **[厳守]** 連番の主キーを RouteKey に使用しない。連番 ID を URL に露出させると列挙攻撃のリスクがあるため、`getRouteKeyName()` で UUID などの非推測な値を Route Key として使用する。
- **[要修正]** シリアライズ時に漏洩させたくない属性（パスワードなど）は `$hidden` で除外する。

## 6. パフォーマンス

- **[要修正]** リレーションを参照する際は `with()` でイーガーロードし、N+1 問題を防ぐ。
- **[要修正]** `$with` によるデフォルトイーガーロードは原則設定しない。`with()` と異なり、`$with` はモデル取得のたびに暗黙的なイーガーロードを実行し、各リレーションに対して `WHERE IN` による追加クエリが発行される。リレーションデータが不要な場合でも常にクエリが走るため、不要なオーバーヘッドになる。

## 7. モデルイベント

- **[要修正]** モデルのライフサイクルに紐づくサイドエフェクト（通知送信、ログ記録など）は Observer に集約し、モデル内には直書きしない。

## 8. 設定

- **[厳守]** UUID など非連番の主キーを使用する場合は `$incrementing = false` と `$keyType = 'string'` を明示する。
- **[要修正]** 論理削除が必要なモデルは `SoftDeletes` トレイトを使用する。

## 9. キャスト

- **[要修正]** ある機能に固有の処理を持たないキャストは、汎用のキャストにする。名前（例外のメッセージも含む）に機能を入れず、どの機能にも依らない場所に置く。使う場所によって変わりうるもの（通貨、桁数など）は、キャストの引数で受け取り、省略したときの既定の値を決める。

```php
// 悪い例：整数と Money を相互に変えるだけなのに、ある機能の専用のキャストにしている
'total_amount' => ReportMoney::class,

// 良い例：汎用のキャスト。通貨は引数で受け取る（省略したときは JPY）
'total_amount' => MoneyCast::class . ':JPY',
```

## 10. リレーション

- **[厳守]** ドメイン固有の命名規則（アルファベット順でない）に従った中間テーブルを持つ `belongsToMany()` を定義する際は、第2引数に中間テーブル名を明示する。Laravel はデフォルトでテーブル名をアルファベット順に解決するため、省略すると誤ったテーブルが参照される。

```php
// Laravel のデフォルト解決はアルファベット順: http_communication_payment
// ドメイン固有の順序には明示的な宣言が必要:
public function httpCommunications(): BelongsToMany
{
    return $this->belongsToMany(HttpCommunication::class, 'payment_http_communication');
}
```
