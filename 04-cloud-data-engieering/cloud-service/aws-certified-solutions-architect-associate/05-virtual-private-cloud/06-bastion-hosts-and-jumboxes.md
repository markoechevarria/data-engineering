# Bastion Hosts and Jumpboxes

* Bastion Host = Jumpbox
* An instance in a public subnet
* Used to allow incoming management connections then access internal VPC resources
* Used as a machine that has all of the management software installed that we need to use inside the VPC
* Used a an entry point where we can log into and, then, jump on over to another machine that we can manage directly
* Often the only way IN to a VPC
