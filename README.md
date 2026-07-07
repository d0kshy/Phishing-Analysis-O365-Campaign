# Phishing Campaign Analysis: Microsoft 365 Credential Harvesting & Evasion

This repository contains the technical analysis of a multi-stage phishing campaign targeting university infrastructure. The threat actors utilized compromised student accounts to bypass spam filters and employed Cloudflare Turnstile to evade automated security scanners (like urlscan.io). The ultimate goal was harvesting Microsoft 365 credentials.

## 1. Kill Chain Analysis

### A. Delivery & Evasion
The initial vector was a phishing email disguised as a mandatory account update. Instead of linking directly to the malicious domain, the attackers utilized a free Jimdo site (`o-365office.jimdofree[.]com`) as a gateway. 
![URLScan Evasion](imgs/01_phishing_email_lure.png)

### B. Anti-Bot Wall (Cloudflare Turnstile)
Clicking the link redirected the victim to a `.cfd` domain hidden behind a Cloudflare Turnstile "Security Check." This successfully blinded automated sandboxes, rendering standard link scanners ineffective.

![URLScan Evasion](imgs/02_urlscan_jimdo_gateway.png)
![URLScan Evasion](imgs/03_urlscan_cloudflare_evasion.png)

### C. Payload Detonation & "Living off the Land"
Dynamic analysis was performed using the ANY.RUN interactive sandbox to manually bypass the CAPTCHA. The payload revealed a highly convincing fake Microsoft 365 login page. Network analysis showed the attackers pulling legitimate CSS and graphical assets directly from Microsoft Azure CDN (`xpaywalletcdn.azureedge[.]net`) to enhance authenticity.

![ANY.RUN Process Tree](imgs/04_anyrun_payload_detonation.png)
![ANY.RUN Process Tree](imgs/05_azure_cdn_network_traffic.png)

### D. Data Exfiltration
Upon submitting credentials, an HTTP POST request is sent directly to `password.php` on the attacker's server. Immediately after capturing the plaintext password, the script responds with a `302 Found` code, redirecting the victim to the legitimate `login.microsoftonline.com` portal to avoid suspicion.

![HTTP POST Request](imgs/06_http_post_exfiltration.png)
![HTTP POST Request](imgs/07_http_302_redirect.png)

## 3. OSINT & Infrastructure Investigation
*   **Directory Listing:** The `/new/` directory hosting the exfiltration script returned a `403 Forbidden`, indicating deliberate OpSec by the attackers to protect the stolen credential logs.
*   **Certificates:** Analysis via `crt.sh` revealed the use of a Wildcard certificate (`*.riocap.cfd`), effectively masking any other subdomains used in this campaign.
*   **Registrar:** The domain was registered via Dynadot LLC.

![HTTP POST Request](imgs/08_crt_sh_wildcard_cert.png)
![HTTP POST Request](imgs/09_osint_domain_registrar.png)

## 4. Tools Utilized
*   **ANY.RUN:** Interactive dynamic malware analysis and CAPTCHA bypass.
*   **urlscan.io:** Initial gateway scanning.
*   **crt.sh:** Certificate Transparency log analysis.
