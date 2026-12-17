---
type: page
title: Editor Single Sign-On (SSO)
listed: true
description: Set up SAML single sign-on so your team signs in to the editor through Google, Okta or another identity provider, and deprovision users.
index_title: Editor Single Sign-On (SSO)
hidden: false
keywords: 
tags: 
---

{% callout type="warning" title="Editor SSO vs Reader SSO" %}
This page is about editors using SSO to sign in to %product%. If you're looking for readers using SSO to sign into your private docs, see [Reader Single-Sign On (SSO)](private-docs/reader-single-sign-on.md).
{% /callout %}

With SSO, you can manage your team access to %product% projects without having to add them one by one.

%product% easily integrates with your existing Identity Provider (IdP) so you can provide your employees with single sign-on to %product% using the same credentials and login experience as your other service providers.

By using SSO, you employees can access %product% directly from the shared dashboard your IdP provides, or through our login page. This brings you far more control over access and security.

%product% supports SAML 2.0, which works with but not limited to:

- Google
- Okta
- OneLogin
- Azure
- Active Directory (ADFS)

## Process for Setting Up SSO

The process for setting up SSO is as follows:

- [Contact us](contact-us.md) to let us know that you require SSO, providing us with which IdP you are integrating with.
- We will provide you with an `sso_id` which you can use to get the ACS URL. The Entity ID and logo are as follows:
  - ACS URL: `https://auth.developerhub.io/login/callback/<sso_id>`
  - Entity ID: `https://auth.developerhub.io/sp`
  - [Logo link](https://res.cloudinary.com/developerhub/image/upload/v1561908888/1/gmoiyrndwsboeffgiz1x.svg).
- We will then require from you
  - IdP SSO URL.
  - IdP Issuer.
  - Are responses signed?
  - X.509 certificate.
- Inform us of the [SSO configuration](editor-single-sign-on--sso-.md#configuration) you require.

{% callout title="Multiple SSO integrations" %}
If you have multiple SSO integrations with %product%, we can provide you with an alternative `entity ID` to be able to have multiple integrations on the same IdP. Please [contact us](contact-us.md) for the alternative `entity ID`.
{% /callout %}

## Attributes

To save on time for your employees to enter their name on %product%, you can set **optional** attributes in your IdP setup as such:

- `firstname` and `lastname` for First Name and Last Name of a user profile.
- `name` if your user profiles have full names.
- `role` to one of `ADMIN`, `PUBLISHER`, `WRITER`, `REVIEWER`.

### Google SSO

While configuring SSO, use `EMAIL` Name ID format with `Basic Information > Primary email`.

The attributes for Google SSO must look as follows:

{% image url="https://uploads.developerhub.io/prod/02/009ra53o0sva71qv6db1t72d4ufge4p8juyv41lbum44bmhjh6ngg9vl86la74ml.jpg" /%}

### Okta SSO

While configuring SSO, use Name ID format `EmailAddress` and Application username to be `Email`.

The attributes for Okta SSO must look as follows:

{% image url="https://uploads.developerhub.io/prod/02/j4n71ww03x0600q8j59oo9618futg89s3it785mxuwz9r09fyzag2pijrlcbd5tl.jpg" /%}

## Configuration

%product% provides configuration settings for SSO connections. They are:

- SSO login enforced: Specifies if editors can only log in using SSO. By default this is disabled until SSO connection is tested.
- Default role: The default [role](collaboration.md#user-roles) for users that get created by signing into SSO.
- Add users to all projects by default: Specifies whether when a user logs in, they would have access to all the projects in the organisation, or if they would require an invitation for each project.
- Email domain: (Optional) The organisation email domain (e.g. `tesla.com`). Used when new users are logging in using SSO.

SSO settings can be viewed by organisation owners from [Organisation Settings](organisation-settings.md) → **SSO status**. SSO settings can be changed by [contacting us](contact-us.md).

## Creating Users

To create/invite users into your project, you can:

- Initiate a session from your IdP.
- Provide them with a link which you can copy from Project Settings → **Team** → **Copy SSO login URL**.
- Invite them by e-mail address from Project Settings → **Team**. They will be sent an e-mail containing the SSO Login URL.
- Ask them to log in directly from [our login screen](https://app.developerhub.io/login) if "Email domain" is configured for the SSO connection.

If someone already has a %product% account with the same email that is not part of an organisation, their first SSO login asks them to sign in the way they usually do, then to confirm joining your organisation with **Connect my account**.

## Logging in Users

To login existing users, they can:

- Initiate a session from your IdP.
- Provide them with a link which you can copy from Project Settings → **Team** → **Copy SSO login URL**.
- Login directly from [our login screen](https://app.developerhub.io/login) by using **Log in Using SSO**.

## Deprovisioning Users

When deprovisioning a user, the following will happen:

- All their projects will be removed, regardless if they are in the organisation or not.
- All their access to the organisation's projects will be revoked.
- Their user account will be deleted. If they needed to be re-activated again, the user will be a new user.

To deprovision a user:

- Open Project Settings → **Team**.
- Click on the badge next to the user, and click **Deprovision from Organisation**.
- Confirm your choice.

You can also deprovision from Organisation Settings → **Team**, which lists everyone in the organisation rather than one project's teammates.

{% callout type="warning" title="Action cannot be undone" %}
Once a user is deprovisioned, their own projects and user account are removed from our system - there's no turning back.
{% /callout %}

{% callout type="warning" title="Remove them from your identity provider first" %}
Deprovisioning does not stop someone signing in again. If they can still authenticate with your IdP, their next login is treated as a new user and an account is created for them. Where the SSO connection adds users to all projects by default, they regain access immediately. Revoke their access in your IdP, then deprovision.
{% /callout %}

If you only need to stop someone logging in, [disable them](organisation-settings.md#disabling-a-member) instead. Disabling keeps their account and history, refuses them on every login route including SSO, and can be undone.

## Debugging SSO Issues

If on SSO login you get a message, which depends on your IdP, indicating that the user is not allowed in this application, then you should ensure that the user is added to the correct group in your IdP application settings.
