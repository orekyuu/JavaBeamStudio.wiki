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

@Injectで注入されないようなクラスではLookupを使用することで実装クラスを取得することができます。  
Lookupを使用する場合は以下の様に書くことができます。
```java
public class ExamplePlugin {
    @OnInit
    public void init() {
        NotificationService service = Lookup.lookup(NotificationService.class);
        service.showWarning("Hello", "Hello World");
    }
}
```
