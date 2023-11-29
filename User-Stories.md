
## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent projects.
      * So that I can easily log out to keep my information secure.

## Projects

### Create Project

* As a logged in user, I want to be able to create a new project.
  * When I'm on the `/project/new` page:
    * I can create and submit a new project with rewards for backers.
      * So that I can get my ideas and products funded by random people.

### Viewing Projects

* As a logged in _or_ logged out user, I want to be able to view some of the projects.
  * When I'm on the `/home` page:
    * I can view the ten most recently posted projects.
      * So that I can back and support the other ideas of random people.

* As a logged in _or_ logged out user, I want to be able to view a specific project and its associated goal and rewards.
  * When I'm on the `/projects/:id` page:
    * I can view the details of the project, as well as the rewards it offers and other backers.
      * So that I can back the project and see what other people thought they should support that nonsense

### Updating Projects

* As a logged in user, I want to be able to edit my projects by clicking an Edit button associated with the product on the product's page and in the user profile.
  * When I'm on the `/projects/:id` or `/users/:id/projects` pages:
    * I can click "Edit" to make permanent changes to projects I have posted.
      * So that I can fix any errors I make in my projects.

### Deleting Projects

* As a logged in user, I want to be able to delete my projects by clicking a Delete button associated with the product on the product's page and in the user profile.
  * When I'm on the `/projects/:id` or `/users/:id/projects` pages:
    * I can click "Delete" to permanently delete a project I have posted.
      * So that when I realize no one wants to fund my peanut brittle museum, I can get rid of it in shame.

## Funding

### Funding Projects

* As a logged in user, I want to be able to help fund the projects I'm interested in by clicking the "Fund this project" button on the product's page.
  * When I'm on the `/projects/:id` page:
    * I can click "Fund this Project" to pledge all the money I want to this random person.
      * So that I can also choose a reward from their list.

### Edit Funding

* As a logged in user, I want to be able to change the amount I pledged to active projects by clicking the "Change Pledge" button on the product's page.
  * When I'm on the `/projects/:id/pledge` page:
    * I can click "Change Pledge" to update the money I want to give to this random person.
      * So that I can correct my poor judgement after I've slept off my enthusiasm.

### View Funding

* As a logged in _or_ logged out user, I want to be able to see how much has already been pledged to projects on any page they appear.
  * When I'm on `/projects`, `/projects/:id`, or `/user/:id/projects` pages:
    * I can see how much has been pledged to a project and the percent that has been filled towards the project's goal.
      * So that I can see how much closer everyone is to fulfilling their dreams than I am...

* As a logged in user, I want to be able to see what I have pledged to a project by clicking the "Manage pledge" button on the product's page.
  * When I'm on the `/projects/:id` page:
    * I can click "Manage Pledge" to see how much I have given to this random person.
      * So that I can bask in how much of a philanthropist I am.

### Remove Funding

* As a logged in user, I want to be able to remove all of the money I pledged to active projects by clicking the "Manage pledge" button on the product's page.
  * When I'm on the `/projects/:id` page:
    * I can click "Manage Pledge" to remove the money I want to give to this random person.
      * So I can course correct when I realize I'm too broke to pledge
