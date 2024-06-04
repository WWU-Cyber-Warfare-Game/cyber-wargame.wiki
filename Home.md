# Overview
The Cyber Wargame is a real-time game where two teams face off with each other. Their goal is to infiltrate the other team's network and compromise all of their core network nodes. Each player has a different role that performs different actions. Currently the game has two win states. The first is if a team captures all of the team's core nodes. The second is if the clock runs down to 0. If this happens, whichever team has the most Victory Points wins. If they both have the same number of Victory Points, there is a tie.

# Current Project Status
Right now, the game is in a state where it can be played all the way though. However, it is somewhat lacking in features and variety. Each team only has a few actions each. There is currently no way to gain Victory Points, making the second victory condition impossible. The code is also pretty messy and hard to follow at points, and there are many design choices that are not great in retrospect. Additionally, further balancing is needed.

# Technology
### [Strapi](https://docs.strapi.io/)
- Backend headless-CMS
- v4 is used for this project
- SQlite is the attached database
### [Socket.io](https://socket.io/docs/v4/)
- Used for socket connections between the frontend and backend
### [Next.js](https://nextjs.org/docs)
- Used in the Frontend
- Typescript dominantly
### [ReactFlow](https://reactflow.dev/api-reference)
- Used for the network diagrams
### [GraphQL](https://graphql.org/learn/)
- Used instead of REST API calls
### [CyberRange](https://horizon.cyberrangepoulsbo.com/horizon/)
- Used to deploy the application on the cloud
- Requires: Cyber-range horizon access

# Further Features
Features and improvements that are needed are located in the Issue tab in the repo, as well as in the Todo list in the project.

# Points of contact
If you have any questions, feel free to contact us.

Aidan A: ![image](https://github.com/WWU-Cyber-Warfare-Game/cyber-wargame/assets/79548729/f590bab4-c43f-4c64-94bf-df8ff79bbeab)

Aidan H: ![aidan_hert_email](https://github.com/WWU-Cyber-Warfare-Game/cyber-wargame/assets/58448489/b5512f48-2b1f-42f2-bc5c-fb63b21be8a2)

