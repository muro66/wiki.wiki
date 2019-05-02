色々調べた結果、手持ちのPCのCPU(Core i7 3770K)では仮想化（virtualization）が対応しておらず、無理だとわかった。


![docker_for_windows_error1](https://github.com/muro66/wiki/blob/master/images/docker_for_windows_error1.png?raw=true)

というエラーメッセージが出現しました。windows10proです（homeだと物理的にDocker無理みたいな話をききました）

で、Windows10でBiOSにたどり着く方法は機種依存らしく手持ちの貸与PC(VAIO)だと、電源を切り、電源ボタンを押さずにassistボタンを押すとBIOSに辿りつけました。
で、virtualizationをenableにしました。

　Intel VT／AMD-Vは、対応したプロセッサであっても、UEFI／BIOSで無効化されていることもある。このような場合、UEFI／BIOSセットアップ画面を開き、該当する項目を「Enabled」にする必要がある。Intel VT／AMD-Vを有効化する方法は、UEFI／BIOSごとに異なるので、マニュアルなどを参照してほしい。

![dd](https://image.itmedia.co.jp/ait/articles/1806/25/wi-win10enablehyperv01.png)

この中でIntel VT-xは、最近のIntelプロセッサでは、ほぼすべてのプロセッサでサポートされています。一方、Intel VT-dはCore i5以上のシリーズに限られています。Core i5以上でも必ずサポートされているわけではなく、Core i7 3770Kのような、Kシリーズのプロセッサではサポートされていません。

もう一つ、以下リンクに従ってdata execution protectionを無効にする設定にあたるものと思われる「署名なしドライバ をインストールする方法」を実施。
http://pasofami.game.coocan.jp/Win10_DrvIns.htm

あと同じく参加者のさらに進んだお方からの情報↓。

docker for windows で docker runするときにディレクトリマウントできないよ問題ですが、docker自体のsetting→Shared DrivesでCドライブとかにチェック入れてやらないとできないようでした。デフォルトでチェックついてないのでご注意ください。