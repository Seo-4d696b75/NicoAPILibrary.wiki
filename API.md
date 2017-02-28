##ニコニコ動画に関する主なＡＰＩの仕様まとめ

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

##ログイン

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

##ユーザ情報




