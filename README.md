# Real Marble

Meta Quest 3 / 3S 用の、MRビー玉転がしゲームです。目の前に置いた約1mの立体コースで、青いガラスのビー玉をゴールまで転がします。USBトラックボールでも、Touchコントローラーでも遊べます。

*An MR marble-rolling game for Meta Quest 3 / 3S. Roll a glass marble through six 3D courses in your own room, with a USB trackball or Touch controllers. English instructions are below.*

![Stage 1](images/title.png)

![Six stages](images/all_stages.png)

## インストール

1. Quest の**開発者モード**をオンにします。
2. [Releases](../../releases/latest) から `RealMarble-1.0.3.apk` をダウンロードします。
3. [SideQuest](https://sidequestvr.com/) か、`adb install -r RealMarble-1.0.3.apk` で入れます。
4. ヘッドセットのアプリ一覧の「提供元不明」から起動します。

初回にカメラの許可を求められます。部屋の景色をビー玉に映り込ませるためのものです。ゲームが映像を保存したり送信したりすることはありません。

## 操作

| | トラックボール | コントローラー |
|---|---|---|
| 転がす | ボール | スティック(両方倒すと速い) |
| ダッシュ | 速く回す | 人さし指トリガー |
| モード変更(スタート台で)・次へ | 左クリック | A |
| ARCADE / EXPERT をやめる | 右クリック長押し | B 長押し |
| FAMILY でやり直し・ステージ選択 | 右クリック | B |
| 音楽オン/オフ | - | X 長押し |

コースは、手でつまむか、グリップで掴むと動かせます。両手なら向きと大きさも変えられます。

## モード

- **ARCADE**: 残り時間だけが命です。余った時間は次の面に持ち越します。
- **EXPERT**: ARCADE をクリアすると開きます。左右が反転し、床が滑ります。
- **FAMILY**: 時間は長め、何度でもやり直せます。

ARCADE と EXPERT では、強く落ちるとガラスにヒビが入って一瞬気絶し、もう一度強く落ちると割れます。次のチェックポイントで直ります。動く床に強く挟まれたときは、どのモードでも割れます。

## English

1. Turn on developer mode on your Quest.
2. Download `RealMarble-1.0.3.apk` from [Releases](../../releases/latest).
3. Install it with SideQuest or `adb install -r RealMarble-1.0.3.apk`, then start it from "Unknown Sources".

Roll with the trackball or the sticks (both sticks together are faster; index trigger = dash). Left click / A changes the mode on the start deck and continues. Hold right click / B to quit an ARCADE or EXPERT run. Pinch, or squeeze the grip, to move the course; use both hands to turn and resize it. The camera permission is only used to reflect your room in the glass; the game does not save or send the images.

## 注意 / Notes

- 個人制作の無保証の配布です。周りの安全を確かめて遊んでください。
- Provided as is, without warranty. Keep your play area clear.
