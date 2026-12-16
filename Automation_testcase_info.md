# AGD Law – Automation Test Case Information

The AGD Law website has **9 automated test cases** written using Playwright: 5 homepage UI tests and 4 contact form tests.

## Homepage
- Verify that the homepage loads and the AGD Law heading is visible.
- Verify that the About, Services, Team, Courts, Blog, FAQ and Contact sections are displayed.
- Verify that the About, Services, Team and Insights navigation links take users to the correct sections.
- Verify that the Request Consultation button takes users to the contact form.

## Services and Blog
- Verify that the Criminal Law service page opens correctly.
- Verify that the All Articles button opens the blog page.
- Verify that the Anticipatory Bail article opens correctly.

## FAQ
- Verify that clicking a question displays its answer.
- Verify that opening another question closes the previous answer.
- Verify that clicking an expanded question closes its answer.
- Verify that the removed testimonial section is not displayed.

## Mobile Navigation
- Verify that the mobile menu opens correctly.
- Verify that the Services and Team navigation links are displayed.
- Verify that selecting Services takes users to the correct section.
- Verify that the mobile menu closes after selecting Services.

## WhatsApp Chat
- Verify that the WhatsApp chat widget opens.
- Verify that selecting a predefined message fills the message box.
- Verify that the Send button opens the correct WhatsApp link with the correct phone number and message.
- Verify that the chat widget returns to its closed state after clicking Send.

## Contact Form
- Verify that the contact form and Send Message button are displayed.
- Verify that users cannot submit the form when the service and preferred timeline are not selected.
- Verify that users see a success message when the API returns success.
- Verify that the correct customer details are sent to the API.
- Verify that the Send button is disabled while submitting.
- Verify that the form fields and selections are cleared after successful submission.
- Verify that an error message is displayed when the API fails.
- Verify that entered customer details are retained when submission fails.

## Automation Setup
- Daily automated execution is configured through Jenkins.
- Automatic test report generation and email reporting are configured.

## Test Files
- [Homepage UI tests](e2e/homepage-ui.spec.js) – 5 test cases.
- [Homepage contact form tests](e2e/homepage-contact.spec.js) – 4 test cases.

**Note:** Contact form API responses are simulated. WhatsApp link generation is verified without actually sending a message. This document describes coverage from source code; it does not confirm that the tests have passed.
