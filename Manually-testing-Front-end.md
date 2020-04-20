
To manually test running the front end on localhost you need to copy the Auth-Token cookie from you deployed version to localhost domain.

- Build the front end locally and run `serve -s build` or `firebase serve`
- Login on the deployed app at cli-journal.web.app and view your cookie in your browser.
- Copy the token from the deploy to local domain