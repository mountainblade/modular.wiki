![modular](https://camo.githubusercontent.com/5d20921ea3961a87f0efdfc94d0a354244e33d02/687474703a2f2f7075752e73682f696f6b33332f653134336631356431332e706e67)

Welcome to the modular wiki!

Modular is a lightweight, annotation-driven modular dependency system for java applications with integrated field-based dependency injection, filters and lots more. The project was created due to the lack of an API that is not just fast, but also very easy to use, thus inspired by [jSPF](https://code.google.com/p/jspf) and other java simple plugin systems.

This wiki has been created to provide a more detailed and structured documentation for the project, than a simple README can provide.

### Getting started
A copy of modular can be retrieved through maven central. It is assumed that it is known how one installs a custom maven repository and dependency as this project uses that build system.

```xml
<dependency>
    <groupId>net.mountainblade</groupId>
    <artifactId>modular</artifactId>
    <version>1.0</version>
</dependency>
```

If the dependency could not be found, you might have to add the Sonatype Nexus repository to your build script:

```xml
<repository>
    <id>modular</id>
    <url>https://oss.sonatype.org/content/groups/public/</url>
</repository>
```