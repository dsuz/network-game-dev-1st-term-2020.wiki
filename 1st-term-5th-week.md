# 今回やること

- RPC(PunRPC) を使ってリモートの関数呼び出しを行う

# 準備

1. 前回のプロジェクトが<u>ない</u>場合は、新しくプロジェクトを作って以下をインポートする
   1. [PUN2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922)
      - インポートしたら AppID を設定すること（Chat は設定しなくてもよい）
   2. [SDユニティちゃん 3Dモデルデータ](https://unity-chan.com/download/releaseNote.php?id=SDUnityChan)
      - インポート後にコンパイル エラーが出たらその行をコメントアウトすること
   3. [4th_week_finish.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/4th_week_finish.unitypackage)
   4. [5th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/5th_week_assets.unitypackage)
2. 前回のプロジェクトが<u>ある</u>場合は [5th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/5th_week_assets.unitypackage) のみをインポートする

## 動作確認

1. シーン "**_104 PunRPC/Tanks using RPC**" を開いて実行し、エラーが起きずに一台のタンクが画面に表示されることを確認する
2. シーン **"Tanks using RPC"** を Scenes In Build の先頭に追加してビルドする
3. クライアントを2つ（以上）起動して、プレイヤーの上に数字が表示されることを確認する
4. お互いに砲弾を当てたら数字が減ることを確認する

# PunRPC

PunRPC (Photon Unity Network Remote Procedure Call) を使うことで、リモート クライアントのコンポーネントに実装された関数を呼び出すことができる。

PunRPC を使うには、以下が必要である。

- PunRPC をする（コンポーネントが追加されている）オブジェクトに PhotonView コンポーネントが追加されている
- PunRPC する関数に [PunRPC] ([Photon.Pun.PunRPC]) 属性が付けられていること
- [PunRpc] 属性が付いた関数を PhotonView.RPC 関数を使って呼び出していること

なお、PhotonView.RPC 関数を使った PunRPC 呼び出しの際、引数に RpcTarget を指定することで「リモートだけ呼び出す (Others)」「リモートもローカルも呼び出す (All)」「MasterClient を呼び出す (MasterClient)」ように、選んで呼び出すことができる。詳細は参考にある PhotonView.RPC 関数のリファレンスを参照のこと。

今回のサンプルでは、[TankController](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/TankController.cs) に PunRPC を使った処理が使われている。RPC を使って「どのプレイヤーが」「いくつのダメージを受けたか」という情報を自分と他のクライアントに送っている。

## 参考

- [UnityでPUNを使ったオンラインマルチプレイの実装 -PunRPC編-](https://tech.pjin.jp/blog/2016/09/25/unity_pun_5/)
- [PhotonView.RPC](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_view.html#ae845a1e7682ac4527c2a50a427f96df8)

その他、PunRPC で検索することで様々な記事を見つけられる。

# 課題

これまでに学んだ以下の機能を使ったゲームをデザインせよ。

1. Transform の同期
2. Rigidbody の同期
3. Room の管理
4. RPC

# 今後の予定について

1. https://github.com/dsuz/simplefps をクローンして、動作を確認しましょう
   - これは、ここまで学んだことを使って、最低限の機能を実装したネットワーク FPS です
2. ネットワーク FPS を作ることを希望する場合は、これを fork して機能を追加していくことになります