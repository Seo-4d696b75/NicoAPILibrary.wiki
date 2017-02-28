#ニコニコ動画に関する主なＡＰＩの仕様まとめ

このライブライ内で使用したＡＰＩ？の仕様や応答は、
使用している各クラスのJavaDocにも簡単に説明があります。
ここでは、備忘録的な目的も兼ねて詳細にまとめてあります。

***
**注意**

* ニコニコ動画では一部を除いてＡＰＩの仕様は非公開です。
現段階では正常な動作が確認できても、APIの仕様変更に伴い
将来的には記載通りの仕様ではない可能性が十分考えられます。
予めご承知おきください。

* レスポンスのXMLやJSONは可読性向上のため適宜スペースや改行を加えてあります

* パラメータをPOSTする代わりにクエリに&で連結してGETしてもいいです。  
ただ、そうすると.....?{name}={value}&....&{name}={value}と長くなり見た目が悪いだけの理由です。

* 各APIに関して以下の方法で挙動を確認しました。

    Android + org.apache.http.*

    Windows + Advanced REST client (Chromeの拡張機能)  
	要求ヘッダは  
	accept: \*/\*  
	accept-language: ja  
***

#ログイン

###RequestURL  

https://account.nicovideo.jp/api/v1/login?show_button_twitter=1&site=niconico&show_button_facebook=1&next_url={0}    
{0} : ログイン成功後にアクセスするURL、ただし空文字でもＯＫ

###Method   

**POST**  
postするパラメータは以下の二つ  
mail_tel={1}　password={2}  
{1} : 登録してある有効なアカウントのメールアドレス  
{2} : アカウントのパスワード 
 
###Response

通信に成功すれば302 Foundが得られるはず   
ログイン成功の可否によって応答ヘッダLocationとSet-Cookieの値が変わる

ログインに成功すると以下のCookieが新たに取得できます。  
user_session=user_session_{userID}_****************  
user_session_secure=**********************          (*文字数は適当)  
Locationには{0}に渡したURLが入っている  
{0}を省略した場合は <http://www.nicovideo.jp/>に誘導される  

以降のログインセッションが必要なAPIにリクエストするときはこのCookieをセットすればよい

不正なパスワードやメールアドレスをPostしてログインに失敗すると  
<https://account.nicovideo.jp/login?site=niconico&next_url=&facebook=1&message=cant_login&twitter=1>  
に誘導される  
(Cookieにmail_for_retry={postしたアドレス}がセットされている模様)

参考：  
[[teratail]Java_ニコニコ動画へのログイン](https://teratail.com/questions/31972)  
[[夏研ブログ]HTTP POST/GET クッキー認証によるWebサイトへのログイン (Android, Java)](http://c-loft.com/blog/?p=1196)  
確認 on 2017.02.25

#ユーザ情報

ユーザを一意に区別する基本的な値はUserIDでしょう。

##1.UserIDの簡単な取得方法

ログイン状態でCookieの値を確認するだけで、  
    user_session=user_session_{userID}_****************  
から分かる。

##2. マイページから取得する方法

###RequestURL

http://www.nicovideo.jp/my

###Method
 
**GET**
ログイン状態のCookieをセットすること

###Response

レスポンスのHTMLから以下のような部分を探せば、

    var User = { id: {0}, age: {1}, isPremium: {2}, isOver18: {3}, isMan: {4} };

{0} : (int)UserID  
{1} : (int)登録してある年齢  
{2} : (boolean)プレミアム会員か否か　(true/false)  
{3} : (boolean)１８歳以上か  
{4} : (boolean)男性か否か

と分かる。またユーザ名を取得するには

    <span id="siteHeaderUserNickNameContainer">{UserName}</span>

を探せばいい。  
ユーザに関する情報を取得する方法は他にも多数存在するが、  
後述のアイコンＵＲＬなども含めてまとめて取得するには、  
このようにマイページのHTMLを解析するのが手っ取り早い。

##3. UsrIDが既知な状況からUserNameを以下のように取得するのも可能  

###(1)静画APIを叩く

###RequestURL

http://seiga.nicovideo.jp/api/user/info?id={5}
{5} : userID

###Method 

**GET**

###Response

    <?xml version="1.0" encoding="UTF-8" ?>
    <response>
	<user>
		<id>{userID}</id>
		<nickname>{userName}</nickname>
 	</user>
    </response>

特別ログインなど必要ないが、条件不明で取得に失敗することもある

###(2)投稿動画RSSから取得

###RequestURL

 http://www.nicovideo.jp/user/{5}/video?rss=2.0

###Method

**GET**

###Response

    <?xml version="1.0" encoding="utf-8" ?>
    <rss version="2.0">
	<channel>
		<title>{userName}さんの投稿動画‐ニコニコ動画</title>
		<link>......</link>
		<atom:link rel="self" type="application/rss+xml" href="http://www.nicovideo.jp/user/{5}/video?rss=2.0" />
		<description>{userName}さんが公開している投稿動画の一覧</description>
		<pubDate>Sat, 23 Jul 2016 09:35:38 +0900</pubDate>
		<lastBuildDate>Sat, 23 Jul 2016 09:35:38 +0900</lastBuildDate>
		<generator>ニコニコ動画</generator>
		<dc:creator>{userName}</dc:creator>
		<language>ja-jp</language>
		<copyright>(c) DWANGO Co., Ltd.</copyright>
		<docs>http://blogs.law.harvard.edu/tech/rss</docs>
		<item>
			......
		</item>
	</channel>
    </rss>
ただし、投稿動画の公開設定によっては取得できない。

###(3)プロフィールから取得

###RequestURL

http://ext.nicovideo.jp/thumb_user/{5}

###Method

**GET**

###Response

プロフィールページのHTML

レスポンスのHTMLから

    <title>{userName}さんのプロフィール‐ニコニコ動画</title>

を探す。ただし、プロフィールの公開設定によっては取得できない

参考：  
[[Hatena Blog]ニコニコ動画で、ユーザーIDからニックネーム（ユーザーネーム）を取得する](http://7cc.hatenadiary.jp/entry/nico-user-id-to-name)  
確認　on 2017.02.25



