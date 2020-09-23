## About

Note: This article is being migrated to the [Technology Services Knowledge Base](https://answers.uillinois.edu/kbAdmin/document.php?group_id=180&sta=4&id=106122), but will still be linked from here for future reference.

This is an aspirational document. A team should not expect to adopt every practice on this list overnight.

The purpose of this document is to help development teams associated with the University of Illinois fulfill their [responsibility][36] to comply with Illinois Cybersecurity standards, including [IT-7][27], [IT08][28], and [IT13][23].

[27]: https://go.illinois.edu/secstd-IT07
[28]: https://go.illinois.edu/secstd-IT08
[23]: https://go.illinois.edu/secstd-IT13
[36]: https://cam.illinois.edu/policies/fo-36/

Use this document to guide discussion on your development team of current and future cybersecurity practices. Any standard adopted internally by the development team will be most effective if all team members understand and commit to it. To that end, teams are encouraged to use this document as a starting point to draft a more detailed specific document internal to the team, and committed to by all team members.

To aid understanding and adoption, see the "Why" section below that outlines the value provided by each suggested practice.

## Development Team members will:

+ Maintain a [CHANGELOG file][1] with a level of detail acceptable to members of the SecDevOps team. 
+ Annually complete cybersecurity development training covering the latest [OWASP Top Ten guidelines][5].
+ Establish and follow a team code review standard. [Example code review standard][8]
+ Maintain regression test suites for all components. - When a bug is found, create a new regression test that confirms the bug and prevents the bug from being re-introduced.
+ Provide modern API documentation with each release (consider [Swagger][10] or [PostMan][9].)
+ Strive to focus each module, component, class and function on a single purpose. Simpler components are easier to test and less likely to have flaws that lead to vulnerabilities.
+ Establish and follow team logging guidelines. Consider starting from these [example guidelines](/techservicesillinois/SecDev-Tools/wiki/Logging-Guidelines).
+ When introducing a new third party vendor, follow [Illinois vendor risk guidelines][11]

## Operations team members will:
+ Help automate and configure test suites and code and external scan tools, ensuring members of the SecDevOps team receive feedback from changes in a timeframe acceptable to members of the SecDevOps team. 
+ Enable cloud security tooling feeding into a security dashboard shared across the SecDevOps team.

## Why?

+ Why maintain a CHANGELOG? A CHANGELOG file facilitates coordination between diverse members of the SecDevOps team, which in turn reduces flaws that can be vulnerabilities. A CHANGELOG file is also a foundation component of a strong regression test suite.
+ Why complete [OWASP Top Ten][5] training every year? The Open Web Application Security Project is compiled from data on actual vulnerabilities and exploits, and represents a broad consensus about the most critical security risks to web applications.
+ Why participate in peer code review? [Code review is effective at preventing defects.][6] and [Code review broadens knowledge of the codebase, elevates the teams performance and accelerates feedback loops][7]. These effects, in turn, also reduce the frequency of introduction of vulnerabilities.
+ Why build and maintain regression suites? Striking the right balance between manual and atuomated, and unit and integration tests can be a challenge. Bad tests waste both time and cause confusion. One test that can alwasy be trusted is a regression based on a previously discovered bug. In these cases we know exactly what to test because we know exactly what went wrong and why and how it was unacceptable. We can't guarantee a new software release will be free of all flaws, but we *can* guarantee it will be free of flaws we have encountered before and created tests for.
+ Why provide modern API documentation? Cybersecurity flaws can be introduced by mistakes in client programs as well. Modern API documentation frameworks help prevent these mistakes.
+ Why try to focus each module on a single purpose? Simpler code is easier to test and code review, leading to fewer flaws and fewer vulnerabilities.
+ Why follow team logging guidelines? When a vulnerability is found, quality log messages are the best tool to define the scope and impact of any exploit. Great log messages can provide assurance that the team's worst case fears did not happen.
+ Why follow [Illinois vendor risk guidelines][11]? Interacting with vendors can introduce risks outside the control of the development and operations teams. [This resource][11] is a first step toward managing those risks.

[1]: https://keepachangelog.com/en/1.0.0/
[5]: https://owasp.org/www-project-top-ten/

[6]: https://rhodecode.com/blog/69/code-review-how-to-convince-a-skeptic#:~:text=Code%20Review%20Statistics%3A&text=94%25%20of%20all%20reviews%20had,defects%20were%20found%20during%20reading.
[7]: https://www.pluralsight.com/blog/platform/introducing-code-review-and-collaboration---a-better-way-to-mana
[8]: /techservicesillinois/SecDev-Tools/wiki/Code-Review-Checklist
[9]: https://learning.postman.com/docs/publishing-your-api/documenting-your-api/
[10]: https://swagger.io/solutions/api-documentation/
[11]: http://go.illinois.edu/vendorrisk