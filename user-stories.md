#  Users

###  Sign Up

- As an unregistered and unauthorized user I want to be able to sign up for the website via a sign-up form. 
  - When I'm on the /signup page:
      - I would like to use a form to sign up for an account using an email address, username and password.
      - Upon successful form submission I'd like to be logged in to the site and redirected to the main page.
  - When I enter invalid data on the sign-up form
      - I would like to be informed of what data was incorrect and repopulate my form with the valid data I've already entered (Not the password).
          - So that I can try again without having to re-enter all of the data.

###  Log In
- As a registered and unauthorized user I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my username and password into a form.
    - I would like to be redirected to the jobs page upon successful submission of the log-in form.
        - So that I can start my management for the job searching status.
  - When I enter invalid data on the log-in form:
       - I would like to be notified of what data was invalid and I want the form to repopulate the valid data I've already entered (Not the password).
            - So that I don't have to re-enter things that were correct.
            
###  Log Out
- As a registered and authorized user I want to be able to log out of the website via a button in the navbar.
  - While on any page of the site:
      - I would like to be able to click a button to log out and be redirected to the splash page.
          - So that I can protect my privacy and keep my information secure.

###  Demo User
- As an unregistered and unauthorized user I would like to easily find a button in the navbar to allow me to visit the site as a guest without signing up or logging in.
  - While on the splash page of the site:
       - I can click on Demo User button to log in and access the site as a normal user.
           - So that I can test the site without entering any credentials.

##  Root Boards
### Create
- As a logged in user, I want to be able to create my own root board.
    - When I'm on the /jobs page:
        - I can click the plus button,
            - So that I can create my own root board.

### Read
- As a logged in user, I want to be able to view all root boards connected to my account.
    - When I'm on the /jobs page:
        - I can view all the root boards connected to my account.

### Edit
- As a logged in user, I want to be able to edit a root board I made.
    - When I'm on the /jobs page:
        - I can click the root board itself to edit.
            - So that I can revise the details of my root board.

### Delete
- As a logged in user, I want to be able to delete a root board that I made.
    - When I'm on the /jobs page:
        - I can click the "delete" button.
            - So that I can remove the root board I made.


# Job Cards and Arranging Job Cards
## Job Cards
### Create
- As a logged in user, I want to be able to create my own job card.
    - When I'm on the /jobs page:
        - I can click the plus button,
            - So that I can create my own job card.
### Read
- As a logged in user, I want to be able to view all job cards connected to my account.
    - When I'm on the /jobs page:
        - I can view all the job cards connected to my account.
### Edit
- As a logged in user, I want to be able to edit a job card I made.
    - When I'm on the /jobs page:
        - I can click the “edit” button.
            - So that I can revise the details of my job info.
### Delete
- As a logged in user, I want to be able to delete a job card that I made.
    - When I'm on the /jobs page:
        - I can click the "delete" button.
            - So that I can remove the job card I made.

## Arranging Job Cards
### Arranging by selecting the dropdown options
- As a logged in user, I want to be able to arrange my own job card and move it into applied, interview, offer and rejected sections.
    - When I'm on the /jobs page:
        - I can click the dropdown button,
        - So that I can select one of the application states to move the job card to the right section.

### Arranging by drag and drop the job card
- As a logged in user, I want to be able to arrange my own job card and move it into applied, interview, offer and rejected sections.
    - When I'm on the /jobs page:
        - I can drag and drop the job card,
        - So that I can move the job card to the right section.          


## Search 

 ### Read
  - As a logged in user, I want to be able to search jobs filtered by a specific job name, date, location.
    - When I'm on the /jobs page:
      - I can type a specific job's name, date, location in the search bar, 
         - So that I can view all available job cards by that specific company name, date, and location  

## Alarm
### Read
- As a logged in user, I want to be able to get an alarm when the interview is coming.
    - When I'm on the /jobs page:
        - I can click the alarm icon,
            - So that I can view all incoming interviews in a list
