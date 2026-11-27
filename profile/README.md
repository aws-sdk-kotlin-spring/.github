**AWS SDK Kotlin for Spring** brings the [AWS SDK for Kotlin](https://github.com/awslabs/aws-sdk-kotlin) to Spring Boot: fluent, coroutine-friendly templates and auto-configured starters that make S3, Secrets Manager, SQS, and SNS feel like first-class Spring citizens — no Java SDK adapters, no blocking calls.

* **awskotlin** ([`awskotlin`](https://github.com/aws-sdk-kotlin-spring/awskotlin)): The library — `S3Template`, `SecretsManagerTemplate`, `SqsTemplate` with `@SqsListener` annotation-driven listeners, `SnsTemplate` with notification parsing, and a Spring Boot starter per service under the `awskotlin.*` configuration prefix.
* **Examples** ([`examples`](https://github.com/aws-sdk-kotlin-spring/examples)): Runnable Spring Boot applications demonstrating storage, secrets, and messaging against LocalStack.

Snapshots are published to [GitHub Packages](https://github.com/orgs/aws-sdk-kotlin-spring/packages) on every push; releases go to Maven Central.