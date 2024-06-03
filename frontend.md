# Pages

## Home
The starting page that users that are not logged in see. There are buttons to login and sign up.

## Log In
Users log in on this page and are redirected to the dashboard.

## Sign Up
Users sign up on this page and are redirected to the dashboard.

## Dashboard
The main page of the dashboard. Users must be logged in to see this page and all subpages. The main dashboard page shows the network graph of both teams.

### Chat
Users can chat with other users on their team.

### Actions
Users can perform actions on this page, as well as see a log of their completed actions.

# Files

## actions.ts
Server actions are defined here. This is how data is fetched. A page calls a server action. That server action then fetches the data from Strapi and processes it, then sends it to the user. User permissions are handled here. For example, only actions that can be performed by the requesting user are returned.

## middleware.ts
Where user page requests are handled. Right now, the only thing it does is check if the user is allowed to visit the dashboard pages. If not, it redirects them to the login page.

## consts.ts
Constants that are meant to be changed easily are stored.

## regex.ts
Regex that is used in multiple places. For example, the username and password regex.

## types.ts
Types and interfaces that are used. Many are shared between the `types.ts` file in Strapi.