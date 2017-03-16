You get this error because you forget to add required JARs into the application classpath (sidenote: this is happening when you do not use [Maven](http://maven.apache.org/)).

---

**Q:** How to solve it?

**A:** Add required JARs into the classpath.

---

**Q:** Where to find required JARs?

**A:** In the ZIP file in ```libs``` directory, as described on the project [main page](https://github.com/sarxos/webcam-capture).

---

More details can be found here:

[[How to solve java.lang.ClassNotFoundException: org.slf4j.LoggerFactory]]