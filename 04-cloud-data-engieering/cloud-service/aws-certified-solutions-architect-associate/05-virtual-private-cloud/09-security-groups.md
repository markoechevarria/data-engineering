# VPC Security Groups (SG)

* Stateful, detect response traffic automatically, allowed (IN or OUT) request means the response is allowed
* No explicit deny, only ALLOW or implicit DENY, can't block specific bad actors
* Supports IP/CIDR, prefix lists, and resources (referenced by the SG)
* Attached to one or more VPC resources. Technically they are not attached to the service itself, rather they are attached to the elastic network interface (ENI) of the resource
* A resource can have multiple security groups attached to it
* Act as a virtual firewall for associated resources

## SG Referencing

* Are capable of using logical references, a sg rule can reference another sg

## SG Self Referencing

* Using a "self reference" means "anything with this SG attached"
* Scales with ADDS and REMOVES from the sg
