

# Replicate a CA for AWS IAM for agents and workloads

This Java example replicates an active primary certificate authority (CA) for AWS IAM for agents and workloads into the Regions that you specify. It reads the primary Region from the primary CA Amazon Resource Name (ARN) and calls `CreateCertificateAuthorityReplica` in that Region for each target Region. A Region that fails doesn't stop the others. `LimitExceededException` means that the Region is at its CA quota, and `ConflictException` means that the CA already has a replica in that Region. The example then polls `ListCertificateAuthorityReplicas` until no replica is `CREATING` or 10 minutes pass.

Run the example as `ReplicateWorkloadIdentityCA {{primary-ca-arn}} {{region}} [{{region}} ...]`. The {{primary-ca-arn}} argument is the ARN of the primary CA, and each {{region}} argument is a Region code such as `us-west-2`. The example prints the ARN of each replica that it requests and the error message for each Region that fails. When polling ends, it prints each replica's Region, status, failure reason (if any), and ARN.

**Important**  
This example creates a replica of your CA in each Region that you specify. Each replica counts as one CA against that Region's CA quota.  
For the latest AWS Private CA pricing information, see [AWS Private Certificate Authority Pricing](https://aws.amazon.com/private-ca/pricing/). You can also use the [AWS pricing calculator](https://calculator.aws/#/createCalculator/certificateManager) to estimate costs. 

```java
package com.amazonaws.samples.workloadidentity;

import java.time.Duration;
import java.time.Instant;
import java.util.Arrays;
import java.util.List;

import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.acmpca.AcmPcaClient;
import software.amazon.awssdk.services.acmpca.model.AcmPcaException;
import software.amazon.awssdk.services.acmpca.model.CertificateAuthorityStatus;
import software.amazon.awssdk.services.acmpca.model.CreateCertificateAuthorityReplicaRequest;
import software.amazon.awssdk.services.acmpca.model.ListCertificateAuthorityReplicasRequest;
import software.amazon.awssdk.services.acmpca.model.Replica;

/**
 * Replicates an active service-affiliated CA for AWS IAM for agents and workloads into one or more
 * Regions, and then waits until every replica is ACTIVE or FAILED.
 */
public class ReplicateWorkloadIdentityCA {

    private static final Duration POLL_INTERVAL = Duration.ofSeconds(5);
    private static final Duration TIMEOUT = Duration.ofMinutes(10);

    public static void main(String[] args) throws Exception {
        if (args.length < 2) {
            System.err.println("Usage: ReplicateWorkloadIdentityCA <primary-ca-arn> <region> [<region> ...]");
            System.exit(1);
        }
        String primaryCaArn = args[0];
        List<String> regions = Arrays.asList(args).subList(1, args.length);

        // Replica operations take the primary CA ARN, and you call them in the primary Region.
        // The ARN's fourth field is the Region, such as us-east-1.
        Region primaryRegion = Region.of(primaryCaArn.split(":")[3]);

        try (AcmPcaClient client = AcmPcaClient.builder().region(primaryRegion).build()) {
            // Request a replica in each Region. The SDK fills in the idempotency token. A Region
            // that fails doesn't stop the others: LimitExceededException means the Region is at
            // its CA quota, and ConflictException means the CA already has a replica there.
            for (String region : regions) {
                try {
                    Replica replica = client.createCertificateAuthorityReplica(
                                    CreateCertificateAuthorityReplicaRequest.builder()
                                            .certificateAuthorityArn(primaryCaArn)
                                            .replicaRegion(region)
                                            .build())
                            .replica();
                    System.out.println("Replica requested in " + region + ": " + replica.arn());
                } catch (AcmPcaException e) {
                    System.err.println("Replica failed in " + region + ": " + e.awsErrorDetails().errorMessage());
                }
            }

            // A replica starts as CREATING and changes to ACTIVE when creation completes.
            Instant deadline = Instant.now().plus(TIMEOUT);
            while (true) {
                List<Replica> replicas = client.listCertificateAuthorityReplicasPaginator(
                                ListCertificateAuthorityReplicasRequest.builder()
                                        .certificateAuthorityArn(primaryCaArn)
                                        .build())
                        .replicas()
                        .stream()
                        .toList();
                boolean creating = replicas.stream()
                        .anyMatch(replica -> replica.status() == CertificateAuthorityStatus.CREATING);
                if (!creating || Instant.now().isAfter(deadline)) {
                    for (Replica replica : replicas) {
                        System.out.println(replica.region() + ": " + replica.statusAsString()
                                + (replica.failureReason() == null ? "" : " (" + replica.failureReasonAsString() + ")")
                                + " " + replica.arn());
                    }
                    break;
                }
                Thread.sleep(POLL_INTERVAL.toMillis());
            }
        } catch (AcmPcaException e) {
            // Print the error message from AWS Private CA, such as why it rejected the request.
            System.err.println(e.awsErrorDetails().errorMessage());
            System.exit(1);
        }
    }
}
```