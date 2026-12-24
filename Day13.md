Amazon Route 53

Amazon Route 53 -
amazon route 53 is a highly available and scalable domain name system (DNS) web service provide by aws
it helps user access websites and application using domain names instead of IP addrasse
by connecting those names to  the correct IP addresses or aws resources
Amazon Route 53 allows users to register domain names, manage DNS records, route internet traffic and monitor the health of application endpoints.
It can route users to AWS resources such as EC2 instances, Elastic Load Balancers, S3 website endpoints and CloudFront distributions.
It also supports routing traffic to resources outside AWS.
global service

1.1 Why Need Amazon Route 53?
Every website or application on the internet needs an address through which users can access it.

For example, suppose we host a website on an EC2 instance with a public IP address.
http://54.123.45.67

Remembering an IP address is difficult for users. Also, the IP address may change when the infrastructure changes.

Using Amazon Route 53, we can connect a domain name to our application.
www.mywebsite.com

Now users can access the website using a simple domain name.
If the server or its IP address changes, we can update the DNS configuration while keeping the same domain name.


1.2 Amazon Route 53 provides three main functions. Amazon Route 53

1. Domain Registration -
Route 53 allows users to search for available domain names, purchase them and manage their registration.

Examples of domain names include:
- mywebsite.com
- mycompany.in
- myapplication.org

2. DNS Routing -
DNS Routing is the process of helping user find the correct server or application based on domain name.

3. Health Check -
regularly checks whether configured application endpoint are available and responding properly.

**Route 53 Architecture**

```mermaid
flowchart TD
    U["User / Browser"] <-->|DNS query and response| D["DNS Resolver"]
    D <-->|DNS lookup| R["Amazon Route 53"]
    R --- Z["Hosted Zone and DNS Records"]
    H["Health Checks"] -.->|Health information| R
    U -->|HTTP / HTTPS after DNS resolution| A["Application Endpoint"]
    A --- E["EC2 / ALB"]
    A --- C["CloudFront / S3"]
```



------------------------------------------------------------------------------------------

2. What is DNS?

DNS – Domain Name System
DNS is a system that translates human-readable domain names into IP addresses that computers use to communicate with each other over a network.


DNS Resolution Process
1. User enters a domain name.
2. Browser checks the DNS cache.
3. DNS Resolver searches for the IP address.
4. Root Server provides TLD Server information.
5. TLD Server provides Authoritative Name Server information.
6. Authoritative Name Server returns the DNS answer.
7. Browser connects to the web server.

**DNS Resolution Flow (Cache Miss)**

```mermaid
sequenceDiagram
    participant U as Browser
    participant R as DNS Resolver
    participant X as Root Server
    participant T as TLD Server
    participant A as Route 53 Authoritative DNS
    participant W as Web Server
    U->>R: Resolve www.example.com
    R->>X: DNS query
    X-->>R: TLD server referral
    R->>T: DNS query
    T-->>R: Authoritative server referral
    R->>A: Request A record
    A-->>R: IP address
    R-->>U: IP address
    U->>W: HTTP/HTTPS request
    W-->>U: Website response
```


-------------------------------------------------------------------------------------------
3 What is a Hosted Zone?
A Hosted Zone is a container that stores and manages DNS records for a domain and its subdomains in Amazon Route 53.
It contains information about how DNS requests should be answered and where users should be directed when they access a domain name.

Amazon Route 53 provides two types of Hosted Zones.

3.1 Public Hosted Zone
A Public Hosted Zone stores DNS records that are used to manage DNS requests from the internet.

It allows users from anywhere in the world to resolve domain names using public DNS.

Public Hosted Zones are commonly used for public websites, e-commerce applications and public APIs.




3.2 Private Hosted Zone
A Private Hosted Zone stores DNS records that are used to manage DNS requests within one or more associated VPCs.

It allows internal applications and servers to communicate with each other using domain names instead of remembering private IP addresses.

Private Hosted Zone records are unavailable through normal public internet DNS queries


-------------------------------------------------------------------------------------------

4. DNS Record Types in Amazon Route 53

4.1 What is a DNS Record?

A DNS record is a set of information stored inside a hosted zone.
It tells DNS which IP address, server or resource belongs to a domain name.
Different records are used for website hosting, email and domain verification.

4.2 types -

A record (Address)
An A record connects a domain name to an IPv4 address.
it is mainly used to connect a website domain to a server using its IPv4 address.
Example - www.example.com → 192.0.2.10

2. AAAA Record (Quad A Record)
An AAAA record connects a domain name to an IPv6 address.
it works in the same way as an A record, but it is used for IPv6 addresses.
Example - www.example.com → 2001:db8::1


3. CNAME Record (Canonical Name)
A CNAME record connects one domain name to another domain name.
It allows multiple domain names to point to the same destination.
Example  - www.example.com → example.com
CNAME cannot be used at the root domain of a Hosted Zone.


4. MX Record (Mail Exchange)
An MX record tells the DNS server which mail server should receive email for a domain.
it is used to manage incoming emails.
For example, when someone sends an email to admin@example.com, the MX record helps the sending mail server find the correct receiving mail server.
Example - example.com → mail.example.com



5. NS Record (Name Server)
An NS record tells us which name servers are responsible for managing the DNS information of a domain.
When we create a Public Hosted Zone, Route 53 automatically provides four name servers.


6. TXT Record (Text Record)
A TXT record is used to store text information related to a domain.
It is mainly used to verify domain ownership and improve email security.
For example, Google may provide a verification code that we need to add to our DNS records to prove that we control the domain.
Example - google-site-verification=abc123xyz



7. SOA Record (Start of Authority)
An SOA record stores basic administrative information about a DNS zone.
It contains information about the primary name server, administrator contact and DNS update settings.
It also contains timing information that helps DNS servers manage DNS records.
Route 53 automatically creates this record when we create a Public Hosted Zone.


8. Alias Record
An Alias record is a special feature provided by Amazon Route 53.
It allows us to connect a domain name directly to supported AWS resources.

We can use Alias records with:
- Application Load Balancer (ALB)
- Network Load Balancer (NLB)
- CloudFront Distribution
- S3 Website Endpoint
- API Gateway

Example example.com → Application Load Balancer


----------------------------------------------------------------------------------------

6. Amazon Route 53 Routing Policies

A Routing Policy is a set of rules that tells Amazon Route 53 how to respond to DNS requests and which resource should receive user traffic.

Routing policies help distribute traffic based on factors such as user location, server availability, network latency and assigned weight.

Amazon Route 53 currently supports 9 types of routing policies.

1. Simple Routing Policy
2. Weighted Routing Policy
3. Latency-Based Routing Policy
4. Failover Routing Policy
5. Geolocation Routing Policy
6. Geoproximity Routing Policy
7. Multivalue Answer Routing Policy
8. IP-Based Routing Policy
9. AZ-Affinity Routing Policy

----------------------------------------------------------------------------------------------
