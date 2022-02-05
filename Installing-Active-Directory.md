### Setting up Azure Active Directory

This application normally uses SilverStripe's default authentication system (username and password). It can optionally be configured to support Azure's Active Directory service or any provider that supports OAuth2. 

Integrating SDLT with Active Directory does not take the traditional SAML + LDAP approach that older Active Directory integrations used. As of 2016, Microsoft's Azure cloud provider allows for managed Active Directory instances and connecting via OAuth2. This enables SilverStripe to authenticate users in the same way that Google, Facebook, and thousands of other identity providers handle online authentications against their service.

Azure supports OAuth2, so we install and configure two open-source modules to authenticate.

composer.json
```json
        ...
        "bigfork/silverstripe-oauth-login": "^2",
        "thenetworg/oauth2-azure": "^1.4.2"
```

Create a new file in app/_config/auth.yml with the following values:
```yml
---
Name: azure_auth
---
SilverStripe\Core\Injector\Injector:
  Bigfork\SilverStripeOAuth\Client\Factory\ProviderFactory:
    properties:
      providers:
        'ActiveDirectory': '%$AzureProvider'
  AzureProvider:
    class: 'TheNetworg\OAuth2\Client\Provider\Azure'
    constructor:
      Options:
        # Taken from the "Application ID" ; Azure AD => App Registrations => {App}
        clientId: '`AZURE_CLIENT_ID`'
        # Create from Azure AD => App registrations => {App} => Settings => Keys
        clientSecret: '`AZURE_CLIENT_SECRET`'
        # From Azure AD => Properties => Directory ID
        tenant: '`AZURE_TENANT_ID`'
        # Add in Azure AD => App registrations => {App} => Reply URLs
        redirectUri: '`AZURE_OAUTH_CALLBACK`'
Bigfork\SilverStripeOAuth\Client\Authenticator\Authenticator:
  providers:
    'ActiveDirectory':
      name: 'Your organisation name'
      scopes: ['offline_access User.Read']
---
Name: oauth_properties
---
Bigfork\SilverStripeOAuth\Client\Mapper\GenericMemberMapper:
  mapping:
    'ActiveDirectory':
      'Email': 'upn'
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

You need to add some values to your .env (or SetEnv) to configure the modules. Follow these instructions to obtain these values from Azure active directory: [https://www.symbiote.com.au/blog/azure-active-directory-and-silverstripe/](https://web.archive.org/web/20190309113139/https://www.symbiote.com.au/blog/azure-active-directory-and-silverstripe/). `.env` is fine for development environments, but production environments should store these in environment variables.

```
# Taken from the "Application ID" ; Azure AD => App Registrations => {App}
AZURE_CLIENT_ID="..."

# Create from Azure AD => App registrations => {App} => Settings => Keys
AZURE_CLIENT_SECRET="..."

# From Azure AD => Properties => Directory ID
AZURE_TENANT_ID="..."

# Add in Azure AD => App registrations => {App} => Reply URLs
# this is the endpoint provided by the oauth-login module
AZURE_OAUTH_CALLBACK="https://yourhostname.localhost/oauth/callback/"

``` 

When users authenticate to SDLT through Active Directory, the default authenticator may be disabled by default. In case of a lockout, or if you have support staff who need to access the admin area, the default authenticator needs to be reactivated to allow non-AD users to log in. This can be done by adding the following logic to your `app/_config.php` file

```php
if (isset($_GET['showloginform'])) {
    Cookie::set('showloginform', (bool)$_GET['showloginform'], 1, 0);
}

if (Cookie::get('showloginform') || isset($_GET['SecurityID'])) {
    Config::modify()->merge(Authenticator::class, 'authenticators', [MemberAuthenticator::class]);

    Config::modify()->merge(Injector::class, Security::class, [
        'properties' => [
            'Authenticators' => [
                'default' => '%$' . MemberAuthenticator::class,
            ]
        ]
    ]);
}
```

Next, the language on your "Sign in with ..." button can be overridden in the lang/en.yml file:
```yml
en:
  Bigfork\SilverStripeOAuth\Client\Authenticator\Authenticator:
    TITLE: 'Log in with YOUR ORGANISATION'
```

Finally, you will need to create `themes/sdlt/templates/forms/FormAction_OAuth_ActiveDirectory.ss` to customise your login button. An example is provided below
```html
<!-- themes/mysite/templates/forms/FormAction_OAuth_ActiveDirectory.ss -->
<button type="submit" name="{$Name}" id="{$ID}" class="sdlt-login">
    Connect with Active Directory
</button>
```


#### Adding new administrators with Active Directory

Once configured to use Active Directory, all users who are intended to use this system must first log into SilverStripe via AD so that SilverStripe can automatically create an account for them. On their first successful login, a Member account containing their first name, surname, email address, and unique Member Identifier will be created in the Security section of the admin area. This account *will not*, and *must not*, have any privileges until an existing Administrator adds them to the appropriate group. Attempts to create the accounts beforehand will result in an error. Once a group is assigned, these users will be able to log in with their Active Directory accounts.
