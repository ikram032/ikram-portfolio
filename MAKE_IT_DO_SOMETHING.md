# Make It Do Something — Contact Form

## Feature
This portfolio has exactly one newly wired dynamic feature: a contact form that sends visitor messages to the portfolio owner's verified email inbox through Web3Forms.

## Backend in plain words
A backend is the part of a website that works behind the scenes. It receives information, processes it, and sends back a result. A website can use a service such as Web3Forms for this job instead of running its own backend server.

## What the contact form does
A visitor can enter their name, email address, and message. The form checks that the required fields are filled in, sends the information to Web3Forms, and shows a success or error message without reloading the portfolio page.

## How the data travels
1. The visitor opens the portfolio and types their name, email address, and message into the form in their browser.
2. The browser's HTML form validation checks the required fields and email format.
3. JavaScript collects the form fields and sends them over HTTPS as a POST request to `https://api.web3forms.com/submit`.
4. The request includes the Web3Forms access key. That key identifies the verified destination inbox; it is designed to be used in public website code.
5. Web3Forms receives the request and forwards the message to the email address verified when the access key was created.
6. Web3Forms returns a response. JavaScript reads it and displays a success or error message to the visitor.

## Service and free-tier note
The implementation uses the Web3Forms free plan, which currently advertises up to 250 submissions per month. No separate backend server is hosted by this portfolio. The browser sends the request directly to Web3Forms.

## Setup before launch
1. Visit https://web3forms.com/ and create a free access key using the inbox where portfolio messages should arrive.
2. Verify the email address if prompted.
3. In `index.html`, replace `YOUR_WEB3FORMS_ACCESS_KEY` in the hidden `access_key` field with the access key Web3Forms emails you.
4. Commit and push the change to GitHub. Netlify should deploy the updated site from the connected repository.
5. Open the live portfolio, submit a genuine test message using an email address you can access, and confirm the message arrives in the destination inbox. Check Spam/Junk if needed.

## Evidence still to capture
- Screenshot of the live form filled with a test message (avoid exposing private personal information).
- Screenshot of the success message on the live website.
- Screenshot of the received test email in the destination inbox.

**Honesty note:** The source code is prepared, but the form is not live until the real Web3Forms access key is added and the deployed form passes an end-to-end test.
