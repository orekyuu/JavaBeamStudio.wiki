# Twitterの機能を使用する
Twitterの機能のほとんどはTwitterUserが提供しています。  
TwitterUserを取得するためにはTwitterUserServiceを使用します。  

TwitterUserServiceは@Serviceがアノテートされているため、@InjectやLookupで実装を取得します。  
ツイートを行う簡単なサンプルコードは以下のとおりです。

```java
TwitterUserService service = Lookup.lookup(TwitterUserService.class);
//登録されている全てのユーザーで非同期でHelloとつぶやく
service.allUser().each(user -> {
  user.createTweet().setAsync().setText("Hello").tweet();
});
```

# UserStreamを使用する
UserStreamもTwitterUserが持っていて、メソッドチェーンでリスナを登録していく方式になっています。  
一時的なダイアログでイベントを受け取る場合は必ずremove○○メソッドで後処理を行ってください。

```java
@Inject
TwitterUserService service;

@OnPostInit
public void init() {
    service.allUser().each(user -> {
        user.userStream().onStatus(tweet -> System.out.println(tweet.getText));
    });
}
```