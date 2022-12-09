
## Code Review Checklist

+ [ ] Secrets are not added to the repository.
+ [ ] Authentication is applied correctly?
+ [ ] Authorization is applied correctly?
+ [ ] Existing data connection security practices are maintained (i.e. database paramterization or API Oauth).
+ [ ] New data connection security is analyzed and secured (i.e. paramterization, authentication, authorization).
+ [ ] Team logging standards are followed. (i.e. [Example guidelines](/techservicesillinois/SecDev-Tools/wiki/Logging-Guidelines).
+ [ ] [CHANGELOG file][1] has been updated.
+ [ ] Tests are passing and have been updated for new and changed functionality.

[1]: https://keepachangelog.com/en/1.0.0/



## Setup for Ongoing Code Review

Set expectations:

+ All team members will participate in on-going peer review of all new code. 

Setup:

+ Configure git pre-commit hooks to help deter checking secrets into public repositories.
+ Configure and maintain master branch protections that prevent un-reviewed commits.
+ Configure the source control system to require each pull request to be reviewed by two senior team members who have completed SANS secure development training within that past year.