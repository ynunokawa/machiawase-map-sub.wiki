## Leaflet小ネタ

### ポップアップを複数表示

* L.Mapをオーバーライド

L.MapはデフォルトでopenPopup時にclosePopupする処理が記述されているので、これを消去すればOK。

    L.Map = L.Map.extend({
            openPopup: function(popup) {
                //        this.closePopup();  // just comment this
                this._popup = popup;
                return this.addLayer(popup).fire('popupopen', {
                    popup: this._popup
                });
            }
    });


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

## チャットルーム実装

### FacebookメッセンジャーのConversation IDを利用してチャットルームUIを作る

チャットルームを作るフローがごちゃごちゃしそうだったので、Facaebookメッセンジャーと連携する方法を模索してみた。

メッセンジャーのConversationにはIDが振られており、それぞれのConversationごとに参加しているユーザーをグループで管理できるので、Conversation IDと参加ユーザーを紐づける方法で実装。

アプリを起動したユーザーは自分が参加しているConversationのリストしか出ないので、自分が参加していないチャットルームには入れないロジックが成立する。

UIはBootstrapのPanelを5つ用意。

            <div class="room1 panel panel-default">
              <div class="panel-heading"><b>るーむ１</b></div>
              <div class="panel-body"></div>
            </div>
            <div class="room2 panel panel-default">
              <div class="panel-heading"><b>るーむ２</b></div>
              <div class="panel-body"></div>
            </div>
            <div class="room3 panel panel-default">
              <div class="panel-heading"><b>るーむ３</b></div>
              <div class="panel-body"></div>
            </div>
            <div class="room4 panel panel-default">
              <div class="panel-heading"><b>るーむ４</b></div>
              <div class="panel-body"></div>
            </div>
            <div class="room5 panel panel-default">
              <div class="panel-heading"><b>るーむ５</b></div>
              <div class="panel-body"></div>
            </div>

スクリプトでログインしたユーザーのConversationのリストをFacebook SDKで取得。

          FB.api('/me/conversations', { access_token: mytoken }, function(conv) {
            console.log('conversations: ', conv);
          });

レスポンス(conv)の中身から以下を抜き取る

* Conversation ID: conv.data[].participants
* Conversation参加ユーザーのID: conv.data[].participants.data[].id

参加ユーザーのIDを抜き取るのは参加ユーザーをアイコン画像で表示したいから。
取得したConversation IDはPanelのDOM IDに、参加ユーザーのIDはimgタグにつっこんで画像化してPanelのbodyに挿入。

          FB.api('/me/conversations', { access_token: mytoken }, function(conv) {
            console.log('conversations: ', conv);
            for(var i=0; i<5; i++) {
              conversations.push({ id: conv.data[i].id, title: 'no title'});
              for(var j=0; j<conv.data[i].participants.data.length; j++) {
                $('.room' + String(i+1) + '> .panel-body').append(createMemberIcon(conv.data[i].participants.data[j].id));
              }
              $('.room' + String(i+1) + '> .panel-heading').attr('id', conv.data[i].id);
            }
            viewRooms(); // チャットルーム画面へ
          });

      function createMemberIcon(id) {
        var memberIcon = $('<img/>').attr("src", 'https://graph.facebook.com/' + id + '/picture').addClass('member-icon');
        return memberIcon;
      }

