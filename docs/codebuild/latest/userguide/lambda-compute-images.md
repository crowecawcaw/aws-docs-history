

# Lambda compute images

AWS CodeBuild supports the following Docker images that are available for AWS Lambda compute in CodeBuild.

**Important**  
The `on-failure` attribute is not supported when using Lambda compute or reserved capacity. This attribute only works with EC2 compute images provided by CodeBuild.


**`aarch64` Architecture**  

| Platform | Image identifier | Definition | 
| --- | --- | --- | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:dotnet10 | [al-lambda/aarch64/dotnet10](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/dotnet10) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:go1.26 | [al-lambda/aarch64/go1.26](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/go1.26) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:go1.27 | [al-lambda/aarch64/go1.27](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/go1.27) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-aarch64-lambda-standard:corretto11 | [al-lambda/aarch64/corretto11](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/corretto11) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-aarch64-lambda-standard:corretto17 | [al-lambda/aarch64/corretto17](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/corretto17) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:corretto21 | [al-lambda/aarch64/corretto21](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/corretto21) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:corretto25 | [al-lambda/aarch64/corretto25](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/corretto25) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:nodejs22 | [al-lambda/aarch64/nodejs22](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/nodejs22) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:nodejs24 | [al-lambda/aarch64/nodejs24](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/nodejs24) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:nodejs26 | [al-lambda/aarch64/nodejs26](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/nodejs26) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-aarch64-lambda-standard:python3.11 | [al-lambda/aarch64/python3.11](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/python3.11) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:python3.12 | [al-lambda/aarch64/python3.12](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/python3.12) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:python3.13 | [al-lambda/aarch64/python3.13](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/python3.13) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:python3.14 | [al-lambda/aarch64/python3.14](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/python3.14) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:python3.15 | [al-lambda/aarch64/python3.15](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/python3.15) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:ruby3.3 | [al-lambda/aarch64/ruby3.3](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/ruby3.3) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:ruby3.4 | [al-lambda/aarch64/ruby3.4](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/ruby3.4) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-aarch64-lambda-standard:ruby4.0 | [al-lambda/aarch64/ruby4.0](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/aarch64/ruby4.0) | 


**`x86_64` Architecture**  

| Platform | Image identifier | Definition | 
| --- | --- | --- | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:dotnet10 | [al-lambda/x86\_64/dotnet10](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/dotnet10) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:go1.26 | [al-lambda/x86\_64/go1.26](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/go1.26) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:go1.27 | [al-lambda/x86\_64/go1.27](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/go1.27) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:corretto11 | [al-lambda/x86\_64/corretto11](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/corretto11) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:corretto17 | [al-lambda/x86\_64/corretto17](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/corretto17) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:corretto21 | [al-lambda/x86\_64/corretto21](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/corretto21) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:corretto25 | [al-lambda/x86\_64/corretto25](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/corretto25) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:nodejs22 | [al-lambda/x86\_64/nodejs22](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/nodejs22) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:nodejs24 | [al-lambda/x86\_64/nodejs24](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/nodejs24) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:nodejs26 | [al-lambda/x86\_64/nodejs26](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/nodejs26) | 
| Amazon Linux 2 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:python3.11 | [al-lambda/x86\_64/python3.11](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/python3.11) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:python3.12 | [al-lambda/x86\_64/python3.12](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/python3.12) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:python3.13 | [al-lambda/x86\_64/python3.13](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/python3.13) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:python3.14 | [al-lambda/x86\_64/python3.14](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/python3.14) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:python3.15 | [al-lambda/x86\_64/python3.15](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/python3.15) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:ruby3.3 | [al-lambda/x86\_64/ruby3.3](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/ruby3.3) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:ruby3.4 | [al-lambda/x86\_64/ruby3.4](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/ruby3.4) | 
| Amazon Linux 2023 | aws/codebuild/amazonlinux-x86\_64-lambda-standard:ruby4.0 | [al-lambda/x86\_64/ruby4.0](https://github.com/aws/aws-codebuild-docker-images/tree/master/al-lambda/x86_64/ruby4.0) | 