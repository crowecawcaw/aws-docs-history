

# Lambda MicroVM compute images

AWS CodeBuild supports the following images for Lambda MicroVM compute. All images run on Amazon Linux 2023 on `aarch64`, with environment type `ARM_LAMBDA_MICROVM`. Use `aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:{{tag}}` as the image.


**Lambda MicroVM compute image runtimes**  


- **dotnet**
  - **Version:** 10
  - **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:dotnet10

- **golang**
  - **Version:** 1.26 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:go1.26
  - **Version:** 1.27 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:go1.27

- **java**
  - **Version:** corretto11 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:corretto11
  - **Version:** corretto17 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:corretto17
  - **Version:** corretto21 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:corretto21
  - **Version:** corretto25 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:corretto25

- **nodejs**
  - **Version:** 22 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:nodejs22
  - **Version:** 24 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:nodejs24
  - **Version:** 26 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:nodejs26

- **python**
  - **Version:** 3.11 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.11
  - **Version:** 3.12 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.12
  - **Version:** 3.13 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.13
  - **Version:** 3.14 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.14
  - **Version:** 3.15 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:python3.15

- **ruby**
  - **Version:** 3.4 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:ruby3.4
  - **Version:** 4.0 / **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:ruby4.0

- **rust**
  - **Version:** 1.99
  - **Image:** aws/codebuild/amazonlinux-aarch64-lambda-microvm-standard:rust1.99

