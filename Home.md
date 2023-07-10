AWS Networking: 

1.Route 53-
•	Global Service
•	AWS managed Authoritative DNS (customer can update the DNS records and have full control over the DNS)
•	Also, a Domain Registrar (for registering domain names)
•	Only AWS service which provides 100% availability SLA
•	Affected by client's DNS caching (not suitable for Blue-Green Deployment if the client caches DNS queries)
It is recommended to use DNS names or URLs instead of IPs wherever possible

Hosted Zone
•	A container for DNS records that define how to route traffic to a domain and its subdomains.
•	Hosted zone is queried to get the IP address from the hostname
•	Two types:
•	Public Hosted Zone
•	resolves public domain names
•	can be queried by anyone on the internet
•	Private Hosted Zone
•	resolves private domain names
•	can only be queried from within the VPC

Record Types
•	A - maps a hostname to IPv4
•	AAAA - maps a hostname to IPv6
•	CNAME - maps a hostname to another hostname
•	The target is a domain name that must have an A or AAAA record
•	Cannot point to root domains (Zone Apex) Ex: you can’t create a CNAME record for example.com, but you can create for something.example.com
•	NS (Name Servers) - controls how traffic is routed for a domain
•	Alias - maps a hostname to an AWS resource
•	AWS proprietary
•	Can point to the root (zone apex) and non-root domains
•	Alias Record is of type A or AAAA (IPv4 / IPv6)
•	Targets can be
•	Elastic Load Balancers
•	CloudFront Distributions
•	API Gateway
•	Elastic Beanstalk environments
•	S3 Websites
•	VPC Interface Endpoints
•	Global Accelerator accelerator
•	Route 53 record in the same hosted zone
•	Target cannot be EC2

Routing Policies-

Simple
•	Route to one or more resources
•	If multiple values are returned, client chooses one at random (client-side load balancing)
•	No health check (if returning multiple resources, some of them might be unhealthy)
•	Image
	 
Weighted
•	Route a fraction of the request to multiple resources
•	Health checks
•	Use case: testing a new application version by sending a small amount of traffic
•	Can be used for Active-Active failover strategy

Latency-based
•	Redirect to the resource that has the lowest latency
•	Health checks
•	Can be used for Active-Active failover strategy

Failover
•	Primary & Secondary Records (if the primary application is down, route to secondary application)
•	Health check must be associated with the primary record
•	Used for Active-Passive failover strategy

Geolocation
•	Routing based on the client's location
•	Should create a “Default” record (in case there’s no match on location)
•	Use cases: restrict content distribution & language preference

Geoproximity
•	Route traffic to your resources based on the proximity of clients to the resources
•	Ability to shift more traffic to resources based on the defined bias.
•	To expand (bias: 1 to 99) → more traffic to the resource
•	To shrink (bias: -1 to-99) → less traffic to the resource
•	Resources can be:
•	AWS resources (specify AWS region)
•	Non-AWS resources (specify Latitude and Longitude)
•	Uses Route 53 Traffic Flow

Multi-value
•	Route traffic to multiple resources (max 8)
•	Health Checks (only healthy resources will be returned)

Health Checks
•	HTTP Health Checks are only for public resources
•	Allows for Automated DNS Failover
•	Three types:
•	Monitor an endpoint (application or other AWS resource)
•	Multiple global health checkers check the endpoint health
•	Must configure the application firewall to allow incoming requests from the IPs of Route 53 Health Checkers
•	Supported protocols: HTTP, HTTPS and TCP
•	Monitor other health checks (Calculated Health Checks)
•	Combine the results of multiple Health Checks into one (AND, OR, NOT)
•	Specify how many of the health checks need to pass to make the parent pass
•	Usage: perform maintenance to your website without causing all health checks to fail
•	Monitor CloudWatch Alarms (to perform health check on private resources)
•	Route 53 health checkers are outside the VPC. They can’t access private endpoints (private VPC or on-premises resources).
•	Create a CloudWatch Metric and associate a CloudWatch Alarm to it, then create a Health Check that checks the CW alarm.
GoDaddy with Route 53
•	Use GoDaddy as registrar and Route 53 as DNS
•	Once we register a hostname at GoDaddy, we need to update the name servers (NS) of GoDaddy to match the name servers of a public hosted zone created in Route 53. This way, GoDaddy will use Route 53’s DNS.
DNS Resolution in Hybrid Cloud
•	To resolve DNS queries for resources in the VPC from the on-premises network, create an inbound endpoint on Route 53 Resolver and then DNS resolvers on the on-premises network can forward DNS queries to Route 53 Resolver via this endpoint.
•	To resolve DNS queries for resources in the on-premises network from the VPC, create an outbound endpoint on Route 53 Resolver and then Route 53 Resolver can conditionally forward queries to resolvers on the on-premises network via this endpoint. To conditionally forward queries, create Resolver rules that specify the domain names for the DNS queries that you want to forward (such as example.com) and the IP addresses of the DNS resolvers on the on-premises network that you want to forward the queries to.


2. API Gateway-
•	Serverless REST APIs
•	Invoke Lambda functions using REST APIs (API gateway will proxy the request to lambda)
•	Supports WebSocket (stateful)
•	Rate Limiting (throttle requests) - returns 429 Too Many Requests
•	Cache API responses
•	Transform and validate requests and responses
•	Can be integrated with any HTTP endpoint in the backend or any AWS API
•	We can use an API Gateway REST API to directly access a DynamoDB table by creating a proxy for the DynamoDB query API.
•	API cache is not enabled for a method, it is enabled for a stage

Endpoint Types
•	Edge-Optimized (default)
•	For global clients
•	Requests are routed through the CloudFront edge locations (improves latency)
•	The API Gateway lives in only one region but it is accessible efficiently through edge locations
•	Regional
•	For clients within the same region
•	Could manually combine with your own CloudFront distribution for global deployment (this way you will have more control over the caching strategies and the distribution)
•	Private
•	Can only be accessed within your VPC using an Interface VPC endpoint (ENI)
•	Use resource policy to define access

Access Management-
IAM Policy
•	Create an IAM policy and attach to User or Role to allow it to call an API
•	Good to provide access within your own AWS account
•	Leverages Sig v4 where lAM credential is in the request headers
•	Diagram
	 
Lambda Authorizer
•	Uses a Lambda function to validate the token being passed in the header and return an lAM policy to determine if the user should be allowed to access the resource.
•	Option to cache result of authentication
•	For OAuth / SAML / 3rd party type of authentication
•	Good to provide access outside your AWS account if you have an existing IDP
•	Diagram
	 
Cognito User Pools (CUP) 
•	Seamless integration with CUP (no custom lambda implementation required)
•	Only supports authentication (authorization must be implemented in the backend)
•	The client (user) first authenticates with Cognito and gets the access token which it passes in the header to API gateway. API gateway validates the token using Cognito and then hits the backend if the token is valid. 	 
Serverless CRUD Application
 

3. Virtual Private Cloud (VPC)- 
•	Soft limit of 5 VPCs per region
•	Only the Private IPv4 ranges are allowed
•	AWS accounts have a default VPC
•	Default VPC has Internet connectivity and all EC2 instances inside it have public IPv4 addresses and public and a private IPv4 DNS names
New EC2 instances are launched into the default VPC if no subnet is specified
Classless Inter-Domain Routing (CIDR) 
•	Way to define a range of IP addresses
•	Two parts
•	Base IP - 192.168.0.0
•	Subnet Mask (defines how many bits are frozen from the left side) - /16
•	Private IP ranges:
•	10.0.0.0 - 10.255.255.255 (10.0.0.0/8) ⇒ used in big networks (24 bits can change)
•	172.16.0.0 - 172.31.255.255 (172.16.0.0/12) ⇒ AWS default VPC
•	192.168.0.0 - 192.168.255.255 (192.168.0.0/16) ⇒ home networks
•	Rest of the IP ranges are Public
•	Max 5 CIDR ever VPC
•	Min. size is /28 (16 IP addresses)
•	Max. size is /16 (65536 IP addresses)

Subnets
•	Sub-ranges of IP addresses within the VPC
•	Each subnet is bound to an AZ
•	Subnets in a VPC cannot have overlapping CIDRs
•	AWS reserves 5 IP addresses (first 4 & last 1) in each subnet. These 5 IP addresses are not available for use. Example: if CIDR block 10.0.0.0/24, then reserved IP addresses are 10.0.0.0, 10.0.0.1, 10.0.0.2, 10.0.0.3 & 10.0.0.255
To make the EC2 instances running in private subnets accessible on the internet, place them behind an internet-facing (running in public subnets) Elastic Load Balancer.
Public subnets are subnets that have: - “Auto-assign public IPv4 address” set to “Yes” - The subnet route table has an attached Internet Gateway
Internet Gateway (IGW) 
•	Allows resources in a VPC to connect to the Internet
•	 
•	Should be used to connect public resources to the internet (use NAT gateway for private resources)
•	Route table of the public subnets must be edited to allow requests destined outside the VPC to be routed to the IGW
•	One IGW per VPC
IGW performs network address translation (NAT) for a public EC2 instance

Bastion Hosts
•	A EC2 instance running in the public subnet (accessible from public internet), to allow users to SSH into the instances in the private subnet.
•	 
•	Security groups of the private instances should only allow traffic from the bastion host.
•	Bastion host should only allow port 22 traffic from the IP address you need (small instances are enough)

High Availability
•	HA options for Bastion Host
•	Run 2 Bastion Hosts across 2 AZ
•	Run 1 Bastion Host across 2 AZ with ASG 1:1:1
•	Routing to the bastion host
•	If 1 bastion host, use an elastic IP with EC2 user-data script to access it
•	If 2 bastion hosts, use a public-facing NLB (layer 4) deployed in multiple AZ. Bastion hosts can live in the private subnet (more secure)
•	Can’t use ALB as it works in layer 7 (HTTP protocol) and SSH works with TCP
 
Network Address Translation (NAT) Instance
•	An EC2 instance launched in the public subnet which allows EC2 instances in private subnets to connect to the Internet without being connected from the Internet (blocks inbound connection)
 
•	Must disable EC2 setting: source/destination IP check on the NAT instance as the IPs can change.
•	Must have an Elastic IP attached to it
•	Route Tables for private subnets must be configured to route internet-destined traffic to the NAT instance (its elastic IP)
•	Can be used as a Bastion Host
•	Disadvantages
•	Not highly available or resilient out of the box. Need to create an ASG in multi-AZ + resilient user-data script
•	Internet traffic bandwidth depends on the EC2 instance type
•	You must manage Security Groups & rules:
•	Inbound:
•	Allow HTTP / HTTPS traffic coming from Private Subnets
•	Allow SSH from your home network (access is provided through Internet Gateway)
•	Outbound:
•	Allow HTTP / HTTPS traffic to the Internet
•	Architecture

NAT Gateway
•	AWS managed NAT with bandwidth autoscaling (up to 45Gbps)
•	Preferred over NAT instances
•	Uses an Elastic IP behind the scenes
•	Bound to an AZ
•	Cannot be used by EC2 instances in the same subnet (only from other subnets)
•	Cannot be used as a Bastion Host
•	Route Tables for private subnets must be configured to route internet-destined traffic to the NAT gateway
•	 
•	No Security Groups to manage
•	Pay per hour
•	Architecture
•	 
•	High Availability
•	Create NAT gateways in public subnets bound to different AZ all routing outbound connections to the IGW (attached to the VPC)
•	No cross-AZ failover is needed because if an AZ goes down, all of the instances in that AZ also go down.
 
DNS Resolution in VPC
•	Two settings need to be enabled to allow DNS resolution within a VPC:
•	DNS Support (enableDnsSupport)
•	Allows the resources within the VPC to query the DNS provided by Route 53 Resolver
•	Enabled by default
•	If disabled, we need to provide a custom DNS server otherwise we won’t be able to reach hostnames

DNS Hostnames (enableDnsHostnames)
•	Assigns public hostname to EC2 instances in our VPC if they have a public IPv4
•	Doesn't work until enableDnsSupport=true
•	By default
•	Default VPC - Enabled
•	Custom VPC - Disabled
•	When disabled, instances in the VPC will have a public IP but no public DNS
•	If you use custom domain names in a Private Hosted Zone in Route 53, you must enable both of these settings
	 
Network Access Control List (NACL) 
•	NACL is a firewall at the subnet level
•	One NACL per subnet but a NACL can be attached to multiple subnets
•	New subnets are assigned the Default NACL
•	Default NACL allows all inbound & outbound requests
NACL Rules
•	Rules number: 1-32766 (lower number has higher precedence)
•	First rule match will drive the decision
•	The last rule denies the request (only when no previous rule matches)
•	NACL vs Security Group
•	NACL
•	Firewall for subnets
•	Supports both Allow and Deny rules
•	Stateless (both request and response will be evaluated against the NACL rules)
•	Only the first matched rule is considered
•	Security Group:
•	Firewall for EC2 instances
•	Supports only Allow rules
•	Stateful (only request will be evaluated against the SG rules)
•	All rules are evaluated
 
•	NACL with Ephemeral Ports
•	In the example below, the client EC2 instance needs to connect to DB instance. Since the ephemeral port can be randomly assigned from a range of ports, the Web Subnets’s NACL must allow inbound traffic from that range of ports and similarly DB Subnet’s NACL must allow outbound traffic on the same range of ports.

 
VPC Peering
•	Connect two VPCs (could be in different region or account) using the AWS private network
•	 
•	Participating VPCs must have non-overlapping CIDR
•	VPC Peering connection is non-transitive (A - B, B - C != A - C)
•	Must update route tables in each VPC’s subnets to ensure requests destined to the peered VPC can be routed through the peering connection
•	 
•	 
•	You can reference a security group in a peered VPC across account or region. This allows us to use SG instead of CIDR when configuring rules.
VPC Peering does not facilitate centrally-managed VPC like VPC Sharing
VPC Endpoints
•	Private endpoints within your VPC that allow AWS services to privately connect to resources within your VPC without traversing the public internet (cheaper)
•	 
•	Powered by AWS PrivateLink
•	Route table is updated automatically
•	Bound to a region (do not support inter-region communication)
•	Two types:
•	Interface Endpoint
•	Provisions an ENI (private IP) as an entry point per subnet
•	Need to attach a security group to the interface endpoint to control access
•	Supports most AWS services
•	Gateway Endpoint
•	Provisions a gateway
•	Must be used as a target in a route table
•	Supports only S3 and DynamoDB

VPC Flow Logs
•	Captures information about IP traffic going into your interfaces
•	Three levels:
•	VPC Flow Logs
•	Subnet Flow Logs
•	ENI Flow Logs
•	Can be configured to show accepted, rejected or all traffic
•	Flow logs data can be sent to S3 (bulk analytics) or CloudWatch Logs (near real-time decision making)
•	Query VPC flow logs using Athena in S3 or CloudWatch Logs Insights

IPv6 Support
•	IPv4 cannot be disabled for your VPC
•	Enable IPv6 to operate in dual-stack mode in which your EC2 instances will get at least a private IPv4 and a public IPv6. They can communicate using either IPv4 or IPv6 to the internet through an Internet Gateway.
•	 
•	If you cannot launch an EC2 instance in your subnet, it’s not because it cannot acquire an IPv6 (the space is very large). It’s because there are no available IPv4 in your subnet. Solution: create a new IPv4 CIDR in your subnet
Egress-only Internet Gateway
•	Allows instances in your VPC to initiate outbound connections over IPv6 while preventing inbound IPv6 connections to your private instances.
•	 
•	Similar to NAT Gateway but for IPv6
•	Must update Route Tables

VPC Console Wizard
•	Supported Configurations:
•	VPC with a single public subnet
•	VPC with public and private subnets (NAT)
•	VPC with public and private subnets and AWS Site-to-Site VPN access
•	VPC with a private subnet only and AWS Site-to-Site VPN access


4 PrivateLink
•	Used to expose services in one VPC to multiple other VPCs, possibly in different accounts
•	Should not use VPC peering as we only want to expose a few services
•	Requires a NLB (common) or GWLB in the service VPC and ENI in the consumer VPC
•	Use multi-AZ NLB and ENIs in multiple AZ for fault-tolerance
 
Exposing ECS tasks
•	ECS tasks require an ALB. So, we can connect the ALB to the NLB for PrivateLink.
•	Corporate Data Centers will still connect through the VPN or Direct Connect.
 


5.Site-to-Site VPN-
•	Easiest and most cost-effective way to connect a VPC to an on-premise data center
•	IPSec Encrypted connection through the public internet
•	Virtual Private Gateway (VGW): VPN concentrator on the VPC side of the VPN connection
•	Customer Gateway (CGW): Software application or physical device on the customer side of the VPN connection
•	If you need to ping EC2 instances from on-premises, make sure you add the ICMP protocol on the inbound rules of your security groups 
 
VPN CloudHub
•	Low-cost hub-and-spoke model for network connectivity between a VPC and multiple on-premise data centers
•	Every participating network can communicate with one another through the VPN connection  

6.Direct Connect (DX)-
•	Dedicated private connection from an on-premise data center to a VPC 
•	Data in transit is not-encrypted but the connection is private (secure)
•	More stable and secure than Site-to-Site VPN
•	Access public & private resources on the same connection using Public & Private Virtual Interface (VIF) respectively
•	Connection to a data center is made from a Direct Connect Location
•	Connects to a Virtual Private Gateway (VGW) on the VPC end
•	Supports both IPv4 and IPv6
•	Supports Hybrid Environments (on-premises + cloud)
•	Lead time > 1 month

Connection Types
•	Dedicated Connection
•	1 Gbps and 10 Gbps (fixed capacity)
•	Physical ethernet port dedicated to a customer
•	Hosted Connection
•	50Mbps, 500 Mbps, up to 10 Gbps
•	On-demand capacity scaling (more flexible than dedicated connection)

Encryption
•	For encryption in flight, use AWS Direct Connect + VPN which provides an IPsec-encrypted private connection
•	Good for an extra level of security

Resiliency
•	Best way (redundant direct connect connections)
•	Cost-effective way (VPN connection as a backup)
•	Implement an IPSec VPN connection and use the same BGP prefix. Both the Direct Connect connection and IPSec VPN are active and being advertised using the Border Gateway Protocol (BGP). The Direct Connect link will always be preferred unless it is unavailable.

Direct Connect Gateway
•	Used to setup a Direct Connect to multiple VPCs, possibly in different regions but same account
•	Using DX, we will create a Private VIF to the Direct Connect Gateway which will extend the VIF to Virtual Private Gateways in multiple VPCs (possibly across regions).	 


7 Transit Gateway
•	Transitive peering between thousands of VPCs and on-premise data centers using hub-and-spoke (star) topology
•	Works with Direct Connect Gateway, VPN Connection and VPC
•	Bound to a region
•	Transitive peering between VPCs in same region & account
•	Route Tables to control communication within the transitive network
•	Supports IP Multicast (not supported by any other AWS service)

Increasing BW of Site-to-Site VPN connection
•	ECMP (equal-cost multi-path) routing is a routing strategy to allow to forward a packet over multiple best path
•	To increase the bandwidth of the connection between Transit Gateway and corporate data center, create multiple site-to-site VPN connections, each with 2 tunnels (2 x 1.25 = 2.5 Gbps per VPN connection). 
•	Only one VPN connection to a VPC having 2 tunnels out of which only 1 is used (1.25 Gbps)
Share DX between multiple Accounts
Share Transit Gateway across accounts using Resource Access Manager (RAM) connection between VPCs in the same region but different accounts
 

8.Networking Costs-
Inter-AZ and Inter-Region Networking
•	Traffic entering the AWS is free
•	Use Private IP instead of Public IP for good savings and better network performance
•	Traffic leaving an AWS region is paid
•	Use same AZ for maximum savings (at the cost of availability)  
Minimizing Egress Traffic
•	Try to keep as much internet traffic within AWS to minimize costs
•	Direct Connect location that are co-located in the same AWS Region result in lower cost for egress network  
S3 Data Transfer
•	S3 ingress (uploading to S3): free
•	S3 to Internet: $0.09 per GB
•	S3 Transfer Acceleration:
•	Additional cost on top of Data Transfer (+$0.04 to $0.08 per GB)
•	S3 to CloudFront: free (internal network)
•	CloudFront to Internet: $0.085 per GB (slightly cheaper than S3)
•	Caching capability (lower latency)
•	Reduced costs of S3 Requests (cheaper than just S3)
•	S3 Cross Region Replication: $0.02 per GB 
 
9.Reachability Analyzer
•	A network diagnostics tool that troubleshoots network connectivity between two endpoints in your VPC
•	It builds a model of the network configuration, then checks the reachability based on these configurations (doesn’t send packets, just tests the configurations)
•	When the destination is:
•	Reachable - it produces hop-by-hop details of the virtual network path
•	Not reachable - it identifies the blocking components (eg. configuration issues In SGs, NACLs, Route Tables, etc.)
•	Use cases:
•	Troubleshoot connectivity issues
•	Ensure network configuration is as intended

10. Traffic Mirroring
•	Capture and inspect network traffic in your VPC without disturbing the normal flow of traffic
•	Inbound and outbound traffic through ENIs (eg. attached to EC2 instances) will be mirrored to the destination (NLB) for inspection without affecting the original traffic.
•	Capture the traffic
•	From (Source) ENIs
•	To (Targets) an ENI or NLB
•	Source and Target can be in the same or different VPCs (VPC Peering)
•	Use cases: content inspection, threat monitoring, troubleshooting, etc.
 

