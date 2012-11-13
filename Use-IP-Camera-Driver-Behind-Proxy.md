To use [Webcam Capture IP Camera Driver](https://github.com/sarxos/webcam-capture/tree/master/webcam-capture-driver-ipcam)
behind proxy, simply set those variables:

From Java code:

```java
System.setProperty(IpCamHttpClient.PROXY_HOST_KEY, "my.proxy.host.com");  // proxy host
System.setProperty(IpCamHttpClient.PROXY_PORT_KEY, "8000");               // proxy port
```

From command line:

```
$ java [program arguments here] \
    -Dhttp.proxyHost=my.proxy.host.com \
    -Dhttp.proxyPort=8000
```