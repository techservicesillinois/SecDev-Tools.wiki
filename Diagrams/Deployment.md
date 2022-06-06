
# Cybersecurity Operations Scripts Deployment

## Next State 2022 - Migration away from JIRA

Includes adoption of Splunk SOAR. See
https://wiki.illinois.edu/wiki/pages/viewpage.action?spaceKey=SEC&title=Migration+away+from+JIRA

In particular, see:
https://wiki.illinois.edu/wiki/display/SEC/SOAR+Automation+Workflow+Diagrams

## Next State 2020

### Why Change our Script Environment?

![SecOps Agile Threat Response Diagram](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Why.PNG)

- Supporting **Agile Cybersecurity Automation** is our goal. The knowledge and talent on this Cybersecurity team merits a platform that can keep pace.
- **GitHub Enterprise** provides a collaboration platform around Git that increases visibility into solutions and reduces time costs of developing solutions. 
- **Docker** is going to let us to each have a functioning development environment on our local laptop. This currently takes 4 commands.
- **Ansible**  is a good enough repeatable way to deploy Python code versioned in git to the server, and we've solved a similar need with it before within SDG. One or several pip packages is a possibility, but is not critical at this time.
- **Drone CI/CD** will be setup to automatically deliver code changes to Stelvio. 
- **Terraform** will be critical later when we start deploying to the cloud.

### You Should Know - Today

- **Cybersecurity Incident Responders** will, for now, continue to log into Stelvio to run the production scripts. 
- ***It will become possible to lose work if you make changes only on production Stelvio.***
- The legacy DEV and TEST servers will eventually be less functional than the new Docker environments we are providing.
- Any `master` branch in GitHub that drives a deployment pipeline will be configured to reject direct changes. You will have to use a `pull request`. 

### You Should Know - Later

- Future generations of this technology will allow us to deliver Cybesecurity automation into other convenient places - i.e. Splunk. 
- The **Cybersecurity Team** will be encouraged to make changes using `git` and `pull requests`. 
- Using a `pull request` does add a delay to the release cycle. The typical delay on my team has been **6 minutes**. You do *not* have to stop working while you wait. 

### You Should Do - Today

- Read `Pull Requests` that you see linked in the SecDevOps channel.
- Participate in discussion in the SecDevOps channel.
- Bring your scripting headaches to the SecDevOps channel.

### You Should Do - Later

- Give the Docker DEV environment a try.
- Read some Git resources. 
- Reach out to a member of SecDev to have a screen-sharing collaboration session (Pair-Programming) to create and review your first `pull request`.
- Make yourself available in the chat room for a few minutes to discuss your `pull request`.

![Next](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Next.png)

### Resources

- [Software Carpentry Git Traininig](https://swcarpentry.github.io/git-novice/)
- Diagrams were created in [Archi - Open Format](https://www.archimatetool.com/download/). See `SecOps.archimate` file for diagram source. Image was done via Snipping tool.