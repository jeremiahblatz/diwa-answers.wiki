The structure of this list follows the testing framework in [@tprynn's web methodology](https://github.com/tprynn/web-methodology/wiki)

# Configuration 

* No TLS
* Cookies missing flags (HTTPOnly, SameSite)
* No CSP

# Design

* Information leakage 
    * Username and email address revealed in profile pages, sequential IDs are brute-forcable
    * Verbose error messages reveal directory structure when trying to use path traversal to download files such as /etc/shadow

# Authentication

* No password policy
* Account enumeration in registration page
    * Existing user (e.g. admin) and wrong invitation code -> username is already in use error
    * Non-existent username and wrong invitation code -> incorrect invitation code error
* Session fixation - sessions are reused between logins

# Authorization 

* No rate limiting on registration + short invitation code = invitation code brute-forcable
