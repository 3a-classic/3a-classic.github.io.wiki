# GithubPageにドメイン登録して、HTTPS通信をする

参考
[カスタムドメインの GitHub Pages で HTTPS を使う](http://qiita.com/superbrothers/items/95e5723e9bd320094537)

## 基本情報

github.ioはデフォルトのドメインでアクセスする分にはHTTPSに対応しているが、ドメインを変更すると、HTTPSが使用できなくなる。

今回は、github.ioでサイトを公開するにあたって、ドメイン (www.3a-classic.com) を登録したいので、3rd partyを使用してHTTPSを実現する。

構成としては以下のような感じになるようです。

[domain] -https-> cloudflare -http-> github.io

## Cloud Flare

参考
[公式ページ](https://www.cloudflare.com/)

* githubのページに「[CNAME](https://github.com/3a-classic/3a-classic.github.io/blob/master/CNAME)」 ファイルを登録する（ファイルの中身は、`www.3a-classic.com`）
CNAMEのファイルはgithubpageとして利用する全リポジトリに登録する。

* 作成されたNSサーバ2つをRoute53に登録する。
rootドメインに登録しないといけないようだった。（subdomainだけだとうまいこと動かなかった）

* `192.30.252.154`と`192.30.252.153`をCloud FlareのDNSにAレコードとして登録する。



どうやらHTTPSの反映までに最大24時間かかるらしい。
[Configuring CloudFlare’s Universal SSL](https://www.benburwell.com/posts/configuring-cloudflare-universal-ssl/)


## Route53

* NSレコード変更前

```
ns-715.awsdns-25.net. 
ns-345.awsdns-43.com. 
ns-1072.awsdns-06.org. 
ns-2030.awsdns-61.co.uk.
```

* NSレコード変更後
```
nick.ns.cloudflare.com.
pola.ns.cloudflare.com.
```