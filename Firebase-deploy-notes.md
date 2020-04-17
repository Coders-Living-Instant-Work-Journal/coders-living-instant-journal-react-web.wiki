## Setup for Google Firebase Hosting (using youtube video)
1. Create Account on Google Firebase:
    - [https://firebase.google.com/](https://firebase.google.com/)
2. Create a Project in your Google Firebase console
3. Install firebase tools on your system
    - Run in terminal:  `npm install -g firebase-tools`
4. In react project run `npm run build` to build your react project in a build folder
5. To deploy via the terminal
  1. Login to firebase with: `firebase login` 
  2. In the terminal go to your react project and run `firebase init` and follow the init prompts provided
      1. Select the features you want to setup for project, in this case select: Hosting
      2. Select the project you created in your Firebase console
      3. Select the directory you want firebase to host, type build 
      4. Answer Yes to SPA
      5. Answer No to Overwrite Index html
      6. Enter your firebase project ID from Firebase console settings
  3. If it does ask for project ID at the end of init you can set it with `firebase use <project id>`
  4. To finish run the command `firebase deploy` 
6. Go to your website, this can be seen after deploy command finishes or in the Firebase projects Hosting page

Re-deploy
 1. Re-run step 4 from above
 2. Re-run step 5d from above

Firebase deployment links:

https://firebase.google.com/docs/hosting?authuser=1

https://www.youtube.com/watch?v=IDHfvpsYShs
Using this youtube video I deployed: 
https://restylab-7e42c.firebaseapp.com/
https://restylab-7e42c.web.app/

https://codelabs.developers.google.com/codelabs/firebase-web/#0
Using this codelabs guide I deployed: 
https://friendlychat-81198.firebaseapp.com/
https://friendlychat-81198.web.app/ 

