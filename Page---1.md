TABLE OF CONTENTS 

 

CONTENTS 

1) WHAT ARE WORKFLOWS? 

2) WHAT ARE GITHUB ACTIONS? 

3) STRUCTURE AND BASIC SYNTAX OF WORKFLOW FILES 

3.1) STRUCTURE 

3.2) SYNTAX OF WORKFLOW FILES 

 

 

1) WHAT ARE WORKFLOWS? 

 

The workflow is an automated procedure that you add to your repository. Workflows are made up of one or more jobs and can be scheduled or triggered by an event and can help to automate almost every from tagging issues, assigning contributors, reviewing pull request and so on as shown in the image above. 

2) WHAT ARE GITHUB ACTIONS? 

 

GitHub Actions makes it easy to automate all your software workflows. They listen to the event and trigger the workflows   

 

3) STRUCTURE AND BASIC SYNTAX OF WORKFLOW FILES 

3.1) STRUCTURE 

 

Workflows consist of one or more jobs which run parallel to each other unless one jobs needs another (and specifies it). 

The jobs can run on either  

1) GitHub hosted runners 

2) Self-hosted runners 

Runners in simple language can be thought of as machines. 

Jobs run steps and steps contain actions. 

The below figure makes this thing more clear. 

 

 

 

 

 

 

 

3.2) SYNTAX OF WORKFLOW FILES 

Workflow files use YAML syntax, and must have either a .yml or .yaml file extension. 

 

 

 

Keyword and Explanation 

name: learn-github-actions 

Name of workflow as it will appear in Actions tab 

 

on: [push] 

Specify event that automatically triggers the workflow file.  

 

jobs: 

Groups together all jobs that run-in workflow file. 

 

check-bats-version: 

 

Name of job stored within the jobs section. 

 

 runs-on: ubuntu-latest 

Configures job to run on Ubuntu Linux runner. 

 

 steps: 

Groups together all steps that run-in job. Each item nested under this section is  separate action or shell command. 

 

   - uses: actions/checkout@v2 

Uses keyword tells the job to retrieve v2 of community action 

 

   - uses: actions/setup-node@v1 

This action installs node software package on runner, giving you access to npm command. 

 

   - run: npm install -g bats 

Run keyword tells job to execute a command on the runner.  

 

   - run: bats -v 

Finally, you'll run the bats command with a parameter that outputs software version. 

 

 