# Upendo Simple Authentication Provider

The Upendo Simple Authentication Provider allows website users to sign in with a verification code sent to the email address associated with their account. Users enter their username, request a code, and enter that code on the login page.

This wiki is written for site administrators and end-users. It describes the current provider workflow, portal configuration, email requirements, troubleshooting, and supported email-template tokens.

## Supported package lines

Use the package that matches the installed site platform:

- **9.x package:** version 9.13.0 or later in the 9.x series.
- **10.x package:** version 10.2.0 or later in the 10.x series.

Do not install a package from one major version line into the other. Always back up the website and database before installation or upgrade.

## Administrator setup

### Install the provider

1. Sign in to the administration interface as a host user or superuser.
2. Open the **Extensions** page.
3. Choose **Install Extension** or the equivalent upload action.
4. Upload the package that matches the installed platform version.
5. Review the package information and complete the installation.
6. Confirm that the installation finishes without an error.

The optional symbols package is for troubleshooting and development. It is not required for normal operation.

### Enable the provider for a portal

Provider enablement is portal-scoped. To enable it:

1. Open the authentication-provider or authentication-settings area.
2. Locate **Upendo Simple Auth**.
3. Open its settings for the intended portal.
4. Enable the provider and save the settings.
5. Open the portal login page and confirm that the provider is available as the active authentication method.

Changing the setting for one portal does not intentionally change the setting for another portal in the same installation.

### Prepare email delivery

The provider sends verification messages through the platform mail service. Before enabling the provider for users:

1. Confirm the portal's site email address.
2. Confirm the host SMTP settings.
3. Send a normal test message if the platform provides that option.
4. Check the recipient inbox and junk or spam folders.
5. Confirm that the sender address is allowed by the site's mail provider.

Verification-code delivery outcomes are recorded in the platform event log. Use those entries together with the mail and SMTP logs when investigating delivery problems.

## End-user workflow

1. Open the website login page.
2. Enter a username, or an accepted email address when the portal is configured to use email addresses as usernames.
3. Select **Send Code**.
4. Check the email inbox and junk or spam folders.
5. Enter the newest code in the **Verification Code** field.
6. Select **Login**, or press Enter while the login form is focused.

The form shows a countdown when another request must wait. The countdown may appear in seconds or in an hours/minutes/seconds format. Users should keep the original login page open while checking email and should use the newest code associated with that page.

If the submitted username cannot be used, the page may show a general message rather than identifying a specific account. This is expected behavior.

## Request intervals and code expiration

The provider assigns each requested code a 15-minute expiration time. Code requests are also subject to wait intervals. The first requests use a shorter interval, while repeated requests can require a longer wait. The login page displays the applicable countdown and tells the user when another request can be made.

These intervals apply to requesting a new code. They should not be described as a failed-login lockout policy.

## Troubleshooting

### The provider is not available

- Confirm that installation completed successfully.
- Confirm that the package matches the platform major version.
- Confirm that **Upendo Simple Auth** is enabled for the current portal.
- Confirm that the provider is selected or available in the authentication configuration.
- Reload the login page after saving portal settings.

### The Send Code action is disabled

- Enter a username or accepted email address.
- Correct any visible validation message.
- Wait for the displayed countdown to finish.
- Reload the login page if it was left open across a long period or configuration change.

### The email does not arrive

1. Confirm the account email address.
2. Check junk, spam, quarantine, and mail-routing folders.
3. Confirm the portal email address and host SMTP settings.
4. Confirm that the configured template path exists and is readable.
5. Review the platform event log for a delivery success or failure entry.
6. Ask the mail administrator to check outbound rejection or throttling.

### The code is rejected or expired

- Use the newest email message.
- Check for copying errors or extra spaces.
- Confirm that the code is being entered on the same portal login page that requested it.
- Confirm that the username matches the account that received the email.
- Request a new code after the page permits another request.

## Customize the verification email

The default template is installed at:

```text
/DesktopModules/UpendoDnnSimpleAuthProvider/Templates/EmailTemplate.html
```

The portal setting that identifies the template is:

```text
UpendoSimpleDnnAuth.ConfirmEmail
```

The supported replacement tokens are documented on the [Available Tokens for the Email Template](https://github.com/UpendoVentures/Upendo-DNN-Simple-Auth-Provider/wiki/Available-Tokens-for-the-Email-Template) page. Tokens are case-sensitive. The default template includes sample footer content, so administrators should customize and test it before production use.

## Upgrade and uninstall guidance

Before upgrading, back up the website and database, confirm the package line, back up customized email templates, and test code request, email delivery, countdown behavior, sign-in, and sign-out after installation.

Before uninstalling, confirm that an alternate sign-in method is available for administrators and users. The uninstall process removes the provider's verification-code table and its portal settings. Keep a backup before uninstalling.

## Support checklist

When requesting help, provide the platform version, provider package version, affected portal, failing workflow step, relevant timestamp, event-log message, and whether the email template is customized.

Do not include passwords, verification codes, SMTP credentials, connection strings, or private user information in a support request.

<hr />

## Sponsors

This project is maintained by [Upendo Ventures](https://upendoventures.com/What/CMS/DNN/Extensions). Please consider [sponsoring the project](https://github.com/sponsors/UpendoVentures).
