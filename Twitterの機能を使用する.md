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
UserStreamのイベントは、リスナーの登録解除を忘れ防止のために弱参照でリスナを保存しています。なので、必ずリスナは適当なフィールドへ束縛しておいてください。

```java
//プラグインのエントリポイントとなるクラスはロードされてからOnInitなどの初期化メソッドを呼び出した後
//どこにも保持されず破棄され、非staticフィールドに保持しておくとGCされるときにリスナが解除される
//そのためstaticなフィールドに束縛しておく必要がある
static OnStatus onStatus = new OnStatus() {
    @Override
    public void onStatus(Tweet tweet) {
        System.out.println(tweet.getText());
    }
};

@Inject
TwitterUserService service;

@OnPostInit
public void init() {
    service.allUser().each(user -> {
        user.userStream().onStatus(onStatus);
    });
}
```