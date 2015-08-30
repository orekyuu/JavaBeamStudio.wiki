# Hello World

プラグインがJavaビーム工房によって読み込まれるとMainClassで指定したクラスの特定のアノテーションが付けられているメソッドが呼び出されます。現在使用されるアノテーションは以下のとおりです。  

@OnInit: 初期化時に呼び出されるメソッドにアノテートする  
@OnPostInit: OnInit後に呼び出されるメソッドにアノテートする  


```java
public class ExamplePlugin {
    @OnInit
    public void init() {
        System.out.println("Hello");
    }
}
```

## Serviceを使用する
MainClassやFXML Controllerなどではフィールドに@Injectをアノテートすることで実装が注入されます。  
注入可能な型のインターフェイスには@Serviceがアノテートされているので、Javadocなどで確認して下さい。  

ここではサンプルとしてNotificationServiceを使用して通知を表示します。
```java
public class ExamplePlugin {
    @Inject
    private NotificationService service;
    @OnInit
    public void init() {
        service.showWarning("Hello", "Hello World");
    }
}
```