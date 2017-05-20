## About

`mumukit-login` allows you to easily change your login provider in a Mumuki Platform application. The following how-to applies to any application using this gem. 

### Setting the provider

The `MUMUKI_LOGIN_PROVIDER` _environment variable_ can take any of the following values:

* `developer`
* `auth0`
* `saml`

#### 5.1 Developer

The developer mode does not need any extra configuration

#### 5.2 Auth0

Just configure the `MUMUKI_AUTH0_CLIENT_ID`, `MUMUKI_AUTH0_CLIENT_SECRET` and `MUMUKI_AUTH0_DOMAIN` _environment variables_ with the values provided by [auth0](https://auth0.com/).

#### 5.3 SAML

First, configure the `MUMUKI_SAML_IDP_SSO_TARGET_URL` _environment variable_ with the "_single sign on URL_" provided by your _SAML IdP_.

Then copy in the root of this project, the _public key certificate_ (also provided by your _SAML IdP_) and save it as `saml.crt`. Check its _permitions_ so _rails_ can read it.

Last, you have to ask your _SAML IdP_ to federate your _SP_. Start _rails_ and send the _XML_ available at `{YOUR_DOMAIN}/auth/saml/metadata` to your _SAML IdP_.
