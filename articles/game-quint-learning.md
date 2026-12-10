---
title: "ゲームでQuintを試す"
emoji: "🦪" 
type: "tech" 
topics: ["quint", "godot"] 
published: false
---

この記事は[Anthrotech Advent Calendar 2026](https://adventar.org/calendars/13298)の9日目の記事です。

ゲーム開発でもAIに実装を任せることが多くなった今日、その分検証に力を入れようという動きがあるように見えます。その中で気になったのがTLA+です。起こり得る出来事と守りたいルールを書くと、状態の変化を機械的に検査することができるツールです。

ゲーム開発でも使えそうだなと思ったので、今回はこのTLA+を自分が作ったゲームでも試してみます。

なお今回はTLA＋をTypeScriptライクな文法で書けてより分かりやすいQuintを使いました。

## 作ったゲームについて

まず自分が作ったゲームを紹介します。「ドパ・牡蠣」は60秒でできるだけ多くの牡蠣を剥き、狼のぐるくんに食べさせるゲームです。SkyrimやFalloutの鍵開けミニゲームに近い操作で、ナイフを動かしながら殻が開く位置を探します。

![ドパ・牡蠣のプレイ画面。左に牡蠣とナイフ、右に狼のぐるくん、上部に残り時間のゲージがある](/images/game-quint-learning/gameplay.png)

<https://bun-agais.itch.io/dopa-gaki>

## 何を検査するか

ドパ・牡蠣では牡蠣が開かない角度で無理に押し続けると、ナイフが折れて交換されるまで一定時間操作できないペナルティが発生します。交換にかかるのはほんの数秒ですが、交換している間もゲーム全体の残り時間は減ります。そのため時間切れになった後に交換タイマーが切れるということが起こり得ます。この場合起こってほしくないのは「ゲーム全体の時間が切れた後に交換タイマーが切れて交換が完了し、ゲームが終了しているのにナイフが操作可能になること」です。これを防ぐために、Quintで状態遷移をモデル化して検査します。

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

モデルに書くのは、今回の検査で必要な「ナイフの状態」「交換タイマー」「制限時間」の3つの状態です。

## Quintのセットアップ

Quintを使うには以下のページに従ってください

<https://quint.sh/docs/getting-started>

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

`var`で変数を、`action` で状態に対する操作を定義していきます。`init` はゲーム開始時の状態です。`'` が付いた変数はaction実行後の値を表します。

## 状態遷移と不変条件

quintでは `init` で定めた初期状態から出発し、`step` を使って次に進める先を調べます。`step` の `any` に並ぶのは、ナイフが折れる `breakKnife`、交換タイマーが切れる `replaceKnife`、ゲームが時間切れになる `end` です。その時点で条件を満たす処理が次の候補になります。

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

 `breakKnife` はナイフが折れた時の処理です。`replacementPending` を `true` にして、操作状態を `KnifeBroken` にします。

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

先ほどのモデルでは問題なく検査できました。では「ナイフ交換時に操作を無条件で有効」にするとどうなるか見てみます。 `replaceKnife` の操作状態の更新だけを次のように変え、先ほどと同じコマンドを実行します。

```diff
-    shuckingState' =
-      if (shuckingState == KnifeBroken) Ready
-      else shuckingState,
+    shuckingState' = Ready,
```

TLCは不変条件の違反を報告し、そこに至る状態の変化を示しました。

1. ナイフが折れ、交換待ちになる。
2. 交換を待っている間にゲームが時間切れになり、操作が無効になる。
3. 交換タイマーが切れ、時間切れのまま操作状態が `Ready` に戻る。

## Godotの実装でも確かめる

TLCで調べたのはQuintのモデルです。Godot側では、制限時間が先に切れたときに操作が無効のままかをテストします。

ナイフが折れると `_play_knife_break_feedback()` が呼ばれ、`await` で交換タイマーが切れるのを待ちます。

```gdscript
func _play_knife_break_feedback() -> void:
    _apply_visuals()
    stage_3d.play_knife_break()
    knife_broken.emit()
    await get_tree().create_timer(knife_replace_seconds).timeout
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

`tests/knife_replacement_timeout_test.gd` で「ナイフが折れる → ゲームが時間切れになる → 交換タイマーが切れる」の順序を再現します。交換タイマーを0.35秒に設定してナイフを折り、そのあとゲームの制限時間タイマーを残り0.05秒で再スタートします。

```gdscript
var game_timer := shucking.get_node("%GameTimer") as Timer
game_timer.start(0.05)
await game_timer.timeout
assert(oyster.state == OysterMinigame.State.DISABLED, "時間切れで操作が無効になる")
var end_delay_timer := shucking.get_node("%EndDelayTimer") as Timer
end_delay_timer.stop()

# 交換タイマーを待つ処理が再開し、終了後の表示を更新するところを観察する。
var gauge := oyster.opening_gauge
gauge.set_value_no_signal(gauge.max_value)
assert(not is_equal_approx(gauge.value, oyster.open_progress * 100.0))
await gauge.value_changed
assert(is_equal_approx(gauge.value, oyster.open_progress * 100.0), "交換処理が開き具合の表示を更新する")
assert(oyster.state == OysterMinigame.State.DISABLED, "交換タイマーが完了しても操作は復活しない")
```

`end_delay_timer.stop()` でリザルト画面への切り替えを止め、同じ牡蠣を残します。交換タイマー後に `_apply_visuals()` がゲージを書き直すので、その通知を待って操作状態をもう一度確認します。

```powershell
godot --headless --path . --script tests/knife_replacement_timeout_test.gd
```

Godot 4.7では時間切れの直後と交換タイマーが切れたあとの両方で `DISABLED` を確認できました。

## ゲームのどんなルールを検査できるか

ドパ・牡蠣なら、ぐるくんが食べた牡蠣の数も題材になります。たとえば「時間切れのあとに数が増えない」というルールなら、牡蠣が開く処理と時間切れがどちらの順序で起きても守れるかを調べられます。

自分のゲームで試すなら、「この処理を待っている間に、別のことが起きたらどうなる？」と思う場面を一つ選ぶと始めやすいです。今回のように、そこで起こり得る出来事と守りたいルールを一つ書けば、手元のPCで検査を試せます。

Quintでルールを書いてTLCで検査する流れは、[チケット販売を題材にした記事](https://zenn.dev/karamage/articles/73027ee36796dc)を参考にしました。
