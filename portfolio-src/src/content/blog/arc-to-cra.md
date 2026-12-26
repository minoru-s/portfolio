---
title: "Arcの移行先にCraを選んだ理由と、最初に変えた設定"
date: 2026-12-20
tags: ["ブラウザ", "Arc", "Cra", "Mac"]
summary: "ArcからCraに乗り換えて最初に戸惑ったのが、スペースをまたいだときのお気に入りの挙動とページ翻訳の遅さだった。両方とも設定で解決したので、移行手順やほかの使い勝手の違いもまとめておく。"
thumbnail: "/img/blog/arc-to-cra-cover.png"
draft: false
---

12月19日にArcを開いたら、画面の下にデータの移行を促す赤い帯が出ていた。残り3日と書いてある。

<a href="/portfolio/img/blog/arc-sunset.png" aria-label="移行期限まであと3日と表示されたArcの画面を拡大" style="display:block;max-width:3104px;margin:1.5rem auto;" target="_blank" rel="noopener"><img src="/portfolio/img/blog/arc-sunset.png" alt="移行期限まであと3日と表示されたArcの画面" width="3104" height="1804" loading="lazy" decoding="async" style="display:block;width:100%;height:auto;margin:0 auto;" /></a>

[Arcのサービス終了は2026年12月22日](https://arc.net/)。移行先の候補だったDiaと[Cra](https://crabrowser.app/)を両方入れて使ってみた。今のところ、自分はCraに落ち着きそうだ。

## Arcで気に入っていたところ

- 1つのウィンドウで用途ごとに**スペース**を切り替えられる
- 開きっぱなしのタブを**自動でアーカイブ**してくれる

Chromeをメインで使っていた頃は、用途ごとにウィンドウを分けて、それぞれのウィンドウでタブを大量に開いていた。ウィンドウが増えると重いし、何よりデスクトップがとっ散らかるのが嫌だった。

Arcにしてからはウィンドウ1つで済むようになった。サイドバーの下に並んでいるアイコンを押すと、スペースごとにタブがごっそり入れ替わる。

## Craを選んだ理由

移行先でもスペースと自動アーカイブは欲しい。あとは自作のChrome拡張があるので、これもそのまま使いたかった。

[Zen](https://docs.zen-browser.app/faq)も気になっていたけど、FirefoxベースなのでChrome拡張が使えない。Arcの開発元が勧めているDiaは実際に使ってみたところ、自分にはちょっとAIの主張が強くて使いづらかった。

[Cra](https://crabrowser.app/)はArcの使い勝手を再現しようというプロジェクトで、スペースも自動アーカイブもある。ChromiumベースなのでChrome拡張も使える。

<a href="/portfolio/img/blog/arc-to-cra.png" aria-label="Dockに並ぶArcとCraを拡大" style="display:block;max-width:340px;margin:1.5rem auto;" target="_blank" rel="noopener"><img src="/portfolio/img/blog/arc-to-cra.png" alt="Dockに並ぶArcとCra" width="452" height="306" loading="lazy" decoding="async" style="display:block;width:100%;height:auto;margin:0 auto;" /></a>

移行時に使ったのはMac版のCra 1.0.2。スクショは当時のものなので英語だが、[1.0.5からは日本語でも使える](#メニューや設定が日本語に対応した)。

## Arcからの移行

[Craをダウンロード](https://crabrowser.app/download)して初回起動時にArcを選ぶと、インポートするスペースを選べる。対応OSはmacOS 14以降。初回に飛ばしてしまった場合は、メニューバーの「Cra → Import from Arc or Dia…」から同じことができる。

<a href="/portfolio/img/blog/cra-import-arc.jpg" aria-label="Craのインポート画面でArcを選択したところを拡大" style="display:block;max-width:1856px;margin:1.5rem auto;" target="_blank" rel="noopener"><img src="/portfolio/img/blog/cra-import-arc.jpg" alt="Craのインポート画面でArcを選択したところ" width="1856" height="1088" loading="lazy" decoding="async" style="display:block;width:100%;height:auto;margin:0 auto;" /></a>

フォルダやピン留めしたタブに加えて、開きっぱなしだったタブまで元のスペースに入ってくる。Chrome拡張も選んで移せるが、各拡張の設定は引き継がれない。

自分は念のため、Arcの「Settings → Advanced → Export Data」からタブの一覧も保存しておいた。`Arc Data Export.md` というファイルに、スペースごとにリンクが書き出される。[移行先が決まっていなくてもできる](https://resources.arc.net/hc/en-us/articles/25583851606039-How-Do-I-Export-My-Data-from-Arc)ので、Arcを起動できるうちに保存しておくと安心だ。

CraはMacに残っているArcのデータを直接読んでくれるので、このMarkdownはあくまで自分用の控え。[Craの公式ガイド](https://crabrowser.app/move-from-arc)によると、12月22日を過ぎてArcが起動できなくなっても、Macにデータが残っていればインポートできるそうだ。

## ArcとCraを並べてみた

どれくらい似ているか気になったので、両方で同じスペースを開いて、ChatGPTの一時チャットを表示してみた。

<a href="/portfolio/img/blog/arc-cra-compare.html" aria-label="ウィンドウ全体を見比べる" style="display:block;max-width:436px;margin:1.5rem auto;"><img src="/portfolio/img/blog/arc-cra-sidebars.svg" alt="左がArc、右がCra。同じスペースのサイドバーを並べた比較" width="484" height="842" loading="lazy" decoding="async" style="display:block;width:100%;height:auto;margin:0 auto;" /></a>

インポートしたのでタブの並び順が同じなのは分かるけど、一番下のGrokまできれいに高さが揃っている。よく見ると「AI」の左にある吹き出しが、Arcは丸くてCraは四角い。

[ウィンドウ全体を切り替えて見比べる](/portfolio/img/blog/arc-cra-compare.html)

## 最初に変えた2つの設定

以下の太字の項目は、Craの設定画面で `⌘F` を押すと検索できる。

### スペース間でお気に入りのタブを共有する

上の比較画像で、サイドバーの上部にアイコンが8つ並んでいるのが「Favorites」（お気に入り）。

Arcではどのスペースからお気に入りを開いても同じタブを使えた。Craに移行したら、どのスペースにも同じアイコンが並んでいるのに、開いてみるとタブはスペースごとに別々だった。

「Settings → Tabs & Links → Behavior」の **Share Favorites across Spaces** をオンにしたら、Arcと同じ挙動になった。

<a href="/portfolio/img/blog/cra-share-favorites.jpg" aria-label="Tabs &amp; LinksのBehaviorでShare Favorites across Spacesをオンにした状態を拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1180/166;border-radius:10px;"><img src="/portfolio/img/blog/cra-share-favorites.jpg" alt="Tabs &amp; LinksのBehaviorでShare Favorites across Spacesをオンにした状態" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:146.44068%;height:auto;left:-38.47458%;top:-110.84337%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

共有されるのは同じプロファイル内のお気に入りで、スペースごとに違うサイトを登録していた場合は1つにまとまる。その下のピン留めタブ（Pinned Tabs）はスペースごとに分けたままにできる。

### ページ翻訳にGoogle翻訳を使う

英語のページを右クリックして翻訳すると、Arcではページの下の方までほぼ一瞬で日本語になっていた。Craだと上から順にちょっとずつ翻訳されていくので、長いページだと結構待たされる。

調べてみると、macOS 15以降のCraは、対応している言語の組み合わせなら標準で[Mac上の翻訳機能](https://crabrowser.app/release-notes/0-1-65-reader-translate-on-your-mac-safaris-engine-for-any-site)を使っているらしい。

「Settings → Privacy」の **Translate with Google** をオンにしたところ、自分の環境ではArcのときと同じくらいの速さで翻訳されるようになった。

<a href="/portfolio/img/blog/cra-translation.jpg" aria-label="PrivacyでTranslate with Googleをオンにした状態を拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1540/220;border-radius:10px;"><img src="/portfolio/img/blog/cra-translation.jpg" alt="PrivacyでTranslate with Googleをオンにした状態" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:112.20779%;height:auto;left:-6.10390%;top:-279.09091%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

この設定をオンにすると、翻訳するページの文章がGoogleに送られる。

## 自動アーカイブまでの時間

自分は24時間にしている。「Settings → Profiles」で使っているプロファイルを選び、**Archive tabs after** から変更できる。

<a href="/portfolio/img/blog/cra-auto-archive.jpg" aria-label="Profilesで自動アーカイブの時間を24 hoursに設定した状態を拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1080/105;border-radius:10px;"><img src="/portfolio/img/blog/cra-auto-archive.jpg" alt="Profilesで自動アーカイブの時間を24 hoursに設定した状態" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:160.00000%;height:auto;left:-50.00000%;top:-559.04762%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

対象はサイドバーの「Today」に入っているタブで、最後にそのタブを見てからの時間で決まる。アーカイブされたタブはコマンドバーで `View Archive` を検索すると確認できる。

Arcで選べた12時間、24時間、7日、30日に加えて、Craでは[90日と180日](https://crabrowser.app/release-notes/0-1-37-back-to-where-the-link-came-from)も選べる。

## 印刷プレビューとPDF保存

WebページをPDFで保存するとき、Arcでは `⌘P` を押して、Chromeでおなじみの印刷プレビューから「PDF に保存」を選んでいた。

Craで `⌘P` を押すと、Mac標準のプリント画面がいきなり出てくる。最初はこれでPDFに保存できなくなったかと思ったが、[左下の「PDF」から「PDFとして保存」](https://support.apple.com/ja-jp/guide/mac-help/mh35838/mac)を選べばちゃんと保存できる。

自分はいつもの印刷プレビューを出したかったので、表示中のページで `window.print()` を呼ぶだけのChrome拡張を用意した。

Craの「Settings → Shortcuts」で「Print」を `⌥⇧P`（Option＋Shift＋P）に変更し、`chrome://extensions/shortcuts` で空いた `⌘P` を拡張機能に割り当てている。

<a href="/portfolio/img/blog/cra-print-shortcut.jpg" aria-label="PrintにOption＋Shift＋Pを割り当てたCraのショートカット設定を拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1048/334;border-radius:10px;"><img src="/portfolio/img/blog/cra-print-shortcut.jpg" alt="PrintにOption＋Shift＋Pを割り当てたCraのショートカット設定" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:164.88550%;height:auto;left:-8.96947%;top:-95.20958%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

## Arcを使っていた頃より便利になったところ

### Webサイトをアプリとしてインストールできる

これは使い始めてから気づいたのだが、CraはPWAにも対応している。アプリにしたいサイトを開いて、[File → Install Page as App…](https://crabrowser.app/release-notes/0-1-64-websites-as-apps-agents-in-the-sidebar) を選ぶと、そのサイト専用のウィンドウとDockアイコンができる。

例えばチャットをアプリにしておくと、Macのアプリ切り替え画面にもCraとは別に表示される。

### 同じスペースで複数のアカウントを使い分けられる

例えば、大学用と個人用のアカウントで同じサービスを開きたいとき、Arcではプロファイルを分ける方法があった。Craなら同じスペースに両方のアカウントの画面を並べられる。

タブを右クリックして「Move to Container」から[コンテナ](https://crabrowser.app/release-notes/1-0-0-cra-1-0)を選ぶと、Cookieなどの保存先が分かれる。例えば片方だけ「Work」に移して、大学のアカウントでログインすればいい。今のところ、この機能が使えるのは「Default」プロファイルのスペースに限られる。

<a href="/portfolio/img/blog/cra-containers.jpg" aria-label="Craで選べるPersonal、Work、Banking、Shoppingの4つのコンテナを拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1188/502;border-radius:10px;"><img src="/portfolio/img/blog/cra-containers.jpg" alt="Craで選べるPersonal、Work、Banking、Shoppingの4つのコンテナ" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:145.45455%;height:auto;left:-37.87879%;top:-77.29084%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

### 4つのページを2行2列で表示できる

Arcで4ページを横に並べると、1ページあたりの幅は画面の4分の1になる。MacBookの画面でこれをやるとなかなか厳しい。

Craでは「Settings → Tabs & Links → Views」の **Show four panes as a grid** をオンにすると、[田の字に4分割](https://crabrowser.app/release-notes/0-1-65-reader-translate-on-your-mac-safaris-engine-for-any-site)できる。製品のスペック表を何枚か開いて見比べるときなんかは、この方が見やすい。

<a href="/portfolio/img/blog/cra-split-grid.jpg" aria-label="Split Viewで青く強調されたShow four panes as a gridの位置。スイッチはオンにする前の状態を拡大" style="display:block;max-width:1728px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1180/752;border-radius:10px;"><img src="/portfolio/img/blog/cra-split-grid.jpg" alt="Split Viewで青く強調されたShow four panes as a gridの位置。スイッチはオンにする前の状態" width="1728" height="1300" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:146.44068%;height:auto;left:-38.47458%;top:-70.47872%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

### メニューや設定が日本語に対応した

この記事を書いた6日後、[12月26日のアップデート（Cra 1.0.5）](https://crabrowser.app/release-notes/1-0-5-french-japanese-and-ukrainian-and-hundreds-of-fixes)で、メニューや設定画面が日本語に対応した。

上で紹介した「最初に変えた2つの設定」も、日本語だとこうなっている。

- Share Favorites across Spaces → **お気に入りをスペース間で共有**
- Translate with Google → **Googleで翻訳**

Arcは最後まで英語のまま使っていたので、こういう細かい設定まで日本語で読めるのはありがたい。これはArcと比べても明確な進歩だと思う。

## 使ってみた感想

最初はお気に入りの挙動と翻訳の遅さが結構気になっていたけど、どちらも設定で変えられた。自分と同じように、Arcのスペースと自動アーカイブが気に入っていて、Chrome拡張も使い続けたい人にはCraがおすすめ。

<h2 id="2026年12月23日-追記" style="display:flex;align-items:center;gap:0.8rem;flex-wrap:wrap;margin:clamp(3.5rem,8vw,5rem) 0 1.25rem;padding-top:clamp(1.75rem,4vw,2.25rem);border-top:2px solid #a69bc4;line-height:1.5;"><span style="background:#60459b;color:#fff;border-radius:6px;padding:0.22em 0.7em;font-size:1rem;font-weight:700;letter-spacing:0.08em;">追記</span> <time datetime="2026-12-23" style="color:#574f6a;font-size:0.9375rem;font-weight:500;font-variant-numeric:tabular-nums;">2026年12月23日</time></h2>

Arcの最後を見届けた。

冒頭のスクショで「あと3日」と出ていた画面下の赤い帯は、12月20日には「あと2日」、21日には「明日が最終日です」に変わった。

<a href="/portfolio/img/blog/arc-two-days.png" aria-label="12月20日、データの移行期限まであと2日と表示されたArcを拡大" style="display:block;max-width:3104px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1128/160;border-radius:10px;"><img src="/portfolio/img/blog/arc-two-days.png" alt="12月20日、データの移行期限まであと2日と表示されたArc" width="3104" height="1804" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:275.17730%;height:auto;left:-50.35461%;top:-922.50000%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

<a href="/portfolio/img/blog/arc-tomorrow.png" aria-label="12月21日、翌日が最終日だと知らせる赤い帯を拡大" style="display:block;max-width:3104px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1128/160;border-radius:10px;"><img src="/portfolio/img/blog/arc-tomorrow.png" alt="12月21日、翌日が最終日だと知らせる赤い帯" width="3104" height="1804" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:275.17730%;height:auto;left:-50.35461%;top:-922.50000%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

その21日の夜、翌日には使えなくなるArcを1.177.0から1.178.2にアップデートした。

<a href="/portfolio/img/blog/arc-update-178.png" aria-label="12月21日23時5分、Arc 1.178.2へのアップデート案内を拡大" style="display:block;max-width:1608px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1384/836;border-radius:10px;"><img src="/portfolio/img/blog/arc-update-178.png" alt="12月21日23時5分、Arc 1.178.2へのアップデート案内" width="1608" height="1060" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:116.18497%;height:auto;left:-8.09249%;top:-9.09091%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

左下に「Update Complete!」と出ているすぐ横で、明日で使えなくなると念を押されている。

<a href="/portfolio/img/blog/arc-updated.png" aria-label="12月21日23時7分、アップデート完了の通知と最終日の案内が並んだ画面を拡大" style="display:block;max-width:3104px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:1350/284;border-radius:10px;"><img src="/portfolio/img/blog/arc-updated.png" alt="12月21日23時7分、アップデート完了の通知と最終日の案内が並んだ画面" width="3104" height="1804" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:229.92593%;height:auto;left:-8.29630%;top:-483.09859%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

12月22日の朝、Arcで[Arcの公式サイト](https://arc.net/)を開いてみた。

<a href="/portfolio/img/blog/arc-farewell.png" aria-label="12月22日10時16分、いつものサイドバーの横に表示された「A farewell to Arc」を拡大" style="display:block;max-width:3104px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:2880/1580;border-radius:10px;"><img src="/portfolio/img/blog/arc-farewell.png" alt="12月22日10時16分、いつものサイドバーの横に表示された「A farewell to Arc」" width="3104" height="1804" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:107.77778%;height:auto;left:-3.88889%;top:-4.81013%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

日付が変わって23日の0時35分には、いつものサイドバーもタブもなくなっていて、左側に「Thank you for using Arc」、右側には手書きのサインがずらっと並んでいた。

<a href="/portfolio/img/blog/arc-thank-you.png" aria-label="12月23日0時35分、Arcの利用終了後の画面を拡大" style="display:block;max-width:2784px;margin:1.5rem auto;" target="_blank" rel="noopener"><span style="display:block;position:relative;overflow:hidden;aspect-ratio:2560/1600;border-radius:10px;"><img src="/portfolio/img/blog/arc-thank-you.png" alt="12月23日0時35分、Arcの利用終了後の画面" width="2784" height="1824" loading="lazy" decoding="async" style="position:absolute;display:block;max-width:none;width:108.75000%;height:auto;left:-4.37500%;top:-4.75000%;margin:0;border:none;box-shadow:none;border-radius:0;" /></span></a>

この記事を読み返してみると、Arcそっくりのブラウザに乗り換えた上に、印刷画面をArcと同じにするためにわざわざChrome拡張まで用意している。我ながら、よっぽどArcが好きだったんだなと思う。

今までありがとう、Arc。
