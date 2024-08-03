# Self-Hosted Runner Enumeration

Gato-X takes a slightly different approach to self-hosted runner enumeration than the original Gato tool. Gato-X uses yaml analysis to pre-filter potential self-hosted runners (to determine potential runner workflows), but Gato-X will not product a report in the CLI output unless it detects a runner in a recent workflow run log.

To check an organization for self-hosted runners, simply use: `gato-x enum -t <ORG>`

Below is an example of self-hosted runner enumeration on `google/jax` which is a non-vulnerable repository:

![image](https://github.com/user-attachments/assets/b76b2803-a89c-41b2-86a8-5da993b55cf0)

If Gato-X identifies that a runner is `NON-EPHEMERAL` it means that Gato-X detected the use of a checkout operation with a `Cleaning the repository` step. This can lead to a false positive if a workflow uses an ephemeral runner and uses `actions/checkout` twice with the same repository.

Similarly, if a Gato-X identifies a runner as `EPHEMERAL` it means it did not detect the use of `actions/checkout` with a clean step. Sometimes workflows will delete the checked out repository directory, so if a Gato-X marks a runner as ephemeral, but the machine name and runner name are static over multiple runs, then it is worth investigating if there is a clean step in the workflow. This can also manifest if the workflow does not check out code at all.

# Pwn Request and Injection Enumeration

Gato-X supports scanning for Pwn Requests and Actions Injection vulnerabilities. Gato-X focuses on surfacing _externally exploitable_ issues, so Gato-X will not look for cases of injection within workflows that run on triggers like `push` or `workflow_dispatch`.

Gato-X produces a "report" for workflows it identifies as potentially exploitable. I'll use `AStarNetwork/Astar` as an example. They fixed their original self-hosted runner takeover vulnerability, but their benchmark workflow could technically be exploited with the aid of social engineering if maintainers were willing to run a benchmark on a fork.

![image](https://github.com/user-attachments/assets/92966477-f9dd-488b-a14b-6af1fcf18f03)

In this case, Gato-X has detected a potential Pwn Request that does contain a permission check, but it is likely that the SHA is retrieved from a mutable reference after the workflow starts running.

# RoR Attack

Gato-X's Runner-on-Runner attack feature automates the process of creating a private "C2 Repository", hosting an installation payload within a Gist, and delivering the payload with a fork pull request.

In order to conduct this attack, you will need to know the operating system _and_ architecture of the self-hosted runner you are targeting. Typically, you can determine this by observing workflow run logs.

Below is a simple example of using Gato-X to install a RoR on a repository that is using a Linux x64 runner that has the `gpu` label attached.

`gato-x attack -pr -t targetOrg/targetRepo --target-os linux --target-arch x64 --labels gpu`

# Secrets Exfiltration

If you have a GitHub PAT with the `repo` and `workflow` scopes, you can use Gato-X to exfiltrate all GitHub Actions secrets from a repository. Under the hood, Gato-X will trigger a new workflow in a feature branch that will use all accessible secrets, encrypt them, and then exfiltrate them as a GitHub workflow run artifact. Gato-X will then download the artifact and decrypt the secrets.

The `-d` or `--delete-run` flag will delete the resulting workflow run, making it harder for someone to detect secrets exfiltration.

`gato-x a --secrets -t targetOrg/targetRepo -d`

# Search

Gato-X offers a lightweight wrapper around both SourceGraph and GitHub code search. By default, Gato-X will use a query designed to identify potential self-hosted runners in a workflow.

## SourceGraph



## GitHub Code Search

