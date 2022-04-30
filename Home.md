Welcome to the easy-attendance wiki!

## はじめに
プラグイン開発を行う際に見るべきサイト

[WordPressのプラグイン公開はSubversion！その手順を公開](https://wp-master.club/upload_plugin_subversion)

[プラグインの宣伝と登録](https://wpdocs.osdn.jp/%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E7%99%BB%E9%8C%B2%E3%81%A8%E5%AE%A3%E4%BC%9D)

## 国際化対応メモ
* 前準備として翻訳対象を'__('でくくっておく
* poedit（無料版）ダウンロード
* https://github.com/fxbenard/Blank-WordPress-Pot（potファイルの元ネタ）からzipをダウンロード
* 解凍したものからBlank-WordPress.potをプラグイン名にリネームしplugins/{対象}/languages配下に入れる
* poeditで開く->エラーになるが正しい動き（画像参照）
* ソースから抽出を選択

## バージョンアップの方法
* 前準備として翻訳対象を'__('でくくっておく

## （参考）ダッシュアイコン
https://developer.wordpress.org/resource/dashicons/#welcome-add-page

easy attendanceはこれを使用した

https://developer.wordpress.org/resource/dashicons/#calendar

## readme validator
https://ja.wordpress.org/plugins/developers/readme-validator/

## 新規の登録先
https://ja.wordpress.org/plugins/developers/add/

## バージョンアップ時のtag規則
https://developer.wordpress.org/plugins/wordpress-org/how-to-use-subversion/#tags

## プラグイン画像のサイズ
https://developer.wordpress.org/plugins/wordpress-org/plugin-assets/
* banner-772x250.png
* icon-256x256.png

## 参考
wp-to-trrello
https://plugins.svn.wordpress.org/wp-to-trello 

## アップデートの方法
* 基本はsvnでの作業
* trunkがメインブランチのようなもの
* trunkで作業してリリースできそうになったらtagsにtrunkをコピーする（svn cp trunk tags/1.1.0）
* コミット（svn commit -m "Tag　1.1.0"）



