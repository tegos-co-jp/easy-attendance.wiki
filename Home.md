Welcome to the easy-attendance wiki!

## はじめに
プラグイン開発を行う際に見るべきサイト

[WordPressのプラグイン公開はSubversion！その手順を公開](https://wp-master.club/upload_plugin_subversion)

[プラグインの宣伝と登録](https://wpdocs.osdn.jp/%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E7%99%BB%E9%8C%B2%E3%81%A8%E5%AE%A3%E4%BC%9D)

## 国際化対応メモ
* 前準備として翻訳対象を'__('でくくっておく
* poedit（無料版）ダウンロード
* [https://github.com/fxbenard/Blank-WordPress-Pot](https://github.com/fxbenard/Blank-WordPress-Pot)
　　　　potファイルの元ネタからzipをダウンロード
* 解凍したものからBlank-WordPress.potをプラグイン名にリネームしplugins/{対象}/languages配下に入れる
* poeditで開く->エラーになるが正しい動き（画像参照）
* ソースから抽出を選択
<img width="1029" alt="image" src="https://user-images.githubusercontent.com/92899345/168233707-49607c26-b8b9-4681-9664-b712ac914333.png">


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
* 普段はdockerの下で作業して行けそうだったらtrunkに上げて「svn commit -m "※readmeのバージョン記載と同じにしてます"」
* trunkで作業してリリースできそうになったらtagsにtrunkをコピーする（svn cp trunk tags/1.1.0）
* コミット（svn commit -m "Tag　1.1.0"）
* しばらくすると公式に反映される。
![image](https://user-images.githubusercontent.com/92899345/170155038-32786c50-fb48-435b-8e35-18ad616ea5d4.png)


## wordpressのバージョンが上がってテストしたとき
* readme.txtの「Tested up to: X.X」をテストしたバージョンに変更する
* 後は通常のアップデートと同じ



***
## レビュー時指摘事項

`Hello Tegos Developer,

There are issues with your plugin code preventing it from being approved immediately. We have pended your submission in order to help you correct all issues so that it may be approved and published.

We ask you read this email in its entirety, address all listed issues, and reply to this email with your corrected code attached (or linked). You have three (3) months to make all corrections, before your plugin will be rejected. Even so, as long as you reply to this email, we will be able to continue with your review and eventually publish your code.

Remember in addition to code quality, security and functionality, we require all plugins adhere to our guidelines. If you have not yet, please read them:

https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/

We know it can be long, but you must follow the directions at the end as not doing so will result in your review being delayed. It is required for you to read and reply to these emails, and failure to do so will result in significant delays with your plugin being accepted.

Finally, should you at any time wish to alter your permalink (aka the plugin slug), you must explicitly tell us what you want it to be. Just changing the display name is not sufficient, and we require to you clearly state your desired permalink. Remember, permalinks cannot be altered after approval.

Be aware that you will not be able to submit another plugin while this one is being reviewed.

## Incorrect Stable Tag

In your readme, your 'Stable Tag' does not match the Plugin Version as indicated in your main plugin file.

Readme:

easy-attendance/readme.txt:8:Stable tag: 1.0

Plugin File:

easy-attendance/easy-attendance.php:6:Version: 0.0.1

Your Stable Tag is meant to be the stable version of your plugin, not of WordPress. For your plugin to be properly downloaded from WordPress.org, those values need to be the same. If they're out of sync, your users won't get the right version of your code.

We recommend you use Semantic Versioning (aka SemVer) for managing versions:

https://en.wikipedia.org/wiki/Software_versioning
https://semver.org/

Please note: While currently using the stable tag of trunk currently works in the Plugin Directory, it's not actually a supported or recommended method to indicate new versions and has been known to cause issues with automatic updates.

We ask you please properly use tags and increment them when you release new versions of your plugin, just like you update the plugin version in the main file. Having them match is the best way to be fully forward supporting.

## Generic function/class/define/namespace names

All plugins must have unique function names, namespaces, defines, and class names. This prevents your plugin from conflicting with other plugins or themes. We need you to update your plugin to use more unique and distinct names.

A good way to do this is with a prefix. For example, if your plugin is called "Easy Custom Post Types" then you could use names like these:

function ecpt_save_post()
define( ‘ECPT_LICENSE’, true );
class ECPT_Admin{}
namespace EasyCustomPostTypes;

Don't try to use two (2) or three (3) letter prefixes anymore. We host nearly 100-thousand plugins on WordPress.org alone. There are tens of thousands more outside our servers. Believe us, you’re going to run into conflicts.

You also need to avoid the use of __ (double underscores), wp_ , or _ (single underscore) as a prefix. Those are reserved for WordPress itself. You can use them inside your classes, but not as stand-alone function.

Please remember, if you're using _n() or __() for translation, that's fine. We're only talking about functions you've created for your plugin, not the core functions from WordPress. In fact, those core features are why you need to not use those prefixes in your own plugin! You don't want to break WordPress for your users.

Related to this, using if (!function_exists(‘NAME ‘)) { around all your functions and classes sounds like a great idea until you realize the fatal flaw. If something else has a function with the same name and their code loads first, your plugin will break. Using if-exists should be reserved for shared libraries only.

Remember: Good prefix names are unique and distinct to your plugin. This will help you and the next person in debugging, as well as prevent conflicts.

Example(s) from your plugin:

easy-attendance/class.easy-attendance-post.php:159: $title = $_POST[$_postmeta_name].' '.$_POST[$_postmeta_date].' '.$_POST[$_postmeta_time_start].'-'.$_POST[$_postmeta_time_end];
easy-attendance/class.easy-attendance-post.php:286: $my_data = $_POST[$_postmeta_name] ;

## Variables and options must be escaped when echo'd

Much related to sanitizing everything, all variables that are echoed need to be escaped when they're echoed, so it can't hijack users or (worse) admin screens. There are many esc_*() functions you can use to make sure you don't show people the wrong data, as well as some that will allow you to echo HTML safely.

At this time, we ask you escape all $-variables, options, and any sort of generated data when it is being echoed. That means you should not be escaping when you build a variable, but when you output it at the end. We call this 'escaping late.'

Besides protecting yourself from a possible XSS vulnerability, escaping late makes sure that you're keeping the future you safe. While today your code may be only outputted hardcoded content, that may not be true in the future. By taking the time to properly escape when you echo, you prevent a mistake in the future from becoming a critical security issue.

This remains true of options you've saved to the database. Even if you've properly sanitized when you saved, the tools for sanitizing and escaping aren't interchangeable. Sanitizing makes sure it's safe for processing and storing in the database. Escaping makes it safe to output.

Also keep in mind that sometimes a function is echoing when it should really be returning content instead. This is a common mistake when it comes to returning JSON encoded content. Very rarely is that actually something you should be echoing at all. Echoing is because it needs to be on the screen, read by a human. Returning (which is what you would do with an API) can be json encoded, though remember to sanitize when you save to that json object!

There are a number of options to secure all types of content (html, email, etc). Yes, even HTML needs to be properly escaped.

https://developer.wordpress.org/plugins/security/securing-output/

Remember: You must use the most appropriate functions for the context. There is pretty much an option for everything you could echo. Even echoing HTML safely.

Example(s) from your plugin:

easy-attendance/templates/single-tegos.php:12: echo "<dt>$title</dt><dd>$value</dd>";

## Generic function/class/define/namespace names

All plugins must have unique function names, namespaces, defines, and class names. This prevents your plugin from conflicting with other plugins or themes. We need you to update your plugin to use more unique and distinct names.

A good way to do this is with a prefix. For example, if your plugin is called "Easy Custom Post Types" then you could use names like these:

function ecpt_save_post()
define( ‘ECPT_LICENSE’, true );
class ECPT_Admin{}
namespace EasyCustomPostTypes;

Don't try to use two (2) or three (3) letter prefixes anymore. We host nearly 100-thousand plugins on WordPress.org alone. There are tens of thousands more outside our servers. Believe us, you’re going to run into conflicts.

You also need to avoid the use of __ (double underscores), wp_ , or _ (single underscore) as a prefix. Those are reserved for WordPress itself. You can use them inside your classes, but not as stand-alone function.

Please remember, if you're using _n() or __() for translation, that's fine. We're only talking about functions you've created for your plugin, not the core functions from WordPress. In fact, those core features are why you need to not use those prefixes in your own plugin! You don't want to break WordPress for your users.

Related to this, using if (!function_exists(‘NAME ‘)) { around all your functions and classes sounds like a great idea until you realize the fatal flaw. If something else has a function with the same name and their code loads first, your plugin will break. Using if-exists should be reserved for shared libraries only.

Remember: Good prefix names are unique and distinct to your plugin. This will help you and the next person in debugging, as well as prevent conflicts.

Example(s) from your plugin:

easy-attendance/easy-attendance.php:82:define( 'TEGOS_TEST__VERSION', '0.0.1' );
easy-attendance/easy-attendance.php:83:define( 'TEGOS_TEST__MINIMUM_WP_VERSION', '5.7' );
easy-attendance/easy-attendance.php:84:define( 'TEGOS_TEST__PLUGIN_DIR', plugin_dir_path( __FILE__ ) );
easy-attendance/easy-attendance.php:85:define( 'TEGOS_TEST__PLUGIN_URL', plugins_url( '/', __FILE__ ) );
easy-attendance/easy-attendance.php:105: define('PLUGIN_NAME', 'easy-attendance');

easy-attendance/class.easy-attendance-post.php:291: function tegos_exportcsvdata() {
easy-attendance/class.easy-attendance-setting.php:3:class Tegos_Test_Setting {
easy-attendance/easy-attendance.php:34: class TEGOS {
easy-attendance/class.easy-attendance.php:3:class Tegos_Test {
easy-attendance/class.easy-attendance-post.php:3:class Tegos_Test_Post {
`

