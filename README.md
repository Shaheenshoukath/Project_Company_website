# Company Landing Page

A responsive, static company website (for the sample company "Northbridge Technologies") built with HTML5 and CSS3. It has no JavaScript, frameworks, backend, database or external APIs.

Sections: navigation bar, hero with call-to-action, About Us, three Services cards, Why Choose Us, Contact and footer.

## Project structure

```
company-website/
├── index.html    Page content and sections
├── style.css     Styling, hover effects and responsive rules
├── Dockerfile    Packages the site into an Nginx image
├── Jenkinsfile   Build, push and deploy pipeline
└── README.md     This document
```

## How Docker is used

The `Dockerfile` starts from the official `nginx:stable-alpine` image, copies `index.html` and `style.css` into `/usr/share/nginx/html/`, and exposes port 80. The base image already starts Nginx, so no `CMD` is needed.

To try it locally:

```bash
docker build -t company-website .
docker run -d --name company-website-test -p 9090:80 company-website
# open http://localhost:9090, then clean up:
docker rm -f company-website-test
```

## Jenkins deployment process

```
GitHub -> build-server (build, push) -> Docker Hub -> deploy-server (pull, run :9090)
```

| Stage | Agent | What happens |
|---|---|---|
| Fetch Repository | build-server | Checks out the `main` branch |
| Build Image | build-server | Builds the image, tagged with the build number and `latest` |
| Push Image | build-server | Logs in to Docker Hub and pushes both tags |
| Pull Image | deploy-server | Logs in and pulls the build-numbered tag |
| Remove Old Container | deploy-server | Stops and removes `company-website` if it exists |
| Run New Container | deploy-server | Starts it with host port 9090 mapped to port 80 |
| Verify Deployment | deploy-server | Requests the page and checks its title |

Nothing is built on the controller, nothing is deployed on the build server, and no SSH step is used: the deploy commands run directly on the `deploy-server` agent.

## Setup

### 1. Prepare the two agents

In **Manage Jenkins → Nodes**, add two agents with the labels `build-server` and `deploy-server`. Use two separate machines, and set the controller's built-in node to 0 executors.

- Both need Docker, and the agent user must be able to run it (`sudo usermod -aG docker <agent-user>`, then reconnect the agent).
- Both need Java (required by the Jenkins agent).
- `build-server` also needs Git.
- `deploy-server` also needs `curl`, and port 9090 open in its firewall or security group.
- The verify step uses `localhost`, so run the deploy agent directly on the host, not inside a container.

### 2. Add Jenkins plugins and the credential

Install the Pipeline, Git, Credentials Binding and Timestamper plugins. Then in **Manage Jenkins → Credentials**, add a **Username with password** credential: your Docker Hub username, a Docker Hub **access token** (Read & Write) as the password, and an ID of your choice.

### 3. Replace the placeholders

All four are in the `environment` block at the top of `Jenkinsfile`. Change only the value inside the quotes, not the variable name on the left.

| Placeholder | Replace with | Example |
|---|---|---|
| `GITHUB_REPOSITORY_URL` | Your repository's HTTPS clone URL | `https://github.com/yourname/company-website.git` |
| `DOCKERHUB_USERNAME` | Your Docker Hub username (lowercase) | `yourname` |
| `DOCKERHUB_REPOSITORY` | Your Docker Hub repository name | `company-website` |
| `DOCKERHUB_CREDENTIAL_ID` | The ID of the Jenkins credential (not the token) | `dockerhub-creds` |

No other file needs a placeholder replaced.

### 4. Create the pipeline job

1. Push all five files to the root of your GitHub repository.
2. In Jenkins, create a **Pipeline** job and choose **Pipeline script from SCM → Git**.
3. Enter the same repository URL, branch `*/main`, script path `Jenkinsfile`.
4. Click **Build Now**, then open `http://<deploy-server-ip>:9090`.

For a private GitHub repository, add a GitHub credential, select it in the job's SCM settings, and add `credentialsId: 'your-git-credential-id'` to the `git` step.

## Customising

Edit the company name, text, email, phone and address in `index.html`. Colours are defined at the top of `style.css`. If you change the words "Company Landing Page" in the page title, update the check in the Verify Deployment stage too.
