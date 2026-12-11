## Overview

[AWS Marketplace Entitlement Service](https://docs.aws.amazon.com/marketplace/latest/userguide/entitlement.html) is a service that allows AWS Marketplace sellers to determine the entitlements of customers who have subscribed to their products.

The AWS Marketplace Entitlement Service connector offers APIs to interact with the service, enabling developers to retrieve entitlement data for a product programmatically.

### Key Features

- Determine entitlements of customers who have subscribed to products
- Programmatic retrieval of entitlement data

## Setup guide

### Prerequisite: an AWS Marketplace seller account

The AWS Marketplace Entitlement Service is a seller-side API: `GetEntitlements` reports the entitlements of customers who have subscribed to *your* products. Before the connector can return any data, you need:

1. An AWS account registered as a seller in the [AWS Marketplace Management Portal](https://aws.amazon.com/marketplace/management/).
2. A published product on an entitlement-based pricing model — SaaS Contract, SaaS Contract with Consumption, SaaS Subscriptions, or an AMI/container product with contract pricing.
3. At least one subscription against that product.

### Obtain IAM User Credentials

To create an IAM user and generate an access key, follow the [obtaining IAM user credentials](https://central.ballerina.io/ballerinax/aws/latest#obtaining-iam-user-credentials) guide.

## Quickstart

To use the `aws.marketplace.mpe` connector in your Ballerina project, modify the `.bal` file as follows:

### Step 1: Import the module

Import the `ballerinax/aws` and `ballerinax/aws.marketplace.mpe` modules into your Ballerina project.

```ballerina
import ballerinax/aws;
import ballerinax/aws.marketplace.mpe;
```

### Step 2: Instantiate a new connector

Create a new `mpe:Client` by providing the region and authentication configurations.

```ballerina
configurable string accessKeyId = ?;
configurable string secretAccessKey = ?;

mpe:Client mpe = check new ({
    region: aws:US_EAST_1,
    auth: {
        accessKeyId,
        secretAccessKey
    }
});
```

#### Alternative authentication methods

##### Profile-based authentication

You can use AWS profile-based authentication as an alternative to static credentials.

```ballerina
mpe:Client mpe = check new ({
   region: aws:US_EAST_1,
   auth: {
      profileName: "myAwsProfile",
      credentialsFilePath: "/path/to/custom/credentials"
   }
});
```

##### Default credential provider chain

The standard default credential provider chain, trying each of the following in order and taking the first source that yields credentials:

1. Environment variables (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, and `AWS_WEB_IDENTITY_TOKEN_FILE` if set)
2. The shared config/credentials file's active profile (`AWS_PROFILE`, or `default` if unset) — which may itself resolve via SSO
, an external process, or a chained `AssumeRole` call, depending on that profile's configuration
3. Container credentials (ECS/EKS)
4. EC2 instance profile (IMDS)

```ballerina
import ballerinax/aws.auth;

mpe:Client mpe = check new ({
   region: aws:US_EAST_1,
   auth: auth:DEFAULT_CREDENTIALS
});
```

> **Note:** Ensure your AWS credentials file follows the standard format.
>
> ```ini
> [default]
> aws_access_key_id = YOUR_ACCESS_KEY_ID
> aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
>
> [myAwsProfile]
> aws_access_key_id = ANOTHER_ACCESS_KEY_ID
> aws_secret_access_key = ANOTHER_SECRET_ACCESS_KEY
> ```


#### Network and TLS settings

`ConnectionConfig` also accepts the shared client settings of the [`ballerinax/aws`](https://central.ballerina.io/ballerinax/aws/latest) package (`aws:ClientConfig`), all optional. They apply to the Marketplace Entitlement client and, when `auth` is an `auth:AssumeRoleConfig`, `auth:WebIdentityConfig` or `auth:SsoAuthConfig`, to the STS/SSO calls made by the credential provider. With `auth:DEFAULT_CREDENTIALS`, the SDK's default credential chain makes its own calls without these settings:

| Field | Type | Description |
|---|---|---|
| `proxy` | `aws:ProxyConfig` | Forward proxy (`host`, `port`, optional `userName` and `password`) |
| `secureSocket` | `aws:ClientSecureSocket` | TLS settings: `cert` is added to the default trust anchors, `key` is the client identity for mutual TLS, `verifyHostName`, and `enable` (`false` trusts every certificate; for development only) |
| `timeout` | `decimal` | Connection and read timeout in seconds |
| `retryConfig` | `aws:RetryConfig` | Retry `count`, `interval`, `maxWaitInterval` and `statusCodes` |
| `poolConfig` | `aws:PoolConfig` | HTTP connection pool limits |

```ballerina
mpe:Client mpe = check new ({
    region: aws:US_EAST_1,
    auth: auth:DEFAULT_CREDENTIALS,
    proxy: {host: "proxy.internal", port: 3128},
    secureSocket: {cert: "/path/to/corporate-ca.pem"},
    timeout: 60
});
```

Invalid values (for example an out-of-range proxy port, an unreadable certificate file or a negative timeout) are returned as an `mpe:Error` at initialization. Setting `secureSocket.enable` to `false` disables certificate checks and logs a warning. See the [`ballerinax/aws` specification](https://github.com/ballerina-platform/module-ballerinax-aws/blob/master/docs/spec/spec.md) for the full details of each setting.

> **Note:** Requires Ballerina Swan Lake Update 13 (2201.13.0) or later.

### Step 3: Invoke the connector operation

Now, utilize the available connector operations.

```ballerina
mpe:EntitlementsResponse response = check mpe->getEntitlements(productCode = "<aws-product-code>");
```

### Step 4: Run the Ballerina application

Use the following command to compile and run the Ballerina program.

```bash
bal run
```

## Examples

The `ballerinax/aws.marketplace.mpe` connector provides practical examples illustrating usage in various scenarios. Explore these [examples](https://github.com/ballerina-platform/module-ballerinax-aws.marketplace.mpe/tree/main/examples):

1. [**Retrieve entitlements**](https://github.com/ballerina-platform/module-ballerinax-aws.marketplace.mpe/tree/main/examples/retrieve-entitlements) – Retrieves the entitlements of customers who have subscribed to a product, and filters them by customer identifier and dimension.
