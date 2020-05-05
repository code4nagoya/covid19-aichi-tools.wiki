- witten by @amay077 at 2020.5.5

Windows10 を例にしますが、macOS や Linux でもパスを読み替えれば実行可能と思われます。

## 1. Docker for Windows のインストール

[Docker for Windowsをインストール | Tech ブログ | JIG-SAW OPS](https://ops.jig-saw.com/tech-cate/docker-for-windows-install) などを参考に。

## 2. ソースコードを clone

``C:\dev`` を作業ディレクトリとして説明します。

```
c:\
cd dev
git clone https://github.com/code4nagoya/covid19-aichi-tools.git
```

## 3. Docker イメージの生成

```
cd covid19-aichi-tools
docker build . -t covid19/tool

...数分かかります...

Successfully built xxxxxxxx
Successfully tagged covid19/tool:latest
```

``docker images`` で、本当に作成できたか確認できます。

##  4. Docker コンテナを実行

```
docker run -it -v C:\dev\covid19-aichi-tools\data:/covid19/data covid19/tool
```

■実行ログ
```
--2020-05-05 02:46:00--  https://docs.google.com/spreadsheets/d/1DdluQBSQSiACG1CaIg4K3K-HVeGGThyecRHSA84lL6I/export?format=csv&gid=1019512361
docs.google.com (docs.google.com) をDNSに問いあわせています... 172.217.161.78, 2404:6800:4004:80b::200e
docs.google.com (docs.google.com)|172.217.161.78|:443 に接続しています... 接続しました。
HTTP による接続要求を送信しました、応答を待っています... 200 OK
長さ: 特定できません [text/csv]
`/covid19/data/main_summary_history.csv' に保存中

/covid19/data/main_summary_histor     [ <=>                                                         ]   5.69K  --.-KB/s 時間 0.002s

2020-05-05 02:46:01 (2.82 MB/s) - `/covid19/data/main_summary_history.csv' へ保存終了 [5822]

/covid19/data/data.json  /covid19/data/inspections_summary.csv  /covid19/data/main_summary_history.csv  /covid19/data/patients.csv
PS C:\dev\covid19-aichi-tools>
```

■出力物

``C:\dev\covid19-aichi-tools\data`` に、以下のファイルが作成・更新されます。

- data.json
- inspections_summary.csv
- main_summary_history.csv
- patients.csv
- source.xlsx

## 5. Docker イメージを削除

```
docker rmi covid19/tool --force
```

## 6. (おまけ)スクリプトを差し替えて再実行したい

Docker イメージが生成された後では、スクリプトは既にイメージ内にコピーされているので、clone したレポジトリ中のソースコードを変更して ``docker run`` しても、その変更は適用されません。

``docker rmi`` でイメージを削除して、``docker build`` からやり直せば、コードの変更が適用されます。

あるいは、

```
docker run -it -v C:\dev\covid19-aichi-tools\data:/covid19/data -v C:\dev\covid19-aichi-tools\build_json.py:/covid19/build_json.py covid19/tool
```

のように、 ``-v`` オプションを追加して、変更したスクリプトを docker コンテナにマウント(上書き)した状態で実行すると、ソースコードの変更が適用できます。

ただし、``pip install`` で新たなライブラリが必要な場合には、``requirements.txt`` にそれを追加した上で、イメージの生成からやり直す必要があります。