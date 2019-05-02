
![docker_for_windows_error1](https://github.com/muro66/wiki/blob/master/images/docker_for_windows_error1.png?raw=true)

というエラーメッセージが出現しました。windows10proです（homeだと物理的にDocker無理みたいな話をききました）

で、Windows10でBiOSにたどり着く方法は機種依存らしく手持ちの貸与PC(VAIO)だと、電源を切り、電源ボタンを押さずにassistボタンを押すとBIOSに辿りつけました。
で、virtualizationをenableにしました。

もう一つ、以下リンクに従ってdata execution protectionを無効にする設定にあたるものと思われる「署名なしドライバ をインストールする方法」を実施。
http://pasofami.game.coocan.jp/Win10_DrvIns.htm

あと同じく参加者のさらに進んだお方からの情報↓。

docker for windows で docker runするときにディレクトリマウントできないよ問題ですが、docker自体のsetting→Shared DrivesでCドライブとかにチェック入れてやらないとできないようでした。デフォルトでチェックついてないのでご注意ください。