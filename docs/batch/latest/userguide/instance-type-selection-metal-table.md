

# Bare metal instance types you can list

A bare metal instance type gives your jobs direct access to the processor and memory of the host. Use the following table to find the exact name to list in `instanceTypes`.

**Important**  
The following table lists examples of Amazon EC2 bare metal instance types that run Linux. The examples were current at publication. Amazon EC2 adds and retires instance types, so the table can be out of date. For the up-to-date list of instance types, see [Amazon EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html) in the *Amazon EC2 Instance Types* guide.

For the Amazon EC2 bare metal instance families, see [Bare metal instances](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) in the *Amazon EC2 Instance Types* guide. Instance type availability varies by AWS Region. For more information about instance type availability, see [Find an Amazon EC2 instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-discovery.html) in the *Amazon EC2 User Guide*.

This table is a reference list and does not depend on AWS Region. The `describe-instance-types` command in [Use bare metal instance types](instance-type-selection-metal.md) returns the bare metal instance types that one AWS Region offers when you run it. To confirm the bare metal instance types that your AWS Region offers, run that command.

**Note**  
Newer instance families add a size to the bare metal name, for example `m7i.metal-24xl` and `c8g.metal-48xl`. These families have no `.metal` instance type, for example no `m7i.metal`. List the exact name shown in the table.


| Instance type | Architecture | vCPUs | Memory | Network bandwidth | 
| --- | --- | --- | --- | --- | 
| a1.metal | arm64 (not supported by Amazon Linux 2023. See [How to migrate from ECS AL2 to ECS AL2023](ecs-migration-2023.md).) | 16 | 32 GiB | Up to 10 Gbps | 
| c5.metal | x86\_64 | 96 | 192 GiB | 25 Gbps | 
| c5d.metal | x86\_64 | 96 | 192 GiB | 25 Gbps | 
| c5n.metal | x86\_64 | 72 | 192 GiB | 100 Gbps | 
| c6a.metal | x86\_64 | 192 | 384 GiB | 50 Gbps | 
| c6g.metal | arm64 | 64 | 128 GiB | 25 Gbps | 
| c6gd.metal | arm64 | 64 | 128 GiB | 25 Gbps | 
| c6i.metal | x86\_64 | 128 | 256 GiB | 50 Gbps | 
| c6id.metal | x86\_64 | 128 | 256 GiB | 50 Gbps | 
| c6in.metal | x86\_64 | 128 | 256 GiB | 200 Gbps | 
| c7a.metal-48xl | x86\_64 | 192 | 384 GiB | 50 Gbps | 
| c7g.metal | arm64 | 64 | 128 GiB | 30 Gbps | 
| c7gd.metal | arm64 | 64 | 128 GiB | 30 Gbps | 
| c7gn.metal | arm64 | 64 | 128 GiB | 200 Gbps | 
| c7i.metal-24xl | x86\_64 | 96 | 192 GiB | 37.5 Gbps | 
| c7i.metal-48xl | x86\_64 | 192 | 384 GiB | 50 Gbps | 
| c8a.metal-24xl | x86\_64 | 96 | 192 GiB | 40 Gbps | 
| c8a.metal-48xl | x86\_64 | 192 | 384 GiB | 75 Gbps | 
| c8g.metal-24xl | arm64 | 96 | 192 GiB | 40 Gbps | 
| c8g.metal-48xl | arm64 | 192 | 384 GiB | 50 Gbps | 
| c8gb.metal-24xl | arm64 | 96 | 192 GiB | 200 Gbps | 
| c8gb.metal-48xl | arm64 | 192 | 384 GiB | 400 Gbps | 
| c8gd.metal-24xl | arm64 | 96 | 192 GiB | 40 Gbps | 
| c8gd.metal-48xl | arm64 | 192 | 384 GiB | 50 Gbps | 
| c8gn.metal-24xl | arm64 | 96 | 192 GiB | 300 Gbps | 
| c8gn.metal-48xl | arm64 | 192 | 384 GiB | 600 Gbps | 
| c8i.metal-48xl | x86\_64 | 192 | 384 GiB | 75 Gbps | 
| c8i.metal-96xl | x86\_64 | 384 | 768 GiB | 100 Gbps | 
| c8ib.metal-48xl | x86\_64 | 192 | 384 GiB | 200 Gbps | 
| c8ib.metal-96xl | x86\_64 | 384 | 768 GiB | 400 Gbps | 
| c8id.metal-48xl | x86\_64 | 192 | 384 GiB | 75 Gbps | 
| c8id.metal-96xl | x86\_64 | 384 | 768 GiB | 100 Gbps | 
| c8in.metal-48xl | x86\_64 | 192 | 384 GiB | 300 Gbps | 
| c8in.metal-96xl | x86\_64 | 384 | 768 GiB | 600 Gbps | 
| c9g.metal-48xl | arm64 | 192 | 384 GiB | 100 Gbps | 
| c9gd.metal-48xl | arm64 | 192 | 384 GiB | 100 Gbps | 
| g4dn.metal | x86\_64 | 96 | 384 GiB | 100 Gbps | 
| g5g.metal | arm64 | 64 | 128 GiB | 25 Gbps | 
| i3.metal | x86\_64 | 72 | 512 GiB | 25 Gbps | 
| i3en.metal | x86\_64 | 96 | 768 GiB | 100 Gbps | 
| i4i.metal | x86\_64 | 128 | 1024 GiB | 75 Gbps | 
| i7i.metal-24xl | x86\_64 | 96 | 768 GiB | Up to 56.25 Gbps | 
| i7i.metal-48xl | x86\_64 | 192 | 1536 GiB | Up to 100 Gbps | 
| i7ie.metal-24xl | x86\_64 | 96 | 768 GiB | 100 Gbps | 
| i7ie.metal-48xl | x86\_64 | 192 | 1536 GiB | 200 Gbps | 
| i8g.metal-24xl | arm64 | 96 | 768 GiB | Up to 56.25 Gbps | 
| i8g.metal-48xl | arm64 | 192 | 1536 GiB | Up to 100 Gbps | 
| i8ge.metal-24xl | arm64 | 96 | 768 GiB | 150 Gbps | 
| i8ge.metal-48xl | arm64 | 192 | 1536 GiB | 300 Gbps | 
| i9g.metal-48xl | arm64 | 192 | 1536 GiB | 300 Gbps | 
| i9ge.metal-48xl | arm64 | 192 | 1536 GiB | 300 Gbps | 
| m5.metal | x86\_64 | 96 | 384 GiB | 25 Gbps | 
| m5d.metal | x86\_64 | 96 | 384 GiB | 25 Gbps | 
| m5dn.metal | x86\_64 | 96 | 384 GiB | 100 Gbps | 
| m5n.metal | x86\_64 | 96 | 384 GiB | 100 Gbps | 
| m5zn.metal | x86\_64 | 48 | 192 GiB | 100 Gbps | 
| m6a.metal | x86\_64 | 192 | 768 GiB | 50 Gbps | 
| m6g.metal | arm64 | 64 | 256 GiB | 25 Gbps | 
| m6gd.metal | arm64 | 64 | 256 GiB | 25 Gbps | 
| m6i.metal | x86\_64 | 128 | 512 GiB | 50 Gbps | 
| m6id.metal | x86\_64 | 128 | 512 GiB | 50 Gbps | 
| m6idn.metal | x86\_64 | 128 | 512 GiB | 200 Gbps | 
| m6in.metal | x86\_64 | 128 | 512 GiB | 200 Gbps | 
| m7a.metal-48xl | x86\_64 | 192 | 768 GiB | 50 Gbps | 
| m7g.metal | arm64 | 64 | 256 GiB | 30 Gbps | 
| m7gd.metal | arm64 | 64 | 256 GiB | 30 Gbps | 
| m7i.metal-24xl | x86\_64 | 96 | 384 GiB | 37.5 Gbps | 
| m7i.metal-48xl | x86\_64 | 192 | 768 GiB | 50 Gbps | 
| m8a.metal-24xl | x86\_64 | 96 | 384 GiB | 40 Gbps | 
| m8a.metal-48xl | x86\_64 | 192 | 768 GiB | 75 Gbps | 
| m8azn.metal-12xl | x86\_64 | 48 | 192 GiB | 100 Gbps | 
| m8azn.metal-24xl | x86\_64 | 96 | 384 GiB | 200 Gbps | 
| m8g.metal-24xl | arm64 | 96 | 384 GiB | 40 Gbps | 
| m8g.metal-48xl | arm64 | 192 | 768 GiB | 50 Gbps | 
| m8gb.metal-24xl | arm64 | 96 | 384 GiB | 200 Gbps | 
| m8gb.metal-48xl | arm64 | 192 | 768 GiB | 400 Gbps | 
| m8gd.metal-24xl | arm64 | 96 | 384 GiB | 40 Gbps | 
| m8gd.metal-48xl | arm64 | 192 | 768 GiB | 50 Gbps | 
| m8gn.metal-24xl | arm64 | 96 | 384 GiB | 300 Gbps | 
| m8gn.metal-48xl | arm64 | 192 | 768 GiB | 600 Gbps | 
| m8i.metal-48xl | x86\_64 | 192 | 768 GiB | 75 Gbps | 
| m8i.metal-96xl | x86\_64 | 384 | 1536 GiB | 100 Gbps | 
| m8ib.metal-48xl | x86\_64 | 192 | 768 GiB | 200 Gbps | 
| m8ib.metal-96xl | x86\_64 | 384 | 1536 GiB | 400 Gbps | 
| m8id.metal-48xl | x86\_64 | 192 | 768 GiB | 75 Gbps | 
| m8id.metal-96xl | x86\_64 | 384 | 1536 GiB | 100 Gbps | 
| m8idb.metal-48xl | x86\_64 | 192 | 768 GiB | 200 Gbps | 
| m8idb.metal-96xl | x86\_64 | 384 | 1536 GiB | 400 Gbps | 
| m8idn.metal-48xl | x86\_64 | 192 | 768 GiB | 300 Gbps | 
| m8idn.metal-96xl | x86\_64 | 384 | 1536 GiB | 600 Gbps | 
| m8in.metal-48xl | x86\_64 | 192 | 768 GiB | 300 Gbps | 
| m8in.metal-96xl | x86\_64 | 384 | 1536 GiB | 600 Gbps | 
| m9g.metal-48xl | arm64 | 192 | 768 GiB | 100 Gbps | 
| m9gd.metal-48xl | arm64 | 192 | 768 GiB | 100 Gbps | 
| r5.metal | x86\_64 | 96 | 768 GiB | 25 Gbps | 
| r5b.metal | x86\_64 | 96 | 768 GiB | 25 Gbps | 
| r5d.metal | x86\_64 | 96 | 768 GiB | 25 Gbps | 
| r5dn.metal | x86\_64 | 96 | 768 GiB | 100 Gbps | 
| r5n.metal | x86\_64 | 96 | 768 GiB | 100 Gbps | 
| r6a.metal | x86\_64 | 192 | 1536 GiB | 50 Gbps | 
| r6g.metal | arm64 | 64 | 512 GiB | 25 Gbps | 
| r6gd.metal | arm64 | 64 | 512 GiB | 25 Gbps | 
| r6i.metal | x86\_64 | 128 | 1024 GiB | 50 Gbps | 
| r6id.metal | x86\_64 | 128 | 1024 GiB | 50 Gbps | 
| r6idn.metal | x86\_64 | 128 | 1024 GiB | 200 Gbps | 
| r6in.metal | x86\_64 | 128 | 1024 GiB | 200 Gbps | 
| r7a.metal-48xl | x86\_64 | 192 | 1536 GiB | 50 Gbps | 
| r7g.metal | arm64 | 64 | 512 GiB | 30 Gbps | 
| r7gd.metal | arm64 | 64 | 512 GiB | 30 Gbps | 
| r7i.metal-24xl | x86\_64 | 96 | 768 GiB | 37.5 Gbps | 
| r7i.metal-48xl | x86\_64 | 192 | 1536 GiB | 50 Gbps | 
| r7iz.metal-16xl | x86\_64 | 64 | 512 GiB | 25 Gbps | 
| r7iz.metal-32xl | x86\_64 | 128 | 1024 GiB | 50 Gbps | 
| r8a.metal-24xl | x86\_64 | 96 | 768 GiB | 40 Gbps | 
| r8a.metal-48xl | x86\_64 | 192 | 1536 GiB | 75 Gbps | 
| r8g.metal-24xl | arm64 | 96 | 768 GiB | 40 Gbps | 
| r8g.metal-48xl | arm64 | 192 | 1536 GiB | 50 Gbps | 
| r8gb.metal-24xl | arm64 | 96 | 768 GiB | 200 Gbps | 
| r8gb.metal-48xl | arm64 | 192 | 1536 GiB | 400 Gbps | 
| r8gd.metal-24xl | arm64 | 96 | 768 GiB | 40 Gbps | 
| r8gd.metal-48xl | arm64 | 192 | 1536 GiB | 50 Gbps | 
| r8gn.metal-24xl | arm64 | 96 | 768 GiB | 300 Gbps | 
| r8gn.metal-48xl | arm64 | 192 | 1536 GiB | 600 Gbps | 
| r8i.metal-48xl | x86\_64 | 192 | 1536 GiB | 75 Gbps | 
| r8i.metal-96xl | x86\_64 | 384 | 3072 GiB | 100 Gbps | 
| r8ib.metal-48xl | x86\_64 | 192 | 1536 GiB | 200 Gbps | 
| r8ib.metal-96xl | x86\_64 | 384 | 3072 GiB | 400 Gbps | 
| r8id.metal-48xl | x86\_64 | 192 | 1536 GiB | 75 Gbps | 
| r8id.metal-96xl | x86\_64 | 384 | 3072 GiB | 100 Gbps | 
| r8idb.metal-48xl | x86\_64 | 192 | 1536 GiB | 200 Gbps | 
| r8idb.metal-96xl | x86\_64 | 384 | 3072 GiB | 400 Gbps | 
| r8idn.metal-48xl | x86\_64 | 192 | 1536 GiB | 300 Gbps | 
| r8idn.metal-96xl | x86\_64 | 384 | 3072 GiB | 600 Gbps | 
| r8in.metal-48xl | x86\_64 | 192 | 1536 GiB | 300 Gbps | 
| r8in.metal-96xl | x86\_64 | 384 | 3072 GiB | 600 Gbps | 
| r9g.metal-48xl | arm64 | 192 | 1536 GiB | 100 Gbps | 
| r9gd.metal-48xl | arm64 | 192 | 1536 GiB | 100 Gbps | 
| u-6tb1.metal | x86\_64 | 448 | 6144 GiB | 100 Gbps | 
| x2gd.metal | arm64 | 64 | 1024 GiB | 25 Gbps | 
| x2idn.metal | x86\_64 | 128 | 2048 GiB | 100 Gbps | 
| x2iedn.metal | x86\_64 | 128 | 4096 GiB | 100 Gbps | 
| x2iezn.metal | x86\_64 | 48 | 1536 GiB | 100 Gbps | 
| x8aedz.metal-12xl | x86\_64 | 48 | 1536 GiB | 37.5 Gbps | 
| x8aedz.metal-24xl | x86\_64 | 96 | 3072 GiB | 75 Gbps | 
| x8g.metal-24xl | arm64 | 96 | 1536 GiB | 40 Gbps | 
| x8g.metal-48xl | arm64 | 192 | 3072 GiB | 50 Gbps | 
| x8i.metal-48xl | x86\_64 | 192 | 3072 GiB | 75 Gbps | 
| x8i.metal-96xl | x86\_64 | 384 | 6144 GiB | 100 Gbps | 
| x9g.metal-48xl | arm64 | 192 | 3072 GiB | 100 Gbps | 
| x9gd.metal-48xl | arm64 | 192 | 3072 GiB | 100 Gbps | 
| z1d.metal | x86\_64 | 48 | 384 GiB | 25 Gbps | 