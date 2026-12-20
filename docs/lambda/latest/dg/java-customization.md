

# Customize Java runtime startup behavior for Lambda Event Functions

This page describes settings specific to Java Event Functions in AWS Lambda. You can use these settings to customize Java runtime startup behavior. This can reduce overall function latency and improve overall function performance, without having to modify any code.

**Topics**
+ [Understanding the `JAVA_TOOL_OPTIONS` environment variable](#java-tool-options)
+ [Replace the default JVM options with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`](#java-tool-options-replace)
+ [Set the maximum heap size in Java 21 and earlier runtimes](#java-tool-options-heap-wrapper)
+ [Log4j patch for Log4Shell](#log4shell-patch)
+ [Ahead-of-time (AOT) and CDS caches](#aot-cds-caches)

## Understanding the `JAVA_TOOL_OPTIONS` environment variable
<a name="java-tool-options"></a>

When the Java virtual machine (JVM) starts, it reads the `JAVA_TOOL_OPTIONS` environment variable and applies its value as additional command-line options. Lambda supports `JAVA_TOOL_OPTIONS` in all Java runtimes. You can use `JAVA_TOOL_OPTIONS` to tune JVM settings, such as tiered compilation and garbage collection, or to load agents with options such as `-javaagent`.

Lambda also adds its own default JVM options when it starts the JVM. These defaults depend on the Java version. You can choose one of the following ways to control the JVM options:
+ **Adjust the Lambda defaults with `JAVA_TOOL_OPTIONS`** – Available in all Java runtimes. Lambda keeps its default options and adds the options that you set in `JAVA_TOOL_OPTIONS`. If your options set a related option, Lambda skips that default. You can't override every default this way. For example, Lambda always sets the maximum heap size. Use this choice when the Lambda defaults suit your function and you want to change only some of them.
+ **Replace the Lambda defaults with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`** – Available only in the Java 25 runtime. Lambda passes the value of `AWS_LAMBDA_JAVA_TOOL_OPTIONS` to the JVM as `JAVA_TOOL_OPTIONS`, exactly as you enter it. Lambda doesn't add any of its default tuning options. Use this choice when you need to control an option that `JAVA_TOOL_OPTIONS` can't override, such as the maximum heap size. You must include each default option that you want to keep. For more information, see [Replace the default JVM options with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`](#java-tool-options-replace).

Java 21 and earlier runtimes ignore `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. In these runtimes, use `JAVA_TOOL_OPTIONS`.

**Important**  
In all Java runtimes, Lambda ignores `-Xmx` and `-XX:MaxHeapSize` in `JAVA_TOOL_OPTIONS`. Lambda sets the maximum heap size on the JVM command line. The JVM reads the command line after `JAVA_TOOL_OPTIONS`, so the Lambda value takes precedence. The exception is [Lambda Managed Instances](lambda-managed-instances.md) in the Java 25 runtime, where Lambda uses the heap size that you set in `JAVA_TOOL_OPTIONS`.  
To set your own maximum heap size on other functions, do one of the following:  
In the Java 25 runtime, use `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. For more information, see [Replace the default JVM options with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`](#java-tool-options-replace).
In Java 21 and earlier runtimes, use a wrapper script. For more information, see [Set the maximum heap size in Java 21 and earlier runtimes](#java-tool-options-heap-wrapper).

The following table compares the two environment variables.


**Comparison of `JAVA_TOOL_OPTIONS` and `AWS_LAMBDA_JAVA_TOOL_OPTIONS`**  

| Behavior | `JAVA_TOOL_OPTIONS` | `AWS_LAMBDA_JAVA_TOOL_OPTIONS` | 
| --- | --- | --- | 
| Lambda default JVM options | Lambda adds them, except the defaults that your options override | Lambda doesn't add any of its default tuning options | 
| Maximum heap size | Lambda always sets it and ignores -Xmx and -XX:MaxHeapSize. The exception is Lambda Managed Instances in the Java 25 runtime. | You set it. If you don't, the JVM uses its own default. | 
| Supported runtimes | All Java runtimes | Java 25 | 

The following tables list the default JVM options for each Java version, and what to include in `JAVA_TOOL_OPTIONS` to make Lambda skip each one. The first table covers the Java 25 runtime. For each default, it also shows when Lambda adds the option.


**Default JVM options in the Java 25 runtime**  

| Default option | When Lambda adds it | To make Lambda skip it, include in `JAVA_TOOL_OPTIONS` | 
| --- | --- | --- | 
| -XX:MaxHeapSize={{calculated-value}} | On all functions. Lambda calculates the value from the function's memory. | You can't make Lambda skip this default, except on Lambda Managed Instances. On Lambda Managed Instances, include -Xmx or -XX:MaxHeapSize. | 
| -XX:\+UseSerialGC | Unless JAVA\_TOOL\_OPTIONS selects a garbage collector | An option that selects another garbage collector, such as -XX:\+UseParallelGC or -XX:\+UseG1GC | 
| -XX:AOTCache=/var/lang/app.aot | When the function doesn't use SnapStart, provisioned concurrency, or Lambda Managed Instances | -XX:AOTCache=, -XX:AOTCacheOutput, -XX:SharedArchiveFile=, or -XX:ArchiveClassesAtExit= | 
| -XX:\+TieredCompilation -XX:TieredStopAtLevel=1 | When the function doesn't use SnapStart, provisioned concurrency, or Lambda Managed Instances | -XX:\+TieredCompilation or -XX:-TieredCompilation. -XX:TieredStopAtLevel on its own has no effect. | 

The following table lists the default JVM options that Lambda adds in the Java 17 and Java 21 runtimes, and what to include in `JAVA_TOOL_OPTIONS` to make Lambda skip each one.


**Default JVM options in the Java 17 and Java 21 runtimes**  

| Default option | To make Lambda skip it, include in `JAVA_TOOL_OPTIONS` | 
| --- | --- | 
| -XX:MaxHeapSize={{calculated-value}} | You can't make Lambda skip this default with JAVA\_TOOL\_OPTIONS. To set your own maximum heap size, use a wrapper script. For more information, see [Set the maximum heap size in Java 21 and earlier runtimes](#java-tool-options-heap-wrapper). | 
| The Log4j patch agent (-javaagent). Only in the java17 (Amazon Linux 2) and java21 runtimes. | You can't make Lambda skip this default with JAVA\_TOOL\_OPTIONS. To disable the patch, set AWS\_LAMBDA\_DISABLE\_CVE\_2021\_44228\_PROTECTION to true. For more information, see [Log4j patch for Log4Shell](#log4shell-patch). | 
| -XX:\+UseSerialGC | An option that selects another garbage collector, such as -XX:\+UseParallelGC or -XX:\+UseG1GC | 
| -Xshare:on -XX:SharedArchiveFile=/var/lang/lib/server/runtime.jsa | You can't make Lambda skip this default. Lambda ignores -Xshare:off and -XX:SharedArchiveFile in JAVA\_TOOL\_OPTIONS. | 
| -XX:\+TieredCompilation -XX:TieredStopAtLevel=1 | -XX:\+TieredCompilation or -XX:-TieredCompilation. -XX:TieredStopAtLevel on its own has no effect. | 

The following table lists the default JVM options that Lambda adds in the Java 8 and Java 11 runtimes, and what to include in `JAVA_TOOL_OPTIONS` to make Lambda skip each one. These defaults are the same on Amazon Linux 2 and AL2023, except for the Log4j patch agent. Lambda also sets the maximum metaspace size (`-XX:MaxMetaspaceSize`) and the maximum code cache size (`-XX:ReservedCodeCacheSize`) in these runtimes.


**Default JVM options in the Java 8 and Java 11 runtimes**  

| Default option | To make Lambda skip it, include in `JAVA_TOOL_OPTIONS` | 
| --- | --- | 
| -XX:MaxHeapSize={{calculated-value}} | You can't make Lambda skip this default with JAVA\_TOOL\_OPTIONS. To set your own maximum heap size, use a wrapper script. For more information, see [Set the maximum heap size in Java 21 and earlier runtimes](#java-tool-options-heap-wrapper). | 
| -XX:\+UseSerialGC | You can't replace the garbage collector in these runtimes. | 
| -Xshare:on. In Java 11, Lambda also adds -XX:SharedArchiveFile=/var/lang/lib/server/runtime.jsa. | You can't make Lambda skip this default. Lambda ignores -Xshare:off in JAVA\_TOOL\_OPTIONS. | 
| -XX:-TieredCompilation | -XX:\+TieredCompilation, to turn on tiered compilation | 
| The Log4j patch agent (-javaagent). Only in the Amazon Linux 2 runtimes (java8.al2 and java11). | You can't make Lambda skip this default with JAVA\_TOOL\_OPTIONS. To disable the patch, set AWS\_LAMBDA\_DISABLE\_CVE\_2021\_44228\_PROTECTION to true. For more information, see [Log4j patch for Log4Shell](#log4shell-patch). | 

The following examples show how to use `JAVA_TOOL_OPTIONS` to adjust the Lambda defaults.

### Example: Customizing tiered compilation settings
<a name="tiered-compilation"></a>

Tiered compilation is a feature of the Java virtual machine (JVM). You can use specific tiered compilation settings to make best use of the JVM's just-in-time (JIT) compilers. Typically, the C1 compiler is optimized for fast startup time. The C2 compiler is optimized for best overall performance, but it also uses more memory and takes a longer time to achieve it.

Tiered compilation has 5 levels. At level 0, the JVM interprets Java byte code. At level 4, the JVM uses the C2 compiler to analyze profiling data collected during application startup. Over time, it monitors code usage to identify the best optimizations.

Customizing the tiered compilation level can help you tune your Java function performance. For small functions that run quickly, setting the tiered compilation to level 1 can help improve cold start performance by having the JVM use the C1 compiler. This setting quickly produces optimized native code, but it doesn't generate any profiling data and never uses the C2 compiler. For larger, computationally intensive functions, setting tiered compilation to level 4 maximizes overall performance at the expense of additional memory consumption and additional optimization work during the first invocations after Lambda provisions each execution environment.

For Java 8 and Java 11, Lambda turns off tiered compilation by default (`-XX:-TieredCompilation`), so the JVM uses only the C2 compiler. To turn on tiered compilation, include `-XX:+TieredCompilation` in `JAVA_TOOL_OPTIONS`. For Java 17 and Java 21, Lambda configures the JVM to stop tiered compilation at level 1 by default. From Java 25, Lambda still stops tiered compilation at level 1 by default, except when the function uses SnapStart, provisioned concurrency, or Lambda Managed Instances. In these cases, the JVM uses its default tiered compilation settings. In the Java 25 runtime, if you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`, Lambda doesn't apply this default.

This improves performance for SnapStart and provisioned concurrency without incurring a cold start penalty, because tiered compilation happens outside of the invoke path in these cases. To maximize this benefit, you can use priming, which runs code paths during function initialization to trigger JIT compilation before Lambda takes the SnapStart snapshot or when Lambda pre-provisions execution environments for provisioned concurrency. For more information, see the following post on the AWS Compute Blog: [Optimizing cold start performance of AWS Lambda using advanced priming strategies with SnapStart](https://aws.amazon.com/blogs/compute/optimizing-cold-start-performance-of-aws-lambda-using-advanced-priming-strategies-with-snapstart/).

**To customize tiered compilation settings (console)**

1. Open the [Event Functions page](https://console.aws.amazon.com/lambda/home#/functions) in the Lambda console.

1. Choose a Java function that you want to customize tiered compilation for.

1. Choose the **Configuration** tab, then choose **Environment variables** in the left menu.

1. Choose **Edit**.

1. Choose **Add environment variable**.

1.  For the key, enter `JAVA_TOOL_OPTIONS`. For the value, enter `-XX:+TieredCompilation -XX:TieredStopAtLevel=1`.   
![Add JAVA_TOOL_OPTIONS environment variable using the Lambda console.](https://docs.aws.amazon.com/lambda/latest/dg/images/java-tool-options-tiered-compilation.png)

1. Choose **Save**.

In all Java runtimes, `-XX:TieredStopAtLevel` on its own has no effect. To change the level, also include `-XX:+TieredCompilation` in `JAVA_TOOL_OPTIONS`, for example `-XX:+TieredCompilation -XX:TieredStopAtLevel=4`.

**Note**  
You can also use Lambda SnapStart to mitigate cold start issues. SnapStart uses cached snapshots of your execution environment to significantly improve startup performance. For more information about SnapStart features, limitations, and supported Regions, see [Improving startup performance with Lambda SnapStart](snapstart.md).

### Example: Customizing GC behavior using JAVA\_TOOL\_OPTIONS
<a name="gc-behavior"></a>

In all Java runtimes, Lambda uses the [ Serial](https://docs.oracle.com/en/java/javase/18/gctuning/available-collectors.html#GUID-45794DA6-AB96-4856-A96D-FDE5F7DEE498) garbage collector (GC) by default, as described in the Oracle Java documentation. In Java 17 and later runtimes, you can choose a different garbage collector by adding an option to `JAVA_TOOL_OPTIONS`. These include the Parallel GC, the G1 GC, and the [Shenandoah GC](https://wiki.openjdk.org/display/shenandoah/Main) (described on the OpenJDK Wiki). When `JAVA_TOOL_OPTIONS` selects a garbage collector, Lambda doesn't add `-XX:+UseSerialGC`. In the Java 25 runtime, Lambda also doesn't add `-XX:+UseSerialGC` if you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. You can't replace the garbage collector in the Java 8 and Java 11 runtimes.

For example, if your workload uses more memory and multiple CPUs, consider using the Parallel GC for better performance. You can do this by appending the following to the value of your `JAVA_TOOL_OPTIONS` environment variable:

```text
-XX:+UseParallelGC
```

If your workload has many short-lived objects, you might benefit from lower memory consumption by enabling the generational mode of the Shenandoah garbage collector introduced in Java 25. To do this, append the following to the value of your `JAVA_TOOL_OPTIONS` environment variable:

```text
-XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational
```

## Replace the default JVM options with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`
<a name="java-tool-options-replace"></a>

In the Java 25 runtime, you can use the `AWS_LAMBDA_JAVA_TOOL_OPTIONS` environment variable to take full control of the JVM options. When you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`, Lambda passes the value to the JVM as `JAVA_TOOL_OPTIONS`, exactly as you enter it. Lambda doesn't add any of the default tuning options listed in [Understanding the `JAVA_TOOL_OPTIONS` environment variable](#java-tool-options), including the maximum heap size.

Use `AWS_LAMBDA_JAVA_TOOL_OPTIONS` when you need to set an option that `JAVA_TOOL_OPTIONS` can't override, such as `-Xmx`. If you want to keep the Lambda defaults and change only some of them, use `JAVA_TOOL_OPTIONS` instead.

On Lambda Managed Instances in the Java 25 runtime, Lambda adds only `-XX:MaxHeapSize` and `-XX:+UseSerialGC`. `JAVA_TOOL_OPTIONS` can override both defaults. To set the heap size, include `-Xmx` or `-XX:MaxHeapSize`. To replace the Serial GC, select another garbage collector. You don't need `AWS_LAMBDA_JAVA_TOOL_OPTIONS` on Lambda Managed Instances, but it works the same way if you use it.

### How `AWS_LAMBDA_JAVA_TOOL_OPTIONS` works
<a name="java-tool-options-replace-behavior"></a>

When you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`, the runtime behaves as follows:
+ Lambda passes the value of `AWS_LAMBDA_JAVA_TOOL_OPTIONS` to the JVM as `JAVA_TOOL_OPTIONS`. Your function code and wrapper scripts see `JAVA_TOOL_OPTIONS` set to this value. This value replaces any `JAVA_TOOL_OPTIONS` value that you set.
+ If you set both `AWS_LAMBDA_JAVA_TOOL_OPTIONS` and `JAVA_TOOL_OPTIONS`, Lambda uses `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. Lambda ignores `JAVA_TOOL_OPTIONS` and logs a warning. For an example of the warning, see [Warning when you set both variables](#java-tool-options-replace-logs).
+ Lambda doesn't apply any of its default tuning options for heap size, garbage collector, AOT cache, and tiered compilation. Lambda still adds a few options that the runtime needs to run. `AWS_LAMBDA_JAVA_TOOL_OPTIONS` can't change these options.
+ If you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS` to an empty value, Lambda treats the variable as set and doesn't add its default tuning options. The JVM uses its own defaults.
+ If you use `AWS_LAMBDA_JAVA_TOOL_OPTIONS`, add agent options, such as `-javaagent`, to `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. Lambda ignores `JAVA_TOOL_OPTIONS` when `AWS_LAMBDA_JAVA_TOOL_OPTIONS` is set. If you only need to add an agent, add it to `JAVA_TOOL_OPTIONS` and keep the Lambda defaults.
+ `AWS_LAMBDA_JAVA_TOOL_OPTIONS` works only in Java 25. It works in the `java25` managed runtime. It also works in container images built from the `public.ecr.aws/lambda/java:25` base image, version `25.2026.10.31.02` or later, that use the image's default entry point. Java 21 and earlier runtimes ignore `AWS_LAMBDA_JAVA_TOOL_OPTIONS`.

**Important**  
When you remove the Lambda defaults, your function's performance can change. Include each default option that you want to keep. Test your function before you use the new settings in production.  
The JVM's own defaults can differ a lot from the Lambda defaults. For example, if you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS` to an empty value, the JVM might use a different garbage collector and a much smaller maximum heap size.  
If you set `-Xmx`, leave enough of the function's memory outside the heap for non-heap memory. Non-heap memory includes metaspace, the code cache, thread stacks, direct buffers, and agents. Otherwise, your function can run out of memory. To cap metaspace and the code cache, you can use `-XX:MaxMetaspaceSize` and `-XX:ReservedCodeCacheSize`.

### Set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`
<a name="java-tool-options-replace-set"></a>

The following example value of `AWS_LAMBDA_JAVA_TOOL_OPTIONS` is for a function with 8,192 MB of memory that doesn't use SnapStart, provisioned concurrency, or Lambda Managed Instances.

```text
-Xmx6144m -XX:+UseSerialGC -XX:AOTCache=/var/lang/app.aot -XX:+TieredCompilation -XX:TieredStopAtLevel=1
```

In this example, `-Xmx6144m` sets the maximum heap size to 6,144 MB. This leaves 2,048 MB of the function's memory outside the heap for non-heap memory. The other options keep the Lambda defaults for this function: the Serial garbage collector, the runtime's AOT cache, and tiered compilation that stops at level 1.

**To set `AWS_LAMBDA_JAVA_TOOL_OPTIONS` (console)**

1. Open the [Event Functions page](https://console.aws.amazon.com/lambda/home#/functions) in the Lambda console.

1. Choose a Java 25 function.

1. Choose the **Configuration** tab, then choose **Environment variables** in the left menu.

1. Choose **Edit**.

1. Choose **Add environment variable**.

1. For the key, enter `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. For the value, enter the JVM options that you want, such as the preceding example value.

1. Choose **Save**.

To set `AWS_LAMBDA_JAVA_TOOL_OPTIONS` with the AWS CLI, run the `update-function-configuration` command.

```bash
aws lambda update-function-configuration \
  --function-name {{my-function}} \
  --environment '{"Variables":{"AWS_LAMBDA_JAVA_TOOL_OPTIONS":"-Xmx6144m -XX:+UseSerialGC -XX:AOTCache=/var/lang/app.aot -XX:+TieredCompilation -XX:TieredStopAtLevel=1"}}'
```

**Note**  
The `--environment` option replaces all of the function's existing environment variables. To keep your existing variables, include them in the command. For more information, see [Working with Lambda environment variables](configuration-envvars.md).

To return to the Lambda default JVM options, delete the `AWS_LAMBDA_JAVA_TOOL_OPTIONS` environment variable from your function.

### Warning when you set both variables
<a name="java-tool-options-replace-logs"></a>

If you set both `AWS_LAMBDA_JAVA_TOOL_OPTIONS` and `JAVA_TOOL_OPTIONS`, Lambda logs the following warning in your function's logs:

```text
Warning: Both JAVA_TOOL_OPTIONS and AWS_LAMBDA_JAVA_TOOL_OPTIONS are set. Only AWS_LAMBDA_JAVA_TOOL_OPTIONS will be used when setting JVM startup arguments. Please migrate your JAVA_TOOL_OPTIONS configuration to AWS_LAMBDA_JAVA_TOOL_OPTIONS.
```

## Set the maximum heap size in Java 21 and earlier runtimes
<a name="java-tool-options-heap-wrapper"></a>

In Java 21 and earlier runtimes, Lambda ignores `-Xmx` and `-XX:MaxHeapSize` in `JAVA_TOOL_OPTIONS`. To set your own maximum heap size, use a wrapper script. Lambda passes the maximum heap size to the JVM as a single argument, `-XX:MaxHeapSize={{value}}k`. The following wrapper script replaces this argument with the value of the `HEAP_SIZE` environment variable. If `HEAP_SIZE` isn't set, the script passes the arguments unchanged.

```bash
#!/bin/bash

# Replace the maximum heap size that Lambda sets with the value of HEAP_SIZE (for example, 1024m)
args=()
for arg in "$@"; do
  [[ -n "$HEAP_SIZE" && "$arg" == -XX:MaxHeapSize=* ]] && arg="-XX:MaxHeapSize=$HEAP_SIZE"
  args+=("$arg")
done

exec "${args[@]}"
```

**To set the maximum heap size with a wrapper script**

1. Save the preceding script in a file named `heap_wrapper`.

1. Give the script executable permissions.

   ```bash
   chmod +x heap_wrapper
   ```

1. Create a .zip file with `heap_wrapper` at the root. Lambda extracts the layer to `/opt`, so the script path is `/opt/heap_wrapper`.

   ```bash
   zip heap-layer.zip heap_wrapper
   ```

1. Publish the .zip file as a layer.

   ```bash
   aws lambda publish-layer-version \
     --layer-name {{heap-wrapper}} \
     --zip-file fileb://heap-layer.zip
   ```

1. Add the layer to your function. Use the layer version ARN from the output of the preceding command.

   ```bash
   aws lambda update-function-configuration \
     --function-name {{my-function}} \
     --layers {{arn:aws:lambda:us-east-1:123456789012:layer:heap-wrapper:1}}
   ```

1. Set the `AWS_LAMBDA_EXEC_WRAPPER` environment variable to `/opt/heap_wrapper`, and set the `HEAP_SIZE` environment variable to the maximum heap size that you want.

   ```bash
   aws lambda update-function-configuration \
     --function-name {{my-function}} \
     --environment '{"Variables":{"AWS_LAMBDA_EXEC_WRAPPER":"/opt/heap_wrapper","HEAP_SIZE":"{{1024m}}"}}'
   ```

**Note**  
The `--environment` option replaces all of the function's existing environment variables. To keep your existing variables, include them in the command.

`Runtime.maxMemory()` reports a value slightly less than the heap size that you set. This is expected with the Serial garbage collector.

**Important**  
Leave enough of the function's memory outside the heap for non-heap memory. Non-heap memory includes metaspace, the code cache, thread stacks, direct buffers, and agents. Otherwise, your function can run out of memory.

The wrapper script also works in the Java 25 runtime, but in Java 25, use `AWS_LAMBDA_JAVA_TOOL_OPTIONS` instead. The script has no effect when `AWS_LAMBDA_JAVA_TOOL_OPTIONS` is set, because Lambda doesn't pass `-XX:MaxHeapSize` then. For more information about wrapper scripts, see [Wrapper scripts](runtimes-modify.md#runtime-wrapper).

## Log4j patch for Log4Shell
<a name="log4shell-patch"></a>

The following Lambda runtimes include a patch to mitigate the Log4Shell vulnerability (CVE-2021-44228) in Log4j, a popular Java logging framework:
+ The Amazon Linux 2 runtimes for Java 8 (`java8.al2`), Java 11 (`java11`), and Java 17 (`java17`)
+ The Java 21 runtime (`java21`)

This patch incurs a cold start performance overhead. If you're using a patched version of Log4j (version 2.17.0 or later), you can disable this patch to improve cold start performance. To disable the patch, set the `AWS_LAMBDA_DISABLE_CVE_2021_44228_PROTECTION` environment variable to `true`.

The AL2023 runtimes for Java 8, Java 11, and Java 17 (`java8.al2023`, `java11.al2023`, and `java17.al2023`) don't include the patch. If you use these runtimes, verify that you're using Log4j version 2.17.0 or later.

Starting with Java 25, Lambda runtimes no longer include the Log4Shell patch. You must verify that you're using Log4j version 2.17.0 or later.

## Ahead-of-time (AOT) and CDS caches
<a name="aot-cds-caches"></a>

Starting with Java 25, the Lambda runtime includes an ahead-of-time (AOT) cache for the Java runtime interface client (RIC). The RIC is a runtime component that actively polls for events from the Lambda Runtime API. The AOT cache improves cold start performance.

AOT caches are specific to a JVM build. When Lambda updates the managed runtime, it also updates the AOT cache for the RIC. However, if you deploy your own AOT caches, a runtime update might invalidate them or cause unexpected behavior. Therefore, we strongly recommend that you don't use AOT caches with managed runtimes. To use AOT caches, deploy your functions as container images.

You can't use AOT caches with Class Data Sharing (CDS) caches. If you deploy CDS caches in your Lambda function, then Lambda disables the AOT cache.

In the Java 25 runtime, if you set `AWS_LAMBDA_JAVA_TOOL_OPTIONS`, Lambda doesn't apply the default `-XX:AOTCache=/var/lang/app.aot` option for the RIC AOT cache. To keep the RIC AOT cache, include this option in `AWS_LAMBDA_JAVA_TOOL_OPTIONS`. For more information, see [Replace the default JVM options with `AWS_LAMBDA_JAVA_TOOL_OPTIONS`](#java-tool-options-replace).