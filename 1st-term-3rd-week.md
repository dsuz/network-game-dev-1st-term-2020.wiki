# 今回やること

- Transform を同期することの問題点を確認する
- Rigidbody を同期する
- ビルドしたアプリケーションを調べるためのログの見方を学ぶ

# 準備

- 前回までのプロジェクトが<u>ある</u>人は [3rd_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/raw/master/UnityPackages/3rd_week_assets.unitypackage) をインポートする
- 前回までのプロジェクトが<u>ない</u>人は新しくプロジェクトを作り、以下をインポートすれば前回終了時の状態になる
  - [PUN2 - FREE](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922)
    - App ID を設定すること
  - [SDユニティちゃん 3Dモデルデータ](https://unity-chan.com/download/releaseNote.php?id=SDUnityChan)
    - インポート後にコンパイル エラーが出たらその行をコメントアウトする
  - [2nd_week_answer.unitypackage](https://github.com/dsuz/network-game-dev-1st-term-2020/blob/master/UnityPackages/2nd_week_answer.unitypackage)

# Transform を同期することの問題点

物理エンジンを使った挙動をしているにもかかわらず、Transform を同期すると「アプリケーション間での同期がとれなくなる」場合がある。以下のようにしてそれを確認せよ。

1. /Assets/_102 Rigidbody/Tanks を Scenes In Build の先頭に追加し、ビルド・起動する
2. Unity Editor 上で同じシーンを実行する
3. クリックで砲弾を撃ち、相手のタンクを落とす
   - この時、相手のアプリケーション側では「落ちない」時がある
   - 「相手側では落ちない」時に、相手側のアプリケーションでタンクを移動させると、落ちたはずのタンクの位置が戻ってしまう
4. また、"Controlled locally" <u>ではない</u>ネットワークオブジェクトのスケールを（Editor 上で）変化させても、それが同期されないことも確認せよ

# Rigidbody を同期する

/Assets/_102 Rigidbody/Resources の下にある CannonPrefab, PlayerTankPrefab に対し、以下のようにして Transform を同期している設定から Rigidbody を同期する設定に変更して、挙動を確認せよ。

| Transform が同期されている状態                               | Rigidbody が同期されている状態                               |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![](https://user-images.githubusercontent.com/4126881/84791271-538d2f80-b02d-11ea-89bb-fdd4f580cfd9.png) | ![](https://user-images.githubusercontent.com/4126881/84791263-51c36c00-b02d-11ea-8139-f5d2c11492ea.png) |



# ログを調べる

Unity Editor の Console に出力される内容は、ビルドしたアプリケーションでも実はファイルに出力されている。以下のマニュアルにその場所が説明されている。

- [ログファイル](https://docs.unity3d.com/ja/2018.4/Manual/LogFiles.html)

まず、ログファイルをテキスト エディタで開いてみる。

次に、以下の方法で、ログファイルを tail で表示する。

1. PowerShell を起動する
2. 次のコマンドを入力する
   - ```Get-Content -Wait -Tail 0 -Path "ログファイルをフルパスで指定する"```

これで、ビルドしたアプリケーションでも、Unity Editor で Console を見るのと同様にログを出力させることができる。

# 課題

前回作った「Unity ちゃんが同期するアプリケーション」に対し、Unity ちゃんが互いに弾を発射するように改造してみましょう。