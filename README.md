# FogShield AI

**Warning before the fog, not after the accident.**

FogShield AI is a winter highway safety prototype built for the AWS Winter Hackathon. Dense winter fog reduces visibility on Indian highways, and drivers often enter fog patches at high speed because existing navigation apps warn only after traffic slows down or an accident happens.

## Core Feature

The user selects a highway stretch and visibility level. FogShield AI instantly returns:

- Fog risk level: Safe, Warning, High Risk, or Danger
- Safe speed for that visibility
- Safe following distance
- Voice alert message
- Nearest safe parking suggestion
- Fog report saved for highway authorities

## How AWS Is Used

`Website (AWS Amplify) -> API Gateway -> Lambda -> DynamoDB`

- **AWS Amplify:** Hosts the website
- **Amazon API Gateway:** Receives fog report requests from the website
- **AWS Lambda:** Calculates fog risk and safe speed
- **Amazon DynamoDB:** Stores fog reports in the `FogReports` table

## Run Locally

Open `index.html` in a browser. The app works in mock mode without AWS. To connect AWS, paste the API Gateway endpoint URL ending with `/report` into the endpoint box in the app.

## Future Scope

- Live GPS geofence warning 2 km before a fog patch
- Road photo verification for fog reports
- Live dashboard for highway authorities
- Voice alerts in Hindi and Tamil
