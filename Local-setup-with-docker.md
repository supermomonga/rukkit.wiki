このページでは、dockerを利用して簡単にローカルでRukkitの開発環境を揃える方法を解説します。

## 必要なもの

- git
- docker

`docker version`コマンドで、dockerデーモンが正常に動作しているかや、それぞれのバージョンを確認できます。

## 最新のRukkitをビルドしてcraftbukkitで動作させるまでの手順

1. `git clone git@github.com:supermomonga/rukkit.git`にて、手元にRukkitプロジェクトをクローンしてきます
2. `cd ./rukkit`により、クローンしたプロジェクトへ移動します
3. ```docker run -i -t -p 25565:25565 -v `pwd`:/rukkit momonga/rukkit```を実行します
  - rukkitのビルドが行われた後、craftbukkitのコンソールが立ち上がります。Rukkitプラグインが読み込まれ、以下の様な表示がされれば成功です。
  - ![](http://d.pr/i/1jgIA+)
4. Minecraftを起動し、`localhost:25565`へ接続できることを確認します。
4. craftbukkitコンソールで`stop`と打鍵し`<CR>`すれば終了します。

## Rukkitソースコードを書き換えた後、実際にビルドし動作を確認するまでの手順

1. ソースコードを編集します
2. 上記「最新のRukkitをビルドしてcraftbukkitで動作させるまでの手順」を行います。
  - dockerコンテナにカレントディレクトリのファイルが同期されるので、ビルド時にカレントディレクトリの最新ソースコードが使用されます。

## dockerコンテナ内のシェルで再ビルドする方法

craftbukkitは初回起動時に地形データをある程度生成するため、起動に30秒1分ほどかかります。毎回この時間を待つのが面倒なので、以下にコンテナをデーモン化し、コンテナ内でプロジェクトの再ビルド、craftbukkitの再起動を行う方法を解説します

1. `docker exec -it xxx bash`
  - xxxに入れる名前は `docker ps -l` あたりで確認してください。
1. `cd /rukkit/` 
1. `lein uberjar`
1. dockerデーモン側で `reload`

（あとでかく）