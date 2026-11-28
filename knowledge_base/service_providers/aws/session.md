# What is a Session

An AWS console session is the period of authenticated, browser-based interaction when a user is signed in to the AWS Management Console.

## Key Characteristics

- Behavioral Sequence: It is not a single click or static action record; rather, it is a continuous chain of browser actions that can trigger dozens or hundreds of backend API calls (recorded in AWS CloudTrail).
- Trust Boundary: Security teams treat an active console session as a distinct trust boundary. Actions performed inside the console can create, change, or delete cloud resources.
- Multi-Session Support: You can sign into up to five different AWS accounts or roles simultaneously within a single browser using AWS multi-session features.


## Session Duration and Control

- Default Duration: Standard console login sessions typically last up to 12 hours (though configurable depending on IAM policies, federation, or IAM Identity Center settings, which allow spans from 15 minutes up to 90 days).
- Expiration / Revocation: A session ends when the token expires, the user manually logs out, or an administrator explicitly revokes the session.
