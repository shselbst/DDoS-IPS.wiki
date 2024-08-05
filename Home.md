# Welcome to the DDoS-IPS wiki!

This project seeks to utilize AWS services to implement an Intrusion Prevention System which protects against some common exploits but focuses primarily on defending against distribute denial of service attacks against web applications. 


## Element of Cloud Security: 
Services to protect web applications from common exploits and DDoS attacks.

## Relevant AWS Services:

[AWS Firewall Manager](https://us-east-1.console.aws.amazon.com/wafv2/fmsv2/home?region=us-east-1#)
Allows us to more easily manage the firewalls that we have configured

[AWS WAF](https://us-east-1.console.aws.amazon.com/wafv2/homev2?region=us-east-1#/)/Shield
AWS’s specifically web application firewall with specific prevention for DDoS attacks
; Use layer 7 firewall to block common exploits and ddos attacks
 
[AWS Guard Duty](https://us-east-1.console.aws.amazon.com/guardduty/home?region=us-east-1#/)
Integrates IDS and anti-malware defenses into one place, will be used for more common exploits

## Tutorials, documentation, or other resources: 
### Documentation on resources within each service:
[Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)

[WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)

[Shield](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)

[Guard Duty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

### Tutorials: 
[HTTP flood prevention in AWS](https://youtu.be/hFoSLRBCMeM?si=5fjAfEYx_JLh7Dvk)

[Rate limiting via WAF](https://repost.aws/knowledge-center/waf-mitigate-ddos-attacks)

[Application level protection against DDoSs in AWS](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-get-started-web-acl-rbr.html)

[DDoS Mitigation with Shield](https://youtu.be/BDeCVOpCsVo?si=QvuE7ak9C4u4bSsg)