## ASN Enumeration
<p align="justify">
An Autonomous System Number is a unique number assigned to a network that is independently managed and controls its own IP routing policies on the internet, allowing it to exchange routing information with other networks using BGP, also represents a network operated by an organization that owns or manages public IP address ranges and controls how they are routed on the internet. In red team reconnaissance, ASN enumeration is used to identify whether a company owns public IP blocks and runs its own infrastructure, helping map servers and network assets that may be in scope.</p>

```
asnmap -d target.com
```
```
dig target.com +short
```
```
whois <IP> | grep -i "origin\|as\|route"
```

  * https://bgp.he.net/
  * https://dnschecker.org/all-dns-records-of-domain.php
  * https://hackertarget.com/as-ip-lookup/
<br></br>
## Acquisition Enumeration
Acquisition enumeration is the process of identifying companies, brands, or subsidiaries acquired by a target organization to uncover additional domains, assets, and infrastructure.In red team reconnaissance, it helps expand attack surface and scope by finding newly acquired or loosely integrated systems that may be less secured.

* https://www.crunchbase.com/
<br></br>
## Tech Stack Enumeration
Identifying a company's technology stack involves examining publicly available information, such as career pages and job postings, to determine the technologies and security products the organization uses. This can include identity providers such as Okta or Microsoft Entra ID, endpoint detection and response (EDR) platforms, security information and event management (SIEM) solutions, cloud platforms, email security services, and other enterprise technologies.
<br></br>
## Email Service Provider Enumeration

```
dig MX example.com
```
```
dig TXT example.com
```
```
dig CNAME example.com
```
```
dig TXT example.com +short | grep spf
```
```
dig TXT _dmarc.example.com +short
```
<br></br>
## Employees  Enumeration
```
site:linkedin.com/in/ ("Company Name") ("Experience" OR "Employment")
```
```
site:linkedin.com/in/ "Company Name" ("current" OR "present")
```
```
site:linkedin.com/in "Company Name" ("engineer" OR "developer" OR "analyst")
```
```
site:linkedin.com/in intitle:"at Company Name" ("IT" OR "security" OR "helpdesk" OR "engineer") -"former" -"ex-"
```
<br></br>
## Email Enumeration
Email enumeration is the process of identifying valid email addresses or users within an organization’s domain  by testing how email systems respond to login attempts, SMTP checks, or error messages. In red team reconnaissance, it helps map real users and email formats, which can be used to assess exposure to phishing, password spraying, or account takeover risks.

Email Scraping:
 * https://snov.io/
 * https://www.lusha.com/
 * https://www.signalhire.com/home
 * prospeo.io
 * leadiq
 * Zoominfo

Username Forging:
* https://github.com/urbanadventurer/username-anarchy
<br></br>
## Email Validation:
Oh365UserFinder can be used to check whether a username has a valid Office 365 (O365) account. It helps verify whether the user account exists and has access to Office 365 services such as Outlook, Word, Excel, Exchange Online, PowerPoint, Teams, OneDrive, and SharePoint, depending on the assigned license and permissions.
* [https://github.com/gremwell/o365enum](https://github.com/dievus/Oh365UserFinder)
```
python3 oh365userfinder.py -r testemails.txt -w valid.txt
```

CredSpy is used to check whether a user account exists in Azure Active Directory (Azure AD), now known as Microsoft Entra ID. CredSpy also displays supported authentication methods for existing accounts.
* https://github.com/RedByte1337/CredSpy
```
credspy emails.txt --save-existing existing.txt --save-ngc ngc.txt --save-password-preferred password-preferred.txt
```

* https://github.com/dievus/geeMailUserFinder

<br></br>

## TLD Enumeration

```
domain check <Domain_Name> --all-tlds
```
```
ds <domainname> --tld all
```

```
dnstwist --registered example.com
```



## Subdomain Enumeration
Subdomain enumeration is the process of discovering subdomains associated with a target domain. In red team reconnaissance, it helps identify additional applications, environments (dev/test/stage), and exposed services that may be less secured and expand the attack surface.

```
subfinder -d example.com -all -silent
```
```
sublist3r -d example.com -o sublist3r.txt
```
```
assetfinder --subs-only example.com
```

```
gotator -sub subs.txt -perm perm-final.txt -depth 2 -numbers 5 -mindup
```

```
sublist3r -d example.com -o output.txt
```
```
theHarvester -d example.com -b all
```

```
github-subdomains -d target.com -t $GITHUB_TOKEN -o subs_github.txt
```

- https://crt.name/
- https://dnshistory.org/
<br></br>


## CDN and WAF Detection
```
httpx -l domains.txt -cdn  -status-code -title -tech-detect -server
```

```
wafw00f -i domains.txt
```

```
dnsx -l subdomains.txt  -cdn  -retry 3 -threads 100
```
<br></br>
## Origin IP Enumeration
* https://github.com/rix4uni/originiphunter
```
cat domains.txt | originiphunter
```
<br></br>
## Favicon Enumeration
* https://github.com/devanshbatham/FavFreak
```
# favUp — finds origin IP via favicon hash + Shodan
python3 favUp.py -ff favicon.ico --shodan-cli
python3 favUp.py --web target-behind-cloudflare.com -sc

# FavFreak — identifies unique favicon hashes across your subdomain list
# Anything with a different hash = different infrastructure = worth investigating
cat subs.txt | python3 favfreak.py
```
<br></br>
## IP Address Enumeration
IP address reconnaissance is the process of identifying, mapping, and analyzing public IP addresses associated with a target organization. In red team reconnaissance, it helps determine hosting location, cloud or on-prem infrastructure, exposed services, and network boundaries, expanding the visible attack surface.

```
dnsx -l domains.txt -a -aaaa -cname -resp -retry 3 -threads 200 -o resolved.txt
```

```
naabu -l ips.txt -p - -o ports_fullscan.txt
```

```
httpx -l domains.txt -ip -status-code -title
```
<br></br>

## Google Dorking
Google dorking is the technique of using advanced Google search operators to discover publicly exposed information related to a target, such as sensitive files, credentials, admin panels, or misconfigured pages. In red team reconnaissance, it helps uncover unintended data exposure and weak security hygiene without directly interacting with the target systems.
* https://dorkengine.github.io/
```
python3 dorks_hunter.py -d domain.com -o output.txt
```

- https://shadohdorks.vercel.app/
<br></br>
## Credential Leak
Credential leak reconnaissance is the process of identifying exposed usernames, passwords, API keys, or tokens that have been leaked through data breaches, public repositories, paste sites, or misconfigurations. In red team reconnaissance, it helps assess account takeover risk and identity exposure caused by leaked credentials.

* https://leak.sx/
* https://link-base.ms/index.php
* https://pwnforums.st/
<br></br>
## Github Enumeration
GitHub enumeration is the process of searching GitHub for code, repositories, commits, and issues related to a target organization to identify exposed credentials, internal domains, API keys, secrets, or infrastructure details. In red team reconnaissance, it helps uncover accidental leaks and developer mistakes that may expose sensitive information publicly.

```
("example.com" OR "example company") (site:github.com OR site:gitlab.com OR site:bitbucket.org OR site:pastebin.com)
```
```
gitleaks detect --source https://github.com/org/repo.git --report-path gitleaks-remote.json --report-format json
```

```
trufflehog git  --repo=https://github.com/org/repo.git --json > trufflehog-report.json
```

- To scan a Complete Organization
```
trufflehog github --org <orgname>
```
<br></br>
## Cloud Asset  Enumeration
Cloud enumeration is the process of identifying a company’s cloud usage and assets such as cloud providers, storage, compute services, and exposed endpoints. In red team reconnaissance, it helps discover cloud infrastructure (AWS, Azure, GCP), misconfigurations, and publicly accessible services that may expand the attack surface.

###  1. AWS

| Resource type      | Service             | Endpoint format / example                                     |
| ------------------ | ------------------- | ------------------------------------------------------------- |
| Virtual machine    | EC2                 | `<public-ip>:<port>`                                          |
| VM public DNS      | EC2                 | `<hostname>.compute-1.amazonaws.com`                          |
| Object storage     | S3                  | `https://<bucket>.s3.<region>.amazonaws.com`                  |
| Object storage     | S3 regional         | `https://s3.<region>.amazonaws.com/<bucket>`                  |
| Load balancer      | ALB / NLB           | `<name>-<id>.<region>.elb.amazonaws.com`                      |
| Managed database   | RDS                 | `<db-id>.<id>.<region>.rds.amazonaws.com:<port>`              |
| Search service     | OpenSearch          | `https://<domain>.<region>.es.amazonaws.com`                  |
| API                | API Gateway         | `https://<api-id>.execute-api.<region>.amazonaws.com/<stage>` |
| Serverless         | Lambda Function URL | `https://<url-id>.lambda-url.<region>.on.aws/`                |
| Container registry | ECR                 | `<account-id>.dkr.ecr.<region>.amazonaws.com`                 |
| Kubernetes         | EKS                 | `https://<cluster-endpoint>`                                  |



###  2. Azure

| Resource type      | Service                  | Endpoint format / example                             |
| ------------------ | ------------------------ | ----------------------------------------------------- |
| Virtual machine    | Azure VM                 | `<public-ip>:<port>`                                  |
| VM public DNS      | Azure VM                 | `<label>.<region>.cloudapp.azure.com`                 |
| Object storage     | Blob Storage             | `https://<account>.blob.core.windows.net/<container>` |
| File storage       | Azure Files              | `https://<account>.file.core.windows.net/<share>`     |
| Web application    | App Service              | `https://<app>.azurewebsites.net`                     |
| Serverless         | Azure Functions          | `https://<app>.azurewebsites.net/api/<function>`      |
| Load balancer      | Application Gateway      | `https://<custom-domain>` or `https://<public-ip>`    |
| Managed database   | Azure SQL                | `<server>.database.windows.net:1433`                  |
| Managed cache      | Azure Managed Redis      | `<name>.<region>.redis.azure.net:<port>`              |
| Container registry | Azure Container Registry | `https://<registry>.azurecr.io`                       |
| Kubernetes         | AKS                      | `https://<cluster-api-endpoint>`                      |
| Secrets management | Key Vault                | `https://<vault>.vault.azure.net`                     |



### 3. GCP

| Resource type      | Service                      | Endpoint format / example                                  |
| ------------------ | ---------------------------- | ---------------------------------------------------------- |
| Virtual machine    | Compute Engine               | `<external-ip>:<port>`                                     |
| Object storage     | Cloud Storage                | `https://storage.googleapis.com/<bucket>`                  |
| Object storage     | Cloud Storage virtual-hosted | `https://<bucket>.storage.googleapis.com`                  |
| Load balancer      | Cloud Load Balancing         | `https://<custom-domain>` or `https://<external-ip>`       |
| Managed database   | Cloud SQL                    | `<public-ip>:3306` or `<public-ip>:5432`                   |
| Serverless         | Cloud Run                    | `https://<service>-<hash>.<region>.run.app`                |
| Serverless         | Cloud Functions              | `https://<region>-<project>.cloudfunctions.net/<function>` |
| Container registry | Artifact Registry            | `<region>-docker.pkg.dev/<project>/<repository>`           |
| Kubernetes         | GKE                          | `https://<cluster-endpoint>`                               |
| Secrets management | Secret Manager API           | `https://secretmanager.googleapis.com`                     |
| Managed cache      | Memorystore                  | `<private-ip>:<port>` (typically private)                  |



* https://kaeferjaeger.gay/

```
python3 cloud_enum.py -k examplecompany.com
```

### Azure Enumeration
* https://github.com/yuyudhn/AzSubEnum
```
azsubenum.py -b retailcorp --thread 10 --permutation permutations.txt --verbose
```
```
site:blob.core.windows.net "COMPANY"
```
```
site:file.core.windows.net "COMPANY"
```
```
site:azurewebsites.net "example.com"
```
```
site:cloudapp.azure.com "COMPANY"
```

```
site:database.windows.net "example.com"
```
```
site:vault.azure.net "COMPANY"
```
```
site:azurecr.io "example.com"`
```

### AWS Enumeration
```
s3scanner -bucket-file names.txt -enumerate
```

```
site:*.s3.amazonaws.com "COMPANY"
```

### GCP
- https://github.com/RhinoSecurityLabs/GCPBucketBrute
```
python3 gcpbucketbrute.py -k test -u
```

Password:fivhdfvhfnvne!@@343445
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
## Automation Tools
- https://github.com/r1cksec/corptrace
- https://bugbounty.info/
