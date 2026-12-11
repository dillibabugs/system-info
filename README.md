Jenkins Linux Server System Information
1. Project Overview

This is my first Jenkins Freestyle Project.

The purpose of this project is to collect and display Linux system information using a simple Bash script.

Jenkins fetches the source code from GitHub and executes the script automatically whenever a new change is pushed to the repository using GitHub Webhook integration.

The project also displays Jenkins build details such as build number, Git branch, job name, build start time, and completion time.

2. Project Structure
text
system-info/
│
├── system_info.sh
├── README.md
└── .gitignore

3. Information Collected

The system_info.sh script displays the following information:

System Information
Current date and time
Logged-in user
Hostname
Operating system version
Kernel version
System architecture
Shell information
CPU Information
Number of CPU cores
CPU model
CPU usage
System load average
Memory Information
Total RAM
Used RAM
Available RAM
Free RAM
Memory usage percentage
Disk Information
Disk partitions
Total disk space
Used disk space
Available disk space
Additional Information
System uptime
Top 10 CPU-consuming processes
Network IP address
Jenkins Build Information
Build start time
Git branch
Build number
Jenkins job name
Build completion time
4. Technologies Used
Linux
Bash Shell Scripting
Git
GitHub
Jenkins
GitHub Webhooks
5. Jenkins Configuration
Open the Jenkins Dashboard.
Click on New Item.
Enter a project name.
Select Freestyle Project.
Click OK.
Navigate to Source Code Management.
Select Git.
Enter your GitHub repository URL.
Select the required branch (main).
Navigate to Build Triggers.
Enable GitHub hook trigger for GITScm polling.
Navigate to Build Steps.
Select Execute Shell.
Add the build script provided below.
Click Save.
6. Jenkins Execute Shell Script

Add the following commands under the Jenkins Execute Shell build step.

bash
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

Script Explanation
Command	Description
date	Displays build date and time
$GIT_BRANCH	Displays the Git branch
$BUILD_NUMBER	Displays the Jenkins build number
$JOB_NAME	Displays the Jenkins job name
bash system_info.sh	Executes the Linux system information script
7. GitHub Webhook Integration

GitHub Webhooks allow Jenkins to automatically trigger a build whenever changes are pushed to the GitHub repository.

Step 1: Configure Jenkins
Open Jenkins Dashboard.
Select your Freestyle Project.
Click Configure.
Navigate to the Build Triggers section.
Enable:

GitHub hook trigger for GITScm polling

Click Save.
Step 2: Configure GitHub Webhook
Open your GitHub repository.
Navigate to Settings.
Click Webhooks.
Click Add webhook.
Enter the following webhook URL:
text
http://YOUR_JENKINS_PUBLIC_IP:8080/github-webhook/


Replace YOUR_JENKINS_PUBLIC_IP with your Jenkins server's publicly reachable IP address or domain.

Select the content type:

application/json

Under Which events would you like to trigger this webhook?, select:

Just the push event

Make sure Active is enabled.
Click Add webhook.

Note: Jenkins must be accessible from GitHub over the network. Use a secure HTTPS endpoint where possible. Do not expose Jenkins directly to the public internet without appropriate security controls.

Step 3: Test GitHub Webhook
Make a change to any file in your GitHub repository.
Commit the changes.
Push the changes to GitHub.
GitHub sends a webhook notification to Jenkins.
Jenkins receives the notification.
Jenkins automatically triggers a new build.
Open Jenkins and check the build history.
Open Console Output to verify the execution.
Step 4: Verify Webhook Delivery
Open your GitHub repository.
Navigate to Settings → Webhooks.
Select your configured webhook.
Open Recent Deliveries.
Select the latest push event.
Verify that Jenkins returned a successful HTTP response.
8. Jenkins Build Execution Flow
text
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
Freestyle Project Triggered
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

9. Expected Result

Whenever a new change is pushed to GitHub:

GitHub sends a webhook notification to Jenkins.
Jenkins receives the notification.
Jenkins triggers a new build.
The Execute Shell script runs automatically.
Linux system information is collected and displayed.
Jenkins build details are displayed in the Console Output.
Build completion time is displayed.
10. Jenkins Console Output

The Jenkins Console Output displays:

text
================================
JENKINS GITHUB WEBHOOK TEST
================================

Build Started At: [Build Date and Time]
Git Branch: [Git Branch]
Build Number: [Build Number]
Job Name: [Jenkins Job Name]

Running Linux System Information

[Linux System Information Output]

Build Completed At: [Build Date and Time]
================================

11. Author

My First Jenkins Automation Practice Project.

Project: Linux Server System Information Using Bash and Jenkins

Automation: GitHub Webhook Integration
