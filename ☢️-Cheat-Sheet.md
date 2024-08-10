This page provides an overview of all available parameters.

# Filter Mode

| Command | Description |
| ---- | --- |
| `Einherjer --filter-mode -nSSH <NMAP_RESULTS_LOCATION>` | The setting reads an separate NMAP ssh script output and filters it to generate a CSV file.. |
| `Einherjer --filter-mode -nSMB <NMAP_RESULTS_LOCATION>` | The setting reads an separate NMAP smb script output and filters it to generate a CSV file.. |
| `Einherjer --filter-mode -sL <SCREENSHOT_LOCATION>` | The setting draws a black frame around all screenshots in the supplied folder. |
| `Einherjer` | Lorem ipsum. |
| `Einherjer` | Lorem ipsum. |

# Scanning Mode

| Command | Description |
| ---- | --- |
| `Einherjer --scanning-mode -sSs -iL targets.txt` | This setting is used to check all web pages and then generate screenshots. |
| `Einherjer --scanning-mode -sSh -iL targets.txt` | The setting specifies that only HTTP headers are checked. |
| `Einherjer --scanning-mode -sSSL -iL targets.txt` | TLS / SSL ciphers are checked with this setting. |
| `Einherjer --scanning-mode -sSSH -iL targets.txt` | The setting specifies that SSH services are checked for vulnerabilities. |
| `Einherjer --scanning-mode -sSSH -aNx nmap_out.xml` | This setting specifies that all SSH services are to be checked for vulnerabilities and a target list is to be generated using an nmap output. |
| `Einherjer --scanning-mode -sSc -sHn -sSh -sSSL -sShm -sSs -sCORS -sSSF -iL targets.txt` | Used to illustrate that several scan options can be used in parallel. |
| `Einherjer --scanning-mode -sALL -il targets.txt` | This activates and checks all available scan options. |
| `Einherjer` | Lorem ipsum. |
| `Einherjer` | Lorem ipsum. |
| `Einherjer` | Lorem ipsum. |
| `Einherjer` | Lorem ipsum. |
| `Einherjer` | Lorem ipsum. |