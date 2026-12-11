Jenkins Linux Server System Information
Project Overview

This is my first Jenkins Freestyle Project.

The purpose of this project is to collect and display Linux system information using a simple Bash script.

Jenkins fetches the source code from GitHub and executes the script automatically using Poll SCM and GitHub Webhook integration.

Project Structure
text
system-info/
|
|-- system_info.sh
|-- README.md
|-- .gitignore

Information Collected

The script displays the following information:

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
Job start time
Job completion time
Technologies Used
Linux
Bash Shell Scripting
Git
GitHub
Jenkins
GitHub Webhooks
Jenkins Configuration
Create a Freestyle Project.
Configure Git under Source Code Management.
Add the GitHub repository URL.
Select the main branch.
Enable Poll SCM or configure GitHub Webhook integration.
Configure the polling schedule if using Poll SCM.
Add Execute Shell under Build Steps.
Jenkins Build Script

The following Bash commands are configured under the Jenkins Execute Shell build step.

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

Build Script Explanation
Build Started At: Displays the build start date and time.
Git Branch: Displays the branch used for the build.
Build Number: Displays the current Jenkins build number.
Job Name: Displays the Jenkins job name.
system_info.sh: Executes the Linux system information script.
Build Completed At: Displays the build completion date and time.
Poll SCM Schedule
text
* * * * *


This checks the Git repository every minute for new changes.

GitHub Webhook Integration

GitHub Webhooks can be configured to notify Jenkins whenever new changes are pushed to the GitHub repository.

Whenever a push event occurs:

GitHub sends a webhook notification to Jenkins.
Jenkins receives the notification.
Jenkins triggers a new build.
Jenkins executes the configured shell script.
Linux system information is displayed in the Jenkins Console Output.
Expected Result

Whenever changes are pushed to GitHub, Jenkins detects the changes through Poll SCM or GitHub Webhook integration and triggers a new build.

The Jenkins Console Output displays:

Jenkins job name
Git branch
Build number
Build start time
Linux system information
Build completion time
