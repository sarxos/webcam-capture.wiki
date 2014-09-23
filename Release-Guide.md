1. Fix all the errors from ```mvn clean install -P full```.
2. Make sure GPG signature is imported in your gpg tool (on Windows use Cryptophane, on Linux use anything, e.g. KGpg).
3. ```mvn release:prepare -P release```
4. ```mvn release:perform -P release```
