# Project Title

VisAIon Insights.

## Description

Visual Insights AI Summary of the cohort replay recording which provides insights of what user has performed, what user has experienced and provides if there any friction points.

## Getting Started

### Installing

* Host the application contents in web server
* Replace the server port number with the hosted web server
```
const res = await fetch("http://localhost:<PORT>/sessionReplayRecords/");
```
* Replace the Google API Key with your project specific one 
```
const API_KEY = "YOUR_API_KEY_HERE"; // <-- REPLACE WITH YOUR API KEY
```

### Running Application

* Open the index.html
* Click on Play Session, it starts playing the cohort replay
* Click on Run LLM Analytics, to see the Trimmed Events, LLM Output and the tokens consumed + cost estimate