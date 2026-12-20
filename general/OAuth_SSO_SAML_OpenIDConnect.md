# OAuth 2.0

5 min youtube video - ByteByteGo [link](https://www.youtube.com/watch?v=ZV5yTm4pT8g)

![alt text](OAuth2_bytebytego.png)

* `Initiating the Request & Scope:` The flow starts when you tell the printing service ("Pre Magic" / "Print Magic") to get photos from your photo app ("Snap Store"). The client sends its client ID and requested scope (access level) to Snap Store's authorization server [02:22].

* `Authentication & Consent:` As the resource owner, you log in directly with Snap Store and approve giving the printing service access to your photos [02:30].

* `Authorization Code Issued:` After you grant consent, the authorization server returns an authorization code to the client [02:48].

* `Exchanging Credentials for an Access Token:` The client sends the authorization code, its client ID, and its client secret—a private secret shared only between the client and the authorization server—back to the authorization server [02:48].

* `Fetching the Protected Photos:` Once the authorization server validates those details, it issues an access token, which the client uses to retrieve your photos from Snap Store's resource server [03:07].

# SSO

* `Core Concept:` SSO is an **authentication scheme** built on Federated identity, letting users access multiple apps with one set of credentials [00:10], [00:35].

![alt text](SSO_SAML_Flow.png)

* `SAML vs. OpenID Connect:`
    * `SAML:` An XML-based open standard commonly used in enterprise environments [00:44]. XML is encrypted.
    * `OpenID Connect:` Uses JWT and is common in consumer and modern web apps such as signing in with Google [01:03], [01:10].
    
* `SAML Login Flow:` 
    * When accessing a service provider like Gmail, the server detects a work domain and returns a SAML authentication request via the browser to the identity provider (such as Okta, Auth0, or OneLogin) [01:29], [01:54]. Authentication request means atypically a login scree to provide user creds. 
    * After login, the identity provider issues a signed SAML assertion, which the browser forwards to the service provider for public-key validation and resource access [02:13], [02:38].
    * SAML has scope / user rights for the application. It will be different for each application. So app need not hhave to authenticate user again due to SSO but app will get new SAML for each app having user scope info.

* `Seamless Multi-App Access:` Visiting another SSO app like Workday repeats the redirect to the identity provider, which skips re-authentication because the user is already signed in and issues a new assertion [03:01], [03:18].

* `Choosing a Protocol:` Both are secure; enterprise platforms often support both, while new web apps integrating with Google, Facebook, or GitHub often favor OpenID Connect [04:09], [04:32].

# SSO Vs OAuth 2.0

| Aspect | SSO (Single Sign-On) | OAuth 2.0 |
| :--- | :--- | :--- |
| **Core Purpose** | **Authentication** (verifies user identity) | **Authorization** (delegates resource/API access) |
| **Core Purpose** | Federated Identity Provider / Authentication mechanism | Authorization Protocol |
| **Main Goal** | Log in once to access multiple apps | Grant third-party apps limited access without sharing passwords |
| **What It Is** | Architectural pattern / UX flow | Open authorization framework / standard |
| **Key Protocols / Specs** | SAML, OpenID Connect (OIDC), Kerberos | OAuth 2.0 RFC 6749 (often paired with OIDC for login) |
| **Primary Artifact** | Session cookie, SAML Assertion (XML), or ID Token (JWT) | AuthCode, Access Token (opaque or JWT) & Refresh Token |
| **Key Roles** | User, Service Provider (SP), Identity Provider (IdP) | Resource Owner, Client, Authorization Server, Resource Server |
| **Typical Use Case** | Corporate portals (Okta/Entra ID -> Gmail, Slack, Workday) | API integrations ("Allow App X to read your Google Drive") |
| **Relationship** | Can use OIDC (built on OAuth 2.0) under the hood | Not an authentication protocol by itself |

# Azure AD (EntraAD) Auth for React App

6 Min video - Secure React App using Microsoft Entra ID | Token based authentication | MSAL [Link](https://www.youtube.com/watch?v=cMxQMGRXFQM)

* `Step 1 - Auth Library (MSAL)`: Fastest and Safest way to connect your Javascript app to Microsoft identity platform. Microsoft Authentication Library. Install as dependency. Battle tested / gold standard for Entra AD integration.  

`Note`: Zero Password Exposure - Users authenticate directly on Microsoft Entra ID; the React app never handles raw passwords. MSAL handles MFA support too.

* `Step 2 - Configurations in Azure Cloud`:  One time, 4 step process.
    * Register the app in Microsoft Entra ID, 
    * set the redirect URI (such as localhost:3000 in dev), 
    * copy 
        * Client ID: Unique ID to identifies your specific app, 
        * Tanent ID: Unique ID to identifies your organization
    * assign basic permissions

* `Step 3 - Connect React to AD`: Actual coding.
    * Install libraries: @azure/msal-browser, @azure/msal-react
    * Configure MSAL: Create authConfig.js and put in Client ID and Tanent ID.
    * Wrap the app in Init provider MsalProvider
    * UseMsal hook to add Login/Logout buttons.

* `Step 4 - Login`: 
    * Its OAuth 2.0 flow with PKCE. (Redirect->Authenticate->Get Auth Code->Generate Access token) 
    * PKCE = Proof Key for Code Exchange. 
    * Security extension for the OAuth 2.0 
    * Prevents attackers from intercepting and using stolen authorization codes for access tokens.

* `Token Types`:
    * `ID Token`: Carries user identity details (name, email) [04:43].
    * `Access Token`: Grants authorized access to protected APIs like Microsoft Graph or custom backends [04:49], [05:31].
    * `Refresh Token`: Renews expired access tokens silently without re-login [04:54].

# OAuth 2.1

* How mcp server authorise tool_call - 
* [mcp-authorization-notes](../mcp/mcp-authorization-notes.md)