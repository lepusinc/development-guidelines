# クラスの設計

このドキュメントでは、フレームワークに依存しない、クラス全般の設計に関するガイドラインを定めます。エンティティに固有のルールは、[ドメインモデル（エンティティ）](./DOMAIN_MODEL.md) にあります。

## 1. メソッドの戻り値

- **[要修正]** 自身のデータを更新するだけで、ほかに返す値がないメソッドは、自身を返す（PHP では、戻り値の型を `static` にして `return $this;` を返す）。エンティティの状態を変える専用のメソッドも含む。値を変えられないオブジェクト（値オブジェクトなど）は、自身を変えずに、新しいオブジェクトを返す。

  理由：Fluent interface にするため。呼び出し側で、メソッドをつなげて呼べるようにする。

```php
// 悪い例：何も返さないので、呼び出し側でつなげて呼べない
public function recalculate(): void
{
    $this->total = $this->items->sum('amount');
}

// 良い例：自身を返す
public function recalculate(): static
{
    $this->total = $this->items->sum('amount');

    return $this;
}

$closing->recalculate()->save();
```
