### Reference
- [VPC with public and private subnets (NAT)](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenario2.html)
# VPC with Public and Private Subnets
The configuration for this scenario includes a virtual private cloud (VPC) with a public subnet and a private subnet. This scenario is typical to run a public-facing web application, while maintaining back-end servers that aren't publicly accessible.  
  
Also can be used for private backend that need to access the internet for software updates, etc...
  
The instances in the public subnet can send outbound traffic directly to the Internet, whereas the instances in the private subnet can't. Instead, the instances in the private subnet can access the Internet by using a network address translation (NAT) gateway that resides in the public subnet. The services can connect to the Internet for software updates using the NAT gateway, but the Internet cannot establish connections to the services.  
  
[[https://github.com/jaythecelt/wiki-aws/blob/master/nat-gateway-diagram.png]]
  
  
