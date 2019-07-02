# Welcome to the noob-board wiki!

## An anonymous goes to the website
- The landing page should be a "Visitor" page
- The Visitor page will have limited access
- The Visitor will have access to:
     * visitor
     * signup
     * login
- need to define the features of the Visitor page

Endpoints:
- Landing page: GET "/" or "/visitor"
     * Redirects to the "/home" page
- View SignUp form: GET "/signup"
- Submit SignUp form: POST "/signup"
     { email, password, userName, firstName, lastName }
- View login form: GET "/login"
- Submit login form: POST "/login"
     WARNING: username = email
     { username, password }
- Logout: GET "/logout"