### Setting up Okta

This application normally uses SilverStripe's default authentication system (username and password). It can optionally be configured to support Okta's service. 

Integrating SDLT with Okta does not require the traditional SAML approach that older Okta integrations use. It also supports OAuth2, so we install and configure two open-source modules to authenticate.

composer.json
```json
        ...
        "bigfork/silverstripe-oauth-login": "^2",
        "foxworth42/oauth2-okta": "^1.0"
```

Create a new file in app/_config/auth.yml with the following values:
```yml
---
Name: okta_auth
---
SilverStripe\Core\Injector\Injector:
  Bigfork\SilverStripeOAuth\Client\Factory\ProviderFactory:
    properties:
      providers:
        'Okta': '%$OktaProvider'
  OktaProvider:
    class: 'Foxworth42\OAuth2\Client\Provider\Okta'
    constructor:
      Options:
        clientId: '`OKTA_CLIENT_ID`'
        clientSecret: '`OKTA_CLIENT_SECRET`'
        redirectUri: '`OKTA_OAUTH_CALLBACK`'
        issuer: '`OKTA_ISSUER`'
Bigfork\SilverStripeOAuth\Client\Authenticator\Authenticator:
  providers:
    'Okta':
      name: 'Your organisation name'
      scopes: 
        - openid
        - email
        - profile
---
Name: oauth_properties
---
Bigfork\SilverStripeOAuth\Client\Mapper\GenericMemberMapper:
  mapping:
    'Okta':
      'Email': 'email'
      'FirstName': 'given_name'
      'Surname': 'family_name'
---
Name: app-auth-reset
After:
  - '#oauthauthenticator'
---
SilverStripe\Core\Injector\Injector:
  SilverStripe\Security\Security:
    properties:
      Authenticators: null
---
Name: app-auth
After:
  - '#app-auth-reset'
---
SilverStripe\Core\Injector\Injector:
  SilverStripe\Security\Security:
    properties:
      Authenticators:
        oauth: '%$Bigfork\SilverStripeOAuth\Client\Authenticator\Authenticator'
```

#### Setting up your Okta environment
Login to your OKTA Admin dashboard. Select **Applications > Applications > Create App Integration > OIDC - OpenID Connect**. Create a unique app integration name, and ensure the "application type" is Web application.

**Under Client Credentials**
* Note your ClientID
* Client authentication should be "Client Secret"
* Copy your ClientSecret


**Under General Settings**
* Note your Okta domain. 
* Ensure your callback(s) are defined:
* Should always end with /oauth/callback
* i.e. https://local.dev/oauth/callback
* i.e. https://example.govt.nz/oauth/callback

**Under Sign On > Settings > Sign On Methods**
* Click the "configure mappings" link
* Ensure user.firstName is mapped to given_name
* Ensure user.lastName is mapped to family_name
* Ensure user.email is maped to email
* Scroll to the bottom and click "Save mappings"

Under Okta API Scopes
* No additional scopes are needed

**Under Security > API -> Authorization Servers.**
There should be a "default" server. It should start with the Okta domain noted earlier, and look something like https:/something.okta.com/oauth2/default. This is the Issuer URI to be set later.

Click the "default" link, then open the Scopes tab. Ensure openid, profile, and email scopes are set at a minimum:

* openid: this is required  for Silverstripe to connect to the API at all
* profile: so Silverstripe can get the first and last name
* email: so Silverstripe can create an account based on the email address

**Environment variables**
Create the following environment variables from the information created above:
```
OKTA_CLIENT_ID=...
OKTA_CLIENT_SECRET=...
OKTA_ISSUER=...
OKTA_OAUTH_CALLBACK=...
```

These values will be automatically loaded by Silverstripe using the YML configuration above

#### Backup authenticator and frontend customisations
See the [Active Directory page](https://github.com/NZTA/SDLT/wiki/Installing-Active-Directory) for more info

#### Adding new administrators with Okta

Once configured to use Okta, all users who are intended to use this system must first log into SilverStripe via Okta so that SilverStripe can automatically create an account for them. On their first successful login, a Member account containing their first name, surname, email address, and unique Member Identifier will be created in the Security section of the admin area. This account *will not*, and *must not*, have any privileges until an existing Administrator adds them to the appropriate group. Attempts to create the accounts beforehand will result in an error. Once a group is assigned, these users will be able to log in with their Okta accounts.
