## About

This is an aspirational document. A team should not expect to adopt every practice on this list overnight.

Buy-in is important. This document is meant as a starting point to discuss your development team's current and future cybersecurity practices. Please use this document as a discussion point for your team, and work to get buy-in. For that purpose, see the "Why" section below that outlines the values provided by the guidelines suggested.

## Development Team members will:

+ Maintain a [CHANGELOG file][1] with a level of detail acceptable to members of the SecDevOps team. 
+ Annually complete cybersecurity development training covering the latest [OWASP Top Ten guidelines][5].
+ Participate in on-going peer review of all new code. Before release, pull requests will be reviewed by two senior team members who have completed SANS secure development training.
  + Configure and maintain master branch protections that prevent un-reviewed commits.
+ Configure git pre-commit hooks to help deter checking secrets into public repositories.
+ Commit to build and maintain regression test suites for all components. Whenever a bug is found, a new regression test that confirms the bug should be created and maintained to prevent that bug from being re-introduced.
+ Prioritize bug reports produced by the automated test tools and work to either fix the bugs, or correct the automation to prevent incorrect reports.
+ Provide modern API documentation with each release (Consider Swagger or PostMan)
+ Follow [vendor interactions guidelines](http://go.illinois.edu/vendorrisk).
+ Strive to focus each module, component, class and function on a single purpose. Simpler components are easier to test and less likely to have flaws that lead to vulnerabilities.
+ Follow the team's agreed on logging guidelines. Consider starting from these [example guidelines](/techservicesillinois/SecDev-Tools/wiki/Logging-Guidelines).

+ Maintain and use a one page secure coding checklist during code review. [example code review checklist](/techservicesillinois/SecDev-Tools/wiki/Code-Review-Checklist).


+ Participate in architecture risk analysis for new features.
+ Proactively communicate privacy affecting changes.

## Operations team members will:
+ Help automate and configure test suites and code and external scan tools, ensuring members of the SecDevOps team receive feedback from changes in a timeframe acceptable to members of the SecDevOps team. (Update this line with the agreed on expectation.)
+ Enable cloud security tooling feeding into a security dashboard shared across the SecDevOps team.

## Why?

+ Why maintain a CHANGELOG? A CHANGELOG file facilitates coordination between diverse members of the SecDevOps team, which in turn reduces flaws that can be vulnerabilities. A CHANGELOG file is also a foundation component of a strong regression test suite.
+ Why complete [OWASP Top Ten][5] training every year? The Open Web Application Security Project is compiled from data on actual vulnerabilities and exploits, and represents a broad consensus about the most critical security risks to web applications.
+ Why participate in peer code review? [Code review is effective at preventing defects.][6] and [Code review broadens knowledge of the codebase, elevates the teams performance and accelerates feedback loops][7]. These effects, in turn, also reduce the frequency of introduction of vulnerabilities.
+ Why build and maintain regression suites? Striking the right balance between manual and atuomated, and unit and integrassion tests can be a challenge. Bad tests waste both time and cause confusion. One type of test you can always trust is a regression based on a previously discovered bug. In these cases we know exactly what to test because we know exactly what went wrong and why and how it was unacceptable. We can't guarantee a new software release will be free of all flaws, but we *can* guarantee it will be free of flaws we have encountered before and created tests for.


[1]: https://keepachangelog.com/en/1.0.0/
[5]: https://owasp.org/www-project-top-ten/

[6]: https://rhodecode.com/blog/69/code-review-how-to-convince-a-skeptic#:~:text=Code%20Review%20Statistics%3A&text=94%25%20of%20all%20reviews%20had,defects%20were%20found%20during%20reading.
[7]: https://www.pluralsight.com/blog/platform/introducing-code-review-and-collaboration---a-better-way-to-mana