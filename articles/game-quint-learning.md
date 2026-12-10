---
title: "ゲームでQuintを試す"
emoji: "🦪" 
type: "tech" 
topics: ["quint", "godot"] 
published: false
---

この記事は[Anthrotech Advent Calendar 2026](https://adventar.org/calendars/13298)の9日目の記事です。

ゲームの実装をAIに任せる機会が増えるなかで、実装が仕様どおりに動くかをどう確かめるかが気になりました。今回は自作ゲームのタイマー処理を題材に、TLA+のモデル検査を試します。モデルの記述に使うのは、TypeScriptに似た文法で書けるQuintです。

## 作ったゲームについて

まず自分が作ったゲームを紹介します。「ドパ・牡蠣」は60秒でできるだけ多くの牡蠣を剥き、狼のぐるくんに食べさせるゲームです。SkyrimやFalloutの鍵開けミニゲームに近い操作で、ナイフを動かしながら殻が開く位置を探します。

![ドパ・牡蠣のプレイ画面。左に牡蠣とナイフ、右に狼のぐるくん、上部に残り時間のゲージがある](/images/game-quint-learning/gameplay.png)

<https://bun-agais.itch.io/dopa-gaki>

## 何を検査するか

ドパ・牡蠣では、殻が開かない角度で押し続けるとナイフが折れます。交換が終わるまで操作できず、その間もゲームの残り時間は減ります。ゲームの制限時間が先に切れた場合、そのあとナイフの交換タイマーが切れても操作は無効のまま。これが今回検査するルールです。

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

モデルが扱うのは、操作状態、交換待ちの有無、時間切れかどうかです。タイマーの残り秒数やフレームは省きます。ナイフが折れて交換待ちになると、交換タイマーが先に切れる順序と、ゲームが先に時間切れになる順序のどちらにも進めます。

## 状態変数と初期化

今回の仕様を検査するにあたり、図の各状態を3つの変数で表します。

* `timedOut` はゲームの制限時間が切れたかどうかです。
* `shuckingState` は牡蠣むきの操作状態です。操作可能なら `Ready`、ナイフが折れていれば `KnifeBroken`、時間切れで操作が無効なら `Disabled` です。
* `replacementPending` は交換タイマーを待っているかどうかです。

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

`var` で状態変数を、`action` で状態遷移を定義します。`init` はゲーム開始時の状態です。`'` が付いた変数はアクション実行後の値を表します。

## 状態遷移と不変条件

Quintでは `init` で定めた初期状態から出発し、`step` を使って次に進める先を調べます。`step` の `any` に並ぶのは、ナイフが折れる `breakKnife`、交換タイマーが切れる `replaceKnife`、ゲームが時間切れになる `end` です。その時点で条件を満たす処理が次の候補になります。

今回はどんな場合でも守りたい不変条件として「ゲームが時間切れなら操作は無効」を定義します。

```quint
action step = any {
  breakKnife,
  replaceKnife,
  end,
}

val noInputAfterTimeUp =
  timedOut implies (shuckingState == Disabled)
```

`val` でこの式に `noInputAfterTimeUp` と名前を付けます。コマンド実行時に `--invariant=noInputAfterTimeUp` を指定すると、Quintは調べた状態ごとに式が `true` かを確かめます。

`end` はゲームが時間切れになったときの処理です。`replacementPending` の状態はそのまま引き継ぎ、操作状態を `Disabled` にして `timedOut` を `true` にします。最初に `not(timedOut)` を条件に置くことで、すでに時間切れの状態から `end` が実行されることを防ぎます。

```quint
action end = all {
  not(timedOut),

  replacementPending' = replacementPending,
  shuckingState' = Disabled,
  timedOut' = true
}
```

`breakKnife` はナイフが折れたときの処理です。`replacementPending` を `true` にして、操作状態を `KnifeBroken` にします。

```quint
action breakKnife = all {
  not(timedOut),
  shuckingState == Ready,

  timedOut' = timedOut,
  shuckingState' = KnifeBroken,
  replacementPending' = true
}
```

`replaceKnife` は交換タイマーが切れたときの処理です。`replacementPending` が `true` なら、この処理に進めます。その時点でナイフが折れている `KnifeBroken` なら `Ready` に戻し、`Disabled` なら操作状態を保ったまま交換待ちを解除します。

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

以下のモデル全文を、Quintをインストールした作業フォルダーに `lesson01_initial.qnt` として保存します。

:::details モデル全文

```quint

module lesson01_initial {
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
    replacementPending' = true
  }

  action replaceKnife = all {
    replacementPending,

    timedOut' = timedOut,
    shuckingState' =
      if (shuckingState == KnifeBroken) Ready
      else shuckingState,
    replacementPending' = false,
  }

  action end = all {
    not(timedOut),

    replacementPending' = replacementPending,
    shuckingState' = Disabled,
    timedOut' = true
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

## TLCで起こり得る状態を調べる

実際にモデルを検査してみます。Quintで記述しましたが、モデル検査を行うのはTLCです。実行するときは `quint verify` に `--backend=tlc` を指定します。

```powershell
npx --no-install quint verify lesson01_initial.qnt --invariant=noInputAfterTimeUp --backend=tlc --verbosity=3
```

結果は以下のように表示されます。

```text
Model checking completed. No error has been found.
6 states generated, 4 distinct states found, 0 states left on queue.
```

`4 distinct states found` は、重複を除くと4つの状態に到達したという意味です。今回は図の4つの状態にあたり、いずれも「時間切れなら操作は無効」という不変条件を満たしました。

## ルールを破る順序を見つける

では、ナイフ交換時に操作を無条件で有効にするとどうなるでしょうか。モデルを `lesson02_bug.qnt` にコピーし、モジュール名も `lesson02_bug` にします。`replaceKnife` で変えるのは、操作状態を更新する部分だけです。

```diff
-    shuckingState' =
-      if (shuckingState == KnifeBroken) Ready
-      else shuckingState,
+    shuckingState' = Ready,
```

```powershell
npx --no-install quint verify lesson02_bug.qnt --invariant=noInputAfterTimeUp --backend=tlc --verbosity=3
```

TLCは不変条件の違反を報告し、違反に至るまでに通った状態を表示しました。次は実行ログから反例の部分を抜き出したものです。`q_inv` は、QuintがTLCに渡した `noInputAfterTimeUp` の名前です。`line ...` は変換後のTLA+での行番号を指します。

```text
Error: Invariant q_inv is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>
/\ timedOut = FALSE
/\ replacementPending = FALSE
/\ shuckingState = [Ready |-> [tag |-> "UNIT"]]

State 2: <breakKnife line 53, col 3 to line 57, col 34 of module lesson02_bug>
/\ timedOut = FALSE
/\ replacementPending = TRUE
/\ shuckingState = [KnifeBroken |-> [tag |-> "UNIT"]]

State 3: <end line 72, col 3 to line 75, col 24 of module lesson02_bug>
/\ timedOut = TRUE
/\ replacementPending = TRUE
/\ shuckingState = [Disabled |-> [tag |-> "UNIT"]]

State 4: <replaceKnife line 63, col 3 to line 66, col 35 of module lesson02_bug>
/\ timedOut = TRUE
/\ replacementPending = FALSE
/\ shuckingState = [Ready |-> [tag |-> "UNIT"]]
```

`State 2` でナイフが折れ、`State 3` でゲームが時間切れになります。この時点では `timedOut = TRUE` で操作状態も `Disabled` なので、ここまでは不変条件を満たしています。次の `State 4` で交換が完了すると、時間切れのまま `Ready` に戻ります。不変条件が破れるのはここです。検査コマンドにイベントの順序を指定していなくても、TLCは `step` で進める状態をたどってこの順序を見つけました。

## Godotの実装でも確かめる

反例の「ナイフ破損 → ゲームの時間切れ → 交換タイマーの完了」を、Godotの回帰テストでも再現します。Quintではイベントの前後関係を調べました。Godotではシーンを起動し、タイマーの `timeout` シグナルから実際の処理が呼ばれることを確かめます。

### 時間切れで操作を無効にする

`GameTimer.timeout` が発火すると `_on_game_timer_timeout()` が呼ばれます。終了処理に入ったことを `_ending` に記録し、そのとき操作している牡蠣の `set_input_enabled(false)` を呼びます。Quintの `end` に対応する部分です。

```gdscript
func _on_game_timer_timeout() -> void:
    if _ending:
        return
    _ending = true
    # 効果音と画面表示の処理を省略
    if is_instance_valid(_current_oyster):
        _current_oyster.set_input_enabled(false)
    # リザルト画面への切り替えを待つ処理を省略
```

牡蠣のコントローラーはこの呼び出しを `_opening.set_input_enabled(enabled)` に渡します。`oyster_opening_model.gd` では、無効化を受けた時点で状態が `DISABLED` になります。

```gdscript
func set_input_enabled(enabled: bool) -> void:
    if not enabled:
        state = State.DISABLED
    elif state == State.DISABLED:
        state = State.KNIFE_BROKEN if knife.is_broken() else State.READY
```

### 交換タイマーが切れたときに状態を確認する

ナイフが折れると `_play_knife_break_feedback()` が呼ばれ、`await` で交換タイマーが切れるのを待ちます。

```gdscript
func _play_knife_break_feedback() -> void:
    _apply_visuals()
    stage_3d.play_knife_break()
    knife_broken.emit()
    _knife_replacement_timer.start(knife_replace_seconds)
    await _knife_replacement_timer.timeout
    if _opening.replace_knife():
        stage_3d.replace_knife()
    _apply_visuals()
```

待機中にゲームの制限時間が切れると、牡蠣の操作状態は `DISABLED` になります。交換タイマーが切れたあとに呼ばれる `replace_knife()` は、その時点の操作状態を確認します。

```gdscript
func replace_knife() -> bool:
    if state != State.KNIFE_BROKEN:
        return false
    knife.replace()
    state = State.READY
    return true
```

時間切れで `DISABLED` になっていれば、ここで `false` を返すので、操作状態は変わりません。この条件がQuintの `replaceKnife` で `KnifeBroken` の場合だけ `Ready` に戻す処理に対応します。

### 回帰テストで反例と同じ順序を作る

`tests/knife_replacement_timeout_test.gd` ではゲームシーンを起動し、交換時間を0.35秒に設定します。ナイフを殻が開かない角度で押して `KNIFE_BROKEN` になったことを確認し、ゲームの制限時間タイマーを残り0.05秒で再スタートします。

```gdscript
var game_timer := shucking.get_node("%GameTimer") as Timer
game_timer.start(0.05)
await game_timer.timeout
assert(oyster.state == OysterMinigame.State.DISABLED, "時間切れで操作が無効になる")
var end_delay_timer := shucking.get_node("%EndDelayTimer") as Timer
end_delay_timer.stop()

var knife_replacement_timer := oyster.get_node("%KnifeReplacementTimer") as Timer
assert(not knife_replacement_timer.is_stopped(), "時間切れの時点で交換を待っている")
await knife_replacement_timer.timeout
await process_frame
assert(oyster.state == OysterMinigame.State.DISABLED, "交換タイマーが完了しても操作は復活しない")
```

`end_delay_timer.stop()` でリザルト画面への切り替えを止め、時間切れ時点の牡蠣をシーンに残します。交換タイマーがまだ動いていれば、時間切れと交換完了の前後関係は反例と同じです。その `timeout` を待ち、次のフレームで `DISABLED` のままかを確認します。

テストを実行すると、制限時間が切れた直後と、交換タイマーが切れたあとの両方で `DISABLED` を確認できました。バグ入りモデルの `State 4` では `Ready` に戻りましたが、Godotでは交換時の状態チェックで操作が無効のまま保たれます。

## 最後に

今回は作ったゲームを題材に、一つの仕様をTLA+を使って検査する方法を紹介しました。状態が少なかったのでシンプルに違反が起きないモデルを定義できましたが、状態と更新の数が増えていくほど検査の重要性は増していきます。

ゲームはどうしても状態の塊になってしまい、仕様が増えるにつれてどんどん複雑になっていくので、形式手法を使う価値は十分にあると思います。コードを書く機会が減った分、形式手法を使って検査を行う機会を増やしてみてもいいかもしれません。

## 参考

<https://zenn.dev/karamage/articles/73027ee36796dc>
