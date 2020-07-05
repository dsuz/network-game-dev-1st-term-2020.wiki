# 今回やること

- これまでは２人プレイ（master ともう一人）であったが、今回は３人以上のプレイヤーを同時にプレイさせる

# 準備

1. 前回のプロジェクトが<u>ない</u>場合は、新しくプロジェクトを作って以下をインポートする
   1. [PUN2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922)
      - インポートしたら AppID を設定すること（Chat は設定しなくてもよい）
   2. [SDユニティちゃん 3Dモデルデータ](https://unity-chan.com/download/releaseNote.php?id=SDUnityChan)
      - インポート後にコンパイル エラーが出たらその行をコメントアウトすること
   3. [3rd_week_finish.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/3rd_week_finish.unitypackage)
   4. [4th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/4th_week_assets.unitypackage)
2. 前回のプロジェクトが<u>ある</u>場合は [4th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/4th_week_assets.unitypackage) のみをインポートする

## 動作確認

1. シーン "**_103 ActorNumber/Tanks 2**" を開いて実行し、エラーが起きずに一台のタンクが画面に表示されることを確認する
2. シーン "Tanks 2" を Scenes In Build の先頭に追加してビルドする
   - 今回は4つ（以上）のクライアントを同時に起動するため、"Resolution and Presentation" の設定をしておくこと
3. クライアントを4つ（以上）起動して、３人プレイのゲームになっていることを確認する

# ３人以上のプレイヤーを識別するには

３人以上のプレイヤーにするために、NetworkGameManager に以下の修正をしている。

1. [PhotonNetwork.LocalPlayer.ActorNumber](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_realtime_1_1_player.html#ae336775e717f1f825f2955fc8b627738) を使ってプレイヤーの（ルーム内での）ID を取得している
2. Transform[] m_spawnPoints として Spawn Point を配列として設定する
3. [RoomOptions.MaxPlayers](https://doc-api.photonengine.com/ja-jp/pun/current/class_room_options.html#a62549ec6e071414957029b07705dc630) （ルームの最大人数）を m_spawnPoints.Length に制限する
4. プレイヤーの ID によって m_spawnPoints の中の異なる要素の場所にプレイヤーを spawn させる
5. ルームの最大人数に達したら [PhotonNetwork.CurrentRoom](https://doc-api.photonengine.com/ja-jp/pun/current/class_photon_1_1_pun_1_1_photon_network.html#a2dbd6558dcdac75a93678adf843c41ee) で現在の部屋を取得し、[Room.IsOpen](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_realtime_1_1_room.html#a94059fb4783e3b6b21123a96c156d4da) に false をセットして部屋を閉じている

変更点の差分は[こちら(diff)](https://github.com/dsuz/network-game-dev-1st-term-2020/commit/b57331f52e8b045480f97b60350c0bbe88327607#diff-341547b332712e572582592bea24710e)です。

ポイントは PhotonNetwork.LocalPlayer.ActorNumber を使ってプレイヤーのルーム内 ID を取得するところです。なお、ActorNumber は入室順に <u>1 から</u>順に振られる。

プレイヤーが途中で抜けた場合はその ActorNumber は欠番となる。（例: プレイヤー 1, 2, 3, 4 が居て、2 が抜けた後、その次に参加したプレイヤーには 5 が振られる）

ActorNumber は入室した時に振られるので、それ以前に取得しようとしても -1 が返ってくる。

２人プレイの場合は、「マスターのクライアント」と「マスターではないクライアント」でよかったが、３人以上になるとそれは使えない。ActorNumber というルーム内 ID を使って識別しなければならなくなる。

現時点では「プレイヤーが入室したら、すぐにプレイヤーを spawn している」が、「プレイヤーがルームの最大人数に達したら一斉にプレイヤーを spawn する」ようにもできるし、「プレイヤーがルームの最大人数に達していなくともゲームを開始してプレイヤーを spawn する」ようにもできる。現時点のような仕様にしているのは「ビルドしなくても Editor から実行することで、とりあえずの動作確認ができる」ようにしたかったためです。

# 課題

これまで作ってきた「Unity ちゃんが同期するアプリケーション」に以下の機能を追加してみましょう。

1. 4人同時プレイ可能にする
2. 参加人数を無制限にする
   - 参加人数を無制限にする場合は、「どこから spawn させるか」が重要になります
   - 参加人数を無制限にした後は、そのために行った NetworkGameManager に対する変更を戻しておいてください