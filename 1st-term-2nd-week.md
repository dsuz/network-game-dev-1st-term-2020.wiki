# 今回やること

- 前回動かしたサンプルを元に、最低限必要な実装を理解する
- 課題: スタンドアロンのシーンをネットワークマルチプレイに改造する
- ビルドしたアプリケーションを調べるためのログの見方を学ぶ

# 準備

前回インポートしたアセットは削除して、[Network101.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/Network101.unitypackage) をインポートして下さい。（フォルダの位置や細かい部分を修正しています）

# 仕組みの説明

（Photon を使って）ネットワークゲームを作るためには、最低限以下のようなことをする必要がある。

1. サーバーに接続する
2. ロビーに入室する
3. 部屋を作る
4. 部屋に入る
5. ネットワークオブジェクトとしてオブジェクトを生成する

これらの処理は、通常はゲームの管理として行われる。サンプルでは [NetworkGameManager](https://github.com/dsuz/network-game-dev-1st-term-2020/blob/c965aca382fc6ef4fa93069f6d71b7aef434aa86/Assets/_101/NetworkGameManager.cs) がそれにあたる。このコンポーネントは、[Photon.Pun.MonoBehaviourPunCallbacks クラス](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_mono_behaviour_pun_callbacks.html)を継承して作る必要がある。処理は非同期にコールバックを利用して行う。

上記の説明で、ネットワークオブジェクトという言葉が出てきた（正式名称ではありません）。ネットワークオブジェクトとは以下のようなオブジェクトである。

1. Photon Transform View, Photon Rigidbody (2D) View, Photon Animator View コンポーネントのいずれかあるいは複数が追加されている
   - Photon xxx View コンポーネントは xxx コンポーネントを必要とする
2. Photon View コンポーネントの Observed Components として前述の Photon xxx View コンポーネントが同期されている

このようなオブジェクトをネットワークオブジェクトという。

上記のような手順を踏んでネットワークオブジェクトを生成すると、例えば位置、回転、スケール、アニメーター、Rigidbody の状態がクライアント間で Photon により同期される。

ここで注意が必要なのは、「自分が操作するオブジェクト」をネットワークオブジェクトとして生成・同期する場合です。この場合は、「そのオブジェクトを生成したクライアント上では、入力を受け付けてオブジェクトを動かす。ネットワークを越えて同期しているオブジェクトの場合は、入力を受け付けず、挙動は同期に任せる」といった制御が必要です。サンプルの場合は[ここ](https://github.com/dsuz/network-game-dev-1st-term-2020/blob/c965aca382fc6ef4fa93069f6d71b7aef434aa86/Assets/_101/BallController.cs#L34)でそれを制御しています。このことの説明は公式ドキュメントの「[ユーザー入力の管理](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/pun-basics-tutorial/player-networking#6qjk5tmkct0r036y)」で説明されています。「入力を受け付ける処理を一つのコンポーネントにまとめ、プレハブではそのコンポーネントを無効にしておき、オブジェクトを生成する時にそれを有効にする」という手法を取ることもある。

## 参考情報

- [Photon チュートリアル](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/pun-basics-tutorial/intro)
- [Photon Unity Networking 2 API Reference](https://doc-api.photonengine.com/en/pun/v2/annotated.html)

# 課題

これまでに知った方法を使って、Standalone で動いているものをネットワークで動くように改造せよ。

## 課題の準備

1. プロジェクトに [SDユニティちゃん 3Dモデルデータ](https://unity-chan.com/download/releaseNote.php?id=SDUnityChan) をインポートする
   - コンパイルエラーが出た時はその行をコメントアウトして回避すること
2. [2nd_week_exercise.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/2nd_week_exercise.unitypackage) をインポートする
3. /Assets/_NetworkUnityChan/Standalone シーンを開いて実行する
   - WASD, Space で UnityChan が動かせます

以上で準備完了です。このシーンを改造して、「２つのクライアントを起動したら、２体の UnityChan がそれぞれの画面の中に現れ、各々が自分の UnityChan を動かすと、ネットワークを超えて動く」ようにしましょう。

## 課題のヒント

1. NetworkGameManager を修正する必要はない（修正してもよい）
2. シーンに SpawnPoint を設定する必要がある
3. Player オブジェクトには、Photon View コンポーネント（等）を追加してプレハブ化しなければならない
4. RigidbodyPlayerController コンポーネントは修正する必要がある

# ログを調べる

Unity Editor の Console に出力される内容は、ビルドしたアプリケーションでも実はファイルに出力されている。以下のマニュアルにその場所が説明されている。

- [ログファイル](https://docs.unity3d.com/ja/2018.4/Manual/LogFiles.html)

まず、ログファイルをテキスト エディタで開いてみる。

次に、以下の方法で、ログファイルを tail で表示する。

1. PowerShell を起動する
2. 次のコマンドを入力する
   - ```Get-Content -Wait -Tail 0 -Path "ログファイルをフルパスで指定する"```

これで、ビルドしたアプリケーションでも、Unity Editor で Console を見るのと同様にログを出力させることができる。

# 課題の回答

課題の回答は [2nd_week_answer.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/2nd_week_answer.unitypackage) をインポートすれば得られます。

