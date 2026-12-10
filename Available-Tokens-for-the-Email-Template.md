# Available Tokens for the Email Template

The provider replaces these tokens before sending the verification email. Tokens are case-sensitive and must be entered exactly as shown.

| Token | Replacement |
| --- | --- |
| `{CODE}` | The verification code sent to the user. |
| `{LOGO_URL}` | The URL of the portal or site icon used by the provider. |
| `{PORTALNAME}` | The current portal name. |
| `{PORTALALIAS}` | The default alias for the current portal. |

## Template location

The default template is installed at:

```text
/DesktopModules/UpendoDnnSimpleAuthProvider/Templates/EmailTemplate.html
```

The portal setting that identifies the active template is:

```text
UpendoSimpleDnnAuth.ConfirmEmail
```

## Editing recommendations

- Keep `{CODE}` prominent and easy to copy.
- Explain that the user should enter the code on the login page that requested it.
- Keep the message readable on mobile devices and in common email clients.
- Keep links and image URLs valid for the deployed portal.
- Replace the sample footer content before production use.
- Test the rendered email after every template change.

The provider supports `{PORTALNAME}` in replacement processing. Use the uppercase token shown above rather than changing its capitalization.
