# Practical 11: Amazon Route 53 – DNS and Domain Management

## Objective
Learn how Amazon Route 53 manages DNS records and routes traffic using different routing policies.

## AWS Service Used
- Amazon Route 53

## Region
Global service (Route 53 is not restricted to a single AWS Region).

## 1. Create a Public Hosted Zone
- Opened Amazon Route 53.
- Navigated to Hosted Zones.
- Created a public hosted zone.
- Practice domain: `route53-lab-2026.net`
- Tier: Standard.
- Description: Route 53 learning practical.

## 2. Understand Default DNS Records

Route 53 automatically created:

- **NS (Name Server):** Identifies the authoritative name servers for the hosted zone.
- **SOA (Start of Authority):** Contains administrative information about the DNS zone.

## 3. Create an A Record

Created an A record with:

- Record name: `www`
- Type: A
- Value: `192.0.2.10`
- Routing policy: Simple
- TTL: Default

An A record maps a domain name to an IPv4 address.

## 4. Create a CNAME Record

Created a CNAME record with:

- Record name: `blog`
- Type: CNAME
- Value: `www.route53-lab-2026.net`
- Routing policy: Simple

A CNAME record maps one domain name to another domain name.

## 5. Create a TXT Record

Created a TXT record with:

- Record name: `verification`
- Type: TXT
- Value: `AWS-Route53-Learning-Practical`

TXT records store text information and are commonly used for domain verification and email security.

## 6. Understand TTL

TTL stands for Time To Live.

It determines how long DNS resolvers can cache a DNS record before querying again.

## 7. Configure Weighted Routing

Created two weighted A records:

| Record ID | IP Address | Weight |
|---|---|---:|
| app-server-1 | `192.0.2.20` | 70 |
| app-server-2 | `192.0.2.21` | 30 |

Weighted routing distributes DNS responses according to configured weights.

## 8. Learn Other Routing Policies

Studied the following Route 53 routing policies:

- Simple routing
- Weighted routing
- Latency-based routing
- Failover routing
- Geolocation routing
- Geoproximity routing
- Multivalue answer routing

Also learned about Alias records and their use with supported AWS resources such as Application Load Balancers and CloudFront distributions.

## 9. Results

Successfully learned how to:

- Create and inspect a public hosted zone.
- Understand NS and SOA records.
- Create A, CNAME and TXT records.
- Configure weighted DNS routing.
- Understand TTL and different routing policies.
- Delete DNS records and hosted zones.

Note: The practice domain was not registered or delegated to the hosted zone's name servers. Therefore, this exercise demonstrated DNS configuration in the AWS console, not live public DNS resolution.

## 10. Screenshots

Add the important practical screenshots to this folder:

- `01-route53-empty-hosted-zones.png`
- `02-route53-hosted-zone-created.png`
- `03-route53-a-record.png`
- `04-route53-cname-record.png`
- `05-route53-txt-record.png`
- `06-route53-weighted-routing.png`

## 11. Cleanup

After completing the practical:

- Deleted the custom DNS records.
- Deleted the public hosted zone.
- Verified that the temporary Route 53 resources were removed.

## Conclusion

Successfully completed an introductory hands-on practical on Amazon Route 53, covering hosted zones, DNS record types, TTL, weighted routing, and other DNS routing policies.
