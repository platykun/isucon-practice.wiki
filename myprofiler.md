# 実行結果サンプル

[[myprofiler_sample]]


# サーバサイド環境構築時コマンド

```
$ sudo -i -u isucon
$ sudo yum install wget
# wget https://github.com/KLab/myprofiler/releases/download/0.2/myprofiler.linux_amd64.tar.gz
$ tar xf myprofiler.linux_amd64.tar.gz
$ sudo mv myprofiler /usr/bin/myprofiler
```

# 実行時コマンド

`myprofiler -host=127.0.0.1 -user=isucon -password=isucon -interval=0.2 -delay=10 -top=30`

一行がとても長い時もあるので、そのときは以下のようにcutコマンドを使って文字を削ること  
`myprofiler -host=127.0.0.1 -user=isucon -password=isucon -interval=0.2 -delay=10 -top=30 | cut -b 1-200`

試してないが、ファイル出力でもOK