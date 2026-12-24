# saka:retalk

Android 8.0 以降向けの、端末内のトーク履歴を読む個人用ビューアです。過去のメッセージを当時の時刻に通知したり、手元の音声や動画で着信を再現したりできます。相手からの新着や実際の通話ではありません。

## ダウンロード

**最新版（プレリリース）：v1.0.0-beta.2**

[最新版のリリースを開く](https://github.com/retalk-studio/saka-retalk-release/releases/tag/v1.0.0-beta.2) → Assets → **[saka-retalk-1.0.0-beta.2.apk](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.2/saka-retalk-1.0.0-beta.2.apk)** を選択してください。履歴データは付属しません。インストール前に[利用条件](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.2/TERMS.md)と[ファイルの確認方法](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.2/SECURITY.md)をご確認ください。

初回ベータ版から更新する際は、旧版を削除せずにAPKを上書きインストールしてください。署名が一致しない場合は更新を中止してください。

版ごとの配布ファイル確認情報：

- v1.0.0-beta.2（最新版）：[SHA256SUMS.txt](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.2/SHA256SUMS.txt) ・ [SIGNER.txt](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.2/SIGNER.txt)
- [v1.0.0-beta.1（初回ベータ版・旧版）](https://github.com/retalk-studio/saka-retalk-release/releases/tag/v1.0.0-beta.1)：[SHA256SUMS.txt](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.1/SHA256SUMS.txt) ・ [SIGNER.txt](https://github.com/retalk-studio/saka-retalk-release/releases/download/v1.0.0-beta.1/SIGNER.txt)

mainブランチにある[SHA256SUMS.txt](SHA256SUMS.txt)は初回ベータ版（v1.0.0-beta.1）の配布時のファイル専用です。更新されたmainのREADMEの照合には使用せず、ダウンロードした版のリリースに添付された確認情報を使用してください。

## ご利用の前に

自分で作成したデータや、複製・保存・外部アプリでの利用が認められているデータだけを読み込んでください。読み込み時に端末内にコピーを作成します。配信元が保存や外部利用を禁じているコンテンツは対象外です。既にファイルを持っていることや、サービスを有料で契約していることだけで利用できるとは限りません。

本アプリは独立した非公式アプリです。各配信サービス、所属団体、出演者による提供・公認・提携を示すものではありません。実在の人物の写真、メッセージ、音声、動画は同梱していません。[利用条件](TERMS.md)により、個人間でもバックアップや内容のやり取りは禁止です。公開Issueにも添付しないでください。

## 読み込める形式

履歴は端末内で読み込みます。配信サービスへのログイン、データの取得、購読機能はありません。認証情報を含めないでください。

- ZIPまたは展開済みフォルダを選びます。ファイル名は「連番_種類_年月日時分秒_投稿者名.拡張子」です。例は「10_0_20251221081500_サンプル.txt」です。
- UTF-8の本文、JPEG・PNG・WebP、MP4、端末で再生できる音声を扱います。種類3の音声付きMP4はボイスとして扱います。本文内のWebリンクは外部アプリで開く前に確認します。専用のリンク形式、全バージョン、全端末での互換性は保証していません。
- 同名の投稿者は同じ人として扱います。入れ替え後は新しい履歴に含まれないメッセージが見えなくなるため、元データは別途保管してください。unknownなど同名のデータを混ぜないでください。
- 1回につき展開後最大4 GiB、30,000項目、12,000件、100人まで。本文は1件256 KiB、合計8 MiBまで。空き容量や画像サイズなどでも制限があります。
- 初回は利用条件を確認し、同意後に呼び名を入力し、履歴の読み込み後に写真と初回メッセージを確認します。受信と着信は「あとで」を選ぶとオフです。端末によって通知に遅れが生じます。
- 時刻がずれる場合はトーク一覧の歯車から「詳細設定」の「表示と配信に使う時刻」を確認してください。初期設定はファイル名の時刻に9時間加算します。

[プライバシー](PRIVACY.md) ・ [配布ファイルの確認と連絡方法](SECURITY.md)

初回画面または一覧の設定で、桜ピンク・水色・紫からアプリ全体のテーマカラーを選べます。

アプリ本体の色は一覧の設定から「アプリアイコン」で変更できます。

配布元の識別にはパッケージ名 io.github.retalkstudio.sakaretalk と署名証明書を併せて確認してください。ベータ版です。動作確認には自作のサンプルを推奨します。

[不具合・権利に関するお問い合わせ](SECURITY.md)
