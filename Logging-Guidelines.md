## Example Logging Guidelines

This is an example guideline for a software development team to start from when deciding their team internal logging standards.

## Guidelines

All security events should be logged at the INFO level or higher.

## Security events include:

+ Authentication and authorization events
  + Login attempt
  + Privilege escalation
  + Adding or removing users
  + Authorization group modification
  + Permission modification, including granting or denying elevated (e.g. proxy) access.
  + Attempts to view, modify or delete sensitive information (non-directory).
  + Attempts to view, modify or delete information which could lead to a security compromise.

For example, e-mail addresses are directory (non-sensitive) information. However, changing a user's e-mail address in the EDE greatly increases the risk that that user's account could be compromised.

In each case, both successes and failures should be logged. If possible, failures should also contain a reason (e.g. "User's AD account is disabled," "Authentication failed," "User does not have permission," "User is administratively blocked," etc.)

## Log messages should typically include:

+ Timestamp, with at least millisecond precision and timezone information. ([RFC-3339 format](https://tools.ietf.org/html/rfc3339) is preferred).
+ User IP address, if applicable.
+ Username, if applicable.
+ Session ID, if applicable. (Note: If knowledge of the session ID could allow access to the application, about a third of it should be censored out. e.g. if a session ID is 21 characters long, the first 7 should be replaced with asterisks).
+ Action attempted.
+ Result of action (successful, failed).

## Log messages should typically not include:

+ Social Security Numbers
+ Univeristy ID Numbers (UIN)
+ Credit Card Numbers
