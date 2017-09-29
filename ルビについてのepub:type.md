村田試案


# 1. ルビ用のepub:type属性値

* `<ruby epub:type="ruby-phonetics-primary">...`
  読みを表す主要なルビ
* `<ruby epub:type="ruby-phonetics-secondary">...`
  読みを表す補足のルビ
* `<ruby epub:type="ruby-note">...`
  読み以外の注を表すルビ

備考: このコンベンションに従っていることをOPF中で明示する手段を
導入すべきかも知れない。

# 2. 期待されるEPUBリーダの動作

## 1) 表示のとき

ルビの表示について三つのモードを設ける。

* ruby-noteのみ表示
* ruby-noteとruby-phonetics-primaryのみ表示
* ruby-noteとruby-phonetics-primaryとruby-phonetics-secondaryのすべてを表示

## 2) 読み上げのとき

- ruby-phonetics-primaryかruby-phonetics-secondaryが指定されたルビ

本文とルビとで合わせて一度しか読み上げない。

- ruby-noteが指定されたルビ

本文とルビとで二回読み上げる。

# 3. EPUB出版物の準備

## 1) 教科書をEPUB化する

紙の教科書にもともとあるルビ（これは読みを表す）はruby-phonetics-primaryを付け、
EPUB化のとき追加されたルビにはruby-phonetics-secondaryを付ける
noteに相当するルビはない

## 2) もともとルビがついている原書を弱視者の邪魔にならないように表現する

選択肢1: EPUB化の時点で邪魔になるルビは削除する（読み以外の注を表すルビに
ついては本文に組み込んでもよい）

選択肢2: EPUBリーダがruby-phonetics-*は隠してくれることに期待し、
epub:typeをちゃんと付ける（読み以外の注を表すルビについては本文に組み
込んでもよい）
