# Email_Analysis_1
A complete Email Analysis of a phishing Email.comprises ;raw phishing email,IOCs,report,video evidences,malicious URL discovered.
Phishing Investigation Report 
Investigator :[Mubarak Babalola]
Date:[13/04/2026]
Email Subject:Microsoft account unusual “sign.in” activity

HEADER: 
Return path :[empty <>]
Display name vs From:[none]
Spoofing detected[none]






HEADER ANALYSIS:[The header analysis is highly suspicious.
1.Return path is empty(SMTP Mail From: <>)
Legitimate senders never use empty “Mail From” for normal emails only for bounce notifications

2.Since  the Return path is empty,SPF has nothing to check that makes  the attacker Bypass SPF(Authentication)

3.He was also able to steal information through the “Reply-to” when a user replies the email



AUTHENTICITY
SPF Result:[none]
DKIM Result:[none]
DMARC Result:[none]

Authenticity Analysis:
The Email Infrastructure was designed to bypass authentication.SPF simply showed “none” because the email contained no “Mail From” DKIM was not configured by the email server so the attacker didn’t have  to sign.DMARC is none because the email server was not configured to reject email if both SPF and DKIM conditions where not met.


URL ANALYSIS 
Malicious URLs found [1]
Malicious URL:[hxxp://sign.in]
Virus total detection[1/94]
Domain Age[2537 days]
Risk level[high]

URL ANALYSIS 
Virus total was able to detect a malware in the URL but it’s a false sense of security as a standalone . Header analysis was able to figure out the malicious intent regardless 



Attachment Analysis
Attachment present :[none]
File names:[none]
File hashes:[none]
VT detection:[none]
Malware family:[none]

Attachment Analysis: 
Contained no attachment 

IOCs:
-sending IP address :[89.144.9.9]
-Reply-to: solutionteamrecognizd03@gmail.com
-malicious URL: hxxp://sign.in
Email Subject: unusual ”sign.in”activity 


Conclusion
Verdict[phishing] ✅ 
Confidence[high]
Recommended actions ;
✅ Do not reply 
✅ Block the sending ip 
✅ Alert the Impersonated CEO/User
✅ Implement DMARC p=reject for strict security and avoid accidental compromise 
✅ Add the reply-to domain to Email gateway Blocklist

VIDEO EVIDENCE AND ORIGINAL EMAIL COPY AVAILABLE HERE;
https://drive.google.com/drive/folders/1fYNTL1ZeB-2Kos85tSgCC0O3VnHJrP26?usp=drive_link

