This page is intended to be used to document the user stories we have garnered to aid in the development of the software for the customer.

# Overall Software User Story
 This software is designed to be an email client for users to send and receive emails based on user specifications.

## User should be able to Login to software using email address and password.

### Failed Login
As an **OFFICE USER** I entered my email address but typed the wrong password.

#### Acceptance Criteria
User should be notified that they have not authenticated and should try again.

### Successful Login
As an **OFFICE USER** I entered my email address and password and should be able to access my email.

#### Acceptance Criteria
User should enter their valid email address and valid password. The application should properly authenticate the user and deliver the standard view of all the user emails.

### View all emails upon opening view
As an **OFFICE USER** I expect to see all my emails upon opening the software.

#### Acceptance Criteria
A valid user should be presented with 15 of their most recent emails upon opening the application.

### Search Emails
As an **OFFICE USER** I expect to be able to enter a query in a search box and hit search to display relevant emails.

#### Acceptance Criteria
When a query is entered into the search box on the view and the search button is hit, the display all emails should be limited to displaying relevant emails. If no emails are relevant, a message should alert that no relevant emails were found.

### Emails should be downloaded from mail server on open
As an **OFFICE USER** I expect my emails to be downloaded from mail server when I open my email.

#### Acceptance Criteria
A valid user who is logged in should have new emails downloaded from the mail server.

### Open individual email
As an **OFFICE USER** I expect to be able to open a single email for reading.

#### Acceptance Criteria
A valid user should be able to click the subject line on a single email and open the single email in a new view.

### Forward individual email
As an **OFFICE USER** I expect to be able to forward a single email when reading.

#### Acceptance Criteria
A valid user should be able to click forward on an individual email when reading. This should open a new window with the email body and subject copied. FW: should be added in front of the subject line and the body should have "FORWARDED" added in front of the body. User should be able to add an email address and hit send.

### Send Email
As an **OFFICE USER** I expect when I hit send on a new email it will be sent to the address in the TO address field.

#### Acceptance Criteria
A valid user should be able to hit send on a new email and the email will be sent through the mail server to the email address in the TO field.

#### Create New Email
As an ***OFFICE USER*** I expect to create new emails.

### Acceptance Criteria
A valid user should be able to create a new email, where a new view opens with a TO, Subject, and Body field are editable. There should also be a send button displayed to the user. This button should complete the Send Email story.





