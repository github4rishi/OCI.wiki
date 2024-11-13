Compartment:
A compartment is a way to organize and group OCI resources in a tenancy.
It is fairly common to see large organizations set up a compartment structure that aligns with their corporate structure or
IT and development departments.

Networking:
A route table in a VCN contains route rules that determine how network traffic in a VCN is directed. No explicit route rules are needed to route traffic within a VCN, such as between subnets. However, if you have a compute instance in a private subnet that needs to talk to the internet, then route rule must exist to send traffic from compute instance to the OCI NAT Gateway.

A more modern method of providing network isolation rather than using subnets is a network security group. An NSG is a logical grouping
that associates compute instances with a set of security rules. NSGs are completely decoupled from the actual networking layout.
In fact, you could have a completely flat network with no subnetting, and still mimic secure network isolation through the creation and application of
various network security groups.

