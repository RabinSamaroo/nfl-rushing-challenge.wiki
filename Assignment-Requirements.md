# Inspecting Challenge Requirements

## Front-end

> 1. Create a web app. This must be able to do the following steps
>    1. Create a webpage which displays a table with the contents of [`rushing.json`](/rushing.json)
>    2. The user should be able to sort the players by _Total Rushing Yards_, _Longest Rush_ and _Total Rushing Touchdowns_
>    3. The user should be able to filter by the player's name
>    4. The user should be able to download the sorted data as a CSV, as well as a filtered subset

Since the required webpage is simple, there is no reason to complicate the solution with a front-end framework (React, Angular, Vue). The table can be generated using Javascript and API calls can be made with `fetch()`

Bare minimum requirements for the web page:
1. Filter section with:
    1. Dropdown for specified fields
    2. Input for Player name filter
2. Dynamically updating table based on filters
3. Download CSV

## Back-end

> 2. The system should be able to potentially support larger sets of data on the order of 10k records.

This implies that the [`rushing.json`](/rushing.json) data should exist in a database and NOT loaded into some singleton in the server.

### Scalability

Step 2 in the requirements mentions the system being able to handle scale. The system should be built in such a way that it could easily scale. Using Google Cloud Platform, Docker, and building a stateless server, the server can scale infinitely in the cloud using Cloud Run or Kubernetes.

The database can also be hosted in the cloud. If the system was to use Cloud Firestore, a NoSQL document database, then by having each player map to a document, the system would have to perform N document reads for each API call, which could get expensive(_not free_) very quickly. Instead, by opting for the CloudSQL solution, the database is hosted in a fully managed server.

By using Cloud Run, if any server overflows in traffic, a clone will be made and the traffic will be evenly distributed. If the database becomes too large or requires more CPU power then the upgrade automatically happens and is completely hands-off. This way scalability can be handled entirely in the cloud with minimal requirements from the developers.