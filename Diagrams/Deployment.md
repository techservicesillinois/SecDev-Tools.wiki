
# Cybersecurity Operations Scripts Deployment

## Next State

### Why?

Why?
  - Supporting **Agile Threat Response** is our goal. The knowledge and talent on this Cybersecurity team merits a platform that can keep pace with you.
  - **GitHub Enterprise** provides a collaboration platform around Git that increases visibility into solutions and reduces time costs of developing solutions. 
  - **Ansible**  is a good enough repeatable way to deploy Python code versioned in git to the server, and we've solved a similar need with it before within SDG. One or several pip packages is a possibility, but is not critical at this time.
  - **Terraform** will be critical later when we start deploying to the cloud.
  - **Reliable Low Effort Deployment** is key because we need to focus on threat response, not on debugging our install process.
  - **Rapid Turn-Around Code Review** - is key because during an indicdent response we want to apply talent and perspectives across the team in a fast collaborative manner. 
  - **Blue/Green Releases** are will allow us to release smaller changes at higher speed with less operational risk. TL;DR: Storage is cheap. When possible, release new functionality right alongside the old and use both until confident in the new.
  - **Zero Downtime Rollback** is key because the bad-guys don't stop attacking just because we make a mistake, and everyone makes mistakes.


![SecOps Agile Threat Response Diagram](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsAgileThreatResponse.png)

### How?

![Next](/techservicesillinois/SecDev-Tools/wiki/Diagrams/SecOpsDeploy_Next.png)


Note: Diagrams were created in [Archi - Open Format](https://www.archimatetool.com/download/). See `SecOps.archimate` file for diagram source. Image was done via Snipping tool.