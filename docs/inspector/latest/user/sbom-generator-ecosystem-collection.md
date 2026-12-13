

# Amazon Inspector SBOM Generator comprehensive ecosystem collection

 The Amazon Inspector SBOM Generator is a tool for creating a software bill of materials (SBOM) and performing vulnerability scanning for supported packages from operating systems and programming languages. It supports the scanning of various ecosystems beyond core operating systems, ensuring a robust and detailed analysis of infrastructure components. By generating an SBOM, you can understand the composition of modern technology stacks, identify vulnerabilities in ecosystem components, and gain visibility into third-party software. 

## Supported ecosystems
<a name="w2aac41c27b5"></a>

 The ecosystem collection extends SBOM generation beyond packages installed through OS package managers. This is done through the collection of applications deployed through alternative methods, such as manual installation. These application collectors run under the `extra-ecosystems` scanner group, which is applied by default for container and localhost scans. For other scan types, add a scanner with the `--additional-scanners` option. For more information, see [Using the Amazon Inspector SBOM Generator](https://docs.aws.amazon.com/inspector/latest/user/sbom-generator.html#using-sbomgen). The Amazon Inspector SBOM Generator supports scanning for the following ecosystems: 


| Ecosystems | Applications | 
| --- | --- | 
|  7-Zip  |  7-Zip archiver (version 21.07 and higher)  | 
| AI agent skills | Claude<br />Cursor<br />Fast-Agent<br />OpenClaw<br />Cross-client | 
| AI IDE extensions | Continue<br />Cody<br />Cline | 
| Amazon Q Developer | Amazon Q Developer CLI<br />Amazon Q VS Code extension<br />Amazon Q JetBrains plugin | 
| Anthropic | Claude Code CLI<br />Claude Desktop | 
| Anysphere | Cursor | 
| Apache | Apache Cassandra<br />Apache httpd<br />Apache Struts<br />Apache tomcat | 
| Atlassian | Jira Core<br />Confluence<br />Jira Software<br />Jira Service Management | 
| Codeium | Windsurf | 
| Conda | Miniconda environments<br />Anaconda environments<br />Miniforge environments<br />Mambaforge environments | 
| Curl | Curl<br />Libcurl | 
| Docker binaries | docker<br />dockerd<br />containerd<br />runc | 
| Elasticsearch | Elasticsearch | 
| Generic AI/ML Models | `.gguf` – GGUF<br />`.safetensors` – Safetensors<br />`.onnx` – ONNX<br />`.pt` – PyTorch<br />`.pth` – PyTorch<br />`.h5` – Keras / HDF5 | 
| GitHub | GitHub Copilot CLI<br />GitHub Copilot VS Code extension<br />GitHub Copilot JetBrains plugin | 
| Google | Chrome | 
| HuggingFace | HuggingFace CLI Models Cache | 
| Jan | Jan | 
| Java | JDK<br />JRE<br />Amazon Corretto | 
|  Jenkins  |  Jenkins (version 2.400.\* and higher)  | 
| Kiro | Kiro CLI | 
| LM Studio | LM Studio | 
| MariaDB and MySQL | MariaDB Server (10.6\+, 11.x, 12.x)<br />Oracle MySQL Server (8.0, 8.4, 9.4\+)<br />MySQL NDB Cluster | 
| Metabase | Metabase | 
| Microsoft applications | PowerShell<br />NuGet CLI<br />Visual Studio Code<br />Microsoft Edge<br />SharePoint Server<br />Microsoft Defender<br />Exchange Server<br />Visual Studio<br />.NET Core Runtime<br />.NET Framework<br />ASP.NET Core Runtime<br />Microsoft Teams<br />Outlook for Windows<br />Microsoft Office<br />Microsoft 365 | 
| Microsoft SQL Server | Microsoft SQL Server | 
| MongoDB | MongoDB Server (7.0\+, 8.0\+) | 
| Mozilla | Firefox<br />Firefox ESR<br />Thunderbird | 
| Nginx | Nginx | 
| Node | Node | 
| Node.js | node | 
| Nomic AI | GPT4All | 
| Ollama | Ollama<br />Ollama Model Collector | 
| OpenSSH | OpenSSH (versions 9 and 10) | 
| OpenSSL | OpenSSL | 
| Oracle | Oracle Database Server | 
|  PHP  |  PHP (version 8.1 and higher)  | 
|  Redis  |  Redis (version 7.2 and higher)  | 
| TabbyML | Tabby | 
| Visual Studio Code extensions | Visual Studio Code<br />Visual Studio Code Insiders<br />VSCodium<br />Cursor<br />Windsurf<br />Kiro | 
| WordPress | core<br />plugin<br />theme | 
| Zed Industries | Zed | 

## 7-Zip ecosystem collection
<a name="w2aac41c27b7"></a>

**Supported applications**
+  7-Zip archiver (version 21.07 and higher) 

**Key features**
+  Examines 7-Zip binaries to extract the embedded version information. 

**Note**  
 Specifically, it searches for the product version value in the binary. 

**Supported platforms – Windows**
+  `C:\Program Files\7-Zip\7z.exe` 
+  `C:\Program Files\7-Zip\7za.exe` 
+  `C:\Program Files\7-Zip\7zz.exe` 
+  `C:\Program Files\7-Zip\7zr.exe` 
+  `C:\Program Files (x86)\7-Zip\7z.exe` 
+  `C:\Program Files (x86)\7-Zip\7za.exe` 
+  `C:\Program Files (x86)\7-Zip\7zz.exe` 
+  `C:\Program Files (x86)\7-Zip\7zr.exe` 

**Example PURL**  
 The following is an example package URL for 7-Zip. 

```
pkg:generic/7zip/7zip@25.01
```

## AI agent skills ecosystem collection
<a name="w2aac41c27b9"></a>

**Supported applications**
+  Claude 
+  OpenClaw 
+  Cursor 
+  Fast-Agent 
+  Cross-client 

**Key features**
+  Detects `SKILL.md` files in default skill directories for supported AI agent skills. 
+  Supports the cross-client standard path (`~/.agents/skills/`) and agent-specific paths (for example, `~/.claude/skills/`). 
+  Skills are not versioned. Each skill is identified by the SHA-256 hash of its `SKILL.md` file. 

**Supported platforms**  
 For localhost scans, the Amazon Inspector SBOM Generator scans the following default paths. For container, directory, and archive scans, `SKILL.md` files are detected anywhere in the filesystem. 

**Linux**
+  `/home/<user>/.agents/skills/` 
+  `/home/<user>/<agent>/skills/` 

**macOS**
+  `/Users/<user>/.agents/skills/` 
+  `/Users/<user>/<agent>/skills/` 

**Windows**
+  `C:\Users\<user>\.agents\skills\` 
+  `C:\Users\<user>\<agent>\skills\` 

**Example PURL**  
 The following is an example package URL for an AI agent skill. 

```
# Claude skill
pkg:generic/agentskills/claude/web-design-guidelines

# Cross-client skill
pkg:generic/agentskills/cross-client/web-design-guidelines
```

## AI IDE extensions ecosystem collection
<a name="w2aac41c27c11"></a>

 The `ai-ide-extensions` collector is a single consolidated scanner that detects AI coding assistant extensions installed in Visual Studio Code and JetBrains IDEs. Detected extensions are reported as CycloneDX components with the `application` type and a `generic` Package URL type. 

**Supported applications**
+  Continue 
+  Cody (by Sourcegraph) 
+  Cline 

**Key features**
+  Detects the extension across both supported IDE families. For Visual Studio Code extensions, the version is read from the extension's `package.json` file. For JetBrains plugins, the version is read from the `plugin.xml` file. 
+  Each supported extension is identified by its IDE extension ID (Visual Studio Code) or plugin directory (JetBrains): 
  +  Continue – Visual Studio Code extension ID `continue.continue-*`, JetBrains plugin directory `continue` 
  +  Cody – Visual Studio Code extension ID `sourcegraph.cody-ai-*` 
  +  Cline – Visual Studio Code extension ID `saoudrizwan.claude-dev-*` 

**Supported platforms**  
 Cross-platform. The Amazon Inspector SBOM Generator scans wherever the IDE stores its extensions. 

**Scanner name**  
 `ai-ide-extensions` 

**Example PURL**  
 The following are example package URLs for the supported AI IDE extensions. 

```
# Continue
pkg:generic/continue-dev/continue@<version>

# Cody
pkg:generic/sourcegraph/cody@<version>

# Cline
pkg:generic/cline/cline@<version>
```

## Amazon Q Developer ecosystem collection
<a name="w2aac41c27c13"></a>

**Supported applications**
+  Amazon Q Developer CLI 
+  Amazon Q VS Code extension 
+  Amazon Q JetBrains plugin 

**Key features**
+  Examines the `q` CLI binary for the embedded `AmazonQ-For-CLI` identity string and extracts the version from AWS tooling user-agent metadata. 
+  For IDE extensions, parses `package.json` (VS Code) and `META-INF/plugin.xml` (JetBrains) to extract the version. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux and macOS**
+  `~/.local/bin/q` 
+  `/usr/local/bin/q` 
+  `~/.vscode/extensions/amazonwebservices.amazon-q-vscode-*/` 
+  `<IDE>/plugins/amazon-q/META-INF/plugin.xml` 

**Windows**
+  `%APPDATA%\npm\q.cmd` 
+  `%USERPROFILE%\.vscode\extensions\amazonwebservices.amazon-q-vscode-*\` 
+  `%APPDATA%\JetBrains\<IDE>\plugins\amazon-q\` 

**Example PURL**  
 The following is an example package URL for Amazon Q Developer. 

```
Sample PURL: pkg:generic/amazon/amazon-q@1.19.7?distro=linux
```

## Apache ecosystem collection
<a name="w2aac41c27c15"></a>

 This section provides details about Apache Cassandra, Apache httpd, Apache Struts, and Apache tomcat applications. 

### Apache Cassandra
<a name="w2aac41c27c15b5"></a>

**Supported applications**
+  Apache Cassandra 

**Key features**
+  Discovers `apache-cassandra-<specific.version>.jar` files and unpacks them to extract the version string from the `Implementation-Version` entry inside the `META-INF/MANIFEST.MF` file. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/usr/share/cassandra/lib/` 
+  `/opt/cassandra/lib/` 

**macOS**
+  `/opt/homebrew/Cellar/cassandra/` 
+  `/usr/local/Cellar/cassandra/` 

**Windows**
+  `C:\Program Files\cassandra\lib\` 
+  `C:\Program Files\apache-cassandra\lib\` 
+  `C:\Program Files (x86)\cassandra\lib\` 
+  `C:\Program Files (x86)\apache-cassandra\lib\` 

**Example `apache-cassandra-<specific.version>.jar/META-INF/MANIFEST.MF` file**  
 The following is an example of content inside an `apache-cassandra-<specific.version>.jar/META-INF/MANIFEST.MF` file. 

```
//truncated

Manifest-Version: 1.0
Implementation-Title: Cassandra
Implementation-Version: 4.1.3
Implementation-Vendor: Apache

//truncated
```

**Example PURL**  
 The following is an example package URL for an Apache Cassandra application. 

```
Sample PURL: pkg:generic/apache/cassandra@4.1.3
```

### Apache httpd
<a name="w2aac41c27c15b7"></a>

**Supported applications**
+  Apache httpd 

**Note**  
 Vulnerability evaluation only applies to Apache httpd version 2.0 and higher. 

**Key features**
+  Parses the `/include/ap_release.h` file to extract installation macros, which contain major identifier strings, minor identifier strings, and patch identifier strings. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Unix**
+  `/usr/local/apache2/include/` 

**Windows**
+  `C:\Apache24\include\` 
+  `C:\Program Files\Apache24\include\` 
+  `C:\Program Files (x86)\Apache24\include\` 

**Example `ap_release.h` file**  
 The following is an example of content inside an `ap_release.h` file. 

```
//truncated

#define AP_SERVER_BASEVENDOR "Apache Software Foundation"
#define AP_SERVER_BASEPROJECT "Apache HTTP Server"
#define AP_SERVER_BASEPRODUCT "Apache"

#define AP_SERVER_MAJORVERSION_NUMBER 2
#define AP_SERVER_MINORVERSION_NUMBER 4
#define AP_SERVER_PATCHLEVEL_NUMBER   1
#define AP_SERVER_DEVBUILD_BOOLEAN    0

//truncated
```

**Example PURL**  
 The following is an example package URL for an Apache httpd application. 

```
Sample PURL: pkg:generic/apache/httpd@2.4.1
```

### Apache Struts
<a name="w2aac41c27c15b9"></a>

**Supported applications**
+  Apache Struts 

**Key features**
+  Discovers `struts2-core-<specific.version>.jar` files (typically deployed inside a web application's `WEB-INF/lib/` directory on a Java application server) and unpacks them to extract the version string from the `Implementation-Version` entry inside the `META-INF/MANIFEST.MF` file. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common Java application server paths across platforms: 

**Linux**
+  `/opt/tomcat/` 
+  `/usr/share/tomcat/` 
+  `/var/lib/tomcat/` 
+  `/usr/local/tomcat/` 
+  `/opt/wildfly/` 
+  `/opt/jboss/` 
+  `/opt/jetty/` 

**Windows**
+  `C:\Program Files\Apache Software Foundation\` 
+  `C:\Program Files (x86)\Apache Software Foundation\` 

**Example `struts2-core-<specific.version>.jar/META-INF/MANIFEST.MF` file**  
 The following is an example of content inside a `struts2-core-<specific.version>.jar/META-INF/MANIFEST.MF` file. 

```
//truncated

Manifest-Version: 1.0
Implementation-Title: Struts 2 Core
Implementation-Version: 6.4.0
Implementation-Vendor: Apache Software Foundation

//truncated
```

**Example PURL**  
 The following is an example package URL for an Apache Struts application. 

```
Sample PURL: pkg:generic/apache/struts@6.4.0
```

### Apache tomcat
<a name="w2aac41c27c15c11"></a>

**Supported applications**
+  Apache tomcat 

**Note**  
 Vulnerability evaluation only applies to Apache tomcat version 9.0 and higher. 

**Key features**
+  Unpacks the `catalina.jar` file to extract installation macros inside the `META-INF/MANIFEST.MF` file, which contains the version string. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/opt/tomcat/lib/` 
+  `/usr/share/tomcat/lib/` 
+  `/var/lib/tomcat/lib/` 

**macOS**
+  `/Library/Tomcat/lib/` 
+  `/usr/local/tomcat/lib/` 

**Windows**
+  `C:\Program Files\Apache Software Foundation\` 
+  `C:\Program Files (x86)\Apache Software Foundation\` 

**Example `catalina.jar/META-INF/MANIFEST.MF` file**  
 The following is an example of content inside a `catalina.jar/META-INF/MANIFEST.MF` file. 

```
//truncated

Implementation-Title: Apache Tomcat
Implementation-Vendor: Apache Software Foundation
Implementation-Version: 10.1.31

//truncated
```

**Example PURL**  
 The following is an example package URL for an Apache tomcat application. 

```
Sample PURL: pkg:generic/apache/tomcat@10.1.31
```

## Atlassian ecosystem collection
<a name="w2aac41c27c17"></a>

 This section provides details about Atlassian server products and applications. 

### Atlassian Server Products
<a name="w2aac41c27c17b5"></a>

**Supported applications**
+ Jira Core
+ Confluence

**Key features**
+  Jira Core – Parses Maven POM properties from `atlassian-jira-webapp` to extract version information. 
+  Confluence – Parses Maven POM properties from `confluence-webapp` to extract version information. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths: 

**Linux**
+  `/opt/atlassian/jira/atlassian-jira/META-INF/maven/com.atlassian.jira/atlassian-jira-webapp/pom.properties` 
+  `/opt/atlassian/confluence/confluence/META-INF/maven/com.atlassian.confluence/confluence-webapp/pom.properties` 

**Example PURL**  
 The following are example package URLs for Atlassian server products. 

```
// Jira Core
pkg:generic/atlassian/jira-core@10.0.1?distro=linux

// Confluence
pkg:generic/atlassian/confluence@9.2.7?distro=linux
```

### Atlassian Applications
<a name="w2aac41c27c17b7"></a>

**Supported applications**
+ Jira Software
+ Jira Service Management

**Key features**
+  Jira Software – Detects via `jira-software-application` JAR and extracts version from Maven POM properties. 
+  Jira Service Management – Detects via `jira-servicedesk-application` JAR and extracts version from Maven POM properties. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths: 

**Linux**
+  `/opt/atlassian/jira/atlassian-jira/WEB-INF/application-installation/jira-software-application/jira-software-application-*.jar` 
+  `/opt/atlassian/jira/atlassian-jira/WEB-INF/application-installation/jira-servicedesk-application/jira-servicedesk-application-*.jar` 

**Example PURL**  
 The following are example package URLs for Atlassian applications. 

```
// Jira Software
pkg:generic/atlassian/jira-software@10.3.9?distro=linux

// Jira Service Management
pkg:generic/atlassian/jira-service-management@10.3.9?distro=linux
```

## Claude Code ecosystem collection
<a name="w2aac41c27c19"></a>

**Supported applications**
+  Claude Code CLI (Anthropic) 

**Key features**
+  Claude Code is distributed as an npm package (`@anthropic-ai/claude-code`). The scanner discovers the `claude` CLI binary and resolves `package.json` relative to it using the standard npm `<prefix>/bin/<binary>` to `<prefix>/lib/node_modules/@anthropic-ai/claude-code/package.json` layout. 
+  Version is read from the `version` field of `package.json`. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux and macOS**
+  `/usr/bin/claude` 
+  `/usr/local/bin/claude` 
+  `~/.local/bin/claude` 
+  `~/.npm-global/bin/claude` 

**Windows**
+  `%APPDATA%\npm\claude.cmd` 

**Example PURL**  
 The following is an example package URL for Claude Code. 

```
Sample PURL: pkg:generic/anthropic/claude-code@1.0.5?distro=linux
```

## Conda ecosystem collection
<a name="w2aac41c27c21"></a>

**Supported applications**
+  Miniconda environments 
+  Anaconda environments 
+  Miniforge environments 
+  Mambaforge environments 

**Key features**
+  Parses `conda-meta/*.json` package records written by conda and mamba in each conda environment. 
+  Extracts the package name, version, build string, subdir (target platform), and archive type (`conda` or `tar.bz2`) per [CEP 26](https://github.com/conda/ceps/blob/main/cep-0026.md). 
+  Generates conda Package URLs. 
+  Filters out macOS resource-fork files (`._*`) and skips records with an empty name or version. 

**Supported platforms**  
 For localhost scans, the Amazon Inspector SBOM Generator scans conda-meta directories at the following installer-default and per-user paths. For container, directory, and archive scans, the Amazon Inspector SBOM Generator detects `conda-meta/*.json` records anywhere in the tree. 

**Linux**
+  `/opt/conda` 
+  `/opt/miniconda3`, `/opt/anaconda3`, `/opt/miniforge3` 
+  `/root/miniconda3`, `/root/anaconda3`, `/root/miniforge3` 
+  `/home/<user>/miniconda3`, `/home/<user>/anaconda3`, `/home/<user>/miniforge3` 
+  `~/.conda/envs/<env>` 

**macOS**
+  `/opt/miniconda3`, `/opt/anaconda3` 
+  `/opt/homebrew/anaconda3`, `/usr/local/anaconda3` 
+  `/opt/homebrew/Caskroom/miniconda/base`, `/opt/homebrew/Caskroom/miniforge/base` 
+  `/Users/<user>/miniconda3`, `/Users/<user>/anaconda3`, `/Users/<user>/miniforge3` 
+  `~/.conda/envs/<env>` 

**Windows**
+  `C:\ProgramData\miniconda3`, `C:\ProgramData\anaconda3`, `C:\ProgramData\miniforge3` 
+  `C:\Users\<user>\miniconda3`, `C:\Users\<user>\anaconda3`, `C:\Users\<user>\miniforge3` 
+  `C:\Users\<user>\.conda\envs\<env>` 

**Example `conda-meta` record path**  
 The following is an example path for a conda package record. 

```
/opt/miniforge3/conda-meta/numpy-1.24.0-py311h64a7726_0.json
```

**Example PURL**  
 The following are example package URLs for a platform-specific conda package and a `noarch` conda package. 

```
pkg:conda/numpy@1.24.0?build=py311h64a7726_0&subdir=linux-64&type=conda
pkg:conda/flask@3.0.0?build=pyhd8ed1ab_0&subdir=noarch&type=conda
```

## Curl ecosystem collection
<a name="w2aac41c27c23"></a>

 This section provides details about Curl and Libcurl applications. 

### Curl
<a name="w2aac41c27c23b5"></a>

**Supported applications**
+  Curl 

**Supported platforms**
+  Unix – Linux and macOS 
  +  `/usr/local/bin/curl` 

**Key features – Curl**
+  Examines curl binaries to extract the embedded version information. 

**Note**  
 Specifically, it searches for version strings in the binary executable `.rodata` section (for ELF binaries on Linux), `.rdata` section (for PE binaries on Windows), or `__cstring` section (for Mach-O binaries on macOS). 

**Curl version string**  
 The following is an example of a version string embedded in a Curl binary: 

```
curl/8.14.1
```

 Version `8.14.1` is extracted from the string to identify the Curl version. 

**Example PURL (Curl)**  
 The following is an example package URL for a Curl binary. 

```
Sample PURL: pkg:generic/curl/curl@8.14.1
```

### Libcurl
<a name="w2aac41c27c23b7"></a>

**Supported applications**
+  Libcurl 

**Supported platforms**
+  Unix – Linux and macOS 
  +  `/usr/local/include/curl/curlver.h` 

**Key features – Libcurl**
+  Examines `curlver.h` to extract embedded version information for Libcurl. 

**Note**  
 Specifically, it extracts the version from the defined `LIBCURL_VERSION_MAJOR`, `LIBCURL_VERSION_MINOR`, and `LIBCURL_VERSION_PATCH` variables. 

**Libcurl version string**  
 The following is an example of the version variables in a `curlver.h` file: 

```
#define LIBCURL_VERSION_MAJOR 8
#define LIBCURL_VERSION_MINOR 14
#define LIBCURL_VERSION_PATCH 1
```

 Version `8.14.1` is extracted from these lines to identify the Libcurl version. 

**Example PURL (Libcurl)**  
 The following is an example package URL for a Libcurl version file. 

```
Sample PURL: pkg:generic/curl/libcurl@8.14.1
```

## Cursor ecosystem collection
<a name="w2aac41c27c25"></a>

**Supported applications**
+  Cursor (by Anysphere) 

**Key features**
+  Examines installations of Cursor, an Electron-based AI code editor by Anysphere. Extracts the version from the application's `resources/app/package.json` Electron manifest. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/usr/share/cursor/` 
+  `/usr/bin/cursor` 
+  `~/.local/bin/cursor` 

**Windows**
+  `%LOCALAPPDATA%\Programs\cursor\` 
+  `<SystemDrive>\Program Files\cursor\` 

**Example PURL**  
 The following is an example package URL for Cursor. 

```
Sample PURL: pkg:generic/cursor/cursor@0.42.3?distro=linux
```

## Docker binaries ecosystem collection
<a name="w2aac41c27c27"></a>

**Supported applications**
+  docker (docker version 20.10.18\+) 
+  dockerd (docker version 20.10.18\+) 
+  containerd (docker version 20.10.18\+) 
+  runc (docker version 29.0.0\+) 

**Note**  
 Vulnerability evaluation only applies to Docker versions 25.0.0\+. Earlier versions of Docker binaries may be collected, but they are no longer supported by Docker. 

**Key features**
+  Examines Docker static binaries to extract version information. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for binaries in the installation paths recommended in Docker's static binary installation documentation: 

**Linux**
+  `/usr/bin/` 

**macOS**
+  `/usr/local/bin/` 

**Windows**
+  `C:\Program Files\Docker\` 

**Example PURL**  
 The following is an example package URL for Docker. 

```
pkg:generic/docker/docker@29.4.0
pkg:generic/docker/dockerd@29.4.0
pkg:generic/docker/containerd@2.2.2
pkg:generic/docker/runc@1.3.5
```

## Elasticsearch ecosystem collection
<a name="w2aac41c27c29"></a>

**Supported applications**
+  Elasticsearch 

**Note**  
 Vulnerability evaluation only applies to Elasticsearch version 7.17.0. 

**Key features**
+  **Version** – Unpacks the `elasticsearch-<specific.version>.jar` file to extract installation macros inside `META-INF/MANIFEST.MF` files, which contain the Elasticsearch version string. 

**Supported platforms**
+  **Linux** – `/etc/elasticsearch/lib/`, `/opt/elasticsearch/lib/`, and `/usr/share/elasticsearch/lib/` 
+  **macOS** – `/usr/local/var/lib/elasticsearch/lib/` 
+  **Windows** – `C:\elasticsearch\`, `C:\Program Files (x86)\Elastic\elasticsearch\lib\`, and `C:\Program Files\Elastic\elasticsearch\lib\` 

**Example `elasticsearch-<specific.version>.jar/META-INF/MANIFEST.MF` file**  
 The following is an example of an `elasticsearch-<specific.version>.jar/META-INF/MANIFEST.MF` file. 

```
//truncated

Manifest-Version: 1.0
Module-Origin: git@github.com:elastic/elasticsearch.git
X-Compile-Elasticsearch-Version: 8.19.0-SNAPSHOT
X-Compile-Lucene-Version: 9.12.1
X-Compile-Elasticsearch-Snapshot: true

//truncated
```

**Example PURL**  
 The following is an example package URL for an `elasticsearch-<specific.version>.jar/META-INF/MANIFEST.MF` file. 

```
pkg:generic/elastic/elasticsearch@8.19.0-SNAPSHOT
```

## Generic AI/ML Models ecosystem collection
<a name="w2aac41c27c31"></a>

**Supported applications**
+  Locally stored AI/ML model files across common frameworks and tools 

**Key features**
+  Detects AI/ML model files based on file extension: `.gguf`, `.safetensors`, `.onnx`, `.pt`, `.pth`, and `.h5`. 
+  Scans common model directories used by popular AI/ML frameworks and local inference tools. 
+  Detected files are generated as components with the `machine-learning-model` component type. 

**Note**  
 No PURL is generated for components detected by this collector. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for model files in common paths across platforms: 

**Linux and macOS**
+  `~/.keras/models` 
+  `~/.cache/lm-studio/models` 
+  `~/.local/share/nomic.ai/GPT4All` 
+  `~/.jan/models` 
+  `~/.cache/llama.cpp` 
+  `~/.tabby/models` 
+  `~/.local/share/localai/models` 
+  `~/text-generation-webui/models` 
+  `~/ComfyUI/models` 
+  `~/stable-diffusion-webui/models` 

## GitHub Copilot ecosystem collection
<a name="w2aac41c27c33"></a>

**Supported applications**
+  GitHub Copilot CLI 
+  GitHub Copilot VS Code extension 
+  GitHub Copilot JetBrains plugin 

**Key features**
+  Detects Copilot across three install surfaces: npm-distributed CLI (resolves `package.json` from the binary path via the npm layout), VS Code extension (parses `package.json` in `github.copilot-<version>` directories; excludes the separate `github.copilot-chat-*` extension), and JetBrains plugin (parses `META-INF/plugin.xml` for the `<version>` element). 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux and macOS**
+  `/usr/bin/github-copilot-cli` 
+  `/usr/local/bin/github-copilot-cli` 
+  `~/.local/bin/github-copilot-cli` 
+  `~/.vscode/extensions/github.copilot-*/` 
+  `<IDE>/plugins/github-copilot/META-INF/plugin.xml` 

**Windows**
+  `%APPDATA%\npm\github-copilot-cli.cmd` 
+  `%USERPROFILE%\.vscode\extensions\github.copilot-*\` 
+  `%APPDATA%\JetBrains\<IDE>\plugins\github-copilot\` 

**Example PURL**  
 The following is an example package URL for GitHub Copilot. 

```
Sample PURL: pkg:generic/github/copilot@0.1.36?distro=linux
```

## Google ecosystem collection
<a name="w2aac41c27c35"></a>

**Supported applications**
+  Google Chrome 
+  Puppeteer (supports the puppeteer library; puppeteer-core is not included) 

**Note**  
 Puppeteer supports the puppeteer library. Puppeteer core is not included. 

**Supported artifacts**  
 Amazon Inspector collects Google Chrome information from the following: 
+  The `chrome/VERSION` file (build source) 
+  The `chrome.exe` file (Windows Chrome installation) 
+  The `puppeteer` file (installation) 

 For each of the supported artifacts, the Sbomgen parses and collects either the chrome file or the puppeteer file. For puppeteer installations, the corresponding Chromium version is collected based on the puppeteer version. For more information, see [Supported browsers](https://pptr.dev/supported-browsers) on the Puppeteer website. 

 When any of the following environment variables is set to `true`, evaluation is skipped, and the `skip_chromium_download=true` qualifier is added to the Puppeteer package URL. 
+  `PUPPETEER_SKIP_CHROMIUM_DOWNLOAD` 
+  `PUPPETEER_CHROME_SKIP_DOWNLOAD` 
+  `PUPPETEER_SKIP_DOWNLOAD` 

**Example `chrome/VERSION` version file**  
 The following is an example of the `chrome/VERSION` version file. 

```
MAJOR=130
MINOR=0
BUILD=6723
PATCH=58
```

**Example PURL**  
 The following is an example package URL for a `chrome/VERSION` version file. 

```
Sample PURL: pkg:generic/google/chrome@130.0.6723.58
```

**Example `puppeteer` version file**  
 The following is an example of the `puppeteer` version file. 

```
{
"name": "puppeteer",
"version": "23.9.0",
"description": "A high-level API to control headless Chrome over the DevTools Protocol",
"keywords": [
  "puppeteer",
  "chrome",
  "headless",
  "automation"
]
}
```

**Example PURL**  
 The following is an example package URL for a `puppeteer` version file. 

```
Sample PURL: pkg:generic/google/puppeteer@23.9.0
```

**Example PURL**  
 The following is an example package URL with skip qualifier for a `puppeteer` version file. 

```
pkg:generic/google/puppeteer@22.15.0?distro=linux&skip_chromium_download=true
```

## Homebrew ecosystem collection
<a name="w2aac41c27c37"></a>

**Supported applications**
+  Homebrew package manager 

**Key features**
+  Detects Homebrew-managed packages by reading each formula's `INSTALL_RECEIPT.json` under the Homebrew `Cellar` directory. 
+  Scans the default `Cellar` locations (`/usr/local/Cellar`, `/opt/homebrew/Cellar`, and `/home/linuxbrew/.linuxbrew/Cellar`), as well as the location named by the `HOMEBREW_CELLAR` environment variable. 
+  Generates Homebrew Package URLs with the `brew` type. 

**Supported platforms**
+  macOS 
+  Linux 

**Example path**  
 The following is an example of a Homebrew package install receipt path. 

```
/opt/homebrew/Cellar/<name>/<version>/INSTALL_RECEIPT.json
```

**Example PURL**  
 The following is an example package URL for a Homebrew-managed package. 

```
pkg:brew/<name>@<version>
```

## HuggingFace ecosystem collection
<a name="w2aac41c27c39"></a>

**Supported applications**
+  HuggingFace `hf` CLI 

**Key features**
+  Extracts locally cached AI/ML models installed by HuggingFace. 
+  Generates HuggingFace Package URLs. 
+  Models downloaded using `hf download --local-dir` are not currently supported. 

**Example path**  
 The following is an example of a cached HuggingFace model path. 

```
/home/ec2-user/.cache/huggingface/hub/models--MiniMaxAI--MiniMax-M2.5/snapshots/<hash>
```

**Example PURL**  
 The following is an example package URL for a HuggingFace model. The component type is `machine-learning-model`. 

```
pkg:huggingface/MiniMaxAI/MiniMax-M2.5@<hash>
```

## Java ecosystem collection
<a name="w2aac41c27c41"></a>

**Supported applications**
+  Oracle JDK 
+  Oracle JRE 
+  Amazon Corretto 

**Key features**
+  Extracts the string of the Java installation. 
+  Identifies the directory path that contains the Java runtime. 
+  Identifies the vendor as Oracle JDK, Oracle JRE, or Amazon Corretto. 

 The Amazon Inspector SBOM Generator scans for Java installations across the following installation paths and platforms: 
+  macOS: `/Library/Java/JavaVirtualMachines` 
+  Linux 32-bit: `/usr/lib/jvm` 
+  Linux 64-bit: `/usr/lib64/jvm` 
+  Linux (generic): `/usr/java` and `/opt/java` 

**Example Java version information**  
 The following are examples of Java release information for Amazon Corretto and Oracle JDK. 

```
// Amazon Corretto
IMPLEMENTOR="Amazon.com Inc."
IMPLEMENTOR_VERSION="Corretto-17.0.11.9.1"
JAVA_RUNTIME_VERSION="17.0.11+9-LTS"
JAVA_VERSION="17.0.11"
JAVA_VERSION_DATE="2024-04-16"
LIBC="default"
MODULES="java.base java.compiler java.datatransfer java.xml java.prefs java.desktop java.instrument java.logging java.management java.security.sasl java.naming java.rmi java.management.rmi java.net.http java.scripting java.security.jgss java.transaction.xa java.sql java.sql.rowset java.xml.crypto java.se java.smartcardio jdk.accessibility jdk.internal.jvmstat jdk.attach jdk.charsets jdk.compiler jdk.crypto.ec jdk.crypto.cryptoki jdk.dynalink jdk.internal.ed jdk.editpad jdk.hotspot.agent jdk.httpserver jdk.incubator.foreign jdk.incubator.vector jdk.internal.le jdk.internal.opt jdk.internal.vm.ci jdk.internal.vm.compiler jdk.internal.vm.compiler.management jdk.jartool jdk.javadoc jdk.jcmd jdk.management jdk.management.agent jdk.jconsole jdk.jdeps jdk.jdwp.agent jdk.jdi jdk.jfr jdk.jlink jdk.jpackage jdk.jshell jdk.jsobject jdk.jstatd jdk.localedata jdk.management.jfr jdk.naming.dns jdk.naming.rmi jdk.net jdk.nio.mapmode jdk.random jdk.sctp jdk.security.auth jdk.security.jgss jdk.unsupported jdk.unsupported.desktop jdk.xml.dom jdk.zipfs"
OS_ARCH="x86_64"
OS_NAME="Darwin"
SOURCE=".:git:7917f11551e8+"

// JDK
IMPLEMENTOR="Oracle Corporation"
JAVA_VERSION="19"
JAVA_VERSION_DATE="2022-09-20"
LIBC="default"
MODULES="java.base java.compiler java.datatransfer java.xml java.prefs java.desktop java.instrument java.logging java.management java.security.sasl java.naming java.rmi java.management.rmi java.net.http java.scripting java.security.jgss java.transaction.xa java.sql java.sql.rowset java.xml.crypto java.se java.smartcardio jdk.accessibility jdk.internal.jvmstat jdk.attach jdk.charsets jdk.zipfs jdk.compiler jdk.crypto.ec jdk.crypto.cryptoki jdk.dynalink jdk.internal.ed jdk.editpad jdk.hotspot.agent jdk.httpserver jdk.incubator.concurrent jdk.incubator.vector jdk.internal.le jdk.internal.opt jdk.internal.vm.ci jdk.internal.vm.compiler jdk.internal.vm.compiler.management jdk.jartool jdk.javadoc jdk.jcmd jdk.management jdk.management.agent jdk.jconsole jdk.jdeps jdk.jdwp.agent jdk.jdi jdk.jfr jdk.jlink jdk.jpackage jdk.jshell jdk.jsobject jdk.jstatd jdk.localedata jdk.management.jfr jdk.naming.dns jdk.naming.rmi jdk.net jdk.nio.mapmode jdk.random jdk.sctp jdk.security.auth jdk.security.jgss jdk.unsupported jdk.unsupported.desktop jdk.xml.dom"
OS_ARCH="x86_64"
OS_NAME="Darwin"
SOURCE=".:git:53b4a11304b0 open:git:967a28c3d85f"
```

**Example PURL**  
 The following are example package URLs for Java releases. 

```
Sample PURL:
# Amazon Corretto
pkg:generic/amazon/amazon-corretto@21.0.3
# Oracle JDK
pkg:generic/oracle/jdk@11.0.16
# Oracle JRE
pkg:generic/oracle/jre@20
```

## Jenkins ecosystem collection
<a name="w2aac41c27c43"></a>

**Supported applications**
+  Jenkins Core 

**Note**  
 Vulnerability evaluation applies to Jenkins version 2.400.\* and higher. 

**Key features**
+  Extracts version information from the `jenkins.war` file by reading the `META-INF/MANIFEST.MF` file, which contains the Jenkins version string. 

 The Amazon Inspector SBOM Generator looks for Jenkins installations in common installation paths across platforms: 

**Linux**
+  `/usr/share/jenkins/jenkins.war` 
+  `/usr/share/java/jenkins.war` 

**macOS**
+  `/opt/homebrew/opt/jenkins-lts/libexec/jenkins.war` 

**Windows**
+  `C:\Program Files\Jenkins\Jenkins.war` 
+  `C:\Program Files (x86)\Jenkins\Jenkins.war` 

**Example files**  
 The following are examples of `jenkins.war/META-INF/MANIFEST.MF` files for different releases. 

```
Manifest-Version: 1.0
Created-By: Maven WAR Plugin 3.4.0
Build-Jdk-Spec: 21
Implementation-Title: Jenkins war
Main-Class: executable.Main
Implementation-Version: 2.516.2
Jenkins-Version: 2.516.2
```

```
Manifest-Version: 1.0
Jenkins-Version: 2.414.1
Implementation-Title: Jenkins
Implementation-Version: 2.414.1
Built-By: kohsuke
Created-By: Apache Maven 3.8.6
```

**Sample PURLs**  
 The following are package URLs for version 2.516.2 of the Jenkins LTS release and version 2.414 of the Jenkins automation server release. 

```
LTS: pkg:generic/jenkins/jenkins-core-lts@2.516.2
Regular: pkg:generic/jenkins/jenkins-core@2.414
```

## Kiro CLI ecosystem collection
<a name="w2aac41c27c45"></a>

**Supported applications**
+  Kiro CLI (Amazon AI coding assistant) 

**Key features**
+  Examines the `kiro-cli` binary (or `kiro-cli.appimage`) to extract embedded version information. 
+  Looks for version strings in the binary executable `.rodata` section (for ELF binaries on Linux) or `__cstring` section (for Mach-O binaries on macOS). Version is extracted from the AWS tooling user agent string pattern `Version<X.Y.Z>/`. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `~/.local/bin/kiro-cli` 
+  `/usr/bin/kiro-cli` 
+  `~/Applications/kiro-cli.appimage` 

**macOS**
+  `/Applications/Kiro CLI.app/Contents/MacOS/kiro-cli` 
+  `~/.local/bin/kiro-cli` 

**Example PURL**  
 The following is an example package URL for Kiro CLI. 

```
Sample PURL: pkg:generic/amazon/kiro@1.29.5?distro=linux
```

## MariaDB and MySQL ecosystem collection
<a name="w2aac41c27c47"></a>

### MariaDB
<a name="w2aac41c27c47b3"></a>

**Supported applications**
+  MariaDB Server (10.6\+, 11.x, 12.x) 

**Key features**
+  Extracts version information from database server binaries and header files using database-specific patterns. 
+  Identifies the directory path containing the database server installation. 
+  Automatically distinguishes between MariaDB and MySQL installations using data-driven file type detection. 

 The Amazon Inspector SBOM Generator looks for the MariaDB installation in common installation paths across platforms: 

**Linux**
+  `/usr/bin/mariadbd` 
+  `/usr/sbin/mariadbd` 
+  `/usr/local/bin/mariadbd` 

**macOS**
+  `/opt/homebrew/Cellar/mariadb/include/mysql/mariadb_version.h` (MariaDB) 

**Windows**
+  `C:\Program Files (x86)\MariaDB\include\mysql\mariadb_version.h` (MariaDB) 
+  `C:\Program Files\MariaDB\include\mysql\mariadb_version.h` (MariaDB) 

**Example PURL**  
The following is an example package URL for a MariaDB server.

```
# MariaDB Server

pkg:generic/mysql/mariadb-server@10.11.8
```

### MySQL
<a name="w2aac41c27c47b5"></a>

**Supported applications**
+  Oracle MySQL Server (8.0, 8.4, 9.4\+) 
+  MySQL NDB Cluster 

**Key features**
+  Extracts version information from database server binaries and header files using database-specific patterns. 
+  Identifies the directory path containing the database server installation. 
+  Automatically distinguishes between MySQL and MariaDB installations using data-driven file type detection. 
+  Identifies MySQL NDB Cluster builds of the server and reports them as `mysql-cluster` with the NDB Cluster version. 

 The Amazon Inspector SBOM Generator looks for the MySQL installation in common installation paths across platforms: 

**Linux**
+  `/usr/local/bin/mysqld` 
+  `/usr/bin/mysqld` 
+  `/usr/sbin/mysqld` 

**macOS**
+  `/usr/local/mysql/include/mysql_version.h` (MySQL) 

**Windows**
+  `C:\Program Files\MySQL\MySQL Server\include\mysql_version.h` (MySQL) 
+  `C:\Program Files (x86)\MySQL\MySQL Server\include\mysql_version.h` (MySQL) 
+  `C:\mysql-cluster-*-winx64\bin\mysqld.exe` (MySQL NDB Cluster) 

**Example PURL**  
The following are example package URLs for a MySQL server and a MySQL NDB Cluster server.

```
# Oracle MySQL Server

pkg:generic/mysql/mysql-server@8.0.43

# MySQL NDB Cluster

pkg:generic/mysql/mysql-cluster@7.6.25
```

## Microsoft applications ecosystem collection
<a name="microsoft-app-ecosystem-collection"></a>

 The following Microsoft applications are inventoried by the Amazon Inspector SBOM Generator. Due to limitations in the Microsoft CVRF API, detections in the InspectorScan API are only supported for versions of these applications released in 2021 or later. Findings are mapped to Microsoft KBs or CVEs (where applicable). 

**Supported Microsoft applications (2021\+)**
+ PowerShell
+ NuGet CLI
+ Visual Studio Code
+ Microsoft Edge
+ SharePoint Server
+ Microsoft Defender
+ Exchange Server
+ Visual Studio
+ .NET Core Runtime
+ .NET Framework
+ ASP.NET Core Runtime
+ Microsoft Teams
+ Outlook for Windows
+ Microsoft Office
+ Microsoft 365

**Key features**
+  PowerShell – Examines the `pwsh.exe` file to extract the embedded version information. 
+  NuGet CLI – Examines the `nuget.exe` file to extract the embedded version information. 
+  Visual Studio Code – Examines the `Code.exe` file to extract the embedded version information. 
+  Microsoft Edge – Examines the `msedge.exe` file to extract the embedded version information. 
+  SharePoint Server – Examines the `Microsoft.SharePoint.dll` file to extract the embedded version information. 
+  Microsoft Defender – Examines the `MsMpEng.exe` file to extract the embedded version information. 
+  Exchange Server – Examines the `Exsetup.exe` file to extract the embedded version information. 
+  Visual Studio – Parses the `state.json` file to retrieve the version string from the `catalogInfo.productDisplayVersion` field. 
+ .NET Core Runtime – Searches for the `Microsoft.NETCore.App.deps.json` file in installation paths and extracts the version string from the following file path pattern. 

  ```
  Microsoft.NETCore.App/<VERSION>/Microsoft.NETCore.App.deps.json
  ```
+ .NET Framework – Parses the Windows Registry and reads file metadata to detect installed .NET Framework versions. The scanner checks the following registry keys, registry values, and files. 
  + **Registry Key** (<VERSION\_SUB\_KEY> represents the .NET Framework version, such as v2.0.50727, v3.5, or v4\\Full)

    ```
    HKLM\SOFTWARE\Microsoft\NET Framework Setup\NDP\<VERSION_SUB_KEY>
    ```

    ```
    HKLM\SOFTWARE\Wow6432Node\Microsoft\NET Framework Setup\NDP\<VERSION_SUB_KEY>
    ```
  + **Registry Value**
    + Install – Indicates whether the .NET Framework version is installed.
    + Version – Installed .NET Framework version (version 4.0 or lower)
    + Release – A REG\_DWORD value that maps to the installed .NET Framework version (version 4.5 or later)
  + **DLL Files**

    The scanner extracts the file version from `mscorlib.dll` and `System.dll`. If these files exist, they are added to the SBOM as nested file components. For .NET Framework version 4.5 or later, the largest file version among these files is reported as the version.
+ ASP.NET Core Runtime – Searches for the `Microsoft.AspNetCore.App.deps.json` file in installation paths and extracts the version string from the following file path pattern. 

  ```
  Microsoft.AspNetCore.App/<VERSION>/Microsoft.AspNetCore.App.deps.json
  ```
+ Outlook for Windows – Parses the Windows Registry and extracts the version from the following registry key. 

  ```
  HKLM\SOFTWARE\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\PackageRepository\Packages\Microsoft.OutlookForWindows_<VERSION>_<ARCH>__8wekyb3d8bbwe
  ```
+ Microsoft Teams – Parses the Windows Registry and extracts the version from the following registry key. 

  ```
  HKLM\SOFTWARE\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\PackageRepository\Packages\MSTeams_<VERSION>_<ARCH>__8wekyb3d8bbwe
  ```
+ Microsoft Office 365 / Microsoft 365 – Parses the Windows Registry and extracts the version from the following registry key and value. 
  + Registry Key

    ```
    HKLM\SOFTWARE\Microsoft\Office\ClickToRun\Configuration
    ```
  + Registry Value
    + VersionToReport – Microsoft Office version
    + ProductReleaseIds – List of product IDs. This is used to identify installed Office products. For more information about product IDs, see [product IDs](https://learn.microsoft.com/en-us/troubleshoot/microsoft-365-apps/office-suite-issues/product-ids-supported-office-deployment-click-to-run) on the Microsoft website.
+ Microsoft Office Suite – Collects each installed Office application by examining the following executable files: 
  + `EXCEL.EXE` – Microsoft Excel
  + `WINWORD.EXE` – Microsoft Word
  + `POWERPNT.EXE` – Microsoft PowerPoint
  + `OUTLOOK.EXE` – Microsoft Outlook

   The version number in the Windows Registry is used as the authoritative version number for each installed Office application. 

**Example `state.json` file**  
 The following is an example of a `state.json` file that is used to collect the installed Visual Studio version. 

```
{
    "icon": {
        "mimeType": "image/svg+xml",
        "fileName": "product.svg"
    },
    "updateDate": "2025-11-06T05:05:35.6517471Z",
    "installDate": "2025-11-06T05:05:35.6527436Z",
    "enginePath": "C:\\Program Files (x86)\\Microsoft Visual Studio\\Installer\\resources\\app\\ServiceHub\\Services\\Microsoft.VisualStudio.Setup.Service",
    "installationName": "VisualStudio/17.14.19+36623.8",
    "catalogInfo": {
        "id": "VisualStudio/17.14.19+36623.8",
        "buildBranch": "d17.14",
        "buildVersion": "17.14.36623.8",
        "localBuild": "build-lab",
        "manifestName": "VisualStudio",
        "manifestType": "installer",
        "productDisplayVersion": "17.14.19",
// truncated
```

Example PURL

 The following are example package URLs for each Microsoft application. 

```
// PowerShell
Sample PURL: pkg:generic/microsoft/powershell@7.5.3

// NuGet CLI
Sample PURL: pkg:generic/microsoft/nuget@6.14.0

// Visual Studio Code
Sample PURL: pkg:generic/microsoft/visualstudiocode@1.104.2

// Microsoft Edge
Sample PURL: pkg:generic/microsoft/edge@140.0.3485.94

// SharePoint Server
Sample PURL: pkg:generic/microsoft/sharepoint@23.38.219.1

// Microsoft Defender
Sample PURL: pkg:generic/microsoft/defender@4.18.23110.3

// Exchange Server
Sample PURL: pkg:generic/microsoft/exchangeserver@15.2.2562.17

// Visual Studio
Sample PURL: pkg:generic/microsoft/visualstudio@17.14.19

// .NET Core Runtime
Sample PURL: pkg:generic/microsoft/dotnet@8.0.18

// .NET Framework
Sample PURL: pkg:generic/microsoft/dotnet-framework-v4.8.1@4.8.9320.0

// ASP.NET Core Runtime
Sample PURL: pkg:generic/microsoft/aspdotnet@8.0.18

// Microsoft Teams
Sample PURL: pkg:generic/microsoft/teams@25241.203.3947.4411

// Outlook for Windows
Sample PURL: pkg:generic/microsoft/outlookforwindows@1.2025.916.400

// Microsoft 365 / Office 365
Sample PURL: pkg:generic/microsoft/office@16.0.19127.20264?product_ids=O365HomePremRetail

// Microsoft Word
Sample PURL: pkg:generic/microsoft/word@16.0.19127.20264

// Microsoft Excel
Sample PURL: pkg:generic/microsoft/excel@16.0.19127.20264

// Microsoft PowerPoint
Sample PURL: pkg:generic/microsoft/powerpoint@16.0.19127.20264

// Microsoft Outlook
Sample PURL: pkg:generic/microsoft/outlook@16.0.19127.20264
```

## Microsoft SQL Server ecosystem collection
<a name="w2aac41c27c51"></a>

**Supported applications**
+  Microsoft SQL Server 

**Key features**
+  Reads from the Windows registry to discover installed Microsoft SQL Server instances and extract version information. 
+  Discovers instances through a two-step process: reads the `InstalledInstances` value, resolves each instance path from the `Instance Names\SQL` subkey, then reads setup information from each instance's `Setup` subkey. 
+  Collects instance name, base version, patch level, edition, service pack (if present), and the registry key path. 
+  The component version and PURL use the patch level (full build number). 

**Supported platforms – Windows**  
 The Amazon Inspector SBOM Generator reads from the following Windows registry key to discover installed instances: 

```
HKLM\SOFTWARE\Microsoft\Microsoft SQL Server
```

 The scanner reads the `InstalledInstances` value to enumerate instances, resolves each instance path from the `Instance Names\SQL` subkey, then reads setup information from each instance's `Setup` subkey. 

**Example PURL**  
 The following is an example package URL for a Microsoft SQL Server instance. 

```
pkg:generic/microsoft/sqlserver@16.0.1000.6
```

## MongoDB ecosystem collection
<a name="w2aac41c27c53"></a>

**Supported applications**
+  MongoDB Server (7.0\+, 8.0\+) 

**Key features**
+  Examines mongod binaries to extract embedded version information. 

**Note**  
 The mongod binary can exceed 200 MB in size. To scan for MongoDB, the Amazon Inspector SBOM Generator file size limit must be configured to allow files over 200 MB. 

 The Amazon Inspector SBOM Generator looks for MongoDB installations in common installation paths across platforms: 

**Linux**
+  `/usr/bin/mongod` 
+  `/usr/local/bin/mongod` 

**macOS**
+  `/usr/local/bin/mongod` 
+  `/opt/homebrew/bin/mongod` 

**Windows**
+  `C:\Program Files\MongoDB\Server\bin\mongod.exe` 

**Example PURL**  
 The following is an example package URL for MongoDB Server. 

```
pkg:generic/mongodb/mongodb-server@8.2.4?platform=linux
```

## Mozilla ecosystem collection
<a name="w2aac41c27c55"></a>

**Supported applications**
+  Firefox 
+  Firefox ESR 
+  Thunderbird 

**Key features**
+  Parses the `application.ini` manifest that ships with Mozilla applications. The parser reads only the `[App]` section and stops at the next section header, so keys from other sections, such as `[Gecko]`, are ignored. 
+  Identifies the product from the `RemotingName` field, which resolves to `firefox`, `firefox-esr`, or `thunderbird`. `RemotingName` is used instead of `Name` because the `Name` field is `Firefox` for both the release and ESR channels. 
+  Extracts the version verbatim from the `Version` field. Both `RemotingName` (matching a known product) and `Version` are required. If either is missing, or the `RemotingName` value is not a known Mozilla product, no component is reported. This excludes non-Mozilla Gecko applications that also ship an `application.ini` file. 
+  Detected applications are reported as CycloneDX components with the `application` type. 
+  Records the `SourceRepository` value as the CycloneDX property `amazon:inspector:sbom_generator:mozilla:source_repository` rather than as a package URL qualifier, so it doesn't affect vulnerability identification. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator discovers `application.ini` files by name with the following default paths across platforms: 

**Linux**
+  `/usr/lib/firefox/`, `/usr/lib/firefox-esr/`, `/usr/lib/thunderbird/` 
+  `/usr/lib64/firefox/`, `/usr/lib64/thunderbird/` 
+  `/opt/firefox/`, `/opt/thunderbird/` 
+  `/usr/local/lib/firefox/`, `/usr/local/lib/thunderbird/` 

**macOS**
+  `/Applications/Firefox.app/Contents/Resources/` 
+  `/Applications/Thunderbird.app/Contents/Resources/` 

**Windows**
+  `C:\Program Files\Mozilla Firefox\`, `C:\Program Files (x86)\Mozilla Firefox\` 
+  `C:\Program Files\Mozilla Thunderbird\`, `C:\Program Files (x86)\Mozilla Thunderbird\` 

**Limitations**
+  Installations in non-default paths aren't on the default localhost scan list. To scan them, use the `--path` option to run a directory scan. 
+  Snap and Flatpak packages of Firefox and Thunderbird aren't supported. 
+  Installations from an OS package manager are detected if they contain an `application.ini` file. These installations are also reported by the operating system package collectors. 

**Example `application.ini` file**  
 The following is an example of content inside an `application.ini` file for a Firefox ESR installation. 

```
//truncated

[App]
Vendor=Mozilla
Name=Firefox
RemotingName=firefox-esr
Version=140.14.0
SourceRepository=https://hg.mozilla.org/releases/mozilla-esr140

//truncated
```

 The product `firefox-esr` is taken from the `RemotingName` field, and version `140.14.0` is taken from the `Version` field. 

**Example PURL**  
 The following are example package URLs for Mozilla applications. 

```
// Firefox
pkg:generic/mozilla/firefox@152.0.6?distro=darwin

// Firefox ESR
pkg:generic/mozilla/firefox-esr@140.14.0?distro=linux

// Thunderbird
pkg:generic/mozilla/thunderbird@153.0.3?distro=darwin
```

## Nginx ecosystem collection
<a name="w2aac41c27c57"></a>

**Supported applications**
+  Nginx 

**Supported platforms**  
 The following are supported platforms. 

**Linux**
+  `/usr/sbin/nginx` 
+  `/usr/local/nginx` 
+  `/usr/local/etc/nginx` 
+  `/usr/local/nginx/nginx` 
+  `/usr/local/nginx/sbin/nginx` 
+  `/etc/nginx/nginx` 

**Windows**
+  `C:\nginx\nginx.exe` 
+  `C:\nginx-x.y.z\nginx.exe` (where `x.y.z` is an arbitrary version) 

**macOS**
+  `/usr/local/etc/nginx/nginx` 

**Key features**  
 This collection examines binaries to extract embedded version information. It searches for version strings in the binary executable `.rodata` section (for ELF binaries on Linux), `.rdata` section (for PE binaries on Windows), or `__cstring` section (for Mach-O binaries on macOS). 

**Example version string**  
 The following is an example of a version string embedded in an Nginx binary. 

```
nginx version: nginx/1.27.5
```

 Version `1.27.5` is extracted to identify the Nginx version. 

**Example PURL**  
 The following is an example package URL for Nginx. 

```
Sample PURL: pkg:generic/nginx/nginx@1.27.5
```

## Node.js runtime collection
<a name="w2aac41c27c59"></a>

**Supported applications**
+  `node` runtime binary for Node.js 

**Supported platforms**  
 The following are supported platforms. In these paths, `*` represents an arbitrary version. 

**Linux**
+  `/usr/local/bin/node` 
+  `/usr/bin/node` 
+  `/nodejs/bin/node` 
+  `~/.nvm/versions/node/*/bin/node` 
+  `~/.local/share/fnm/node-versions/*/installation/bin/node` 
+  `~/.asdf/installs/nodejs/*/bin/node` 
+  `~/.local/share/mise/installs/node/*/bin/node` 
+  `~/.volta/tools/image/node/*/bin/node` 

**Windows**
+  `C:\Program Files\nodejs\node.exe` 
+  `C:\Program Files (x86)\nodejs\node.exe` 
+  `%APPDATA%\fnm\node-versions\*\installation\node.exe` 

**macOS**
+  `/opt/homebrew/Cellar/node/*/bin/node` 

**Key features**  
 This collection examines binaries to extract embedded version information. It searches for version strings in the binary executable `.rodata` section (for ELF binaries on Linux), `.rdata` section (for PE binaries on Windows), or `__cstring` section (for Mach-O binaries on macOS). 

**Example version string**  
 The following is an example of a version string embedded in a Node.js runtime binary. 

```
node.js/v24.11.1
```

 Version `24.11.1` is extracted to identify the Node.js runtime version. 

**Example PURL**  
 The following is an example package URL for Node.js. 

```
Sample PURL: pkg:generic/nodejs/node@24.11.1
```

## Ollama ecosystem collection
<a name="w2aac41c27c61"></a>

**Supported applications**
+  Ollama (local LLM runtime) 

**Key features**
+  Examines the `ollama` binary (or `ollama.exe` on Windows) to extract embedded version information. 
+  Ollama is a Go binary with the version injected at build time via `-ldflags -X`, which appears in the binary's data section as a tilde-prefixed string (for example, `~0.21.0`). On Homebrew-built macOS binaries, the version may alternatively be present in the Go module build info as `ollama\tv<version>`. 
+  Detects Ollama 0.35 and later release binaries for Linux (amd64 and arm64), such as those installed by the Ollama install script. These binaries record the module version as `(devel)` and have no tilde before the version string, so the Amazon Inspector SBOM Generator identifies them by the `github.com/ollama/ollama` main module in the Go build info and reads the version from the binary's constant section. If more than one version candidate remains, no component is reported. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/usr/local/bin/ollama` 
+  `/usr/bin/ollama` 
+  `~/.local/bin/ollama` 

**macOS**
+  `/Applications/Ollama.app/Contents/MacOS/ollama` 
+  `/usr/local/bin/ollama` 
+  `/opt/homebrew/bin/ollama` 

**Windows**
+  `%LOCALAPPDATA%\Programs\Ollama\ollama.exe` 
+  `%ProgramFiles%\Ollama\ollama.exe` 

**Example version string**  
 The following is an example of a version string embedded in an Ollama binary. 

```
~0.21.0
```

 Version `0.21.0` is extracted to identify the Ollama version. 

**Example PURL**  
 The following is an example package URL for Ollama. 

```
Sample PURL: pkg:generic/ollama/ollama@0.21.0?distro=linux
```

## Ollama Model Collector ecosystem collection
<a name="w2aac41c27c63"></a>

**Supported applications**
+  Ollama CLI 

**Key features**
+  Extracts locally cached AI/ML models installed by Ollama. 
+  Generates Ollama Package URLs. 

**Example path**  
 The following is an example of a cached Ollama model path. 

```
/usr/share/ollama/.ollama/models/manifests/registry.ollama.ai/library/gemma4/latest
```

**Example PURL**  
 The following is an example package URL for an Ollama model. The component type is `machine-learning-model`. 

```
pkg:ollama/gemma4@<hash>
```

## OpenSSH ecosystem collection
<a name="w2aac41c27c65"></a>

**Supported applications**
+  OpenSSH (version 9) 
+  OpenSSH (version 10) 

**Supported platforms – Linux and macOS**
+  `/usr/sbin/sshd` 
+  `/usr/local/sbin/sshd` 

**Supported platforms – Windows**
+  `C:\Windows\System32\OpenSSH\sshd.exe` 
+  `C:\Program Files\OpenSSH\sshd.exe` 
+  `C:\Program Files (x86)\OpenSSH\sshd.exe` 
+  `C:\OpenSSH\sshd.exe` 

**Key features**
+  Examines `sshd` binaries to extract embedded version information. 
+  Looks for version strings in the binary executable `.rodata` section (for ELF binaries on Linux), `__cstring` section (for Mach-O binaries on macOS), or `.rdata` section (for PE binaries on Windows). 
+  Adds a `distro` qualifier to the package URL that names the operating system family (`linux`, `darwin`, or `windows`), so that advisories affecting a single platform can be matched. 

**Example version string**  
 The following is an example of a version string embedded in an OpenSSH binary. 

```
OpenSSH_9.9p2
```

 Version `9.9p2` is extracted to identify the OpenSSH version. 

**Example PURL**  
 The following is an example package URL for OpenSSH. 

```
Sample PURL: pkg:generic/openssh/openssh@9.9p2?distro=linux
```

## OpenSSL ecosystem collection
<a name="w2aac41c27c67"></a>

**Supported applications**  
 Support for OpenSSL libraries and development packages is limited to software built with official OpenSSL 3.0.0 releases and later. The software also must follow semantic versioning. Custom or forked OpenSSL variants and versions lower than 3.0.0 are not supported. 

 The Amazon Inspector SBOM Generator extracts key package information for each installed OpenSSL instance. 

**Key features**
+  Extracts the base semantic version (SemVer) string from the OpenSSL header file. 
+  Identifies the directory path containing the OpenSSL installation. 

 The Amazon Inspector SBOM Generator looks for OpenSSL installations by scanning for the `opensslv.h` file in common installation paths across platforms. 

**Example installation paths for Linux and Unix**  
 The following are example installation paths for Linux and Unix. 

```
/usr/local/include/openssl/opensslv.h
/usr/local/ssl/include/openssl/opensslv.h
/usr/local/openssl/include/openssl/opensslv.h
/usr/local/opt/openssl/include/openssl/opensslv.h
/usr/include/openssl/opensslv.h
```

 The Amazon Inspector SBOM Generator extracts version information by parsing the `opensslv.h` file and looking for the version definitions. 

```
# define OPENSSL_VERSION_MAJOR  3
# define OPENSSL_VERSION_MINOR  4
# define OPENSSL_VERSION_PATCH  0
```

**Example PURL**  
 The following is an example package URL for the OpenSSL version. 

```
Sample PURL: pkg:generic/openssl/openssl@3.4.0
```

## Oracle Database Server collection
<a name="w2aac41c27c69"></a>

**Supported applications**
+  Oracle Database 

**Supported platforms – Linux**
+  `/opt/oracle` 
+  `/u01/app/oracle` 

**Note**  
 Vulnerability evaluation applies only to Oracle Database Server version 19 and higher. 

**Key features**
+  Examines Oracle binaries to extract embedded version information. 
+  Looks for version strings in the binary executable `.rodata` section (for ELF binaries on Linux). 
+  Version information follows a specific format that includes the RDBMS version string. 

**Example version string**  
 The following is an example of a version string embedded in an Oracle Database binary: 

```
RDBMS_23.7.0.25.01DBRU_LINUX.X64_240304
```

 Version `23.7.0.25.01` is extracted to identify the Oracle Database version. 

**Example PURL**  
 The following is an example package URL for Oracle Database. 

```
Sample PURL: pkg:generic/oracle/database@23.7.0.25.01
```

## PHP ecosystem collection
<a name="w2aac41c27c71"></a>

**Supported applications**
+  PHP (version 8.1 and higher) 

**Key features**
+  Extracts version information from PHP binary executables using embedded version strings. 
+  Identifies the directory path containing the PHP binary. 
+  Automatically detects both standard PHP binaries and versioned installations, such as `php8.1`, `php8.2`, and `php8.3`. 

 The Amazon Inspector SBOM Generator looks for PHP installations in common installation paths across platforms: 

**Linux**
+  `/usr/bin/php8.1` through `/usr/bin/php8.9` 
+  `/usr/sbin/php8.1` through `/usr/sbin/php8.9` 
+  `/usr/local/bin/php`, `/usr/bin/php`, `/usr/sbin/php` 
+  `/usr/local/bin/php8.1` through `/usr/local/bin/php8.9` (versioned binaries) 

**macOS**
+  `/opt/homebrew/bin/php` 
+  `/usr/bin/php` 
+  `/usr/local/bin/php` 

**Windows**
+  `C:\php\php.exe` 
+  `C:\php8.1\php.exe` through `C:\php8.9\php.exe` (versioned directories) 

**Example PHP version extraction**  
 The Amazon Inspector SBOM Generator extracts version information from PHP binaries by searching for embedded version strings using the following pattern. 

```
X-Powered-By: PHP/8.4.12
```

 Version `8.4.12` is extracted from this pattern to identify the PHP version. 

**Example PURL**  
 The following is an example package URL for PHP. 

```
pkg:generic/php/php@8.4.12
```

## Redis ecosystem collection
<a name="w2aac41c27c73"></a>

**Supported applications**
+  Redis (version 7.2 and higher) 

**Key features**
+  Extracts version information from Redis `redis-server` binary executables using embedded version strings. 
+  Searches for version strings in the binary executable `.rodata` section (for ELF binaries on Linux) or `__cstring` section (for Mach-O binaries on macOS). 

 The Amazon Inspector SBOM Generator looks for Redis installations in common installation paths across platforms: 

**Linux**
+  `/usr/bin/redis-server` 
+  `/usr/local/bin/redis-server` 

**macOS**
+  `/opt/homebrew/bin/redis-server` 
+  `/usr/local/bin/redis-server` 

**Example version string**  
 The following is an example of a version string embedded in a Redis binary. 

```
redis-7.2.6
```

 Version `7.2.6` is extracted to identify the Redis version. 

**Example PURL**  
 The following is an example package URL for Redis. 

```
pkg:generic/redis/redis@7.2.6
```

## Standalone AI applications ecosystem collection
<a name="w2aac41c27c75"></a>

 The Amazon Inspector SBOM Generator detects standalone AI desktop and local LLM applications that are installed outside a package manager. Detected applications are reported as CycloneDX components with the `application` type and a `generic` Package URL type. The version-extraction method differs per application, as described in the following table. 


| Application | Scanner name | Version source | Example PURL | 
| --- | --- | --- | --- | 
| Tabby (TabbyML) | `tabby-installation` | Binary constant section (OTEL `service.version`) | `pkg:generic/tabbyml/tabby@<version>` | 
| Claude Desktop | `claude-desktop-installation` | Windows PE `ProductVersion` (`StringFileInfo`) | `pkg:generic/anthropic/claude-desktop@<version>` | 
| LM Studio | `lm-studio-installation` | Electron `resources/app/package.json` | `pkg:generic/lmstudio/lm-studio@<version>` | 
| Jan | `jan-installation` | Binary anchor `<version>jan.ai.app` (Tauri) | `pkg:generic/janhq/jan@<version>` | 
| GPT4All | `gpt4all-installation` | Binary anchor: the application-name string `GPT4All` followed by a null byte and `<version>` (Qt) | `pkg:generic/nomic-ai/gpt4all@<version>` | 

**Supported platforms**  
 Windows and Linux (application-only scope). 

**Note**  
 Installations in non-default install prefixes require the `--path` argument. A build that lacks the expected version anchor yields no component. 

## Visual Studio Code extensions ecosystem collection
<a name="w2aac41c27c77"></a>

 The `vscode-extensions` scanner detects editor extensions installed in the Visual Studio Code family of editors. It belongs to the `localhost-only` scanner group, so it runs by default for localhost scans. For other scan types, add it with `--additional-scanners vscode-extensions`. 

**Supported applications**
+  Visual Studio Code and Visual Studio Code Insiders 
+  VSCodium 
+  Cursor 
+  Windsurf 
+  Kiro 

**Key features**
+  Reads each extension's `package.json` manifest for its publisher, name, and version. 
+  Skips extensions that the editor has marked as obsolete in the `.obsolete` file, and reports an extension installed in more than one editor once. 
+  Reads the editor's `extensions.json` file to add qualifiers to the package URL: `platform` for a platform-specific extension, and `repository_url=https://open-vsx.org` for an extension installed from Open VSX by VSCodium, Cursor, Windsurf, or Kiro. 
+  With the `--collect-licenses` argument, reports the license declared in the manifest. 

**Supported platforms**  
 Cross-platform. The Amazon Inspector SBOM Generator scans the `extensions` directory under the following editor directories in each user's home directory. On Windows, it also scans the SYSTEM profile. 
+  `.vscode` (Visual Studio Code) 
+  `.vscode-insiders` (Visual Studio Code Insiders) 
+  `.vscode-oss` (VSCodium) 
+  `.cursor` (Cursor) 
+  `.windsurf` and `.devin` (Windsurf) 
+  `.kiro` (Kiro) 

**Scanner name**  
 `vscode-extensions` 

**Example PURL**  
 The following is an example package URL for a Visual Studio Code extension. 

```
pkg:vscode-extension/eamodio/gitlens@19.4.0
```

## Windsurf ecosystem collection
<a name="w2aac41c27c79"></a>

**Supported applications**
+  Windsurf (by Codeium) 

**Key features**
+  Examines installations of Windsurf, an Electron-based AI code editor by Codeium. Extracts the version from the application's `resources/app/package.json` Electron manifest. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/usr/share/windsurf/` 
+  `/usr/bin/windsurf` 

**Windows**
+  `%LOCALAPPDATA%\Programs\windsurf\` 
+  `<SystemDrive>\Program Files\Windsurf\` 

**Example PURL**  
 The following is an example package URL for Windsurf. 

```
Sample PURL: pkg:generic/codeium/windsurf@1.10.5?distro=linux
```

## WordPress ecosystem collection
<a name="w2aac41c27c81"></a>

**Supported components**
+  WordPress core 
+  WordPress plugins 
+  WordPress themes 

**Key features**
+  WordPress core – Parses the `/wp-includes/version.php` file to extract the version value from the `$wp_version` variable. 
+  WordPress plugins – Parses the `/wp-content/plugins/<WordPress Plugin>/readme.txt` file or `/wp-content/plugins/<WordPress Plugin>/readme.md` file to extract the `Stable tag` value as the version string. 
+  WordPress themes – Parses the `/wp-content/themes/<WordPress Theme>/style.css` file to extract the version from the version metadata. 

**Example `version.php` file**  
 The following is an example of a WordPress core `version.php` file. 

```
// truncated

/**
* The WordPress version string.
*
* Holds the current version number for WordPress core. Used to bust caches
* and to enable development mode for scripts when running from the /src directory.
*
* @global string $wp_version
*/
$wp_version = '6.5.5';

// truncated
```

**Example PURL**  
 The following is an example package URL for WordPress core. 

```
Sample PURL: pkg:generic/wordpress/core/wordpress@6.5.5
```

**Example `readme.txt` file**  
 The following is an example of a WordPress plugin `readme.txt` file. 

```
=== Plugin Name ===
Contributors: (this should be a list of wordpress.org userid's)
Donate link: https://example.com/
Tags: tag1, tag2
Requires at least: 4.7
Tested up to: 5.4
Stable tag: 4.3
Requires PHP: 7.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

// truncated
```

**Example PURL**  
 The following is an example package URL for a WordPress plugin. 

```
Sample PURL: pkg:generic/wordpress/plugin/exclusive-addons-for-elementor@1.0.0
```

**Example `style.css` file**  
 The following is an example of a WordPress theme `style.css` file. 

```
/*
Author: the WordPress team
Author URI: https://wordpress.org
Description: Twenty Twenty-Four is designed to be flexible, versatile and applicable to any website. Its collection of templates and patterns tailor to different needs, such as presenting a business, blogging and writing or showcasing work. A multitude of possibilities open up with just a few adjustments to color and typography. Twenty Twenty-Four comes with style variations and full page designs to help speed up the site building process, is fully compatible with the site editor, and takes advantage of new design tools introduced in WordPress 6.4.
Requires at least: 6.4
Tested up to: 6.5
Requires PHP: 7.0
Version: 1.2
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: twentytwentyfour
Tags: one-column, custom-colors, custom-menu, custom-logo, editor-style, featured-images, full-site-editing, block-patterns, rtl-language-support, sticky-post, threaded-comments, translation-ready, wide-blocks, block-styles, style-variations, accessibility-ready, blog, portfolio, news
*/
```

**Example PURL**  
 The following is an example package URL for a WordPress theme. 

```
Sample PURL: pkg:generic/wordpress/theme/avada@1.0.0
```

## Zed ecosystem collection
<a name="w2aac41c27c83"></a>

**Supported applications**
+  Zed (by Zed Industries) 

**Key features**
+  Examines the standalone Zed binary distributed by Zed Industries. 
+  Zed is a Rust binary with no manifest. The version is extracted from a constant string embedded in the binary. 

**Supported platforms**  
 The Amazon Inspector SBOM Generator scans for installations in common installation paths across platforms: 

**Linux**
+  `/usr/bin/zed` 
+  `/usr/local/bin/zed` 
+  `~/.local/bin/zed` 

**Windows**
+  `%LOCALAPPDATA%\Zed\` 
+  `<SystemDrive>\Program Files\Zed\` 

**Example PURL**  
 The following is an example package URL for Zed. 

```
Sample PURL: pkg:generic/zed-industries/zed@1.2.6?distro=linux
```