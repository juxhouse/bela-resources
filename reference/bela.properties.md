# Configure BELA

When you first run the BELA container, it will create this file in the `config` folder:

```bash
   $HOST_DIRECTORY/config/bela.properties
```

Edit that file to configure user access to BELA. You have 2 options:

## Anonymous Access (Option 1)

If you are just trying out BELA on your local machine or inside your company's VPN, you only need this line in the `bela.properties` file:
```
anonymous=true
```
Anyone will be able to access BELA as an admin without needing to log in. That's the simplest configuration.


## Restricted Access (Option 2)

```properties
# The email of the owner of the BELA installation within your organization.
owner.email=person@your-company.com

# Set this password when configuring BELA for the first time or
# when the owner is locked out for any reason (lost password, SSO provider is down, etc).
# Remember to comment out this line afterwards.
owner.recovery.password={your-password}
```

Restart the container and access the BELA app using the password above.

All the following settings are done in the BELA UI.


## Settings

In the `BELA > Settings` page you can configure the following:

- Enable email+password logins, if you want.
- Configure Single Sign-On

#### Single Sign-On

Examples for some popular providers:
- [Google](/reference/SSO-Google.md)
- [Microsoft Entra ID](/reference/SSO-Microsoft-Entra-ID.md)
- [Okta](/reference/SSO-Okta.md)


## Collaborators

In the `BELA > Collabrators` page:

List the emails of 
List the users.

## Single Sign-On (SSO) (Optional)

You can activate SSO in BELA using OAuth2 OpenID (not SAML).

1. Register BELA as an application with your SSO provider. Use this as the redirect URI:
```
https://{your-bela-host}/callback
```




## User+Password Authentication (Optional)

If you do not want to use SSO, you can enable this line in the template above:
```
auth.passwords=true
```
Anyone will be able to log in using the `owner.email` set above until the password for that email is reset the first time.


# URL for OpenAI's chat completion API endpoint.
openai.api.url=https://api.openai.com/v1/chat/completions
# API token for authenticating with OpenAI.
openai.api.token=openai-api-token

