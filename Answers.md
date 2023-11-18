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
* Passwords stored as MD5 hashes - exploit SQLi or LFI to view

# Authorization 

* Horizontal authorization
    * Can edit other users' posts - browse to /?page=editpost&id=XXXX where XXXX is the id of another user's post

* Vertical authorization
    * "Admin only Thread" visible to non-admins - browse to /?page=thread&id=2 as non-admin
    * Non-admins can post on admin only thread
    * Can edit other users' profiles/passwords - browse to /?page=editprofile&id=XXXX where XXXX is the id of another user. (These pages are only linked for the admin user.)
    * Can change your user to an administrator - add "&is_admin=1" to POST request when saving your user profile.
    * Authentication bypass in all of downloads section - unauthenticated users can delete and approve downloads

* Business Logic Bypasses
    * Limit on the maximum size of uploaded files is sent with the request, and can be changed. 
    * Can send email to arbitrary addresses - in /?page=contact POST you can change the recipients parameter

* Rate Limiting
    * No rate limiting on registration + short invitation code = invitation code brute-forcable

# Frontend Attacks

* XSS
    * Stored XSS in thread title when creating a thread
    * Stored XSS in comment bodies - filter only blocks `<script>`, instead e.g. use `<iframe src="" onload=alert(document.cookie)></iframe>`
    * Stored XSS via profile parameters (email, country)
    * Stored XSS via uploaded file description
    * Reflected XSS in page parameter - `/?page="><i>Hi, there!</i><q b="`
    * Reflected XSS in contact page - email parameter
    * Reflected XSS in register page - email & username parameters

* No CSRF protection - every function vulnerable 

# Input Handling

* Injection
    * SQLi in ID parameter of profile page - /?page=profile&id=2-1
    * SQLi in login page - log in a user `' or 1=1--`
    * SQLi in ID parameter of edit post page - ?page=thread&id=3-1

* File handling
    * Local file inclusion in download - /download.php?file=/../../../../etc/passwd
    * Local file inclusion in documentation - /?page=documentation&path=../../../../../
