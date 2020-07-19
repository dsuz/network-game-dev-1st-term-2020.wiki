# 今回やること

- 2D のネットワークゲームで遊んでみる
- Photon の Event 機能を使う

# 準備

1. 前回のプロジェクトが<u>ない</u>場合は、新しくプロジェクトを作って以下をインポートする
   1. [PUN2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922)
      - インポートしたら AppID を設定すること（Chat は設定しなくてもよい）
   2. [5th_week_finish.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/5th_week_finish.unitypackage)
   3. [6th_week_2dgame_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/6th_week_2dgame_assets.unitypackage)
   4. [6th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/6th_week_assets.unitypackage)
2. 前回のプロジェクトが<u>ある</u>場合は以下のアセットをインポートする
   1. [6th_week_2dgame_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/6th_week_2dgame_assets.unitypackage)
   2. [6th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/6th_week_assets.unitypackage)

# 2D ネットワークゲームを試す

1. Photon Server Settings に皆で同じ AppId を指定する
2. 6th_week_2dgame_assets.unitypackage によってインポートされたシーン /Assets/_2DNetworkGame/2DGame を開いて実行する
3. 遊んでみましょう

このゲームはこれまで学んだ以下の機能を使っています。

- サーバー接続と Room 管理 (NetworkManager コンポーネントを変更せずに使っています）
- Rigidbody2D の同期
- Animator Controller（のパラメータ）の同期

RPC や今回学ぶ Event は使っていません。

# Event の動作を確認する

1. Photon Server Settings に自分の AppId を指定する
2. 6th_week_assets.unitypackage によってインポートされたシーン /Assets/_105 Event/Event を開いて実行する
3. 入室したら Raise Event ボタンをクリックする
4. ボタンを押すたびに Console に２つのログが追加されていれば正しく動作している
   - RaiseEventButtonCanvasPrefab にボタンがある
   - ボタンを押すとイベントが発生する
   - ReceiveEventPrefab でイベントを受け取り、ログを出している
5. ビルドして 2つ（以上）クライアントを起動し、片方のクライアントで発生したイベントを他方のクライアントで受け取れることを確認する
   - [ログを調べる](https://github.com/dsuz/network-game-dev-1st-term-2020/wiki/1st-term-3rd-week#%E3%83%AD%E3%82%B0%E3%82%92%E8%AA%BF%E3%81%B9%E3%82%8B) を参照して、Tail でログをウォッチするとよい

# Event の実装方法

全体的に namespace があちこちに飛んでいるのでコーディング時には注意が必要である。基本的には Photon.Realtime, ExitGames.Client.Photon, Photon.Pun の３つを参照するとよい。詳細は以下の通り。

## Event を起こす (Raise/Fire)

[RaiseEvent.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/RaiseEvent.cs) に実装されている。イベントを起こすのに必要なことは以下の通り。

1. [Photon.Pun.PhotonNetwork.RaiseEvent()](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_network.html#af05461cb7a83c79bbd206bb2ed2a07b8) メソッドを呼び出すことでイベントを起こせる
2. PhotonNetwork.RaiseEvent のパラメータの型は以下になる
   - [Photon.Realtime.RaiseEventOptions](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_realtime_1_1_raise_event_options.html) （誰に送るかはここで指定する）
   - ExitGames.Client.Photon.SendOptions（リファレンスは見つからなかった）

その他の注意事項は以下の通り。

- イベントコードは 0~199 の範囲で指定できる
- RaiseEventOptions.Receiver に  [ReceiverGroup](https://doc-api.photonengine.com/en/pun/v2/namespace_photon_1_1_realtime.html#a8058430b43015a65b81946afb4017e41) を指定することで、All, Others, MasterClient から誰がイベントを受け取るのか指定できる
- イベントコード 200 以降は Photon のシステムが利用している
  - そのため 200 以降のイベントコードは指定できない（指定すると警告が出力され、イベントは発生しない）
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない
  - シンプルに PhotonNetwork.RaiseEvent を呼び出せばよい

## Event を受け取る (Receive)

イベントを受け取る方法は以下の２通りのやり方がある。

### IOnEventCallback インターフェイスでコールバックを受ける

[ReceiveEventA.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/ReceiveEventA.cs) に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. MonoBehaviour の代わりに Photon.Pun.MonoBehaviourPunCallbacks クラスを継承する
2. [Photon.Realtime.IOnEventCallback](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_realtime_1_1_i_on_event_callback.html) インターフェイスも継承し、クラスに IOnEventCallback.OnEvent(ExitGames.Client.Photon.EventData) を実装する
3. イベントが Raise されると OnEvent メソッドが呼ばれる

注）イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい

### PhotonNetwork.NetworkingClient.EventReceived に「呼び出されるメソッド」を登録する

[ReceiveEventB.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/ReceiveEventB.cs) に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. ExitGames.Client.Photon.EventData 型の変数をパラメータとして受け取るメソッドを定義する
2. 定義したメソッドを [PhotonNetwork](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_network.html).NetworkingClient.EventReceived イベントに登録する
3. イベントが Raise されると「登録したメソッド」が呼ばれるので、呼ばれた時の処理を実装する

注）

- イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない

## 参照

- [RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)
- [Migaration Notes](https://doc.photonengine.com/ja-jp/pun/v2/getting-started/migration-notes) - バージョン１でできたことをバージョン２ではどのようにやるかが説明されている

それ以外では、以下のキーワードで検索するとよい

- Photon.Pun.PhotonNetwork.RaiseEvent
- Photon.Realtime.IOnEventCallback
- PhotonNetwork.NetworkingClient.EventReceived
