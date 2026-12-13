

# Custom build and configuration with a Buildfile on Elastic Beanstalk

To specify a custom build and configuration command for your Go application, include a file called `Buildfile` at the root of your source bundle. For more information about the format, an example, and how Elastic Beanstalk runs the commands, see [Buildfile](platforms-linux-extend.build-proc.md#platforms-linux-extend.build). For more information about how the `Buildfile` interacts with `application.go`, see [How Elastic Beanstalk builds and runs your Go application](go-build.md). For long-running application processes that should not exit, use the [Procfile](go-procfile.md) instead.