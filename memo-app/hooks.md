Reactのカスタムフック（useMemos）を使ってバックエンドAPIと通信するメモアプリの仕組みの解説

### Reactの仕事
データの変化に合わせて画面を書き直すこと


### フック
Reactで画面を作るときに使う、あらかじめ用意された便利な道具セット
名前がuse〇〇から始まるのが特徴
- useState (状態管理)
画面上で変化するデータを記憶しておく「特別な箱」をつくる
→　・画面が再描画されてもデータを忘れず記憶しておく
　　・データが変わった瞬間にReactへ画面更新の合図を送る



> useStateの中身は「Reactが管理している記憶領域（裏側のメモリ）に保存される
    • 実際の動きのイメージ：
	1. const [text, setText] = useState(""); が実行されると、Reactが裏側の倉庫に「text 用の特別なロッカー」を1つ用意し、最初に ""（空文字）を入れます。
	2. ユーザーが画面で「あ」と入力して setText("あ") が呼ばれると、裏側のロッカーの中身が "あ" に書き換わります。
	3. コード上の useState("") という文字自体は書き換わりませんが、次に画面が更新されるとき、Reactは裏側のロッカーから最新の "あ" を取り出して text に渡してくれます。


> useStateはReact公式の関数であり、呼び出された瞬間に「1番目にデータ、2番目に更新用関数」をセットで「2つの要素が入った配列」として作って返してくれる仕様
	// useState([]) が返してくるもののイメージ
	[
  	　[],                      // 0番目：あなたが () の中で指定した初期値（空の配列）
  	　function() { /* 更新処理 */ } // 1番目：Reactが自動で用意してくれた更新用関数
	]


- useEffect(タイミング制御)
特定のタイミングで裏側の処理を動かすスイッチ
画面の表示とは直接関係ない裏方の作業をさせるときに用いる
ex. 
* 初回表示時のデータ所得
アプリを開いた瞬間に、データベースやAPIから「過去のメモ一覧」をとってくる
* ブラウザの機能を操作する
画面が開いたら自動で入力欄にカーソルを合わせる
ページの上部に表示されるブラウザのタブのタイトルを書き換える
* タイマーや監視のスタート
「1秒ごとに時計を進める」「画面のスクロール長を監視する」といった処理をスタートさせる

### カスタムフック
Reactの基本機能（useStateなど）を組み合わせて、自分で作った「オリジナルの便利機能セット」
プログラムが見やすく、管理しやすくなる
ex. UseMemos
- useState<Memo[]>([])
サーバーから取ってきた「メモの一覧データ」を記憶しておく箱。
- useState("")
ユーザーが画面の入力欄に打ち込んだ「入力中の文字」を記憶しておく箱。
- useEffect(...)
値が変更されたときに中の処理を行う。


### 型
「データの種類」のこと。
定めた型と異なるデータが入力された場合、コンピュータがプログラムを動かす前に警告してくれる為、バグを未然に防げる。
- string（文字列型）: "こんにちは" や "" など、テキストデータ。
- number（数値型）: 100 や 3.14 など、計算に使う数字
- boolean（真偽値型）: true（はい・正しい）か false（いいえ・間違い）の2択。完了フラグなどに用いる。
- 配列型（〇〇[]）: 同じ種類のデータをリスト（一覧）にまとめたもの。<Memo[]> は「Memo というデータが複数並んだリスト」という意味。
- オブジェクト型（自作の型）: 複数のデータをひとまとめにした「設計図」。

```
// 例：Memoというオリジナルの型（設計図）を作る
type Memo = {
  id: number;      // IDは数字
  title: string;   // タイトルは文字
  isDone: boolean; // 完了したかはtrue/false
};

```
> ()だと型も決まっていないこともある

#### 型注釈
変数や関数の後ろに : string のように書いて、手動で型を指定する
ex. const count: number = 10;

#### 型推論
わざわざ型を書かなくても、TypeScriptが初期値の見た目から自動で型を判断する
ex. useState("")
初期値に""(文字)が入っているので、string型だと判断してくれる
	"" や "こんにちは" →　string 型
	0 や 100 や 3.14　→　number 型
	true や false　→ boolean 型
	["りんご", "みかん"]　→ string[] 型
	{ id: 1, name: "田中" }→ { id: number; name: string } 型

#### ジェネリクス
<>を使って型を後から柔軟に決められる仕組み全体
ex. useState<Memo[]>
	<string>, <number>, <boolean> 
	<string[]>,<number[]>, <Memo[]>
	<User | null>, <string | null>,
	<"loading" | "success" | "error"> ←特定の文字しか入らないようにする
	<{ id: number; text: string }>
> 初期値が[]や`null`のときよく用いる

**ジェネリクスの例**
1. Promise<○○>（非同期処理の結果）
// 通信して、最終的に Memo の一覧（Memo[]）を返す関数
async function getMemos(): Promise<Memo[]> {
// ...
}

2. useState<○○>（Reactのデータ保存）
// 入力されたテキスト（string）を保存する箱
const [text, setText] = useState<string>("");

// メモの一覧（Memo[]）を保存する箱
const [memos, setMemos] = useState<Memo[]>([]);


3. イベント名<HTML要素名>（画面操作のイベント）
// フォームが送信されたとき
function handleSubmit(e: React.FormEvent<HTMLFormElement>) { ... }

// 入力欄の文字が変わったとき
function handleChange(e: React.ChangeEvent<HTMLInputElement>) { ... }


#### ユニオン型
「A　または B のどちらか」という複数の型を許可する書き方
ex. string | null（文字が入っているか空っぽ）


### 非同期処理(async / void)
時間がかかる作業を待っている間に他の作業を止めない仕組み

## 今回のコード
### import { useEffect, useState, type SubmitEvent } from "react";

#### 型説明
- **`SubmitEvent`**: 標準のフォーム送信イベント本体（`(e: SubmitEvent) => {}`）
- **`HTMLFormElement`**: 送信元の `<form>` 要素の型（`e.currentTarget as HTMLFormElement`）
- **`HTMLButtonElement`**: 押された送信ボタンの型（`e.submitter as HTMLButtonElement | null`）
- **`React.FormEvent<HTMLFormElement>`**: React の `onSubmit` 用のイベント型（※React 19+ は `React.SubmitEvent<HTMLFormElement>`）

### export function useMemos() {
`export`によって`useMemos`を他のファイルでも使えるように外へ公開することを許可している
> UIを作るファイル(App.tsx やMemoPage.tsx, TodoList.tsx)でimportして呼び出す
`function useMemos(){ ... }`
useMemos という名前のレシピを作ります詳しい手順は{}の中に書きます

### const [memos, setMemos] = useState<Memo[]>([]);
2つの変数memosとsetMemosを同時に宣言している
- memos: メモリ上に貼る配列データが保存されている場所を指す 
コード内でmemos →配列データが読みだされる
- setMemos: メモリ上にある「Reactが用意した関数」が保存されている場所を指す　
コード内 →処理プログラムが実行される

	`useState<Memo[]>([]);`
	Reactの標準機能 useState を実行するよ！最初は空っぽの配列 [] でスタートするけど、TypeScriptさん、ここには将来 Memo 型のデータが入るからそのつもりでチェックしてね！

> <Memo[]>([])より初期値空、Memo[]型指定がなされているがこれはすべてmemosに入る値に対するもの（setMemosは処理を行う関数のため）

`const`：中身をロックする箱　(⇔`let`)
Reactでは新しいデータを更新する際に配列は交換せず、setMemosを通じて中身のみ更新する仕様である。
配列を好感しないから今回はconst
✕✕✕✕ memos = "new data"✕✕✕✕
	「ロック付きの箱（const）を2つ用意するよ！
	1つ目の箱 memos には、最初は空っぽのリスト（[]）を入れておくね。
	中身を変えたいときは、= で直接いじるんじゃなくて、2つ目の箱に入っている専用リモコン setMemos を使ってね！」

`memos`には配列1個が対応しているから変数（中身は配列）


### const [text, setText] = useState("");
変数（データと関数）を文字型で宣言
> [text, setText]は配列を宣言しているのではなく、「1番目と2番目をそれぞれ別の変数として受け取るための記号」として使っているから注意

###   useEffect(() => {
    async function loadMemos() {
      // Memoの一覧を取得するリクエスト
    }
    void loadMemos();
  }, []);

`useEffect(() => {},[]);`
第1引数で、画面の描画が終わった後に実行したい関数を渡す。Reactの描写とは直接関係のない処理（副作用）を記述する。
第2引数でどの値が変わったら再実行するかを指定する。
[]は見張るものが何もないという意味で(中に変数が入っていないためずっと[]のまま変化しない)、アプリを開いた最初の一回だけ実行する（memosやtextの値の変化には反応しない）

`async`: 関数に「非同期処理ができる」という性質をつける。(定義するときのオプション) 時間がかかる処理を順番に待つための宣言。
`loadMemos()`: 定義した関数を実際に実行する命令
`void`:結果を受け取らないという指示。(処理を実行するときのオプション)

### async function addMemo(event: SubmitEvent<HTMLFormElement>) {
        // textを追加するリクエスト
        // Memoの一覧を取得するリクエスト
	}
　`addMemo`:　フォームが送信されたときに実行される関数名

event: SubmitEvent<HTMLFormElement>
`event`：引数（ユーザー指定）
`: SubmitEvent<>`：ジェネリック型
`<HTMLFormElement>`：型引数
SubmitEventという型の工場にHTMLFormElementという型引数を渡して完成品を作るイメージ

### async function removeMemo(id: number) {
        // Memoを削除するリクエスト
        // Memoの一覧を取得するリクエスト
}
id（数値）を引数として受け取り、そのIDのメモを削除して最新の一覧を取得する関数

オブジェクト型のidのみ指定
> この場合引数名がid

### return {
		memos,
		text,
		setText,
		addMemo,
		removeMemo,
	};

データを返すよう決定している。(処理関数は入らない)


### fetch
`fetch`: 書き方次第で「所得・作成・更新・削除」のすべてのHTMLメソッドをこなせる  

> 基本の3ステップ
  1. `await fetch(URL, オプション)でサーバーにリクエストを送る。
  2. `if(!response.ok)で通信が本当に成功したかチェックする。
  3. `await response.json()`でレスポンスから中身を取り出す
※ URLだけを書く ⇒ "GET"


> `fetch` の2つの特徴（注意点）
  1. データ取り出しは2段階（2回の `await`）
     * `fetch()` で届くのは「箱（Response）」の状態。
     * 中身を取り出すために `await response.json()` などが別途必要。
  2. 404や500エラーでも `catch` に行かない
     * ネットワーク自体が繋がっていれば「通信成功」とみなされる。
     * `if (!response.ok)` で手動チェックしてエラーを投げる（`throw`）必要がある。




### getの所得

```ts
async function loadMemos() {
    try {
        const response = await fetch("/api/memos");
        if (!response.ok) throw new Error("メモを読み込めませんでした");

        setMemos((await response.json()) as Memo[]);
    } catch (cause) {
        console.error(cause);
    }
}

void loadMemos();
```
APIからメモの一覧データを非同期で所得し、画面の状態に保存する処理

#### try ... catch
エラーが起きるかもしれない処理を安全に実行し、もしエラーが起きた時にプログラム全体が止まってしまうのを防ぐ仕組み
> tryがサーカスの綱渡りで、catchが下に張られた安全ネット
```ts
try {
  // 1. まずはここを実行してみる（綱渡り）
  // エラーが起きるかもしれない処理を書く
} catch (error) {
  // 2. もし try の中でエラーが起きたら、ここに飛んでくる（安全ネット）
  // エラーが起きたときの対処法を書く
}
```
#### const response = await fetch("/api/memos");

`await ○○`: ○○の処理が完了するまで、一時停止して待てという命令
> awaitを書かないと、データが届く前に次の行のプログラムが勝手に進んでエラーになってしまう

`fetch()`
```ts
// 今回の書き方
await fetch("/api/memos");
// 実際に裏側でやっていること（オプションを省略した形）
await fetch("/api/memos", {
  method: "GET" // ← これが自動で選ばれる！
});
```

`"/api/memos"`
URL。
```
URL
- 先頭が `/` (相対パス)　＝ 100 ％同じサーバー
- 先頭が `http://` または `https://` （絶対URL）＝ 外部のサーバー
```

#### if (!response.ok) throw new Error("メモを読み込めませんでした");
`response.ok` : HTTPステータスコード200~299
`!○○`: ○○でないとき
> JS/TS 意味を変える主な記号
* **`!`**（否定）: `true` と `false` を反転させる（例: `!isDone`）
* **`!!`**（二重否定）: 値を強制的に `true` か `false` に変換する（例: `!!text`）
* **`?.`**（オプショナルチェーン）: データが空（`null`等）でもエラーにせず安全に取り出す（例: `user?.name`）
* **`??`**（Null合体）: 左が空のときだけ右の初期値を使う（例: `title ?? "無題"`）
* **`...`**（スプレッド構文）: 配列やオブジェクトの中身を展開・コピーする（例: `[...memos, newMemo]`）
* **`変数!`**（TS限定・非null宣言）: 「絶対に空ではない」とTSに言い切る（例: `el!`）

`new`: 設計図から新しいデータを作る
※実は今回のErrorも最初からJavaScriptに用意されているクラス

`new Error("...")` : エラーオブジェクト（報告書）を作成する
> ** Errorオブジェクト **
* name: "Error"
* message :"..."(今回の場合「メモを読み込めませんでした」)
* stack: "at getMemos (App.tsx:15:23)..."　プログラムの何行目で起きたかの追跡記録

`throw ○○` : ○○（通常は new Error(...)）を外の階層（catch）に投げる命令。投げた瞬間、その後の処理は一切実行されずに強制中断される。


