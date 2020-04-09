
# Cybersecurity Operations Scripts Deployment

## Next State

### Why?

![SecOps Agile Threat Response Diagram](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsAgileThreatResponse.png)

Why?
  - Supporting **Agile Threat Response** is our goal. The knowledge and talent on this Cybersecurity team merits a platform that can keep pace with you.
  - **GitHub Enterprise** provides a collaboration platform around Git that increases visibility into solutions and reduces time costs of developing solutions. 
  - **Ansible**  is a good enough repeatable way to deploy Python code versioned in git to the server, and we've solved a similar need with it before within SDG. One or several pip packages is a possibility, but is not critical at this time.
  - **Terraform** will be critical later when we start deploying to the cloud.
  - **Reliable Low Effort Deployment** is key because we need to focus on threat response, not on debugging our install process.
  - **Rapid Turn-Around Code Review** - is key because during an indicdent response we want to apply talent and perspectives across the team in a fast collaborative manner. 
  - **Blue/Green Releases** are will allow us to release smaller changes at higher speed with less operational risk. TL;DR: Storage is cheap. When possible, release new functionality right alongside the old and use both until confident in the new.
  - **Zero Downtime Rollback** is key because the bad-guys don't stop attacking just because we make a mistake, and everyone makes mistakes.

### How?

![Next](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Next.png)

- **Docker** is going to let us to each have a functioning development environment on our local laptop. This currently takes 4 commands.
- The **Cybersecurity Team** will be encouraged to suggest changes using `git` and `pull requests`. 
- `git` training will be provided by SecDev, primarily though live one-on-one collaboration, but stay tuned - we may decide to arrange [git training](https://swcarpentry.github.io/git-novice/) session for the team.
- Protections will be added to the GitHub `master` branches so that changes can only reach `master` using code reviewed pull requests. This ensures that multiple team members are aware of every change.
- Expect delays due to the `pull request` mechanism. My teams usually average about 6 minutes. I suggest the team commits to next-day business day response times at latest. The nature of `git` tends to mean that you don't usually actually need to stop working when waiting on a pull request response. We can discuss that further during training.
- After submitting a `pull request`, please use the SecDevOps Microsoft Teams channel to announce it for review. Are we getting a chat bot? You bet. Please do the announcement manually in the meantime.
- Please make yourself available in the chat room for a few minutes to discuss your `pull request`.
- Our **CI/CD** pipeline will be setup to automatically deliver merged code to Stelvio in some fashion. Rollbacks will typically be done through the same **CI/CD** pipeline, but should also still be possible to accomplish with `git`.
- ***WARNING:*** Once the CI/CD pipeline is fully enabled, if you make changes directly on Stelvio, you will likely lose your work. There will be plenty or warning, but please plan to work with SecDev to setup a local development environment for yourself. (It takes four commands to setup and two commands to refresh, and is maturing daily.)
- **Cybersecurity Incident Responders** will, for now, continue to log into Stelvio to run the scripts. Future generations of this technology will bring this functionality into other convenient places like Splunk. We're still in early exploration on that.

Note: Diagrams were created in [Archi - Open Format](https://www.archimatetool.com/download/). See `SecOps.archimate` file for diagram source. Image was done via Snipping tool.