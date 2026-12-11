# Jenkins Linux Server System Information

## Project Overview

This is my first Jenkins Freestyle Project. The goal is to collect and display Linux server information using a Bash script. Jenkins pulls the code from GitHub and runs the script automatically whenever new changes are pushed using GitHub Webhooks.

## Project Structure

```text
system-info/
├── system_info.sh
├── README.md
└── .gitignore
```

## Information Collected

### System Information
- Current date and time
- Logged-in user
- Hostname
- Operating system version
- Kernel version
- System architecture
- Shell information

### CPU Information
- Number of CPU cores
- CPU model
- CPU usage
- System load average

### Memory Information
- Total RAM
- Used RAM
- Available RAM
- Free RAM
- Memory usage percentage

### Disk Information
- Disk partitions
- Total disk space
- Used disk space
- Available disk space

### Additional Information
- System uptime
- Top 10 CPU-consuming processes
- Network IP address

## Technologies Used

- Linux
- Bash Shell Scripting
- Git
- GitHub
- Jenkins
- GitHub Webhooks

## Jenkins Configuration

### 1. Create a Freestyle Project
1. Open the Jenkins Dashboard.
2. Click **New Item**.
3. Enter the project name.
4. Select **Freestyle Project**.
5. Click **OK**.

### 2. Configure Source Code Management
1. Select **Git**.
2. Enter the GitHub repository URL.
3. Specify the required branch (for example, `main`).

### 3. Configure Build Triggers
Under **Build Triggers**, enable:
- **GitHub hook trigger for GITScm polling**

<img width="942" height="301" alt="image" src="https://github.com/user-attachments/assets/5a3c5dc7-4e9b-42f1-98c7-023c3f6cb052" />


### 4. Configure Build Steps
Under **Build Steps**, select **Execute Shell** and add the following script:

```bash
echo "================================"
echo "JENKINS GITHUB WEBHOOK TEST"
echo "================================"

echo "Build Started At: $(date)"
echo "Git Branch: $GIT_BRANCH"
echo "Build Number: $BUILD_NUMBER"
echo "Job Name: $JOB_NAME"

echo ""
echo "Running Linux System Information"

bash system_info.sh

echo ""
echo "Build Completed At: $(date)"
echo "================================"
```

Click **Save** when finished.

## GitHub Webhook Configuration

GitHub Webhooks let Jenkins trigger a build automatically whenever new commits are pushed to the repository.

### 1. Add Webhook in GitHub
1. Open your GitHub repository.
2. Go to **Settings** > **Webhooks**.
3. Click **Add webhook**.
4. Set **Payload URL** to:
   ```text
   http://YOUR_JENKINS_PUBLIC_IP:8080/github-webhook/
   ```
5. Set **Content type** to `application/json`.
6. Select **Just the push event**.
7. Ensure **Active** is checked, then click **Add webhook**.

> **Note:** Replace `YOUR_JENKINS_PUBLIC_IP` with your publicly reachable Jenkins IP address or domain. Jenkins must be reachable from GitHub; use HTTPS and proper access controls in production.

### 2. Test the Webhook
1. Edit a file in your local repository.
2. Commit and push the changes to GitHub.
3. Confirm Jenkins starts a new build automatically.
4. Open the build in Jenkins and check **Console Output**.

### 3. Verify Webhook Delivery
1. Go to **GitHub Repository** > **Settings** > **Webhooks** > **Recent Deliveries**.
2. Open the latest push event.
3. Check the HTTP response status to confirm Jenkins received the event.


<img width="1605" height="455" alt="image" src="https://github.com/user-attachments/assets/397e346e-5d04-4c4d-a17c-4b9fea54eee1" />


<img width="1007" height="858" alt="image" src="https://github.com/user-attachments/assets/b7bf6c51-ab56-47bb-b338-410643a3246e" />


## Build Execution Flow

```text
Developer Pushes Code
        |
        v
GitHub Repository
        |
        v
GitHub Webhook
        |
        v
Jenkins Server
        |
        v
Freestyle Project
        |
        v
Execute Shell Script
        |
        v
system_info.sh
        |
        v
Linux System Information
        |
        v
Jenkins Console Output
        |
        v
Build Completed
```

## Expected Output

Jenkins **Console Output** displays:
- Build start time
- Git branch
- Build number
- Jenkins job name
- Linux system information
- Build completion time

## Author

- **Project:** Jenkins Linux Server System Information
- **Description:** Linux system monitoring using Bash scripting and Jenkins automation with GitHub Webhooks.
