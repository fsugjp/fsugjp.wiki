# これはなに

* C# コードを読んで F# コードに置き換えるためのチートシート
* チートシートなので詳しく知るにはちゃんとした解説を別に読んでほしい
* このとおりに置き換えても "F# らしい" コードになるとは限らない

## なら "F# らしい" コードはどうやったら書けるようになるのさ

→ [[F# らしいコードを書けるようになるためには]]

# 基本

## リテラル・識別子

リテラルは基本的に C# と同じで，それらに加えて文字列リテラルに以下の形式が追加されている．

```fsharp
// トリプルクォート
// @".." 形式との違いは，" を一個だけ入力することで
// " という文字を書ける．XML とかに便利
let str1 = """<book title="Paradise Lost">
  <author>Milton, John</author>
</book>"""

// suffix `B` をつけると string 型ではなくバイト列にできる
let strBytes : byte[] = "foobar"B
"""
```

識別子も C# と同様なのに加えて，シングルクォート記号 `'` を使える．

```fsharp
let a' = f a
```

予約語を識別子として使うには，C# では `@return` と書くところを F# では ``` ``return`` ``` と書く．ダブルバッククォートは予約語以外にも，スペース記号を含む文章とかも識別子にする能力がある（[[テストを書く]]時によく使われる）．

```fsharp
let ``return`` = 42

let ``return must be positive``() =
  assert (``return`` > 0)
```

## 宣言周り

|文法|C# での書き方|F# での書き方|
|---|---|---|
| 変数宣言 | `int x;` | F# にはない (注1) |
| 変数宣言+初期化 | `int x = 0;` | `let x : int = 0` |
| 型推論付き変数宣言 | `var x = 0;` | `let x = 0 ` |
| 複数宣言 | `var a = 1, b = 2;` | `let a, b = 1, 2` (注2) |
| 再代入 | `x = 0;` | F# にはない．後述 |
| 定数宣言 | `const int x = 42;` | `let [<Literal>] x = 42` |
| using 文 | `using (var x = new FileStream(..)) { ... }` | `use x = new FileStream(..) in ...` |
| 同上・変数束縛なし | `using (new Window(..)) { ... }` | `use _ = new Window(..) in ...` |


**(注1):** どうしても必要な場合は `let mutable x = Unchecked.defaultof<int>`．型名は `Unchecked.defaultof` の型パラメータとして渡す．

**(注2):** F# は C# と違って，複数宣言でそれぞれの型が違ってもいい．なぜならば，これは実際はタプル（複数の値の組）を作ってその場で分解する構文だからである．

注意: F# における変数宣言 `let x = t in ..` は C# で言うところの `var x = t; { .. }` のように，後ろの文をすべて一段深いスコープに入れる．すなわち，

```fsharp
let f () =
  let x = 1 in
  let y = 2 in
  let z = 3 in
  x + y + z
```

は

```csharp
public static int F()
{
    var x = 1;
    {
        var y = 2;
        {
            var z = 3;
            {
                return x + y + z;
            }
        }
    }
}
```

と同じような意味．C# における using ステートメントと同じ構造をしていると思えばよい．`use x = t in ..` も同じ理屈であり，スコープを抜けたタイミングで dispose される．

`let` や `use` の `in` は改行がある時省略可能（[[軽量構文|軽量構文のインデントがよくわからない時]]）．

## 変数に再代入したい場合

詳しくは [[変更可能な値・データ]] へ．

**Option 1:** 抽象化されたポインタ `ref` を使う

```fsharp
// 変数宣言．型自体に `ref` が付くのに注意．
let xr = ref 0
// val xr : int ref = {contents = 0;}

// 再代入
xr := 42
// val it : unit = ()

// 値の取り出し． `!` 演算子を使って取り出す必要がある．
printfn "%i" !xr
// 42
// val it : unit = ()
```

**Option 2:** 再代入可能な変数 `let mutable` を使う

```fsharp
// 変数宣言．型は `int` のままなのに注意．
let mutable x = 0
// val mutable x : int = 0

// 再代入．`ref` とは使う演算子が違う．
x <- 42
// val it : unit = ()

// 値の取り出し．普通の変数と同じ．
printfn "%i" x
// 42
// val it : unit = ()
```

## 演算子

全然違って戸惑いそうなものだけ

|分類|C#|F#|
|---|---|---|
|等値判定| `a == b`,`a != b` | `a = b`, `a <> b` |
|数値型のキャスト| `(float)42` | `float 42` **(ただの関数)** |
| スーパークラス/インターフェースへの変換(アップキャスト) | `(IEnumerable<int>)xs` | `xs :> seq<int>` |
| サブクラス/インターフェースの実装への変換(ダウンキャスト) | `(SomeClass)x` | `x :?> SomeClass` |
| bool の否定 | `!flag` | `not flag` **(ただの関数)** |
| ビット演算 | `&`,　`^`, `~`, `>>`, `<<` | `&&&`, `^^^`, `~~~`, `>>>`, `<<<` |
| 三項演算子 | `a ? b : c` | ない．if が式なのでいらない |

F# は自前で演算子定義し放題なのでバンバン作って使うとよい：

```fsharp
// C# でいう ?? 演算子のような雰囲気で使う
let ( ?| ) xopt y = defaultArg xopt y

let a = Some 42 ?| 0   // 42
let b = None    ?| 0   //  0
```

ただし使える記号に制限があり，記号によって結合や優先度が変わる．詳しくは [[演算子のオーバーロードとインデクサ/スライス]] へ．

# プログラムの構造

## コメント

* ふつうの行末までのコメントは C# と同じく `//`
* 範囲コメントは `(* ... *)` で書く

## Main 関数

[[評価順序とエントリーポイント]] も参照．

```csharp
// C#
class Program
{
    static void Main(string[] args)
    {
        ...
    }
}
```

```fsharp
// F# では関数をクラスの中に入れない．
[<EntryPoint>]
let main argv =
  ..
```

## アクセス修飾

[[アクセス制御 (.fsi)]] も参照．

C# は `public` を付けないと他の場所から使えないが F# はすべてのものはデフォルトで `public` である．逆に F# では明示的に `private` を付けなければ `private` にならない．

```fsharp
// public
let x = 42

// internal
let internal y = 42

// private
let private z = 42

// mutable とアクセス修飾子を一緒に使う時
let mutable private z2 = 42
```

ただし，ネストされた let 束縛は外側からは見えない．見えるようにする方法もない．

```fsharp
let x =
  let a = 21
  a + a

printfn "%i" x // OK
printfn "%i" a // エラー！
```

## 名前空間，静的クラス/モジュール

詳しくは [[モジュール]] や [[名前空間]] へ．

|すること|C# での書き方|F# での書き方|
|---|---|---|
| 名前空間を開く | `using System;` | `open System` |
| 静的クラスを開く | `using static System.Math;` | **できない(対応予定)** (注) |
| モジュールを開く | C# にはない | `open Foo.Bar` |
| 名前空間のエイリアスを作る | `using S = System;` | **できない** |
| 静的クラスのエイリアスを作る | `using SM = System.Math;` | `type SM = System.Math` (注) |
| モジュールのエイリアスを作る | C# にはない | `module FB = Foo.Bar` |

**注:** 静的クラスは F# では普通のクラスの一種として扱われ，モジュールとは同一視されない！ただし[対応予定](https://github.com/fsharp/fslang-design/blob/master/preview/FS-1068-open-static-classes.md)で[F# 4.7](https://devblogs.microsoft.com/dotnet/announcing-f-4-7/)でプレビュー版が使える．

```csharp
// C#
namespace Foo
{
    internal static class Bar
    {
        static int X = 4;
    }
    namespace Nested
    {
        class SomeClass { ... }
    }
}
```

```fsharp
// F#
// 別の namespace 宣言にぶつかるまで，全てを指定した名前空間に入れる
namespace Foo

// アクセス修飾のルールは let と同じ
module internal Bar =
  // モジュール内の let は static
  let X = 4

// namespace をネストして書くことはできない
namespace Foo.Nested
// ここから下は Foo.Nested の中に入る

type SomeType = ...
```

## メソッド/関数

F# では変数と関数の区別が基本的にはない．

```csharp
// C#
static class MyMath
{
    public static readonly double PI = 3.14;
    public static int Add (int a, int b) { return a + b; }
}
```

```fsharp
module MyMath
  let PI = 3.14
  let add a b = a + b // カリー化引数
  let add2 (a, b) = a + b // タプル引数
```

F# のタプル引数は複数の引数を取っているわけではなく，（複数の値が入った）タプルを1つ取っているという扱い．

クラスのメンバメソッドについては後述．

## 制御構文

### if 文（式）

```csharp
// C#
if (i == 3) { ... } else { ... }

int x;
if (i > 0) { x = 42; } else { x = 0; }
```

```fsharp
// F# の比較演算子は `==` ではなく `=`
if i = 3 then ... else ...

// F# の if は式なので，直接値を返せる．
let x =
  if i > 0 then 42 else 0
```

### for 文，foreach 文

```csharp
for (int i = 0; i < 10; i++) { ... }

foreach (var x in xs) { ... }
```

```fsharp
for i = 0 to 9 do ...

for x in xs do ...
```

### while 文

```csharp
while (condition) { ... }
```

```fsharp
while condition do
  ...
```

### switch 文

F# にはない．[[パターンマッチ]] のほうが高性能なのでそれで書く

### goto, break, continue

そんなものはない ないので `while true do ...` みたいなのは使わない

### 例外の定義・発生・処理

```csharp
// C#

public class BarException : Exception
{
    public BarException(string msg) { ... }
    ...
}

throw new BarException("error!");

try { ... }
catch (FooException ex) { ... }
catch (BarException ex) { ... }
catch { .. }

try { ... }
finally { ... }

try { ... }
catch { ... }
finally { ... }
```

```fsharp
// F#

// 新しい例外の定義は専用構文で，バリアントと同様の形
// 伝統的に名前に Exception は付けないことが多い
exception BarError of string

// 例外発生はただの関数で，戻り値は任意の型にできる
let x : int = raise (BarError "error!")

// 例外処理はパターンマッチの形になる
try
  ...
with
  // C# で定義された例外は型チェック構文を使う
  | :? FooException as ex -> ...
  // F# で定義された例外は楽にハンドルできる
  | BarError msg -> ...
  | _ -> ...

try
  ...
finally
  ...

// F# では try .. with と try .. finally を同時には使えないので，ネストする必要がある
try
  try
    ...
  with
    ...
finally
  ...
```

# 型周り

## 基本型

以下を除いて同じ

|型|C#|F#|
|---|---|---|
|値なし|`void`|`unit`|
|単精度浮動小数点|`float`|`float32` or `single`|
|倍精度浮動小数点|`double`|`float` or `double`|
|16bit整数|`short`, `ushort`|`int16`, `uint16`|
|符号なし32bit整数|`uint`|`uint32`|
|64bit整数|`long`,`ulong`|`int64`, `uint64`|
|ネイティブポインタ|`IntPtr`, `UIntPtr`|`nativeint`, `unativeint`|

## 標準ライブラリの型のエイリアス

|C#|F#|
|---|---|
|`System.Collections.Generic.IEnumerable<T>`|`'T seq`|

## 配列の初期化・アクセス・代入

### 初期化

一次元配列は `let xs = [| 1; 2; 3 |]` で初期化できる．

ジャグ配列は `[| .. |]` を入れ子にするだけ:

```fsharp
let xss : int[][] = [| [| 1; 2 |]; [| 3; 4; 5 |] |]
```

2次元配列は `array2D` 関数を使ってジャグ配列から作る．ただし，多次元配列は根本的に F# のスタイルと相性が悪く，また3次元配列以上へのサポートが薄いので，基本的にジャグ配列を用いたほうがいい．

```fsharp
let xss : int[,] = array2D [| [| 1; 2 |]; [| 3; 4; 5 |] |]
```

### アクセス

`xs.[index]` のようにアクセスする（ドットが必要なのに注意！）

また，`xs.[0..2]` と書くと 0番目〜2番目 の要素が入った長さ3の新しい配列を作れる(array slicing)．

なお，ジャグ配列は `xs.[i].[j]` で2次元配列は `xs.[i, j]`，

### 代入

`let mutable` と同じ演算子 `<-` を使う．

```fsharp
// 1次元配列
xs.[0] <- 42

// ジャグ配列
ys.[0].[0] <- 42

// 2次元配列
zs.[0,0] <- 42
```

# クラスベース OOP 関連の機能

## クラスオブジェクトの初期化

```csharp
// C#

public class Foo
{
    public int A { get; set; }
    public int B { get; set; }
    public int C { get; set; }
    
    public Foo(int a) { A = a; }
}

// コンストラクタに続けて，{ .. } で
// 初期化したいプロパティを並べる
var foo = new Foo(0) { B = 42; C = 128 };
```

```fsharp
// F#

type Foo(a: int) =
  member val A = a with get, set
  member val B = 0 with get, set
  member val C = 0 with get, set

// コンストラクタの本来の引数に続けて，
// 初期化したいプロパティを name = value で並べる
let foo = new Foo(0, B = 42, C = 128)

// こうでもいいんだけど圧倒的にだるい
// これも配列同様 let mutable と同じ演算子 `<-` を使う
let foo' = new Foo(0)
foo'.B <- 42
foo'.C <- 128
```
## クラスの作成・メンバの定義

上にもちょろっと登場したが，実は F# での[[クラス]]の定義は大変ややこしい (参考: http://bleis-tift.hatenablog.com/entry/fsadvent2015)

ここでは本来もっと短く書けるようなケースでも，脳死で翻訳できることを重視して冗長な書き方を選んでいる．

### コンストラクタ

TODO: ややこ死

### フィールド，プロパティ

`val` でフィールド，`member / member val` でプロパティを作る

```csharp
// C#

private string _firstName;
private string _lastName;
public string Name => $"{_firstName} {_lastName}";

private double _seconds = 0;
public double Hours
{
    get { return _seconds / 3600; }
    set { 
       if (value < 0 || value > 24)
          throw new ArgumentOutOfRangeException("value must be between 0 and 24.");

       _seconds = value * 3600; 
    }
}

public string Address { get; set; }
public string Country { get; set; } = "Japan";  
```

```fsharp
// F#

[<DefaultValue>] val mutable private _firstName: string
[<DefaultValue>] val mutable private _lastName: string
member this.Name = sprintf "%s %s" this._firstName this._lastName

// デフォルト値があるフィールドは書くのが大変だるい．よほどの理由がなければプロパティで代用するべし
member val private _seconds = 0.0 with get, set
member this.Hours
  with get () = this._seconds / 3600.0
  and  set value =
    if value < 0.0 || value > 24.0 then
      ArgumentOutOfRangeException("..") |> raise
    else
      this._seconds <- value * 3600.0

// プロパティでは明示的にデフォルト値を割り当てる必要がある([<DefaultValue>] は使えない)
member val Address : string = Unchecked.defaultof<_> with get, set

member val Country = "Japan" with get, set
```

なお，`member val` はプロパティではあるが primary constructor(上述) がないと使えないので注意．これは値が primary constructor での初期化時に一回のみ作られるようになっているため．

一方，`member` で定義したプロパティは `get` と同じ扱いになり毎回値が作られる．つまり

```fsharp
member this.Foo = ref 42 // ダメ
```

は**毎回違う reference cell を返し，意図したように動かない**ので注意！

### メソッド・インデクサ

```csharp
// C#

private int _value = 0;

public void Add(int x) { _value += x: }
```

```fsharp
// F#

member val private _value : int = 0 with get,set

member this.Add(x) = this._value <- this._value + 1
```

### 継承

TODO: コンストラクタによって違う base constructor を呼ぶのがめんどい

## 抽象クラス・仮想メンバの定義・継承

```csharp
// C#

public abstract class A
{
    public abstract void DoWork(int i);
}

public class B : A
{
    public override void DoWork(int i)
    {
        Console.WriteLine(i);
    }
}

public class C
{
    public virtual void DoWork2(int i)
    {
        Console.WriteLine($"{i}!");
    }
}
```

```fsharp
// abstract member しかないと自動的に interface になってしまうので，[<AbstractClass>] 属性を付ける．
// 通常の member などがある場合は不要．
[<AbstractClass>]
type A =
  abstract member DoWork: i:int -> unit

type B() =
  inherit A()
  override this.DoWork (i: int) = printfn "%i" i

type C() =
  abstract member DoWork2: i:int -> unit
  default this.DoWork2 (i: int) = printfn "%i!" i
```

**C# の `abstract override` は F# では書けない** ([[C# と非互換の機能]])．

## インターフェースの定義・実装・利用

```csharp
// C#

interface IMyEquatable<T>
{
    bool MyEquals(T other);
}

public class Car : IMyEquatable<Car>
{
    public string Make {get; set;}
    public string Model { get; set; }
    public string Year { get; set; }

    public bool MyEquals(Car car)
    {
        return this.Make == car.Make &&
               this.Model == car.Model &&
               this.Year == car.Year;
    }
}

// 使う
new Car().MyEquals(..);
```

```fsharp
// F#

// abstract member しかないと自動的に interface になる．
// 一方それ以外があると abstract class になってしまうので，
// それをエラーにしたい場合は [<Interface>] 属性を付ける．
type IMyEquatable<'T> =
  abstract member MyEquals: other:'T -> bool

type Car() =
  member val Make: string = Unchecked.defaultof<_> with get, set
  member val Model: string = Unchecked.defaultof<_> with get, set
  member val Year: string = Unchecked.defaultof<_> with get, set
  
  interface IMyEquatable<Car> with
    member this.MyEquals(other) =
      this.Make = other.Make && this.Model = other.Model && this.Year = other.Year

// 使うときにはインターフェースへのダウンキャストが必須
(Car() :> IMyEquatable<_>).MyEquals(..)
```

F# ではインターフェースごとに明示的にメンバの実装をするため，同じ名前のメソッドがあっても特別な注意は必要ない．一方，C# と違って F# では**同じジェネリックインターフェースを異なる型で具体化して複数実装することができない** ([[C# と非互換の機能]])．