

# How Elastic Beanstalk builds and runs your Go application

The files at the root of your source bundle determine what Elastic Beanstalk builds. For when this step runs, see [Instance deployment workflow](platforms-linux-extend.workflow.md).


| Source bundle root contains | Build behavior | 
| --- | --- | 
| Buildfile | Elastic Beanstalk runs each command in the [Buildfile](go-buildfile.md), in order. It doesn't build application.go automatically, even if that file is present. | 
| application.go, no Buildfile | Elastic Beanstalk runs go build -o bin/application application.go. | 
| Neither file | Elastic Beanstalk doesn't build anything and runs the binary in your source bundle. | 

If there's no `Procfile` and no `bin/application` or `application` binary, the deployment fails.

Elastic Beanstalk doesn't run a separate dependency installation step. If your application has a `go.mod` file, **go build** downloads the modules that it lists and checks them against `go.sum`. Go modules don't distinguish development dependencies. Your [environment properties](go-environment.md#go-options-properties) are set for build commands, so you can set Go variables such as `GOPROXY`, `GOPRIVATE`, and `GOFLAGS` (for example, `-mod=vendor`).

If your `go.mod` file requires a newer Go version than the platform's, the build fails. Use a platform version that includes the required Go version, or set the environment properties `GOTOOLCHAIN=auto`, `GOSUMDB=sum.golang.org`, and `GOPROXY=https://proxy.golang.org,direct` to let Go download it.

If a build command fails, the deployment fails. Common causes are a `go.sum` file that's missing entries and a module proxy that the instance can't reach. For build output, see [Buildfile](platforms-linux-extend.build-proc.md#platforms-linux-extend.build).