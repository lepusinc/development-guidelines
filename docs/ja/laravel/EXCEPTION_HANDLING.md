# 例外ハンドリング / ロギング

このドキュメントでは、Laravel アプリケーションにおける例外ハンドリングとロギングに関するガイドラインを定めます。

## 基本方針

- **[厳守]** 例外時のレスポンス・コマンドの出力制御・ロギングは `app/Exceptions/Handler.php` で一元管理する（HTTP は `render()`、コンソールは `renderForConsole()`、ロギングは `report()`）。アプリケーションコード内でこれらを目的とした例外キャッチを行わない。
- **[厳守]** アプリケーション層のコードで `Throwable` を catch しない。`Throwable` には `Error` クラス（`TypeError`・`ParseError`・`OutOfMemoryError` 等）が含まれ、これらはプログラミングミスや回復不能なランタイムエラーを示す。すべての `Throwable` のハンドリングはグローバル例外ハンドラ（`App\Exceptions\Handler`）に委ねて一元管理する。アプリケーション層の `try`/`catch` は `Exception` または具体的なサブクラスのみを対象とする。（Laravel が定義するシグネチャ `failed(Event $event, Throwable $exception)` のように `Throwable` を引数で受け取ることは catch ではないので問題ない）
- ただし、以下の目的での例外キャッチは許容する：
  - トランザクションのロールバック（`DB::beginTransaction()` を手で書く既存のコードに限る。新しいコードは `DB::transaction()` を使う。[サービス](./SERVICE.md) の「トランザクション」参照）
  - ファイルやリソースのクローズ
  - 想定された例外に対して `false` や代替値を返す（ビジネスロジック上の分岐）。ただし `DB::transaction()` のコールバックの中では行わない（[トランザクション](../TRANSACTION.md) の「3. 例外」参照）
  - ユーザー向けメッセージに載せ替えて throw し直す（詳細は「コントローラでの例外ハンドリングパターン」参照）
- **[厳守]** UX を変更する目的のためだけに例外をキャッチして握りつぶすことは絶対に許容しない。結果によってレスポンスを変える必要があるときは、結果を返り値で表現する（後述「パターン 2」参照）。
- **[厳守]** Handler で扱うのは汎用の例外だけにする。汎用の例外とは、フレームワークや HTTP の例外（404・419・401/403・422 など）と、アプリケーション全体で共通の例外（後述「パターン 1」のユーザー向け例外など）を指す。機能固有の例外のための分岐を Handler に書かない（`renderable()`・`$dontReport`・`render()` 内の `instanceof` 判定など）。

  理由: Handler はすべてのルートで共有される。1 つの機能のための分岐を書くと、その機能の知識が全体の共通部分に入り、コントローラを読む人から見えなくなる。コントローラに何の手がかりもないまま、レスポンスが変わる。

- **[厳守]** 機能の結果は次のように扱う。
  - 画面に示す必要がある想定内の結果（競合、前提条件を満たさない、など）：サービスが結果を値として返し、コントローラがその値で分岐する（後述「パターン 2」）。Handler に変換させるための例外を throw しない。
  - 想定外の例外：既定の扱い（500 レスポンスと `ERROR` ログ）に任せる。ステータスコードやログレベルを変えない。
- **[要修正]** サービスが投げる想定内の例外によって、コントローラの応答を変えるときは、例外を投げるクラスと、例外を捕まえて値に変えるクラスを分ける。
  - メインの処理のクラスは、想定内の失敗を例外で知らせ、自分では捕まえない。成功したときは、作ったもの（モデルなど）をそのまま返し、結果を表す型（`Result`、`Success` など）に包まない。包むのは、上位のクラスだけとする。
  - 上位のクラスが、例外を捕まえて、値に変えて返す。これは、上の「想定された例外に対して `false` や代替値を返す」に当たる。応答を決めるわけではないので、レスポンスの制御を目的とした例外キャッチにも、握りつぶしにも当たらない。
  - コントローラは、上位のクラスが返した値で分岐する（後述「パターン 2」）。

  どこでも捕まえず、既定の扱い（Handler の 500 レスポンス）に任せる例外は、このルールの対象ではない。サービスが、はじめから結果を値で返す場合も、対象ではない。

- **[推奨]** 機能固有の例外レスポンスが必要に見える場合は、責務境界や例外設計の見直しを検討する。多くの場合、その結果は返り値にすべき想定内の結果である。

## 例外クラスの設計

- **[厳守]** 例外によってログレベルを変える仕組みは、今はない。Handler がログに残す例外は、既定の `ERROR` のままにする（404 や 422 などフレームワークの例外は、Laravel が既定でログに残さない）。
- **[厳守]** 例外によってログレベルを変える必要が出たら、仕組みとして設計してから導入する。Handler の `$levels` などに、個別の例外を場当たり的に書かない。

  理由: Handler に個別に書くと、どの例外がどのレベルで残るかが、機能のコードから見えなくなる。気づくべき障害が、低いレベルのログに埋もれるおそれもある。

- **[推奨]** ドメイン固有のエラーにはカスタム例外クラスを作成し、例外の意味をクラス名で表現する（例：`PaymentFailedException`、`ResourceNotFoundException`）。ただし、Eloquent モデルには当てはめない。モデルでは、独自の例外を投げない（[ドメインモデル（エンティティ）](../DOMAIN_MODEL.md) 参照）。

## ログレベルの基準

ログを明示的に書くとき（イベントリスナーで記録する業務上の出来事や、つなぐ役で書く診断用のログ。[サービス](./SERVICE.md) の「ログ」参照）に、次のレベルを使う。

| レベル | 用途の目安 |
| --- | --- |
| `INFO` | バリデーションエラーなどユーザー起因の想定内エラー |
| `WARNING` | ビジネスルール違反、リトライ可能な外部サービスエラーなど |
| `ERROR` | システム障害、データ不整合など即時対応が必要なもの |
| `CRITICAL` | サービス継続不能レベルの障害 |

## レスポンス

- **[厳守]** 例外から HTTP レスポンスへの変換は `Handler` の `render()` または `renderable()` で一元管理する。対象は汎用の例外だけとする（「基本方針」参照）。機能固有の結果のレスポンスは、コントローラがサービスの返り値から作る（後述「パターン 2」）。
- **[厳守]** スタックトレースや内部情報を本番環境のレスポンスに含めない。
- **[要修正]** エラーレスポンスのフォーマット（構造・フィールド名）をアプリケーション全体で統一する。

## コントローラでの例外ハンドリングパターン

コントローラで例外を catch した後の処理として、以下の 2 パターンのみを許容する。

### パターン 1: ユーザー向けメッセージに載せ替えて throw し直す

低レベルの例外をユーザーに見せられるメッセージに差し替え、ユーザー向け例外として throw し直す。ユーザー向け例外のクラスはアプリケーション全体で 1 つを共通で使い、機能ごとに作らない。Handler が識別して、そのメッセージを含むユーザー向けエラーレスポンスを返す（具体的な HTTP ステータスコードやビューは Handler 側の責務）。元の例外は `previous` に渡してスタックトレースを保持する。

```php
// ✅ 許容：ユーザー向けメッセージに載せ替えて throw し直す
try {
    // ...
} catch (Exception $e) {
    throw new XxxException(__('messages.alerts.try_again_later'), previous: $e);
}

// ❌ 禁止：コントローラで例外をキャッチしてリダイレクトを制御する
try {
    // ...
} catch (Exception $e) {
    return redirect()->back()->with(['warning' => __('messages.alerts.try_again_later')]);
}
```

### パターン 2: サービス層が返り値で成否を表現し、コントローラが if 制御する

結果によってレスポンスを変える必要がある場合（別の画面へのリダイレクト、同じ画面でのエラーメッセージ、JSON のエラー本文など）は、例外ではなく返り値で成否を表現し、コントローラはその値で分岐する。返り値の具体的な形（Result オブジェクト・DTO・タプル・enum・`null` とオブジェクトの組み合わせ、など）は実装詳細であり、重要なのは成否を throw ではなく値として運ぶこと。サービスの中で例外を投げる場合も、上位のクラスが値に変えてから、コントローラに返す（「基本方針」参照）。

```php
// ✅ 許容：サービスが成否と理由を値で返し、コントローラが分岐
$result = $updateService->save($fund, $values);
if ($result->failed()) {
    return redirect()->route('admin.fund.other', $fund->id)
        ->with(['warning' => $this->updateFailureFormatter->format($result->reason())]);
}

// ✅ 許容：メインの処理が投げた例外を、上位のクラスが値に変えて返し、コントローラが分岐
// メインの処理：作ったものをそのまま返す。想定内の失敗は、例外で知らせる
public function execute(Input $input): Item
{
    if (!$input->isAcceptable()) {
        throw new ExpectedException(Reason::NotAcceptable);
    }

    return $this->createItem($input);
}

// 上位のクラス：結果を表す型に包むのは、ここだけ
public function execute(Input $input): Result
{
    try {
        $item = $this->mainService->execute($input);
    } catch (ExpectedException $e) {
        return Result::failure($e->reason());
    }

    return Result::success($item);
}

// コントローラ
$result = $this->upperService->execute($input);
if ($result->failed()) {
    // $result->reason() で応答を変える
}

// ❌ 禁止：コントローラで例外をキャッチしてリダイレクト先を制御する
try {
    $updateService->save($fund, $values);
} catch (Exception $e) {
    return redirect()->route('admin.fund.other', $fund->id)
        ->with(['warning' => __('messages.alerts.try_again_later')]);
}
```

## イベントリスナーの例外ハンドリング

Laravel 公式ドキュメントが明示的に規定しているのは `ShouldQueue` リスナーの `failed()` パターンのみ。それ以外は本プロジェクトが採用する設計原則として、「`event()` の呼び出し元は、リスナーが同期実行かキュー実行かを意識しない」を置く。同期／非同期はリスナー側の実装詳細であり、後から `ShouldQueue` を付ける／外すといった変更も起こり得る。したがってリスナーの失敗の扱いはリスナー側に閉じる。

- **[厳守]** `ShouldQueue` リスナーは `handle()` から例外を外に伝播させる。失敗時の後処理は `InteractsWithQueue` トレイトを use したうえで `failed(Event $event, Throwable $exception)` メソッドに書く。

  理由: Laravel のキューリトライ機構（`$tries`・`backoff`・`retryUntil`）とリトライ使い果たし時の `failed()` 呼び出しは、例外が `handle()` から伝播することで初めて機能する。`handle()` を try/catch で握りつぶすとこれらがまとめて効かなくなる。参考: [Laravel Events — Handling Failed Jobs](https://laravel.com/docs/12.x/events#handling-failed-jobs)

- **[推奨]** 呼び出し元は `event()` を try/catch で囲まない。失敗処理はリスナー側に閉じる。

  理由: 呼び出し元に例外が伝播するのは同期リスナーの場合だけで、try/catch は全リスナーが同期実行の間しか機能しない。いずれかのリスナーに `implements ShouldQueue` が付いた瞬間、catch 節は無音で効かなくなる。この try/catch はリスナーの実行モード（同期／キュー）という実装詳細に呼び出し元が結合することを意味する。Laravel 公式には明文規定がなく、本プロジェクトの設計原則。

- **[要修正]** 操作と成否をそろえる記録（操作ログ、監査ログなど。[サービス](./SERVICE.md) の「ログ」）を書くリスナーは、同期でもキューでも、同じ書き方のまま動くようにする。同期とキューの切り替えは、`ShouldQueue` を付けるか外すかだけで済むようにする。
  - `handle()` で catch しない。同期なら、例外で操作のトランザクションごと巻き戻し、キューなら、上の [厳守] のとおりリトライする。
  - 同じ記録を何度書いても、1件になるようにする（キューのリトライで重なるため）。
  - `InteractsWithQueue` を use し、`failed()` で、書けなかったことを知らせる（キューでリトライを使い切ったときに呼ばれる。イベントのモデルが削除されていたときなど、イベントを復元できずに失敗したジョブでは呼ばれない。Laravel の [Ignoring Missing Models](https://laravel.com/docs/12.x/queues#ignoring-missing-models) と [Failed Job Events](https://laravel.com/docs/12.x/queues#failed-job-events) を参照）。
  - どちらで動かすかは、[サービス](./SERVICE.md) の「ログ」に従い、キューのときのそのほかの要件は、[ドメインロジック](../DOMAIN_LOGIC.md) の処理の整合性に従う。
  - キューで動かすときに要るもの（失敗したジョブの通知など）は、汎用のルールと仕組みとして用意してから切り替える。リスナーの書き方は、そのとき変えずに済むようにしておく。

  理由: 同期で catch すると、記録がないまま操作だけが確定し、キューで catch すると、リトライされずに記録が欠ける。どちらでも同じ書き方で正しく動くようにしておけば、記録の保存先や負荷に合わせて同期とキューを切り替えても、リスナーを書き直さずに済む。成否をそろえるかどうかはリスナーの実装詳細ではなく機能の仕様なので、呼び出し元に記録の処理を書かず、リスナーに置く。

- **[推奨]** それ以外の同期リスナーで、失敗がメインフローを壊してはならない場合（例: 閲覧数の更新）は、`handle()` 内で catch して `report()` する。リスナーの結果（作ったデータや、決めた値）をメインフローが使うなら、そのロジックは呼び出し元または専用サービスに移す。

  理由: Laravel は同期リスナーの例外処理について特定のパターンを規定しておらず、設計判断となる。リスナーは疎結合な副作用を載せる仕組みであり、メインフローが結果を使うロジックを置くと結合度が上がる。

```php
// ✅ 正しい実装：操作と成否をそろえる記録のリスナー — 同期でもキューでも、このまま動く
class RecordOperationLogListener // キューで動かすときは、implements ShouldQueue を付けるだけ
{
    use InteractsWithQueue;

    public function handle(OperationEvent $event): void
    {
        // catch しない：同期なら操作のトランザクションごと巻き戻し、キューならリトライする
        $this->operationLog->record($event); // 同じ出来事を何度書いても、1件になる
    }

    public function failed(OperationEvent $event, Throwable $exception): void
    {
        // キューでリトライを使い切ったら、書けなかったことをログに書く。担当者に知らせるのは、プロジェクトのエラーログの監視
        // 共通の例外で包む：Handler がログに書かない例外がある（ModelNotFoundException など）
        report(new OperationLogFailedException($event, previous: $exception));
    }
}

// ✅ 正しい実装：同期の副作用リスナー — handle() 内で catch してメインフローを守る
class IncrementViewCountListener
{
    public function handle(DocumentViewed $event): void
    {
        try {
            $this->viewCounter->increment(...);
        } catch (Exception $e) {
            report($e);
        }
    }
}

// ✅ 正しい実装：キュー済みリスナー — 例外を伝播させ、failed() で後処理する
class SendNotificationListener implements ShouldQueue
{
    use InteractsWithQueue;

    public function handle(FundUpdated $event): void
    {
        // try/catch しない — キューがリトライできるよう例外を伝播させる
        $this->notifier->send(...);
    }

    public function failed(FundUpdated $event, Throwable $exception): void
    {
        report($exception);
    }
}

// ❌ 禁止：キュー済みリスナーの handle() を try/catch で握りつぶす
class SendNotificationListener implements ShouldQueue
{
    public function handle(FundUpdated $event): void
    {
        try {
            $this->notifier->send(...);
        } catch (Throwable $e) {
            report($e); // キューがリトライできず、failed() も呼ばれない
        }
    }
}

// ❌ 非推奨：呼び出し元が event() を try/catch で囲む
// リスナーが同期実行のうちしか機能しない。後からリスナーに `implements ShouldQueue`
// を付けた瞬間、この catch は無音で呼ばれなくなる。呼び出し元がリスナーの実装詳細に結合する。
try {
    event(new UpdateFundEvent(...));
} catch (Throwable $e) {
    report($e);
}
```
