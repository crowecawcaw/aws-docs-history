

# Building JARs on-server with a Buildfile

You can build your application's class files and JAR(s) on the EC2 instances in your environment by invoking a build command from a `Buildfile` file in your source bundle.

Commands in a `Buildfile` are only run once and must terminate upon completion, whereas commands in a [Procfile](java-se-procfile.md) are expected to run for the life of the application and will be restarted if they terminate. To run the JARs in your application, use a `Procfile`.

For details about the placement and syntax of a `Buildfile`, see [Buildfile and Procfile](platforms-linux-extend.build-proc.md).

A build tool that you call from a `Buildfile` downloads the dependencies in your `pom.xml` or `build.gradle`, so your instances need network access to their repositories.

The following `Buildfile` example runs Apache Maven to build a web application from source code. It assumes that your `pom.xml` configures a plugin, such as the Maven Shade Plugin, that packages your application and its dependencies into a single executable JAR. For a sample application that uses this feature, see [Java web application samples](java-getstarted.md#java-getstarted-samples).

**Example Buildfile**  

```
build: mvn clean package
```

Maven writes the JAR to the `target` folder. Elastic Beanstalk only looks for a JAR to run in the root of the source bundle, so add a `Procfile` that runs the JAR from its build location:

**Example Procfile**  

```
web: java -jar target/{{my-app}}.jar
```

If you build in a `predeploy` platform hook instead, include a `Procfile`.

`JAVA_HOME` is set to the platform's Corretto installation. To override it, set a `JAVA_HOME` [environment property](java-se-platform.md#java-se-options-properties). For more information about how Elastic Beanstalk runs `Buildfile` commands, see [Buildfile](platforms-linux-extend.build-proc.md#platforms-linux-extend.build).

The Java SE platform includes the following build tools, which you can invoke from your build script:
+ `javac` – Java compiler
+ `ant` – Apache Ant
+ `mvn` – Apache Maven
+ `gradle` – Gradle