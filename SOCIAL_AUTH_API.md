# Social Auth API

Base route: `/api/mobile/auth`

All responses use `ApiResponse<T>`:

```json
{
  "isSuccess": true,
  "data": {},
  "message": "..."
}
```

## GET `/social-providers`

Returns configured public provider values.

```json
{
  "isSuccess": true,
  "data": {
    "google": {
      "enabled": true,
      "clientId": "google-client-id"
    },
    "facebook": {
      "enabled": true,
      "appId": "facebook-app-id"
    }
  },
  "message": "Social providers loaded successfully."
}
```

## POST `/social-login`

Google request:

```json
{
  "provider": "Google",
  "idToken": "GOOGLE_ID_TOKEN_FROM_OFFICIAL_SDK",
  "accessToken": null,
  "referralCode": "ABC123",
  "deviceId": "iphone-15",
  "fcmToken": "optional-fcm-token"
}
```

Facebook request:

```json
{
  "provider": "Facebook",
  "idToken": null,
  "accessToken": "FACEBOOK_ACCESS_TOKEN_FROM_OFFICIAL_SDK",
  "referralCode": "ABC123",
  "deviceId": "pixel-8",
  "fcmToken": "optional-fcm-token"
}
```

Success:

```json
{
  "isSuccess": true,
  "data": {
    "accessToken": "project-jwt",
    "refreshToken": "project-refresh-token",
    "user": {
      "id": "aspnet-user-id",
      "name": "User Name",
      "email": "user@example.com",
      "phone": null,
      "profileImage": "https://provider/image.jpg"
    },
    "isNewUser": true,
    "provider": "Google"
  },
  "message": "Logged in successfully."
}
```

## POST `/link-social-login`

Requires `Authorization: Bearer <project-jwt>`.

Body is the same provider-token request as `/social-login`. The backend verifies the provider token and links provider + provider user id to the authenticated account.

## DELETE `/social-login/{provider}`

Requires `Authorization: Bearer <project-jwt>`.

Unlinks `Google` or `Facebook`. The API rejects unlinking when the account has no password and no other linked provider.

## Backward Compatible Route

`POST /api/mobile/auth/social/google` remains available. It now delegates to the verified Google flow and accepts:

```json
{
  "idToken": "GOOGLE_ID_TOKEN_FROM_OFFICIAL_SDK"
}
```

## Error Codes

| Code | Meaning |
|---|---|
| `SOCIAL_PROVIDER_NOT_SUPPORTED` | Provider is not Google or Facebook. |
| `SOCIAL_PROVIDER_NOT_CONFIGURED` | Provider is disabled or missing configuration. |
| `SOCIAL_TOKEN_REQUIRED` | Required provider token was not sent. |
| `SOCIAL_TOKEN_INVALID` | Provider rejected the token or claims were invalid. |
| `SOCIAL_EMAIL_REQUIRED` | Provider did not return an email for new account creation. |
| `SOCIAL_EMAIL_ALREADY_EXISTS` | Email belongs to an existing account without this provider link. |
| `SOCIAL_ACCOUNT_DISABLED` | Linked account profile is inactive or deleted. |
| `SOCIAL_LOGIN_LINKED_TO_ANOTHER_USER` | Provider account is already linked elsewhere. |
| `SOCIAL_LINK_ALREADY_EXISTS` | Provider account is already linked to current user. |
| `SOCIAL_UNLINK_NOT_ALLOWED` | Unlink would remove the only login method. |
| `REFERRAL_CODE_INVALID` | Referral code is invalid or already unusable. |
| `REFERRAL_PROGRAM_DISABLED` | Referral program is disabled. |
| `REFERRAL_PROGRAM_EXPIRED` | Referral program is expired. |

## Security Notes

- Mobile must obtain tokens from official Google/Facebook SDKs.
- Backend verifies the provider token before issuing the project JWT.
- Do not send or trust client-supplied email/name for social identity.
- Do not log provider tokens.
- Do not store provider access tokens.
- Configure HTTPS in production.
- The social login and link endpoints are rate limited.

## Testing Notes

Unit and integration tests should mock `ISocialAuthProviderValidator` or fake provider HTTP responses. Live QA requires real provider credentials and real SDK-issued tokens.
