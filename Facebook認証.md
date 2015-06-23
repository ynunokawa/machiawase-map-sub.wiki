## Facebook認証

### 一番簡単なFacebookログイン(OAuth2)の実装方法

* Facebook Developers ページ

https://developers.facebook.com/apps/

1. [My Apps]でアプリを登録
1. アプリのDashboard画面から[Getting Started]ボタンをクリック
1. ウェブサイト(WWW)を選択
1. 何もせず[次へ]
1. [次のステップ]セクションにある[ログイン]を選択
1. [Quickstart]のコードをコピペ
1. {your-app-id}に登録したアプリIDを上書き

これだけでFacebookログイン ボタンが実装される。

### Facebookログイン時のPermissionについて

* <fb:login-button>を使う場合

scope属性にPermissionを指定

`<fb:login-button scope="public_profile,email,user_friends,read_mailbox" onlogin="checkLoginState();"><fb:login-button>`

* Facebook SDKのloginメソッドを使う場合

scopeパラメーターにPermissionを指定

    FB.login(function(response) {
      statusChangeCallback(response);
    }, {scope: 'public_profile, user_friends, read_mailbox, read_page_mailboxes, manage_pages'});

* Graph API 2.0からPermissionの制限がきつくなった

「公開プロフィール情報（public_profile）」「メールアドレス（email）」「いいね！リスト（user_likes）」「友達リスト（user_friends）」以外のPermissionは、全て申請をして受理されないと使えなくなった。

参考：http://snowadays.jp/2014/05/2762

* デフォルトではない制限化のPermissionの利用

公式に利用：申請が必要。「申請は基本的には7営業日以内、一部の権限については14営業日以内での承認。」らしい。

開発時に利用：登録したアプリのページの[Roles]から[テスト担当者]にPermissionを通したいユーザーを追加