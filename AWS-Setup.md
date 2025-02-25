* Created a VPC
  * 2 public subnets
  * 2 private subnets without internet access (NAT is paid)
* Created Secutiry Group
  * Orchestrator: Allow all for now (FIX)
  * Lambdas: Allow outbound traffic to Orchestrator security group
* Created Role
  * Lambda Role: TBD
* Created Lambdas: Same subnets(private), role and security for all
  * Genereate Ticket
  * Reserve Ticket
  * Unreserve Ticket
* Created VPC endpoint
