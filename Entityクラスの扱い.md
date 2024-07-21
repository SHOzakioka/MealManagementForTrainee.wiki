Entityクラスは通常、Beanとして扱われない。Beanとして扱えるのはアプリケーションクラス(`@Component`)やサービスクラス（`@Service`）などのインターフェースを実装しているクラスに限定される。 <br>
Entityクラスはクリーンアーキテクチャの中心に位置する層；ビジネスロジック層で定義される。<br>
従って、Entityクラスを利用する場合は次のように、インスタンスの生成を行ってりようすること <br>
```java
Entity entity = new Entity();
```
<br>
また、`@Autorwired`アノテーションでDIを行う時は次のようにコンストラクタによる注入がオススメされる。<br>

```java
@Autowired
public HogeClass(Service service,Repository repository){
  this.service = service;
  this.repository = repository;
}
```

