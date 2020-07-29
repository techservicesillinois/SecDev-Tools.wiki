## About

## Development Team members will:

+ Maintain a [CHANGELOG file][1] with a level of detail acceptable to members of the SecDevOps team. 
+ Annually complete cybersecurity development training covering the latest OWASP Top Ten guidelines.
+ Participate in on-going peer review of all new code. Before release, pull requests will be reviewed by two senior team members who have completed SANS secure development training.
+ Configure and maintain master branch protections that prevent un-reviewed commits.
+ Configure git pre-commit hooks to help deter checking secrets into public repositories.
+ Commit to build and maintain regression test suites for all components. Whenever a bug if found, a new regression test that confirms the bug should be created and maintained to prevent that bug from being re-introduced.
+ Prioritize bug reports produced by the automated test tools and work to either fix the bugs, or correct the automation to prevent incorrect reports.
+ Apply authentication and authorization consistently.
+ Provide modern API documentation with each release (Consider Swagger or PostMan)
+ Follow [vendor interactions guidelines](http://go.illinois.edu/vendorrisk).
+ Strive to focus each module, component, class and function on a single purpose. Simpler components are easier to test and less likely to have flaws that lead to vulnerabilities.
+ Follow the team's agreed on logging guidelines. Consider starting from these [example guidelines](/techservicesillinois/SecDev-Tools/wiki/Logging-Guidelines).
+ Maintain and use a one page secure coding checklist during code review.


+ Participate in architecture risk analysis for new features.
+ Proactively communicate privacy affecting changes.

[1]: https://keepachangelog.com/en/1.0.0/

## Operations team members will:
+ Help automate and configure test suites and code and external scan tools, ensuring members of the SecDevOps team receive feedback from changes in a timeframe acceptable to members of the SecDevOps team. (Update this line with the agreed on expectation.)
+ Enable cloud security tooling feeding into a security dashboard shared across the SecDevOps team.