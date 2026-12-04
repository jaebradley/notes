# [Launching S3 Wormhole](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html)
* Data transferred between Availability Zones in the same Region is charged at $0.01/GB on ingress **and** egress
* Author has found that the _fear_ of cross-Availability Zone data transfer charges is more powerful than the charges themselves
  * Customers deploy applications in a single Availability Zone because they are worried about what it might cost
* Data transfer between Amazon EC2 and Amazon S3 in the same region is free
* So the S3 "Wormhole" works by writing data to an S3 endpoint in Availability Zone A
  * Then this data is retrieved by an S3 endpoint in Availability Zone B
  * This data is then used by an EC2 instance in Availability Zone B
* Author was able to measure 10 Gbps of TCP throughput across 128 parallel streams and 41.2 Gbps of UDP throughput
* A gateway VPC must be used to interact with S3
  * If network traffic passes through a NAT gateway instead, the $0.045/GB data processing makes this system more expensive than the cross-AZ data transferring
* S3 traffic occurs in objects of up to 16 MiB, by default
  * Efficiency of this "Wormhole" approach is dependent on how many packets are able to fit into these objects
  * Anything below 270 kB per object would make the S3 request charges exceed the cross-AZ data transfer charges
* The security groups of both the source EC2 instance and the destination EC2 instance must allow traffic using the private IP address of the other instance or the CIDR range of the subnet containing it
* Cross-Region "Wormhole" saves nothing as reading from a bucket in another Region incurs cross-Regional data transfer charges
