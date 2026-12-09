---
title: "ゲームでQuintを試す"
emoji: "🦪" 
type: "tech" 
topics: ["quint", "godot"] 
published: false
---

この記事は[Anthrotech Advent Calendar 2026](https://adventar.org/calendars/13298)の9日目の記事です。

皆さんバイブコーディングしてますか？てかもう当たり前すぎてバイブコーディングって言い方も古いかもしれません。

僕もゲーム開発でガンガン使っていますが、最近は実装をAIにやらせたうえで、検証の部分に力を入れてる人をちょくちょく見かけます。その中で気になったのが、形式手法で使うTLA+という言語です。システムで起こり得る動きと守りたいルールを書くと、ルールを破る動きがあるかを機械で調べられます。ゲーム開発にも使えそうだと感じました。

そこで今回は、僕が以前作ったゲームでこの検査を試してみました。モデルを書くのに使ったのは、TLA+と同じ考え方に基づき、TypeScriptに似た文法で書けるQuintです。

最初のモデルは検査に通りました。でも、見たかった「ゲームが時間切れになったあとに交換タイマーが切れる」という順序が抜けていました。今回は、その抜けにどう気づいたかを書きます。

## 作ったゲームについて

「ドパ・牡蠣」は60秒でできるだけ多くの牡蠣を剥き、狼のぐるくんに食べさせるゲームです。SkyrimやFalloutの鍵開けミニゲームに近い操作で、ナイフを動かしながら殻が開く位置を探します。

![ドパ・牡蠣のプレイ画面。左に牡蠣とナイフ、右に狼のぐるくん、上部に残り時間のゲージがある](/images/game-quint-learning/gameplay.png)

<https://bun-agais.itch.io/dopa-gaki>

## 何を検査するか

ナイフには耐久値があり、殻が開かない角度で無理に押し続けると折れます。交換を待つ間は牡蠣を剥けませんが、ゲームの残り時間は減っていきます。そこで、交換待ちの間に時間切れになったら、そのあとで交換タイマーが切れても操作できないままかを確かめます。

まずは状態遷移を図で整理してみます。

```mermaid
graph TB
    Ready["時間切れ前：操作可能"]
    Broken["時間切れ前：ナイフ破損・交換待ち"]
    EndPending["時間切れ後：操作無効・交換待ち"]
    Ended["時間切れ後：操作無効・交換待ちなし"]
    Ready -->|ナイフが折れる| Broken
    Broken -->|交換タイマーが切れる| Ready
    Ready -->|時間切れになる| Ended
    Broken -->|時間切れになる| EndPending
    EndPending -->|交換タイマーが切れる| Ended
```

時間切れが先に来た場合は、図の「時間切れ後：操作無効・交換待ち」を通ります。そこから交換タイマーが切れても、変わるのは交換待ちの有無だけです。この動きをQuintで書いてみます。

## Godotの交換処理

実際にGodotの実装を見てみます。ナイフが折れたときに呼ばれる `_play_knife_break_feedback()` の一部です。`await` の行で、交換タイマーが切れるまで待ちます。

```gdscript
  await get_tree().create_timer(knife_replace_seconds).timeout

  if _opening.replace_knife():
      stage_3d.replace_knife()
  _apply_visuals()
```

この処理が待っている間も、ゲームの制限時間は進みます。先に時間切れになると、ゲーム側は `set_input_enabled(false)` を呼び、操作状態を `DISABLED` にします。

交換タイマーが切れると、処理は `await` の次の行から再開します。`replace_knife()` を呼ぶと、その時点の状態に応じてナイフを交換します。

```gdscript
  func replace_knife() -> bool:
      if state != State.KNIFE_BROKEN:
          return false
      knife.replace()
      state = State.READY
      return true
```

時間切れで `DISABLED` になったあとに `replace_knife()` が呼ばれると、`false` を返します。この場合、ナイフは交換されず、操作状態も `READY` に戻りません。

## Quintのセットアップ

手元で試すにはNode.jsとnpmを使います。モデルを置く作業フォルダーを作り、その中でQuint 0.33.1をインストールします。

```powershell
npm init -y
npm install --save-dev --save-exact @informalsystems/quint@0.33.1
```

## 状態変数と初期化

ここからは、Godotの実装で見た動きをQuintで表します。残り秒数やナイフの耐久値、描画は省き、図の箱に書いた情報を3つの変数で表します。

* `timedOut` は、ゲームの制限時間が切れたかどうかを表します。
* `shuckingState` は牡蠣剥きの操作状態を表します。操作可能、ナイフ破損で操作停止、時間切れで操作無効の3つです。
* `replacementPending` は交換タイマーを待っているかどうかを表します。

```quint
type ShuckingState = Ready | KnifeBroken | Disabled

var timedOut: bool
var shuckingState: ShuckingState
var replacementPending: bool

action init = all {
  timedOut' = false,
  shuckingState' = Ready,
  replacementPending' = false,
}
```

`var` で変数を宣言し、`action` で状態に対する操作を宣言します。`action init` は初期状態を表します。変数名の末尾の `'` は、「その操作が行われた後の値」を表します。`all { ... }` は中の条件が全部成り立つという意味です。

## 状態遷移と不変条件

このあと `quint run` でモデルを動かすと、Quintはまず `init` で初期状態を作り、次の状態に進むたびに `step` を実行します。

`step` では今の状態から次に何が起こり得るかを定義します。このモデルでは、ナイフが折れるなどのイベント1回が1ステップにあたります。`any` に並べた処理のうち、その時点で条件を満たすものが次の候補です。

**不変条件**はゲーム開始からたどり着けるどの状態でも成り立ってほしいルールです。ここでは「`timedOut` が `true` なら、`shuckingState` は `Disabled`」を `noInputAfterTimeUp` として定義します。つまり「時間切れのあとは牡蠣を剥く操作ができない」というルールです。

```quint
action step = any {
  breakKnife,
  replaceKnife,
  end,
}

val noInputAfterTimeUp =
  timedOut implies (shuckingState == Disabled)
```

`val` は式に名前を付けるために使います。`noInputAfterTimeUp` は、その状態の `timedOut` と `shuckingState` の値から `true` か `false` が決まる式です。後で実行するコマンドで `--invariant=noInputAfterTimeUp` を指定すると、Quintは調べた状態ごとにこの式が `true` か確かめます。

ゲームが時間切れになると、`end` が操作状態を `Disabled` にします。`action` の先頭に実行できる条件を書き、そのあとに変数の更新を並べます。

```quint
action end = all {
  not(timedOut),

  replacementPending' = replacementPending,
  shuckingState' = Disabled,
  timedOut' = true
}
```

`replacementPending' = replacementPending` は、交換待ちの有無を引き継ぐ指定です。最初のモデルでは、`replaceKnife` を実行できる条件を「時間切れ前で、ナイフが折れていること」にしました。

```quint
action replaceKnife = all {
  not(timedOut),
  shuckingState == KnifeBroken,

  timedOut' = timedOut,
  shuckingState' = Ready,
  replacementPending' = false,
}
```

以下のモデル全文を、Quintをインストールした作業フォルダーに `lesson00_closed.qnt` として保存します。

:::details 最初のモデル全文

```text
module lesson00_closed {
  type ShuckingState = Ready | KnifeBroken | Disabled

  var timedOut: bool
  var shuckingState: ShuckingState
  var replacementPending: bool

  action init = all {
    timedOut' = false,
    shuckingState' = Ready,
    replacementPending' = false,
  }

  action breakKnife = all {
    not(timedOut),
    shuckingState == Ready,
    timedOut' = timedOut,
    shuckingState' = KnifeBroken,
    replacementPending' = true,
  }

  action replaceKnife = all {
    not(timedOut),
    shuckingState == KnifeBroken,
    timedOut' = timedOut,
    shuckingState' = Ready,
    replacementPending' = false,
  }

  action end = all {
    not(timedOut),
    replacementPending' = replacementPending,
    shuckingState' = Disabled,
    timedOut' = true,
  }

  action step = any {
    breakKnife,
    replaceKnife,
    end,
  }

  val noInputAfterTimeUp =
    timedOut implies (shuckingState == Disabled)
}
```

:::

## 最初のモデルは時間切れで止まる

`quint run` は、その時点で実行できる処理を選んでモデルを動かし、途中の状態で不変条件を確かめます。ここでは、ナイフが折れたあとにゲームが時間切れになる試行を1回見ます。`--seed=5` を指定すると、同じ試行を再現できます。

```powershell
npx --no-install quint run lesson00_closed.qnt --backend=typescript --invariant=noInputAfterTimeUp --max-steps=20 --max-samples=1 --seed=5
```

```text
An example execution:

[State 0] { replacementPending: false, shuckingState: Ready, timedOut: false }

[State 1]
{ replacementPending: true, shuckingState: KnifeBroken, timedOut: false }

[State 2] { replacementPending: true, shuckingState: Disabled, timedOut: true }

[ok] No violation found
```

`State 1` でナイフが折れ、`State 2` でゲームが時間切れになりました。ここでは操作が無効なので、不変条件を満たしています。気になったのは、`replacementPending` が `true` のまま試行が終わったことです。

最初のモデルでは、時間切れになると `not(timedOut)` が成り立たず、`replaceKnife` に進めません。Godotでは、そのあともタイマーが切れると `await` の続きが動きます。図でいうと「時間切れ後：操作無効・交換待ち」から「時間切れ後：操作無効・交換待ちなし」へ進む矢印が、最初のモデルから抜けていました。

## 交換タイマーが切れるところまでモデルに書く

`lesson00_closed.qnt` を `lesson01_initial.qnt` にコピーし、先頭のモジュール名も `lesson01_initial` に変えます。`replaceKnife` を実行する条件は、タイマーを待っていることを示す `replacementPending` に変えます。タイマーが切れた時点でまだ `KnifeBroken` なら `Ready` に戻し、すでに `Disabled` なら操作状態を保ったまま交換待ちを解除します。

```quint
action replaceKnife = all {
  replacementPending,
  timedOut' = timedOut,
  shuckingState' =
    if (shuckingState == KnifeBroken) Ready
    else shuckingState,
  replacementPending' = false,
}
```

同じ設定で修正後のモデルを動かします。

```powershell
npx --no-install quint run lesson01_initial.qnt --backend=typescript --invariant=noInputAfterTimeUp --max-steps=20 --max-samples=1 --seed=5
```

出力では、時間切れを表す `State 2` のあとに、交換タイマーが切れた `State 3` が続きました。

```text
[State 2] { replacementPending: true, shuckingState: Disabled, timedOut: true }

[State 3] { replacementPending: false, shuckingState: Disabled, timedOut: true }

[ok] No violation found
```

`State 3` で `replacementPending` は `false` になり、操作状態は `Disabled` のままです。これで、確かめたかった順序の最後まで進めました。

## TLCの結果はどちらも4状態だった

シミュレーションでは、選ばれた順序を1つずつ見ました。今度は `quint verify` でモデル検査器のTLCを使います。TLCは `init` の初期状態から出発し、`step` で進める先をたどって、到達できる状態をすべて調べます。実行にはJava 21が必要です。

```powershell
npx --no-install quint verify lesson00_closed.qnt --invariant=noInputAfterTimeUp --backend=tlc --verbosity=3
npx --no-install quint verify lesson01_initial.qnt --invariant=noInputAfterTimeUp --backend=tlc --verbosity=3
```

出力の `distinct states found` は、たどり着いた異なる状態の数です。どちらも4状態で、不変条件の違反はありませんでした。

| モデル | 到達した状態の数 | 不変条件違反 | 時間切れ後の交換タイマー満了 |
| --- | --- | --- | --- |
| 最初のモデル | 4 | なし | たどれない |
| 修正後のモデル | 4 | なし | たどれる |

状態の数が同じなのは、「時間切れ後：操作無効・交換待ちなし」には、ナイフが折れずに時間切れになったときも到達できるからです。修正後に加えた矢印も同じ状態に着くため、到達できる状態は増えません。

検査に通ったときに分かるのは、**そのモデルでたどれる状態では、書いたルールが成り立つ**ことです。今回は、見たかった順序をシミュレーションの出力で追い、時間切れ後までたどれるかを確かめました。

## 同じ順序をGodotで再現する

`tests/knife_replacement_timeout_test.gd` では、同じシーン内で「ナイフ破損 → 時間切れ → 交換完了」の順序を再現します。押し込み処理を直接呼んでナイフを破損させ、制限時間のタイマーが交換タイマーより先に満了するように設定します。

時間切れ直後に `DISABLED` になったことを確認します。交換処理が終わるまで同じ牡蠣を観察できるよう、テストではリザルト画面への切り替えを止めました。交換タイマーを待っていた処理が再開すると、ゲージが更新されます。テストではその通知 `gauge.value_changed` を待ち、もう一度状態を確認します。

```gdscript
await gauge.value_changed
assert(is_equal_approx(gauge.value, oyster.open_progress * 100.0), "交換処理が開き具合の表示を更新する")
assert(oyster.state == OysterMinigame.State.DISABLED, "交換タイマーが完了しても操作は復活しない")
```

```powershell
godot --headless --path . --script tests/knife_replacement_timeout_test.gd
```

Godot 4.7で実行したテストでは、時間切れの直後と交換処理の完了後の両方で `DISABLED` を確認できました。実装には、待機中に牡蠣が初期化し直された場合に古い処理を打ち切る判定もあります。今回のテストは、同じ牡蠣がシーンに残っている間に交換タイマーが満了した場合を対象にしています。

## ゲームのどんなルールを検査できるか

ドパ・牡蠣で別のルールを選ぶなら、ぐるくんが食べた牡蠣の数も題材になります。たとえば「同じ牡蠣を2回数えない」なら、どの牡蠣をすでに数えたかをモデルに持たせます。「時間切れのあとに数が増えない」なら、牡蠣が開く処理と時間切れの順序を調べます。どちらも今回のモデルには入れていません。

今回試してみて、個人制作でもゲームのルールを一つ取り出せば、手元のPCで検査できると分かりました。僕の場合は、ゲームの時間切れと交換タイマーの満了がどちらもモデルに入っていても、肝心の順序が抜けていました。自分のゲームで試すなら、処理の順序によって結果が変わりそうな場面を一つ選び、何を守りたいかを書き出してから、その順序をモデルでたどれるか確かめるところから始められます。

QuintのシミュレーションとTLCによる検査の使い方は、[チケット販売を題材にした記事](https://zenn.dev/karamage/articles/73027ee36796dc)を参考にしました。
