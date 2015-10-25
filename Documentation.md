See https://letsencrypt.readthedocs.org for up-to-date documentation.

## Notes on Security

Threat Model: Attackers can have user level access to the filesystem (perhaps from an unpatched vulnerability in the existing web server).  However, the attacker should not be able to receive a certificate if they do not have authoritative "root" access to the web server.

The security and safety of this code is extremely important.  The program runs with root privileges and its goal is to display authoritative ownership of the service.  As with securing any program, all inputs must be carefully scrutinized.  The Let's Encrypt client attempts to guarantee all inputs are "trusted". Most of the inputs to Let's Encrypt are sensitive and many are [executed](http://olsner.se/2008/01/21/an-excursion-in-mod_rewrite/) in [one](http://httpd.apache.org/security/vulnerabilities_22.html) way or [another](http://en.wikipedia.org/wiki/Server_Side_Includes).  Therefore all inputs must be checked for root privilege in order to avoid [privilege escalation attacks](https://en.wikipedia.org/wiki/Privilege_escalation).  

`le_util.py` contains several helper functions to ensure a safe execution environment.  These functions are also designed to avoid [TOCTOU attacks](http://www.hpenterprisesecurity.com/vulncat/en/vulncat/cpp/file_access_race_condition.html).

The project's goal is to minimally raise the attack surface of Let's Encrypt webservers.  The code aims avoid the  introduction of any new vulnerabilities to an existing webserver.  If you find any vulnerabilities given this threat model, please raise a Github issue about it.