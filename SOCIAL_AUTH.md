# Mobile Social Authentication

## Business Overview

The mobile app can register or log in users with Google and Facebook without using browser redirects from the API. The mobile app obtains the provider token through the official SDK first, then sends that token to the backend. The backend verifies the provider token and issues the normal EShop JWT/refresh token pair.

The backend never trusts client-sent email, name, or avatar fields for social login. Email, display name, and provider user id are taken only from the verified provider response.

## Mobile Flow

1. Mobile app signs in with the Google or Facebook SDK.
2. Google returns an ID token. Facebook returns an access token.
3. Mobile app calls `POST /api/mobile/auth/social-login`.
4. Backend verifies the token with Google or Facebook.
5. Backend uses provider + provider user id as the identity key.
6. Existing provider link logs in the user.
7. New verified provider account creates an Identity user, `Users` profile, referral code/referral record, and provider link.
8. Backend returns the project JWT response shape plus social metadata.

## Configuration

Local placeholders live in `EShop.Api/appsettings.Development.json`:

```json
{
  "Authentication": {
    "Google": {
      "Enabled": false,
      "ClientId": "",
      "AllowedAudiences": []
    },
    "Facebook": {
      "Enabled": false,
      "AppId": "",
      "AppSecret": ""
    }
  }
}
```

Production values must come from environment variables or a secret manager. Do not commit Facebook app secrets.

## Google Requirements

- Configure a Google OAuth client for the mobile app.
- Send the Google ID token to the backend as `idToken`.
- Backend validates issuer, expiry, and audience against `ClientId` plus `AllowedAudiences`.

## Facebook Requirements

- Configure Facebook App ID and App Secret.
- Mobile app sends the Facebook access token as `accessToken`.
- Backend validates the token with Facebook `debug_token`, verifies app id, then fetches the profile.

## Data Model

The project uses ASP.NET Core Identity, and `AspNetUserLogins` already exists. Social links use:

- `UserManager.FindByLoginAsync`
- `UserManager.AddLoginAsync`
- `UserManager.RemoveLoginAsync`

No provider access tokens are stored.

## Rules

- Supported providers: `Google`, `Facebook`.
- New social registration requires provider email.
- Duplicate email without an existing provider link is blocked with `SOCIAL_EMAIL_ALREADY_EXISTS`.
- Account linking is allowed only for the authenticated user.
- Unlinking is blocked when it would remove the only login method.
- Referral code behavior uses the existing `IReferralService` registration path.

## Limitations

Live end-to-end validation requires real Google/Facebook app credentials and real mobile SDK tokens. Automated tests can use mocked provider validators or fake HTTP provider responses.
