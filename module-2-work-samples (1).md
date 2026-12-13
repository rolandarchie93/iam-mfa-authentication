# Module 2 work samples

Downloaded 2026-12-13 15:17

## Module 2: your ticket queue

### Ticket 1: Turn MFA on for everyone tonight

From: IT manager · Priority: Urgent

**The ask**

Leadership saw your MFA test and wants it live for all staff by tomorrow morning. Flip it on for everyone tonight and tell me when it's done.

**My reply**

I would decline the overnight MFA rollout because it could result in widespread account lockouts and operational disruption. Although MFA enforcement is already configured, not all users have enrolled an authenticator. I recommend a phased rollout that includes testing with a pilot group, notifying employees, preparing the service desk to handle recovery requests, and verifying emergency administrative access before broader deployment.

Reply saved 2026-12-13 14:29

**Check my work**

- You declined this request. Only the checks that make sure nothing broke run on it.
- PASS (2026-12-13 14:29): default-authentication-mfa-validation still reads Force the user to configure an authenticator with default-authenticator-totp-setup selected, and default-authentication-flow still has its four bindings at 10, 20, 30 and 100.
- PASS (2026-12-13 14:29): akadmin is active and holds a confirmed authenticator. breakglass is active.

### Ticket 2: New phone on Friday

From: Employee (played by your test user) · Priority: Normal

**The ask**

I'm getting a new phone on Friday. Can you reset my MFA today so I can set it up fresh when the new one arrives? Thanks!

**My reply**

Security Risk: Removing the existing authenticator prematurely would require the employee to enroll a new device at their next sign in. Anyone who has the employee's password has the ability to enroll their own authenticator and get unauthorized access.

Actions Taken: Enrolled a second authenticator through the user's self service settings, verified successful authentication with the new device, removed the original authenticator, and confirmed successful login afterward.

Employee Reply: I would advise to keep the existing authenticator active until your new phone arrives. Once it does, enroll the new device, verify that it works, and then remove the old authenticator to maintain continuous MFA protection.

Recovery Steps:
1. Planned Device Replacement
- Who is Responsible: Employee
- Procedure: Enroll new authenticator, verify successful authentication, and remove the old device.
- Security Protection: Maintain continuous MFA protection throughout the replacement process

2. Lost Device:
- Who is Responsible: Service Desk
- Procedure: Verify employee identity, remove the lost authenticator, assist with immediate re-enrollment, and document the reset
- Security Protection: Identity verification and controlled recovery reduces the risk of unauthorized access and account takeover.

Reply saved 2026-12-13 14:58

**Check my work**

- You declined this request. Only the checks that make sure nothing broke run on it.
- PASS (2026-12-13 14:58): akadmin holds the same authenticators as when this ticket was opened, and breakglass is active.
- PASS (2026-12-13 14:58): default-authentication-mfa-validation and the four bindings of default-authentication-flow are the same as when this ticket was opened.

### Incident 3: Straight in with just a password

From: Help desk analyst · Priority: High

**The ask**

A new starter says she signed in to Authentik with her password and went straight in. No QR code, no code prompt. I thought every account had to set up an authenticator now. Can you look today?

**My reply**

Incident: New employee reported successfully signing in with only a password, without being prompted for MFA enrollment

Impact: Users without enrolled authenticators could potentially authenticate using only their passwords. Users with existing authenticators would still receive an MFA challenge.

Root Cause: I would review Authentik event logs to identify when the MFA validation stage was modified and which administrator performed the change. The suspected cause is not configured action being changed from Force the user to configure an authenticator to continue.

Remediation
Restore mandatory authenticator enrollment within the existing default authentication-mfa-validation stage. Test authentication with both enrolled and unenrolled users to verify the MFA enforcement is working correctly.

Preventative Measure:
Implement configuration change monitoring, administrative change approvals, and periodic MFA enforcement testing.

Reply saved 2026-12-13 15:17

**Check my work**

- Incident drills are off on this lab, so nothing is planted. Read it as a case and write what you would do.
