村田試案
<p xmlns:dct="http://purl.org/dc/terms/" xmlns:vcard="http://www.w3.org/2001/vcard-rdf/3.0#">
  <a rel="license"
     href="http://creativecommons.org/publicdomain/zero/1.0/">
    <img src="http://i.creativecommons.org/p/zero/1.0/88x31.png" style="border-style: none;" alt="CC0" />
  </a>
  <br />
  <a rel="dct:publisher"
     href="https://github.com/Advanced-Publishing-Laboratory/A11Y">
    <span property="dct:title">APL</span></a>は
  <span property="dct:title">この文書「ルビについてのepub:type」</span>すべての著作権を放棄する。
この文書は
<span property="vcard:Country" datatype="dct:ISO3166"
      content="JP" about="https://github.com/Advanced-Publishing-Laboratory/A11Y">
  日本</span>で出版された。
</p>

改定方針: どうしても決めたいことだけを決める。総ルビとパラルビの使い分けをしたいことはあるがclass属性なりalternate style tagに任せる。


# 1. ルビ用のepub:type属性値

* <s>`<ruby epub:type="ruby-phonetics-primary">...`
  読みを表す主要なルビ</s>
* <s>`<ruby epub:type="ruby-phonetics-secondary">...`
  読みを表す補足のルビ</s>
* `<ruby epub:type="ruby-note">...`
  読み以外の注を表すルビ

<s>指定されていない場合は、ruby-phonetics-primaryが指定されているものとみなす。</s>
指定されていない場合は、 読みを表すルビとみなす。

備考: このコンベンションに従っていることをOPF中で明示する手段を
導入すべきかも知れない。

# 2. 期待されるEPUBリーダの動作

## 1) 表示のとき

ruby-noteが指定されているrubyだけを表示し、それ以外のrubyは表示しないというモードを備えるリーダがあるかも知れない。

<s>ルビの表示について三つのモードを設ける（現実には、実質的に三番目のモードしかサポートしないリーダが多いだろう）。</s>

<s>* ruby-noteのみ表示</s>
<s>* ruby-noteとruby-phonetics-primaryのみ表示</s>
<s>* ruby-noteとruby-phonetics-primaryとruby-phonetics-secondaryのすべてを表示</s>

## 2) 読み上げのとき

<s>- ruby-phonetics-primaryかruby-phonetics-secondaryが指定されたルビ</s>

<s>本文とルビとで合わせて一度しか読み上げない。</s>

<s>- ruby-noteが指定されたルビ</s>

<s>本文とルビとで二回読み上げる。</s>

ruby-noteが指定されているルビは読み上げ、それ以外のルビは読み上げないというモードを備えるリーダがあるかも知れない。

# 3. EPUB出版物の準備

## 1) 教科書をEPUB化する

<s>紙の教科書にもともとあるルビ（これは読みを表す）はruby-phonetics-primaryを付け、
EPUB化のとき追加されたルビにはruby-phonetics-secondaryを付ける。</s>
noteに相当するルビはない。

## 2) もともとルビがついている原書を弱視者の邪魔にならないように表現する

選択肢1: EPUB化の時点で邪魔になるルビは削除する（読み以外の注を表すルビに
ついては本文に組み込んでもよい）。

<s>選択肢2: EPUBリーダがruby-phonetics-*は隠してくれることに期待し、
epub:typeをちゃんと付ける（読み以外の注を表すルビについては本文に組み
込んでもよい）。</s>

## 3) 総ルビとパラルビの両方を一つのEPUB出版物で表現する

<s>パラルビ表示のときに表示するルビにはruby-phonetics-primaryを指定し
総ルビ表示のときだけ表示するルビにはruby-phonetics-secondaryを付ける。</s>