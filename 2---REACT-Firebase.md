This chapter describes how to use Firebase in our project in the case of a development and test environment.

# Prerequisites
0. In `swiss_student_location/src/config/` create a copy of `example.firebase.tsx` and rename it `firebase.tsx`

> If the project is not created yet
1. Log in with your `Google account` to [https://firebase.google.com](https://firebase.google.com).
2. Go to `Get started`
3. Create a project
4. Add Firebase to your application with the Web icon: `</>`
5. For now create the project with `Firebase hosting`.
6. You don't need to install `firebase`, `firebase-tools` in our project.
7. Copy past the generated credentials `firebaseConfig` in `firebase.tsx`

> Firebase project is already created
7. Go to the project name
8. In the settings view: `Project parameters` you should be able to find the credentials of their SDK in `Your application` section.