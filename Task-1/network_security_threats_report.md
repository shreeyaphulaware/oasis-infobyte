# *Common Network Security Threats: Research Report*

## *1. Introduction*

Network security is an essential part of modern cybersecurity because organizations depend on interconnected systems to store, process and exchange sensitive
information.As businesses increasingly adopt cloud computing, online banking, remote working and digital communication their networks face growing threats
from cybercriminals.Attackers exploit networks vulnerabilities to interrupt services, steal confidential information, impersonate legitimate systems, and gain unauthorized 
access. Common network security threats such as Denial-of-Service (DoS/DDoS),Man in the Middle,IP Spoofing and DNS Poisoning can affect individuals, businesses, and critical 
infrastructure. Uderstanding how these attacks operate, their consequences and the appropriate mitigation strategies is essential for maintaining network confidentiality, integrity
and availability.

## *2. DoS and DDoS Attacks

## *2.1 What are DoS and DDoS attacks?
A Denial-of-Service attack is a cyberattack in which an attacker attempts to make a website, server, or network resource unavailable to legitimate users
by overwhelming it with excessive traffic or requests.

A Distributed Denial-of-Service attack follows the same principle but uses multiple compromised devices to generate traffic simultaneously
These devices are often part of a group of the internet connected devices controlled by attackers.

## *How the attack works*
1. The attacker identifies a target,such as a website or server.
   
2.In a DoS attack,one source sends excessive requests or traffic to the target.

3.In DDoS attack, multiple compromised devices send traffic simultaneously.

4.The targets bandwidth,processing capacity, or network resources become exhausted.

5.Legitimate users experience slow connections, service interriptions, or complete unavailability.

 ## *2.2 Real-world example:Dyn DNS attack (2016)
 On October 2016, Dyn, a major Domain Name System(DNS) provider, experienced a large-scale DDoS attack.The incident affected access to several popular
 online services, including Twitter,Spotify and other websites that relied on Dyn's DNS infrastructure.

 The attack was associated with the Mirai botnet, which compromised devices and used them to generate malicious traffic.

 This incident demonstrated how an attack against one important internet infrastructure provider can affect many unrelated online services.

 ## *2.3 Impact of DoS/DDoS attacks
 - Website and application downtime.
 - Loss of revenue due to interrupted business operations.
 - Increased infrastructure and incident-response costs.
 - Reduced customer confidence and reputational damage.

 ## *2.4 Mitigation strategies

  1.Deploy DDoS protection services

  Use specialized DDoS protection services, such as Cloudflare or other reputable mitigation provides to detect and filter   malicious
  traffic before it reaches the organzations infrastructure.

  2.Configure firewalls and rate limiting

  Implement firewalls rules,traffic filtering,connection limits and rate excessive requests from overwhelming network resources.

  3.Use load balancing and network redundancy

  Distribute incoming traffic across multiple servers and maintain redundant network infrastructure.
  
  ## *3. Man-in-the-Middle(MITM) Attacks*
  ## *3.1 What is a MITM attack?* 
  A Man-in-the-Middle (MITM) attack occurs when an attacker secretly positions themselves between two communicating parties and intercepts their
  communication.

  The attacker may monitor, steal or modify information exchanged between the victim and the intended destination without either party realizing that the ccommunication
  has been compromised.This attack commonly occur through insecure public Wi-Fi networks,DNS manipulation, malicious proxy server and compromised network infrastructurre.

  ## *How the attack works:*
  1. A user connects to a network or attempts to communicate with a legitimate website.
  2. The attacker positions themselves between the user and the intended destination.
  3. The users traffic is redirected through the attackers system.
  4. The attacker intercepts or monitors the communication.
  5. If the communication is not protected,the attacker may steal credentials, session cookies or sensitive information or modify the data.

  ## *3.2 Real-world example: Lenovo Superfish incident (2015)*
  In 2015, security researchers discovered that certain Lenovo consumer laptops came preinstalled with software called Superfish    VisualDiscovery.

  The software intercepted HTTPS connections using a self-signed root certificate installed on affected computers.This created a    serious security weakness because encrypted comunications
  could be intercepted and inspected.The vulnerability also made affected systems susceptible to HTTPS spoofing and otherr        interception risks.

  This incident demonstrated how software installed on an endpoint can undermine encrypted network communications and expose   s  sensitive information.

  ## *3.3 Impact of MITM attacks

  - Theft of usernames and passwords.
  - Exposure of banking and financial information.
  - Session hijacking and unauthorized account access.
  - Modification of communication or transmitted data.
  - Lost of privacy and trust.
  
## *3.4 Mitigation strategies*
1. Enforce HTTPS and TLS encryption

Use properly configured HTTPS connections with modern TLS versions.Ensure that digital certificates are valid.

2. Use secure VPN connections

Use trusted Virtual Private Network(VPN), particularly when accessing organizational resources over public or untrusted Wi-Fi networks.

3. Implement network authentication and monitoring

Use secure Wi-Fi authentication,WPA2- Enterprise or WPA-3 Enterprise where appropriate and network monitoring to identify suspicious ARP
activity, rouge access points and unexpected traffic redirections.

## *4. IP Spoofing Attacks*
## *4.1 What is IP spoofing?*
IP Spoofing is a technique in which an attacker modifies the source IP address in network packets to make them appear as if they originated from
another device or network.

Normally, an IP packet contains a source IP address and a destination IP adress.The source adress identifies where the packet appears to originate,
while the destination address identifies where it should be delivees.By spoofing the source IP address, attackers hide their identity, impersonate
systems, or enable DDoS attacks.

## *How the attack works*
1.The attacker prepares network packets with a forged source IP adrress.

2.The packets are transmitted toward the target.

3.The receiving system sees the forged source address instead of the attacker's actual address.

4.The target may respond to the spoofed address or process the malicious traffic.

5. The attacker may use this technique to conceal their identity, disrupt services or support reflection attacks.
   
## *4.2 Real-world example: GitHub DDoS attack(2018)*
On February 28,2018 GitHUb experienced a major DDoS attack involving memcached-based amplification.

Attackers exploited publicly accessible and misconfigured memcached servers. By spoofing the victims IP address, they caused these servers to send large
responses toward GitHub instead of the original requester.GitHub reported that the attack peaked at approximately 1.35 Tbps. The incident was mitigated with
assistance from its network infrastructure and traffic protection partners.

 The incident demonstrated how IP spoofing can be used to redirect amplified traffic toward a victim and cause large scale service
  disruption.

  ## *4.3 Impact of IP spoofing*
  - Increased difficulty in tracing malicious traffic.
  - Impersonation of trusted systems or nwtwork devices.
  - Disruption of network services.
  - Potential bypass of poorly configured IP based access controls.
   
 ## *4.4 Mitigation strategies*
  1. Implement inress and egress filtering

  Configure routers and firewalls to reject packets with source addresses that are invalid for the network from which they   originate.

 2. Enable anti-spoofing firewall rules

Use access control lists and firewall rules to block suspicious packets, including packets containing invalid, private, or unexpected source addrresses arriving from external interfaces.

 3.Use source address validation

 Implement source address validation mechanisms such as Unicast Reverse Path Forwarding where appropriate, to check whether  packet source
addresses are consistent with expected routing information.

  ## *DNS Poisoning*
  ## *5.1 What is DNS Poisoning?*
 DNS (Domain Name System) translates human-readable domain names, such as google.com, into IP addresses that computersuse to communicate.DNS Poisoning,also called DNS Cache Poisoning,is an attack in which an attacker introduces false DNS records into an DNS resolvers cache.As a result, users may be redirected to malicious websites instead of the legitimate destinations they intended to visit.

## *How the attack works:*
1. A user requests the IP address associated with a domain name.
2. The user's device sends a DNS query to a DNS resolver.
3. The attacker attempts to inject a forged DNS reponse or compromise the DNS resolution process.
4. The resolver or affected system accepts an incorrect domain-to-IP mapping.
5. The user is redirected to an attacker controlled website or server.

## *5.2 Real world example:MyEtherWallet DNS hijacking (2018)*
In April 2018, MyEhterWallet a cryptocurrency wallet service, was affected ny a DNS related attack involving BGP route manipulation.

Attacker hijacked routes associated with Amazon's Route 53 DNS infrastructure,redirecting certain DNS queries to an unauthorised DNS service.Users attemptimg to access MyEtherWallet were redirected to a fraudulent website designed to steal cryptocurrency wallet credentials and private keys.

The incident demanstrated how weakness in internet routing and DNS infrastructure can redirected uses to malicious destinations.

## *5.3 Impact of DNS Poisoning*
- Redirection of users to fraudulent websites.
- Theft of login credentials and financial information.
- Phishing and malware distribution.
- Loss of customer trust.
- Potential compromise of organzational systrms.

## *5.4 Mitigation strategies*
1.Implement DNSSEC

DNS Security Extensions (DNSSEC) use digital signatures to validate DNS data and ensure that DNS responses originate from an authorized source and have not been modified.

2.Use trusted DNS resolvers

Configure systems and network devices to use reputable DNS resolvers.

3.Keep DNS software and infrastructure updated

Regularly update DNS server software,routers and network devices.

## *6. Comparison of Common Network Security Threats*

| Threats | Attack Vector | Who is at risk? | Difficulty to Execute |Ease of Mitigation |
|----------|--------------|----------       |----------             |----------         |
| DoS/DDoS | Excessive traffic,botnets,protocol exploitation |Websites,businesses,servers,online services. | High for large scale attacks.   | Moderate           |
| MITM   | ARP poisoning,route Wi-Fi,malicious proxies,DNS manipulation | Individuals,businesses,public Wi-Fi users | Moderate |Moderate   |
| IP Spoofing | Forged source IP addresses in network packets | Networks,servers,organizations,internet users  | Low to Moderate              | Moderate           |
| DNS Poisoning  | Forged DNS responses,cache manipulation,DNS compromise | Website visitors,businesses,DNS infrastructure          | Moderate to High              | Moderate to Difficult          |

## *7. Conclusion:Three Key Takeaways for Network Administrators*
Network administrators play an important role in protecting organizational networks against evolving cyber threats.The following three practices are essential:

1.Implement proactive network security controls

Deploy firewalls,intrusion detection and prevention systems,secure DNS configuations,encryption and anti-spoofing measures to reduce the attack surfacce.

2.Continuously monitor network traffic

Monitor network activity,analyze unusual traffic patterns,review system logs and investigate suspicious connections.

3.Maintain regular updates and incident response preparedness

Keep network devices,operating systems and security software updated.

Ultimately,efective network security requires a combination of preventive controls,continuous monitoring,timely updates,and well prepared incident response procedures.

## *8. References*

1. [MITRE ATT&CK – Network Denial of Service](https://attack.mitre.org/techniques/T1498/)

2. [CISA – Understanding DDoS Attacks](https://www.cisa.gov/resources-tools/resources/understanding-and-responding-distributed-denial-service-attacks)

3. [NIST – Secure DNS Deployment Guide](https://csrc.nist.gov/pubs/sp/800/81/r3/final)

4. [GitHub – DDoS Incident Report (2018)](https://github.blog/news-insights/company-news/ddos-incident-report/)

       

    




     

       
