*NOTE: THIS WIKI IS NOT UP TO DATE, FOR FINAL DETAILS CONSULT THE REPORT*
* Created a VPC
  * 2 public subnets
  * 2 private subnets without internet access (NAT is paid)
* Created Security Group
  * Orchestrator: Allow all for now (FIX); Allow DB connection
  * Lambdas: Allow outbound traffic to Orchestrator security group
  * Conductor-DB: Allow Orchestrator connection
* Created Role
  * Lambda Role: TBD
* Created Lambdas: Same subnets(private), role and security for all
  * Genereate Ticket
  * Reserve Ticket
  * Unreserve Ticket
  * TBD
* Create RDS
* Created EC2 instance for testing deployment
  *  sudo docker run -v /app/config:/app/config --env CONFIG_PROP=config-aws-ticket-booking.properties -p 8080:8080 -p 5000:5000 --name conductor r0drigo/conductor-oss:3.21.12
