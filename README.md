# FogShield AI

**Warning Before the Fog, Not After the Accident.**

FogShield AI is a software-based winter road safety prototype for the AWS Winter Hackathon. It identifies reported fog zones, warns approaching drivers with a simulated vehicle demo, accepts community fog reports, and gives highway authorities a centralized review dashboard.

## Features

- Driver dashboard with simulated vehicle and red, orange, and yellow fog zones
- Distance to nearest reported fog zone with advance warning
- Voice alert and visibility-based prototype advisory
- Community report form with reporter, highway, location, visibility, severity, and optional photograph
- Authority dashboard with total, severe, and pending report counts
- Report review action

Simulated vehicle and sample fog zones are demonstration data. This is not real GPS tracking, photographs are not AI-verified, and speed guidance is a prototype advisory, not a certified recommendation.

## AWS Architecture

`Browser -> AWS Amplify Hosting -> Amazon API Gateway -> AWS Lambda -> Amazon DynamoDB / Amazon S3`

- **AWS Amplify Hosting:** Hosts the web application
- **Amazon API Gateway:** HTTP API endpoints
- **AWS Lambda:** Processes reports, retrieves data, and generates presigned upload URLs
- **Amazon DynamoDB:** Stores fog reports, visibility information, and review status
- **Amazon S3:** Stores uploaded photographs using presigned upload URLs
- **AWS IAM:** Manages permissions between AWS services
- **Amazon CloudWatch:** Monitors Lambda logs and errors

The prototype works in mock mode. Paste a deployed API Gateway endpoint ending in `/report` into the app to connect the report flow to Lambda and DynamoDB.

## How to Run

Open `index.html` in a browser, or host this repository using AWS Amplify Hosting.
