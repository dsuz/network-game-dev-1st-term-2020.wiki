# 今回やること

- 新しく加えたサンプルゲームを実行してみる
- チーム分け、作るゲームを決めたり、プロジェクト リポジトリ等を準備する

# 準備

1. 前回のプロジェクトが<u>ない</u>場合は、新しくプロジェクトを作って以下をインポートする
   1. [PUN2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922)
      - インポートしたら AppID を設定すること（Chat は設定しなくてもよい）
   2. [5th_week_finish.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/5th_week_finish.unitypackage)
   3. [6th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/6th_week_assets.unitypackage)
   4. [Medium Mech Striker](https://assetstore.unity.com/packages/3d/characters/robots/medium-mech-striker-124342)
   5. Probuilder (Package Manager を使う）
   6. Cinemachine (Package Manager を使う）
   7. [7th_week_robotgame_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/7th_week_robotgame_assets.unitypackage)
2. 前回のプロジェクトが<u>ある</u>場合は以下のアセットをインポートする
   1. [Medium Mech Striker](https://assetstore.unity.com/packages/3d/characters/robots/medium-mech-striker-124342)
   2. Probuilder (Package Manager を使う）
   3. Cinemachine (Package Manager を使う）
   4. [7th_week_robotgame_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/7th_week_robotgame_assets.unitypackage)

# 3D ロボットアクションゲームを実行してみましょう

1. Photon Server Settings に皆で同じ AppId を指定する
2. 7th_week_robotgame_assets.unitypackage によってインポートされたシーン /Assets\_3DRobotNetworkGame/RobotBattle を開いて実行する
3. 遊んでみましょう

このゲームはこれまで学んだ以下の機能を使っています。

- サーバー接続と Room 管理 (NetworkManager コンポーネントを変更せずに使っています）
- Rigidbody の同期
- Transform (Rotation) の同期
- Animator Controller（のパラメータ）の同期

RPC や Event は使っていません。
