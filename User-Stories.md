This page is intended to be used to document the user stories we have garnered to aid in the development of the software for the customer.

# Overall Software User Story
 This software is designed to be an email client for users to send and receive emails based on user specifications.

## User should be able to Login to software using email address and password.

### Failed Login
As an **OFFICE USER** I entered my email address but typed the wrong password.

#### Verify
User should be notified that they have not authenticated and should try again.

### Successful Login
As an **OFFICE USER** I entered my email address and password and should be able to access my email.

#### Verify
User should enter their valid email address and valid password. The application should properly authenticate the user and deliver the standard view of all the user emails.

### View all emails upon opening view
As an **OFFICE USER** I expect to see all my emails upon opening the software.

#### Verify
A valid user should be presented with 15 of their most recent emails upon opening the application.

### Emails should be downloaded from mail server on open
As an **OFFICE USER** I expect my emails to be downloaded from mail server when I open my email.

#### Verify
A valid user who is logged in should have new emails downloaded from the mail server.

### Open individual email
As an **OFFICE USER** I expect to be able to open a single email for reading.

#### Verify
A valid user should be able to click the subject line on a single email and open the single email in a new view.

### Forward individual email
As an **OFFICE USER** I expect to be able to forward a single email when reading.

#### Verify
A valid user should be able to click forward on an individual email when reading. This should open a new window with the email body and subject copied. FW: should be added in front of the subject line and the body should have "FORWARDED" added in front of the body. User should be able to add email address and hit send.



