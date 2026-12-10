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

- **[要修正]** つなぐ役のクラス（上の「読み込み・処理・保存」）は、操作ごとに1つにする。同じデータへの複数の操作（作成、更新、確定、削除、公開など）を、1つのクラスにまとめない。同じものを入れたり切ったりするだけの2つの操作（公開と非公開）は、1つのクラスにしてよい。それぞれのクラスは、その操作で使うものだけを受け取る。

  理由：1つのクラスに複数の操作があると、名前から、どの操作があるのかが分からない。また、1つの操作だけが使うものと、ほかの操作が使うものが混ざる。

- **[要修正]** クラス名は、そのクラスが行う操作に合わせる（例：`CreateClosing`、`FinalizeClosing`、`PublishClosing`）。クラスがしていることの一部だけを表す名前を付けない。
- **[要修正]** サービスのクラスは、機能の名前空間（`App\Services\<機能>\`）に置く。画面を使う人で分けて置かない（`App\Services\Admin\` など）。使う人の名前の名前空間は、その人そのものを操作するサービス（管理者のアカウントの管理など）の置き場所である。

## トランザクション

トランザクションは、データの整合性を保つために使います。まとめてすべて反映するか、すべて反映しないかのどちらかにすべき書き込みの組を守るためです。

- **[厳守]** データの整合性のためのトランザクションは、まとめて成功または失敗すべき書き込みの組（たとえば、行を作り、その ID を参照する側の行に保存する）を範囲にする。そのトランザクションは、その書き込みを行うサービスの中に閉じ込める。コントローラー、コマンド、ジョブから呼ばれる場合も、ほかのサービスの中から呼ばれる場合も、サービス自身が `DB::transaction()` で張る。呼び出し側が張ることに頼らない。
  - ほかのトランザクションの中では、Laravel は `DB::transaction()` をセーブポイントとして実行する。同時実行のエラー以外の例外が起きると、セーブポイントまで戻して、例外を投げ直す。トランザクションの中では例外を捕まえない（下のルール）ので、その例外は最上位の `DB::transaction()` まで伝わり、すべてが巻き戻る。デッドロックやロック待ちのタイムアウトのような同時実行のエラーでも、Laravel は最上位まで例外を投げ、最上位のトランザクションが全体を巻き戻して、最上位だけが再試行する。そのため、サービス自身の書き込みは、最上位のトランザクションかどうかにかかわらず、すべて反映されるか、すべて反映されないかのどちらかになる。トランザクションの外にいる呼び出し側が例外を捕まえて処理を続けた場合は、呼んだサービスの書き込みだけが巻き戻る。
  - サービスがほかのサービスを呼ぶときは、それぞれのサービスが、自分の書き込みに必要なトランザクションを張る。つなぐ役のトランザクション（上の「読み込み・処理・保存」）は、自分がつなぐ書き込みのためのもので、呼び出すサービスのトランザクションの代わりにはならない。
- **[要修正]** トランザクションは `DB::transaction()` で張る。新しいコードでは、`DB::beginTransaction()`・`DB::commit()`・`DB::rollBack()` を手で書かない。トランザクションの開始と終わりが離れ、巻き戻すために `catch` が要るため。手で書いている既存のコードは、別の PR で、振る舞いを変えないリファクタリングとして直す。
- **[要修正]** `DB::transaction()` に渡すコールバックと、その中身として呼ぶメソッドの中では、例外を捕まえない（`catch` を書かない）。握りつぶすことも、投げ直すことも、別の例外に包んで投げることもしない。例外の扱いが必要なときは、トランザクションの外側で捕まえる。
  - 後片付けのための `try … finally`（`catch` のないもの）はよい。
  - 失敗した件を特定できるように、例外を投げる側が、必要な情報（ID など）を持った例外を投げる。
  - 一部の件の失敗を許して続けたい場合は、その件のトランザクションの外側で捕まえる。一意制約の違反のような想定内の失敗も、トランザクションの外で捕まえて、結果を値で返す（書き込む前に判定するだけでは、同時のリクエストで違反が起きうる）。`upsert()` は、既存の行を更新してよい場合にだけ使う。
  - 呼び出した別のサービスが、自分のトランザクションの外で、想定内の例外を捕まえて代わりの値を返すのは、このルールの対象ではない。ただし、その処理が自分の書き込みと一緒に成功すべきものなら、代わりの値を受け取った側は、それを失敗として扱い、例外を投げる（例外を投げるのは、捕まえることではないのでよい）。デッドロックやロック待ちのタイムアウトのような同時実行のエラーは、想定内の例外ではないので、代わりの値を返す対象ではない。
- **[要修正]** データの整合性以外の目的のトランザクションは、その目的を持つ呼び出し側で張り、呼ばれる側のサービスには入れない。呼び出し側は、コントローラーでも、ほかのサービスでもよい。たとえば、互いに独立した複数件の処理を、1件が失敗したときにまとめて巻き戻して、画面で結果を分かりやすくするかどうかは、複数件をまとめて呼び出す側（コントローラー、または複数件をまとめて扱うサービス）が決めて、そこでトランザクションを張る。1件を処理するサービスには入れない。呼び出し側でトランザクションを張る箇所には、理由をコメントに書く。
- デッドロックなど同時実行のエラーのときの再試行の回数（`DB::transaction($callback, $attempts)`）は、そのトランザクションが最上位のときにだけ使われる。ほかのトランザクションの中では、Laravel は再試行せずに外側へ例外を投げ、最上位のトランザクションだけが再試行する。再試行させたいときは、最上位のトランザクションに回数を付ける。
- DB の外の処理（メール送信、外部 API の呼び出しなど）とデータの整合性を、DB のトランザクションで保つかどうかは、ケースによる。適切に設計すること。たとえば、送ったメールは、その後にトランザクションが巻き戻っても取り消せない。トランザクションの中で外部を待つと、その間ロックを持ち続ける。トランザクションの中でキューに積んだジョブが一緒に巻き戻るかどうかは、キューのドライバーによって違う。

## 排他制御（ロック）

同時に実行されると困る処理にロックを使うときは、守る対象に合わせてロックを選びます。

| 守る対象 | 使うもの |
| --- | --- |
| すでにある行を読み、その内容で判断してから書く処理（状態を確かめてから、更新・削除する、など） | 行のロック（`SELECT ... FOR UPDATE`） |
| 行がまだない処理や、複数の行・テーブルにまたがるひとまとまりの処理を、同時に1つだけ実行したいとき | `Cache::lock()` |

- **[要修正]** ロックやトランザクション（制御）は、つなぐ役に置き、その中で行う判断や保存（中身）とメソッドを分ける（[ドメインロジック](../DOMAIN_LOGIC.md) の「3. 制御の仕組みと、処理の中身を分ける」）。ロックがあるかどうかより、この役割の分離が重要である。
- **[推奨]** ロックと、ロックした中で行う処理は、メソッドだけでなくクラスも分ける。ロックを取るクラスは、ロックを取って処理を呼ぶことだけをし、処理は、ロックをどう取ったかを知らない別のクラスにする。
- **[推奨]** 行の内容で判断してから書く処理は、トランザクションの中で、その行をロックして読み直してから判断する（ロックなしで読んだ値で判断すると、判断と書き込みの間に、ほかのトランザクションが割り込めるため）。
- **[要修正]** 競合によってデータの整合性が壊れてはならない処理かどうかは、機能の仕様で決める。仕様が求める場合は、行のロックや DB の制約（一意制約、条件付きの更新など）で守る。
- **[要修正]** 行のロックを取るときは、`lepusinc/laravel-foundation` の `Lepus\Laravel\Foundation\Database\LockForUpdate` を使う。`lockForUpdate()` を、サービスに直接書かない。このクラスは、トランザクションの開始とロックを同じ場所に書かせ、トランザクションの外で呼ぶと例外を投げる（このパッケージを使っていないプロジェクトは、対象外）。
- **[要修正]** 複数の行をロックするときは、どの処理でも同じ順番でロックする（デッドロックを防ぐため）。
- **[要修正]** `Cache::lock()` を、データの正しさの最後の守りにしない。有効時間が切れると外れ、トランザクションとも連動しないため。最後の守りは、DB の制約（一意制約など）や行のロックにして、`Cache::lock()` はその上に重ねる。
- **[要修正]** `Cache::lock()` は、次の形で使う。
  - ストアは、すべてのアプリサーバーで共有するものを使う（`file` ストアは、サーバーごとになる）。
  - 有効時間は、処理にかかる時間より十分長くする。
  - ロックは、トランザクションの外で取り、コミットの後に解放する。ロックを取る処理は、どのトランザクションにも入っていない場所（つなぐ役のいちばん外側）から呼ぶ。外側にトランザクションがある場所から呼ぶと、内側の `DB::transaction()` はコミットせず、外側のコミットより前にロックが外れる。外側にトランザクションが要る場合は、その外側の呼び出し元がロックを取る。
  - ロックを取れないときの動き（待つ時間、または、すぐに断る）を決めて、利用者に理由が伝わるようにする。
- **[要修正]** DB の名前付きロック（MySQL の `GET_LOCK` など）を、SQL で直接書かない。

```php
// ❌ 誤った実装：トランザクションのクロージャの中に、判断と保存を直接書いている。ロックなしで読んだ状態で判断している（判断の後に、ほかの処理が確定できる）
DB::transaction(function () use ($closing): void {
    $closing = Closing::query()->findOrFail($closing->id);
    if ($closing->isFinalized()) {
        throw new ClosingNotEditableException($closing);
    }
    $closing->rows()->delete();
});

// ✅ 正しい実装：制御（トランザクションとロック）と中身（deleteRows）を分け、行をロックして読み直してから判断する
DB::transaction($this->lockForUpdate->withModel($closing, function (Closing $locked): void {
    $this->deleteRows($locked); // ロックした行の canDelete() で確かめてから削除する
}));

// ✅ 正しい実装：行がまだない「作成」は、一意制約を最後の守りにして、処理全体を Cache::lock() で守る
// このメソッドは、どのトランザクションにも入っていない場所から呼ぶ（外側にトランザクションがあると、コミットの前にロックが外れる）
$lock = Cache::store('database')->lock('closing:create', 600);
if (! $lock->get()) {
    return CreateResult::inProgress(); // 待たずに断る
}
try {
    return DB::transaction(fn () => $this->createClosing($year)); // year には一意制約がある
} finally {
    $lock->release(); // コミットの後に解放する
}
```

## ログ

ログは、業務上の出来事（操作を断った、確定した、など）と、診断用のログ（外部 API の失敗の詳細、リトライ、バッチの進み具合など）に分けて扱う。例外のログは、[例外処理・ログ](./EXCEPTION_HANDLING.md) に従い、`Handler` で残す。

- **[厳守]** 「処理」のクラスでは、ログを書かない（副作用を持たせない）。
- **[要修正]** 業務上の出来事は、つなぐ役が `event()` で出し、イベントリスナーで記録する。イベントは、トランザクションの外（コミットした後、または巻き戻した後）で出す。トランザクションの中で出すと、巻き戻した処理が記録されたり、記録が抜けたりするため。
- **[厳守]** 診断用のログは、つなぐ役で書く。ログの書き方を、クラスごとに独自に作らない。
  - ロガーは、PSR-3 の `Psr\Log\LoggerInterface` として受け取る（コンストラクタで受け取るか、`LoggerAwareInterface` と `LoggerAwareTrait` で設定する）。プロジェクトに、ログ用の共通のインターフェースやトレイトがあれば、それを使う。
  - クラスごとに、ログ用の独自のメソッドやプロパティ（チャンネル名やメッセージの接頭辞など）、ロガーを包むクラスを作らない。受け取ったロガーをプロパティに持つことは構わない。`Log::` のファサードや `logger()` を直接呼ばない。

```php
// ❌ 誤った実装：業務上の出来事を、サービスから直接ログに書いている
Log::info('操作を拒否しました。', ['year' => $year, 'reason' => $reason]);
return new Rejection($reason);

// ✅ 正しい実装：つなぐ役がイベントを出し、ログはリスナーで記録する（トランザクションの外で出す）
event(new OperationRejected($year, $reason));
return new Rejection($reason);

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
- 診断用のログの書き方がクラスごとに違うと、ログの形がそろわず、出力先やテストの差し替えも、クラスごとに直すことになる。共通のインターフェースで受け取れば、テストではダミーのロガーを渡すだけで済む。
