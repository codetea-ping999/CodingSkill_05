# CodingSkill_05 · MicroMouse

[日本語](#日本語) · [Java source](CodingSkill_05_MicroMouseApp.java)

An archived Java Swing exercise in moving through a maze. **The source does not compile as checked in.** You can still follow a turn by reading `NezumiThread.run()`.

![Illustrative local view of a mouse facing up. With the left path open, it turns left and checks ahead on the next step.](docs/turn.svg)

## Follow one decision

The example starts mid-walk, facing up with `chokushinFlag` cleared. The initial position in the source is (1, 1), facing south.

1. If the left cell is open, the mouse turns left in place and sets the flag.
2. On the next iteration, a clear path ahead takes priority. The mouse moves one cell and clears the flag.
3. Both canvases request a repaint. The loop sleeps for 200 ms between iterations.

**Maze Create** constructs walls on a 31 × 31 grid. **MicroMouse Start** starts a new thread each time. The loop has no goal check or shortest-path search. These are source observations. The sketch is an invented example.

## Reproduce the compile failure

From the repository root with a JDK and a POSIX shell, copy the source under the public class name in a temporary directory.

```sh
out=$(mktemp -d)
cp CodingSkill_05_MicroMouseApp.java "$out/MicroMouseApp.java"
javac -proc:none -encoding UTF-8 -d "$out" "$out/MicroMouseApp.java"
```

The original filename differs from `MicroMouseApp.java`. Even with the matching name, javac 11.0.32 reports 12 unresolved references to `hito` in `Maze3DCanvas`, starting at line 296. There is no verified launch command. The GUI and movement have not been run.

## 日本語

迷路の生成と移動を題材にしたJava Swingの学習記録です。**現状ではコンパイルできません。** 上の図は処理を手で追うために作った架空の局面です。

[ソース](CodingSkill_05_MicroMouseApp.java)では、初期位置は (1, 1) で南向きです。図では途中で上を向き、直進フラグが解除された状態を想定しています。左が通路ならその場で左を向き、次の判定で前が空いていれば1マス進みます。ループは2つの描画領域に再描画を要求し、200ミリ秒待ちます。

**Maze Create** は31×31の盤面に壁を作ります。**MicroMouse Start** は押すたびに新しいスレッドを開始する構造です。ゴール判定や最短経路探索はありません。

上のコマンドはJDKとPOSIXシェルを使い、一時コピーでコンパイルエラーを確認する手順です。公開クラス名にファイル名を合わせても、296行目以降の `hito` が未定義のため12件のエラーが残ります。画面表示や移動は未検証です。
