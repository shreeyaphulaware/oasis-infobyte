# *TASK 6 - Research Report: The Importance of Patch Management*

## *1. Introduction*
Patch management is the process of identifying,downloading,testing,installing and verifying software updates to fix security vulnerabilities
,improve performance and maintain system stability.

A patch is a software update released by a vendor to fix bugs,remove security weakness, or improve existing features.
Patch management plays an important role in the vulnerability management lifecycle because it helps organisations identify and fix security weakness
before attackers can exploit them.Without regular patching, systems may contain known vulnerabilities that allow attackers to gain unauthorised
access, steal sensitive information or install malicious software.

Therefore, patch management is an essential part of maintaining a secure IT environment.

## *Why Patches Matter*
Software applications and operating systems may contain security vulnerabilities due to programming errors, design weakness, or configuration
problems.When a vulnerability is discovered, it may receive a CVE (Common Vulnerabilities and Exposures) ID for identification and tracking.

CCVSS (Common Vulnerability Scoring System) measures vulnerability severity on a scale of 0.0 to 10.0.

| Score    | Severity |
|----------|----------|
| 0.1 - 3.9 | Low   |
| 4.0 - 6.9 | Medium  |
| 7.0 - 8.9  | High   |
| 9.0 - 10.0 | Critical   |

## *Real-World Examples*
## *1. WannaCry Attack(2017)
- Exploited a Windows vulnerability called EternalBlue.
- Microsoft had already released a security patch.
- Many organisations failed to install it.
- The ransomware encrypted files and affected computers worldwide.

## *2. Equifax Data Breach (2017)
Equifax, a major credit reporting agency in the United States, experienced a significant data breach in 2017.

- Attackers exploited a vulnerability in Apache Struts (CVE-2017-5638).
- A security patch was already available.
- Failure to apply the patch exposed personal information of approximately 147 million people.

## *3. Consequences of Not Patching
Failure to install security updates can create serious security and business risks.

## *3.1 Data Breaches*
Attackers can exploit unpatched vulnerabilities to access confidential information, including customer records, passwords, financial information and business data.

## *3.2 Ransomware Attacks*
Outdated systems can become targets of ransomware attacks. Attackers may encrypt important files and demand money to restore access.

## *3.3 Financial Losses*
A security incident can result in recovery expenses, business interruptions, legal costs, and customer compensation.

## *3.4 Compliance Violations*
Organisations that fail to maintain reasonable security practices may violate applicable data protection and cybersecurity regulations.

## *3.5 Business Disruptions
Unpatched systems can be compromised or become unstable, causing downtime and affecting normal business operations.

## *Patch Management Lifecycle*
An effective patch management process consists of five major phases.

## *Step 1: Discovery
The organisation identifies all hardware, software, operating systems, applications and network devices that require security updates.

The security team maintains an inventory of IT assets and check which systems are running outdated software.

## *Step 2: Assessment
The security team evaluates available patches and identifies which vulnerabilities need immediate attention.

They consider:

- Vulnerability severity and CVSS score.
- Whether attackers are actively exploiting the vulnerability.
- Importance of the affected system.
- Potential impact on business operations.

## *Step 3: Testing
Before deploying patches across the organisation, IT teams test them in a controlled environment.This helps identify compatibility issues, software errors, or unexpected system failures.

## *Step 4: Deployment
After successful testing, the approved patches are installed on the affected systems.Organisations can use automated patch management tools to simplify the deployment process.

## *Step 5: Verification 
After deployment, the security team verifies that patches have been successfully installed.

They also check whether:

- Systems are functioning properly.
- The vulnerability has been fixed.
- No unexpected errors have occurred.
- All targeted devices have received the update.

## *Best Practices*
Organisations should follow these seven practices to maintain an effective patch management strategy.

## *1. Maintain an Asset Inventory
Keep an updated record of all hardware, operating systems, applications and network devices.

## *2. Monitor Security Updates Regularly
Follow official vendor security announcements,vulnerability databases and CISA security alerts.

## *3. Prioritise Critical Vulnerabilities
Fix actively exploited and critical vulnerabilities first, considering their severity and the importance of affected systems.

## *4. Test Patches Before Deployment
Test updates in a controlled environment to avoid compatibility issues and unexpected failures.

## *5. Automate Patch Management*
Use patch management tools to identify missing updates, schedule installations and reduce manual work.

## *6. Maintain Backups and Recovery Plans*
Create regular backups before major updates so that systems and data can be restored if something goes wrong.

## *7. Verify and Document Every Update*
Confirm successful installations, perform vulnerability scans, and maintain records of patching activities.

## *6. Challenges in Patch Management and Their Solutions
Organisations may face several challenges when implementing a patch management strategy.

| Challenge | Explanation | Solution |
|----------|----------|----------|
| Legacy Systems | Older systems may no long receive security updates  |Upgrade unsupported systems or isolate them from critical networks.          |
| Downtime Concerns    | Installing patches may require restarting systems and interrupting business operations   | Schedule updates during planned maintenance periods   |
| Compatibility Issues   |  Some patches may cause problems with existing applications or sorftware  | Test updates in a controlled environment before deployment          |
| Limited Resources   | Small organisations may lack sufficient IT staff and resources         | Use automated patch management tools and prioritise high-risk systems         |
| Delayed Updates    | Organisations may postpone updates due to operational concerns         |    Establish patching deadlines based on vulnerability severity      |
| Incomplete Asset Inventory    | Some devices may be missed during patch deployment         |  Maintain an update inventory and conduct regular vulnerability scans        |

By addressing these challenges,organisations can improve their patch management process and reduce security risks.

## *7. Conclusion
Patch management is an essential cybersecurity pratices that protects systems from known vulnerabilities.Incidents like WannaCry and the Equifax breach demonstrate the risks of ignoring security updates.

Regular patching,testing, automation and verification help organisations reduce cyber risks and protect sensitive information.

## *8. References*
CVE Database: https://www.cve.org/

NIST Vulnerability Database: https://nvd.nist.gov/

CISA – Known Exploited Vulnerabilities: https://www.cisa.gov/known-exploited-vulnerabilities-catalog

Microsoft – WannaCry Analysis: https://www.microsoft.com/en-us/security/blog/2017/05/12/wannacrypt-ransomware-worm-targets-out-of-date-systems/

