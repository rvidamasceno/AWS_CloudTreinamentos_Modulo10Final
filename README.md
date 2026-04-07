# AWS Cloud Training Final Project

This repository contains the final project for the AWS Upper program by Cloud Treinamentos. It combines a small React frontend with AWS-oriented build and deployment files that demonstrate a simple delivery workflow.

## Overview

The project was created as a practical training exercise to connect frontend development with cloud deployment fundamentals. Beyond the React application itself, the repository includes the configuration files and shell scripts required to build artifacts and deploy them to an EC2 instance running Apache.

## What This Repository Demonstrates

- React application structure for a basic single-page app
- Build automation with `buildspec.yml`
- Deployment orchestration with `appspec.yml`
- Lifecycle scripts for EC2/Apache delivery
- Hands-on familiarity with AWS delivery concepts

## Tech Stack

- React 17
- JavaScript
- AWS CodeBuild
- AWS CodeDeploy
- Amazon EC2
- Apache HTTP Server

## Repository Structure

- `src/`: application source code
- `public/`: static assets
- `buildspec.yml`: build commands used by AWS CodeBuild
- `appspec.yml`: deployment mapping used by AWS CodeDeploy
- `Scripts/`: lifecycle hooks executed during deployment

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start the project locally:

   ```bash
   npm start
   ```

3. Create a production build:

   ```bash
   npm run build
   ```

## Deployment Notes

This repository includes deployment scripts that copy the generated `build/` output to an EC2 host and start Apache. It should be viewed as a learning project that demonstrates the shape of a simple CI/CD workflow in AWS rather than a production-ready application.

## Why It Matters

For recruiters and collaborators, this project shows early hands-on work with cloud delivery pipelines, automation, and the connection between application code and infrastructure-oriented deployment steps.

## Author

Ravi Damasceno  
Cloud & AI Engineer focused on AWS, automation, and intelligent systems.

- GitHub: [rvidamasceno](https://github.com/rvidamasceno)
- LinkedIn: [linkedin.com/in/ravidamasceno](https://www.linkedin.com/in/ravidamasceno/)
