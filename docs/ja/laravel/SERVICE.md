# サービス

このドキュメントでは、Laravel アプリケーションにおけるサービス層の設計に関するガイドラインを定めます。

## クエリの取得方法

- **[厳守]** `->get()`（全件取得）と `->paginate()`（ページネーション取得）のどちらを使うかは、呼び出し側（コントローラー等）が判断する。リポジトリ/サービス層で「ページネーションする版」「しない版」を別々のメソッドとして用意せず、単一のクエリ構築メソッドが `Builder` を返す（`Collection` や `LengthAwarePaginator` に確定させない）ようにし、呼び出し側でその `Builder` に対して `->get()` または `->paginate()` を呼ぶ。本ルールは [リポジトリ](./REPOSITORY.md) 層にも同様に適用される。

```php
// ❌ 誤った実装：get() 版と paginate() 版を別メソッドとして重複させる
interface FooRepositoryInterface
{
    public function findByParams(array $params): Collection;
    public function findByParamsWithPaginator(array $params, int $limit): LengthAwarePaginator;
    public function buildQueryByParams(array $params): Builder;
}

class FooRepository implements FooRepositoryInterface
{
    public function findByParams(array $params): Collection
    {
        return $this->buildQueryByParams($params)->get();
    }

    public function findByParamsWithPaginator(array $params, int $limit): LengthAwarePaginator
    {
        return $this->buildQueryByParams($params)->paginate($limit);
    }

    public function buildQueryByParams(array $params): Builder
    {
        // ...
    }
}

// ✅ 正しい実装：クエリ構築のみを提供し、呼び出し側が get()/paginate() を判断する
interface FooRepositoryInterface
{
    public function buildQueryByParams(array $params): Builder;
}

class FooRepository implements FooRepositoryInterface
{
    public function buildQueryByParams(array $params): Builder
    {
        // ...
    }
}

// 呼び出し側（コントローラー等）で判断する
$query = $repository->buildQueryByParams($params);
$items = $query->paginate($perPage); // または $query->get();
```

理由:

- `->get()` 版と `->paginate()` 版は実質的に「クエリを組み立てた後に何を呼ぶか」だけが違い、クエリ構築ロジック自体は同一。これを別メソッドとして重複させると、条件を追加・変更する際に両方のメソッドを同期して直す必要が生じ、片方だけ直し忘れるバグの温床になる。
- ページネーションの要否・件数（`per_page`）は本質的にリクエスト（画面や API の用途）に紐づく関心事であり、データ取得ロジックを持つリポジトリ/サービス層の関心事ではない。レイヤーの責務を混ぜないために、呼び出し側に判断を委ねる。

## 読み込み・処理・保存

汎用の考え方は [ドメインロジック（読み込み・処理・保存）](../DOMAIN_LOGIC.md) にあります。Laravel では、次のように当てはめます。

- **[要修正]** それぞれの役割を、次の場所に置く。
  - 読み込み：クエリの組み立ては、Builder のメソッド（[Eloquent モデル](./ELOQUENT.md) の「2. クエリビルダー」）か、リポジトリに置く。組み立てたクエリは `Builder` のまま返し、実行（`get()`、`lazy()`、`paginate()` など）は、つなぐ役が行う（上の「クエリの取得方法」と同じ）。
  - 処理：1つのモデルのデータだけで完結するロジックは、そのモデルのメソッドに置く。コレクションの中のモデルだけで完結するロジックは、独自コレクションに置く（[Eloquent モデル](./ELOQUENT.md) の「3. コレクション」）。それ以外（複数の種類のデータから結果を組み立てるなど）は、クエリを実行しないクラスに置く。
  - 保存：保存のためのクラス。状態の列は、モデルの専用のメソッドで変えてから保存する。`forceFill()` などで、状態の列を直接書かない（[Eloquent モデル](./ELOQUENT.md) の「4. 責務と設計」）。
  - つなぐ役（制御の側）：コントローラーやコマンド、ジョブから呼ばれるサービスクラス。3つの役割をつなぎ、`DB::transaction()`、ロック、`event()`、ループを受け持つ。ロジックは持たせない。どのサービスがどのトランザクションを張るかは、下の「トランザクション」にある。
- **[厳守]** 「処理」の中で、`Model::query()`、リレーションのクエリ（`$model->children()->...`）、`DB::`、`config()`、設定のヘルパーを呼ばない。読み込んだモデル、コレクション、値を引数で渡す。リレーションをプロパティとして読むこと（`$model->children`）は構わない。「処理」は、リレーションが先に読み込まれているかどうかに依存しない（N+1 を防ぐための `with()` は、[Eloquent モデル](./ELOQUENT.md) の「6. パフォーマンス」に従い、クエリを組み立てる側で行う）。
- **[要修正]** 「処理」のユニットテストでは、処理が読むデータ（属性と、`setRelation()` で設定するリレーション）を、呼び出す前にすべてモデルに設定する。DB にアクセスせずにテストが動くようにする。テストを遅延読み込みに頼らせない。
- **[要修正]** 「処理」の中で `now()` を呼ばない。時刻は引数で受け取る。

```php
// ❌ 誤った実装：チャンクのクロージャの中で、クエリの実行・判断・DTO の組み立てをまとめて行っている
Investor::query()->completed()->chunkById(100, function ($investors) use (&$reports, $query) {
    $groups = (clone $query)->whereIn('investor_id', $investors->pluck('id'))->get()->groupBy('investor_id');
    foreach ($investors as $investor) {
        $rows = $groups->get($investor->id, collect());
        $prefix = $investor->isJuristic() ? 'rep_' : '';           // 判断
        $reports[] = new InvestorSnapshot(
            name: InvestorHelper::fullName($investor),
            dividend_amount: (int) $rows->sum('distribution_amount'), // 計算
            post: $investor->getAttribute($prefix . 'post'),
        );
    }
});

// ✅ 正しい実装：読み込みはデータを返し、処理が結果を作り、保存が書く
final class CreateClosing // つなぐ役（制御の側）
{
    public function create(int $year, CarbonImmutable $now): Closing
    {
        return DB::transaction(function () use ($year, $now): Closing {
            $issuer   = $this->settings->issuer();               // 読み込み
            $snapshot = new ClosingSnapshot($year, $issuer, $now);
            $investors = Investor::query()->issuedFor($year)->with('distributions'); // 読み込み：Builder のメソッドでクエリを組み立てる
            foreach ($investors->lazy() as $investor) {           // つなぐ役がクエリを実行して、対象を回す
                $snapshot->add($this->builder->build($investor));  // 処理：中でクエリを実行しない
            }

            return $this->saver->save($snapshot);                // 保存
        });
    }
}

// 処理のクラスは、DB なしでユニットテストできる
final class InvestorSnapshotBuilder
{
    public function build(Investor $investor): InvestorSnapshot
    {
        // $investor と $investor->distributions だけを使う
    }
}

// ユニットテスト：処理が読むデータを設定してから呼ぶ（DB にアクセスしない）
$investor = new Investor(['juristic_type' => 'juristic', 'rep_post' => '100-0001']);
$investor->setRelation('distributions', new Collection([
    new Distribution(['distribution_amount' => 1000, 'tax_amount' => 204]),
]));

$snapshot = (new InvestorSnapshotBuilder())->build($investor);
```

## サービスのクラス

- **[要修正]** 1つのサービスのクラスに、複数の操作のメソッドを定義してよいのは、どのメソッドも同じプロパティを過不足なく使い、振る舞いだけが異なる場合に限る。一部のメソッドだけが使うプロパティがあるなら、クラスを分ける。依存するオブジェクトをメソッドの引数で受け取って、この規則を避けない。

  理由：一部の操作だけが使うものが混ざると、どの操作が何に頼っているのかが見えなくなる。テストでも、使わないものまで用意することになる。

- **[要修正]** クラス名で、そのクラスが持つ操作がすべて分かるようにする（例：`CreateClosing`、`FinalizeClosing`。公開と非公開を持つなら `ClosingPublication`）。すべてを表す名前が付けられないなら、クラスを分ける。
- **[要修正]** サービスのクラスの中で、`app()`（`resolve()`、`App::make()` なども同じ）でオブジェクトを取り出さない。必要なオブジェクトは、外から受け取って（コンストラクタなど）、プロパティに持つ。

  理由：振る舞いを、委譲するクラスで切り替えるときは、プロパティに設定するオブジェクトで切り替えるため。中で `app()` で取り出すと、コンテナのバインドで切り替わることになり、どのクラスに委譲しているのかが、サービスのクラスを組み立てる所から見えない。テストで切り替えるときも、コンテナのバインドを書き換えることになる。

- **[要修正]** サービスのクラスは、機能の名前空間（`App\Services\<機能>\`）に置く。画面を使う人で分けて置かない（`App\Services\Admin\` など）。使う人の名前の名前空間は、その人そのものを操作するサービス（管理者のアカウントの管理など）の置き場所である。

## トランザクション

トランザクションは、データの整合性を保つために使います。まとめてすべて反映するか、すべて反映しないかのどちらかにすべき書き込みの組を守るためです。

- **[厳守]** データの整合性のためのトランザクションは、まとめて成功または失敗すべき書き込みの組（たとえば、行を作り、その ID を参照する側の行に保存する）を範囲にする。そのトランザクションは、その書き込みを行うサービスの中に閉じ込める。コントローラー、コマンド、ジョブから呼ばれる場合も、ほかのサービスの中から呼ばれる場合も、サービス自身が `DB::transaction()` で張る。呼び出し側が張ることに頼らない。
  - ほかのトランザクションの中では、Laravel は `DB::transaction()` をセーブポイントとして実行する。同時実行のエラー以外の例外が起きると、セーブポイントまで戻して、例外を投げ直す。トランザクションの中では例外を捕まえない（下のルール）ので、その例外は最上位の `DB::transaction()` まで伝わり、すべてが巻き戻る。デッドロックやロック待ちのタイムアウトのような同時実行のエラーでも、Laravel は最上位まで例外を投げ、最上位のトランザクションが全体を巻き戻して、最上位だけが再試行する。そのため、サービス自身の書き込みは、最上位のトランザクションかどうかにかかわらず、すべて反映されるか、すべて反映されないかのどちらかになる。トランザクションの外にいる呼び出し側が例外を捕まえて処理を続けた場合は、呼んだサービスの書き込みだけが巻き戻る。
  - サービスがほかのサービスを呼ぶときは、それぞれのサービスが、自分の書き込みに必要なトランザクションを張る。つなぐ役のトランザクション（上の「読み込み・処理・保存」）は、自分がつなぐ書き込みのためのもので、呼び出すサービスのトランザクションの代わりにはならない。
- **[要修正]** トランザクションは `DB::transaction()` で張る。`DB::beginTransaction()`・`DB::commit()`・`DB::rollBack()` を手で書かない。トランザクションの開始と終わりが離れ、巻き戻すために `catch` が要るため。
- **[要修正]** `DB::transaction()` に渡すコールバックと、その中身として呼ぶメソッドの中では、例外を捕まえない（`catch` を書かない）。握りつぶすことも、投げ直すことも、別の例外に包んで投げることもしない。例外の扱いが必要なときは、トランザクションの外側で捕まえる。
  - 後片付けのための `try … finally`（`catch` のないもの）はよい。
  - 失敗した件を特定できるように、例外を投げる側が、必要な情報（ID など）を持った例外を投げる。
  - 一部の件の失敗を許して続けたい場合は、その件のトランザクションの外側で捕まえる。一意制約の違反のような想定内の失敗も、トランザクションの外で捕まえて、結果を値で返す（書き込む前に判定するだけでは、同時のリクエストで違反が起きうる）。`upsert()` は、既存の行を更新してよい場合にだけ使う。
  - 呼び出した別のサービスが、自分のトランザクションの外で、想定内の例外を捕まえて代わりの値を返すのは、このルールの対象ではない。ただし、その処理が自分の書き込みと一緒に成功すべきものなら、代わりの値を受け取った側は、それを失敗として扱い、例外を投げる（例外を投げるのは、捕まえることではないのでよい）。デッドロックやロック待ちのタイムアウトのような同時実行のエラーは、想定内の例外ではないので、代わりの値を返す対象ではない。
- **[要修正]** データの整合性以外の目的のトランザクションは、その目的を持つ呼び出し側で張り、呼ばれる側のサービスには入れない。呼び出し側は、コントローラーでも、ほかのサービスでもよい。たとえば、互いに独立した複数件の処理を、1件が失敗したときにまとめて巻き戻して、画面で結果を分かりやすくするかどうかは、複数件をまとめて呼び出す側（コントローラー、または複数件をまとめて扱うサービス）が決めて、そこでトランザクションを張る。1件を処理するサービスには入れない。呼び出し側でトランザクションを張る箇所には、理由をコメントに書く。
- デッドロックなど同時実行のエラーのときの再試行の回数（`DB::transaction($callback, $attempts)`）は、そのトランザクションが最上位のときにだけ使われる。ほかのトランザクションの中では、Laravel は再試行せずに外側へ例外を投げ、最上位のトランザクションだけが再試行する。再試行させたいときは、最上位のトランザクションに回数を付ける。
- DB の外の処理（メール送信、外部 API の呼び出しなど）とデータの整合性を、DB のトランザクションで保つかどうかは、ケースによる。適切に設計すること。たとえば、送ったメールは、その後にトランザクションが巻き戻っても取り消せない。トランザクションの中で外部を待つと、その間ロックを持ち続ける。トランザクションの中でキューに積んだジョブが一緒に巻き戻るかどうかは、キューのドライバーによって違う。

## 排他制御（ロック）

一般論は [排他制御](../CONCURRENCY.md) にあります。Laravel では、次のように当てはめます。

| ケース | 使うもの |
| --- | --- |
| 画面を開いてから保存するまでに、ほかの人が同じデータを変えていたら止めたい | `lepusinc/laravel-foundation` の `HasRowFingerprint`（行の指紋）を画面に持たせ、保存のときに、行のロックの中で比べる |
| すでにある行を読み、その内容で判断してから書く | 行のロック：`lepusinc/laravel-foundation` の `LockForUpdate` |
| 1つの更新文で済む（残りの数を減らす、状態を移す、など） | 条件付きの `update()`（`->where(...)->update(...)`）。状態の列なら、モデルの専用のメソッドの中で行う |
| 行がまだなく（作成など）、重複させたくない | マイグレーションで付ける一意制約（`unique()`）。必要なら、その上に `Cache::lock()` |
| 複数の行・テーブルにまたがるひとまとまりの処理を、同時に1つだけ動かす | `Cache::lock()` |
| スケジュールで動くコマンドが、重なって動かないようにする | スケジューラーの `withoutOverlapping()`（サーバーが複数なら `onOneServer()` も） |
| キューのジョブが、重なって動かないようにする | ジョブのミドルウェア `WithoutOverlapping`（ロックの期限 `expireAfter()` を、処理にかかる時間より長くする） |
| 同じジョブを、待っている間や動いている間に、重ねてキューに入れない | `ShouldBeUnique`。重なって動くことは防げない。ジョブが `retry_after` を超えて動くと、別のワーカーが取り直す |

- **[要修正]** ロックやトランザクション（制御）は、つなぐ役に置き、その中で行う判断や保存（中身）とメソッドを分ける（[ドメインロジック](../DOMAIN_LOGIC.md) の「2. 制御の仕組みと、処理の中身を分ける」）。ロックがあるかどうかより、この役割の分離が重要である。
- **[推奨]** ロックと、ロックした中で行う処理は、メソッドだけでなくクラスも分ける。ロックを取るクラスは、ロックを取って処理を呼ぶことだけをし、処理は、ロックをどう取ったかを知らない別のクラスにする。
- **[要修正]** 行のロックを取るときは、`lepusinc/laravel-foundation` の `Lepus\Laravel\Foundation\Database\LockForUpdate` を使う。`lockForUpdate()` を、サービスに直接書かない。このクラスは、トランザクションの開始とロックを同じ場所に書かせ、トランザクションの外で呼ぶと例外を投げる。使い方は、[パッケージのドキュメント](https://github.com/lepusinc/laravel-foundation/blob/main/docs/locks.md) にある（このパッケージを使っていないプロジェクトは、対象外）。
- **[要修正]** `Cache::lock()` は、次の形で使う。
  - ストアは、すべてのアプリサーバーで共有するものを使う（`file` ストアは、サーバーごとになる）。
  - 有効時間は、処理にかかる時間より十分長くする。
  - ロックは、トランザクションの外で取り、コミットの後に解放する。ロックを取る処理は、どのトランザクションにも入っていない場所（つなぐ役のいちばん外側）から呼ぶ。外側にトランザクションがある場所から呼ぶと、内側の `DB::transaction()` はコミットせず、外側のコミットより前にロックが外れる。外側にトランザクションが要る場合は、その外側の呼び出し元がロックを取る。
- **[要修正]** ジョブのミドルウェア `WithoutOverlapping` は、次の形で使う。
  - ロックのストアは、すべてのワーカーで共有するものを使う（`Cache::lock()` と同じ）。
  - キーは、対象が分かるものにする（`new WithoutOverlapping($accountId)`）。クラスの違うジョブが同じ対象を扱うときは、同じキーにして `shared()` を付ける。付けないと、ロックはクラスごとに別になる。
  - ロックの期限（`expireAfter()`）は、処理にかかる時間より長くする。
  - ロックを取れなかったジョブはキューに戻され、これも試行の回数に数える。待っているジョブが動く前に失敗しないよう、`tries` か `retryUntil()`（と、戻すまでの間隔 `releaseAfter()`）を決める。スキップしてよいジョブなら、`dontRelease()` を使う。
- **[要修正]** DB の名前付きロック（MySQL の `GET_LOCK` など）を、SQL で直接書かない。

```php
// ✅ 正しい実装：行がまだない「作成」は、一意制約を最後の守りにして、処理全体を Cache::lock() で守る
// このメソッドは、どのトランザクションにも入っていない場所から呼ぶ（外側にトランザクションがあると、コミットの前にロックが外れる）
$result = Cache::store('database')->lock('closing:create', 600)
    ->get(fn () => DB::transaction(fn () => $this->createClosing($year))); // コミットの後に解放される。year には一意制約がある

return $result === false ? CreateResult::inProgress() : $result; // 取れなかったときは、待たずにやめる
```

## ログ

ログは、業務上の出来事（操作を断った、確定した、など）と、診断用のログ（外部 API の失敗の詳細、リトライ、バッチの進み具合など）に分けて扱う。例外のログは、[例外処理・ログ](./EXCEPTION_HANDLING.md) に従い、`Handler` で残す。

- **[厳守]** 「処理」のクラスでは、ログを書かない（副作用を持たせない）。
- **[要修正]** 業務上の出来事は、つなぐ役が `event()` で出し、イベントリスナーで記録する。
- **[条件付き]** 記録と操作の成否をそろえない場合は、リスナーを動かす時機を、`event()` を呼ぶ場所ではなく、イベントやリスナーで決める。リスナーが、データと同じ DB 接続で、トランザクションの中で保存する記録は、操作と一緒に確定・巻き戻しされるので、時機を気にしなくてよい。
  - DB の外に副作用を出すリスナー（メール、外部 API、ファイルへのログなど）は、コミットの後に動かし、巻き戻したときは動かないようにする。同期のリスナーには `ShouldHandleEventsAfterCommit` を付ける。キューのリスナー（`ShouldQueue`）には `ShouldQueueAfterCommit` を付ける。`ShouldHandleEventsAfterCommit` では、キューのリスナーをキューに入れるのがコミットの後にならないため。イベントのすべてのリスナーをコミットの後に動かすときは、イベントに `ShouldDispatchAfterCommit` を付ける。この3つは Laravel 10.30 以降で使える。Laravel 8.19 以降、10.30 より前の版では、代わりにリスナーに `public $afterCommit = true;` を書く（同期とキューのどちらのリスナーにも効く）。
  - Laravel 11.0 より前の `sync` キューは、キューのリスナーをその場で動かし、`ShouldQueueAfterCommit` と `$afterCommit` を見ない。Laravel 10.30 以降で、イベントのすべてのリスナーをコミットの後に動かすときは、代わりにイベントに `ShouldDispatchAfterCommit` を付け、イベントの発行そのものをコミットの後にする。一部のリスナーだけをコミットの後に動かすときと、Laravel 10.30 より前では、`sync` 以外のキュードライバーを使うか、Laravel を上げる。これらの仕組みが待つのは、Laravel が追っている最後の開いたトランザクションで、操作に使った接続のコミットではない。複数の DB 接続でトランザクションを同時に開くときは、副作用を操作先の接続の結果に合わせる方法を、別に設計する。
  - 操作を断った・失敗したことの記録は、いちばん外側のトランザクションが終わった後（コミットでも巻き戻しでも）に、つなぐ役が出す。トランザクションの中で書いた記録は、そのトランザクションと、それを囲むすべてのトランザクションと一緒に巻き戻るため。
- **[要修正]** 記録と操作の成否をそろえる場合（[ドメインロジック](../DOMAIN_LOGIC.md) の「2. 制御の仕組みと、処理の中身を分ける」の処理の整合性）は、1つのトランザクションの中で、データの操作（行のロック、状態の変更、保存）の後にイベントを出す。
  - データの操作とイベントの発行を、コードの上で分ける。データの操作は、サービスのメソッドなどにまとめ、その中でイベントを出さない。
  - データの操作とイベントの発行を分けるためだけに、トランザクションを入れ子にしなくてよい。呼び出すサービスが、自分の書き込みのために張るトランザクション（上の「トランザクション」）は、外さない。その場合は入れ子になってよい。
  - イベントやリスナーを、コミットの後に動く・キューに入るようにしない（`ShouldDispatchAfterCommit`、`ShouldHandleEventsAfterCommit`、キューの `after_commit` など）。いちばん外側のコミットの後になるので、記録やジョブが、このトランザクションの外になる。
  - `Cache::lock()` のようにトランザクションの外で取るロックは、このトランザクションの外で取る。
  - 記録を同期で書くのは、記録をデータと同じ DB 接続で書き、同じトランザクションで確定するときだけにする。リスナーの書き方は、[例外処理・ログ](./EXCEPTION_HANDLING.md) の「イベントリスナーの例外ハンドリング」に従う。
  - 記録をキューで後から書くとき（DB 以外に書くときを含む）は、ジョブを、操作と同じ DB 接続を使う `database` ドライバーのキュー（`config/queue.php` のキューの `connection`）に、このトランザクションの中で入れる。そのほかの要件は、[ドメインロジック](../DOMAIN_LOGIC.md) の処理の整合性に従う。
- **[要修正]** 記録は、共通のリスナーと共通の仕組みで書く。機能ごとに、専用のハンドラや記録の書き方を作らない。足りないこと（1つの出来事で複数の記録を書く、など）は、共通の仕組みに足す。
- **[厳守]** 診断用のログは、つなぐ役で書く。ログの書き方を、クラスごとに独自に作らない。
  - ロガーは、PSR-3 の `Psr\Log\LoggerInterface` として受け取る（コンストラクタで受け取るか、`LoggerAwareInterface` と `LoggerAwareTrait` で設定する）。プロジェクトに、ログ用の共通のインターフェースやトレイトがあれば、それを使う。
  - クラスごとに、ログ用の独自のメソッドやプロパティ（チャンネル名やメッセージの接頭辞など）、ロガーを包むクラスを作らない。受け取ったロガーをプロパティに持つことは構わない。`Log::` のファサードや `logger()` を直接呼ばない。

```php
// ❌ 誤った実装：業務上の出来事を、サービスから直接ログに書いている
Log::info('操作を拒否しました。', ['year' => $year, 'reason' => $reason]);
return new Rejection($reason);

// ✅ 正しい実装：つなぐ役がイベントを出し、ログはリスナーで記録する（断った記録なので、いちばん外側のトランザクションが終わった後に出す）
event(new OperationRejected($year, $reason));
return new Rejection($reason);

// ✅ 正しい実装：記録と操作の成否をそろえる。1つのトランザクションの中で、データの操作の後にイベントを出す
public function finalize(Closing $closing, User $actor): Closing
{
    return DB::transaction($this->lockForUpdate->withModel(
        $closing,
        function (Closing $locked) use ($actor): Closing {
            $finalized = $this->finalization->finalize($locked); // データの操作（イベントは出さない）
            event(new ClosingFinalized($actor, $finalized));     // データの操作の後、同じトランザクションの中で出す

            return $finalized;
        },
    ));
}

// ❌ 誤った実装：クラスごとに独自のログの書き方を作り、ファサードを直接呼んでいる
final class ImportMembers
{
    private function writeLog(string $message): void
    {
        Log::channel('batch')->info('[ImportMembers] ' . $message);
    }
}

// ✅ 正しい実装：共通のインターフェースで受け取って書く
final class ImportMembers
{
    public function __construct(private readonly LoggerInterface $logger)
    {
    }

    private function skipRow(int $line, string $reason): void
    {
        $this->logger->warning('Skipped a row.', ['line' => $line, 'reason' => $reason]);
    }
}
```

理由:

- 業務上の出来事は、ログのほかに、アクションログや通知にも使える。イベントにしておけば、使い道を増やすときにサービスを直さずに済む。
- 記録と操作の成否をそろえる場合でも、記録はリスナーで書く。データの操作とイベントの発行を、コードの上で分けておくと、どこまでがデータの操作で、どこからが記録との整合のためなのかが、コードから分かる。
- 診断用のログの書き方がクラスごとに違うと、ログの形がそろわず、出力先やテストの差し替えも、クラスごとに直すことになる。共通のインターフェースで受け取れば、テストではダミーのロガーを渡すだけで済む。
