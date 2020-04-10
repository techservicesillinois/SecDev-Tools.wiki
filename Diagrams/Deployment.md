
# Cybersecurity Operations Scripts Deployment

## Next State

### Why?

![SecOps Agile Threat Response Diagram](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Why.png)

Why?
  - Supporting **Agile Cybersecurity Automation** is our goal. The knowledge and talent on this Cybersecurity team merits a platform that can keep pace.
  - **GitHub Enterprise** provides a collaboration platform around Git that increases visibility into solutions and reduces time costs of developing solutions. 
- **Docker** is going to let us to each have a functioning development environment on our local laptop. This currently takes 4 commands.
  - **Ansible**  is a good enough repeatable way to deploy Python code versioned in git to the server, and we've solved a similar need with it before within SDG. One or several pip packages is a possibility, but is not critical at this time.
  - **Drone CI/CD** will be setup to automatically deliver code changes to Stelvio. 
  - **Terraform** will be critical later when we start deploying to the cloud.

### Resources

- [Software Carpentry Git Traininig](https://swcarpentry.github.io/git-novice/)

### What is changing?

![Next](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Next.png)

 - The **Cybersecurity Team** will be encouraged to make changes using `git` and `pull requests`. 
 - ***It will become possible to lose work if you make changes only on production Stelvio.***
 - Any `master` branch in GitHub that drives a deployment pipeline will be configured to reject direct changes. You will have to use a `pull request`. 
- Expect delays due to the `pull request` mechanism. My teams usually average about 6 minutes, but you can keep working during those minutes.
- After submitting a `pull request`, please use the SecDevOps Microsoft Teams channel to announce it for review. Are we getting a chat bot? You bet. Please do the announcement manually in the meantime.
- Please make yourself available in the chat room for a few minutes to discuss your `pull request`.
- **Cybersecurity Incident Responders** will, for now, continue to log into Stelvio to run the scripts. 
- Future generations of this technology will allow us to deliver Cybesecurity automation into other convenient places - i.e. Splunk. We're still in early exploration, but that's the target.
- ***Reach out to a member of SecDev when ready to release a change, and we will walk you through it together. It's not hard, but it is easiest to learn by doing.***

Note: Diagrams were created in [Archi - Open Format](https://www.archimatetool.com/download/). See `SecOps.archimate` file for diagram source. Image was done via Snipping tool.