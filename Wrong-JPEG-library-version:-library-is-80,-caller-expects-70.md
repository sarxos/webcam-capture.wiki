# Wrong JPEG library version: library is 80, caller expects 70

This can be reproduced by:

```java
public class Main  extends Application {

  public static void main(String[] args) {
    Webcam.getDefault();
    Application.launch(Main.class, args);
  }

  @Override
  public void start(Stage stage) throws Exception {
    // ...
  }
}
```

This error is most likely caused by the fact that OpenIMAJ is loading system library libjpeg-8 when JavaFX expects libjpeg-7 which is bundled with the JRE.

The solution is to initialize your JavaFX application first and then use Webcam Capture API (just move all your webcam-related code after application is launched).

```java
public class Main  extends Application {

  public static void main(String[] args) {
    Application.launch(Main.class, args);
  }

  @Override
  public void start(Stage stage) throws Exception {
    Webcam.getDefault();
    // ...
  }
}
```


![](https://cloud.githubusercontent.com/assets/4777622/15587001/dea436ce-238f-11e6-95ab-24947aa31b51.png)

