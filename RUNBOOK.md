# Runbook: MFA Configuration and Recovery

## Purpose
Enforce TOTP-based multi-factor authentication in Authentik to strengthen authentication security.

## Implementation
1. Verify administrative and break-glass account access.
2. Configure the existing MFA validation stage to require authenticator enrollment.
3. Select the TOTP setup stage.
4. Verify MFA validation is bound at order 30 in the authentication flow.
5. Test MFA enrollment and authentication with a standard user account.

## Validation
- Confirm users are prompted to enroll an authenticator.
- Verify MFA is required after password entry.
- Confirm successful authentication using a valid TOTP code.
- Verify enrolled devices through the administrative console.

## Account Recovery
If a user loses their authentication device:

1. Verify the user's identity.
2. Navigate to Directory > Users > Credentials / Tokens > MFA Authenticators.
3. Remove the affected authentication device.
4. Have the user re-enroll during their next sign-in.
5. Document the recovery action.

## Production Considerations
- Maintain emergency administrative access.
- Monitor failed authentication attempts.
- Regularly audit enrolled MFA devices.
- Use HTTPS and consider phishing-resistant MFA.

## Lab Environment
Completed as part of the All Things Identity hands-on IAM labs using Authentik.
