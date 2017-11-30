This page describes how to build and deploy Maven site to Webcam Capture page.

Add setting for server in ```~/.m2/settings.xml```:

```xml
<server>
  <id>webcam-capture-site</id>
  <username>ftp-user</username>
  <password>ftp-passwd</password>
</server>
```

1. Go to project root.
2. ```mvn site```
3. ```mvn site:stage```
4. ```mvn site:deploy```

Voilla.