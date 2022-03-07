# About Single Sign On

Clients who maintain their own customer login system may conduct [Single Sign On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) through the VirTrial virtual care management system. SSO makes VirTrial seamless to users and enables control over access to consultations.

VirTrial uses [JSON Web Token (JWT)](https://en.wikipedia.org/wiki/JSON_Web_Token) to ensure that users may log in to the system securely. The JWT is easy to use and should fit into most systems with minimal work.

The SSO process with JWT uses asymmetrical authentication.

# Requirements for SSO

VirTrial must have an account set up for a specific user before that user may implement SSO. Usually, this account can be set up, for a patient or staff (clinician or admin), via the VirTrial API. See the API area pages for [patients](Patients) and [hospital staff](Hospitals-and-Staff) pages for details.

To set up SSO for a user's site, VirTrial requires the public half of a [2018 RSA key pair](Creating-A-Key-Pair-For-SSO) and the issuer name the site uses in its JWT data. Instructions for both of these will be provided when VirTrial receives an SSO request.

The key pair ensures that a login request comes from a known server by signing it cryptographically. The issuer name matches a site's login request to its public key, which VirTrial has on file. These measures prevent an attacker from tampering with JWT data.

# JWT Libraries

For most purposes, clients should use a JWT library in the programming language their site uses. While it is possible to build the token manually, there is more chance for coding errors to happen. A list of JWT libraries can be found at [JWT.io](https://jwt.io/#libraries-io). To ensure that the library can generate the required data, it must support RS256 encryption as well as signing.

# JWT Validation

VirTrial validates the following fields in JWT:

* **jti** (string): A unique identifier for the JWT.  Should be in GUID format if [Secured Session Option](SSO-Secured-Session-Option-and-Language-Parameters) is included.
* **email** (string): The e-mail address for the user. This is used to identify the account in the VirTrial system.
* **role** (string): The role of the user to be logged on. Currently, "study_participant", "site_staff", "study_monitor" are supported.
* **iss** (string): The issuer. This should be the issuer name that you verified with VirTrial support when setting up SSO.
* **aud** (string): The audience for this token. It should always be "virtrial".
* **exp** (integer): A timestamp ([UNIX time](https://en.wikipedia.org/wiki/Unix_time)) indicating a time after which the token should be considered invalid. VirTrial recommends that it be the current time plus 5-15 minutes. Longer expiration periods can be used in the sandbox for troubleshooting.

## Important Validation Note

VirTrial does not check the referrer header or do any source restriction on SSO calls. A token is verified by its cryptographic signature. As such, the private key a user employs to log into the system must be protected at all times. If this key is compromised, an attacker can impersonate users on a client site.

# Using the JWT Token String

The JWT library, from the data provided by the client, generates a string of characters called a token string. This signed token allows a user to log directly into the system.

This token is combined with a client's web site address to create the login URL that the user will access. The formats are:

* Study Participant access: `https://DOMAIN/study_participant.access?jwt=TOKEN[&page=selfscheduling&searchtext=PROVIDER_NAME&op=SECURED_SESSION_OPTION&language=[en|en-GB|es|es-MX]]`
* Site Staff access: `https://DOMAIN/site_staff.access?jwt=TOKEN`
* Study Monitor access: `https://DOMAIN/study_monitor.access?jwt=TOKEN`

In the above URLs, "DOMAIN" is the domain for the client site and TOKEN is the JWT token created for the user. Redirect the user to this login URL or provide a clickable link, and the user will be taken to their homepage in the VirTrial system.  The Patient access URL may contain optional parameters for target page and search text as part of redirect.