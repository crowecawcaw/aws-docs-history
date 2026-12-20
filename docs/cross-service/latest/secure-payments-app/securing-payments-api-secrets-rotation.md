

# Automatic secrets rotation

Hard-coded credentials are the most common root cause of payment data breaches. This architecture eliminates them entirely: the payments Lambda function retrieves credentials from AWS Secrets Manager at runtime, and a rotation Lambda function replaces them automatically every 30 days.

**Topics**
+ [Store the secret](#securing-payments-api-storing-secret)
+ [The four-step rotation lifecycle](#securing-payments-api-rotation-lifecycle)
+ [Handle rotation in the application](#securing-payments-api-rotation-app)

## Store the secret
<a name="securing-payments-api-storing-secret"></a>

The following AWS CDK snippet creates the secret and grants the payments Lambda function permission to read it.

```javascript
const paymentSecrets = new secretsmanager.Secret(this, "PaymentSecrets", {
  secretName: "payments-app/credentials",
  generateSecretString: {
    secretStringTemplate: JSON.stringify({
      PAYMENT_PROCESSOR_API_KEY: "YOUR_PAYMENT_PROCESSOR_API_KEY",
      DB_HOST: "your-db-host.rds.amazonaws.com",
      DB_USER: "payments_app",
    }),
    generateStringKey: "DB_PASSWORD",
    excludePunctuation: true,
    passwordLength: 32,
  },
});

// Lambda gets read-only access - no credentials in code or env vars
paymentSecrets.grantRead(paymentsFunction);
```

The AWS CDK generates a strong 32-character password at deployment time and stores it alongside your other credentials. The Lambda function receives only the secret's ARN (through an environment variable) and calls `GetSecretValue` at runtime.

## The four-step rotation lifecycle
<a name="securing-payments-api-rotation-lifecycle"></a>


| Step | What happens | 
| --- | --- | 
| createSecret | Generate a new password and store it as AWSPENDING. | 
| setSecret | Apply the new password to the target system (for example, ALTER USER on Amazon Relational Database Service (Amazon RDS)). | 
| testSecret | Verify that the new password works (attempt a connection). | 
| finishSecret | Promote AWSPENDING to AWSCURRENT. | 

The following AWS CDK snippet attaches the rotation function to the secret and sets a 30-day rotation schedule.

```javascript
// Enable rotation with a 30-day cycle
paymentSecrets.addRotationSchedule("RotationSchedule", {
  rotationLambda: rotationFunction,
  automaticallyAfter: cdk.Duration.days(30),
});
```

## Handle rotation in the application
<a name="securing-payments-api-rotation-app"></a>

When rotation occurs, the cached secret becomes stale. The payments Lambda function includes retry logic that detects authentication failures and forces a cache refresh.

The following snippet is from the payments Lambda function's handler code, not the AWS CDK app.

```javascript
try {
  await callDatabase(secret);
} catch (err) {
  if (err.code === "AUTH_FAILED") {
    const freshSecret = await getSecret(true); // force refresh
    await callDatabase(freshSecret);
  } else throw err;
}
```

This pattern provides zero-downtime rotation: the application transparently picks up new credentials without restarts or redeployments.