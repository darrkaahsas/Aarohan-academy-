# Aarohan Academy — Coaching Website Demo

A modern, responsive **single-page website demo** for a coaching institute or tuition centre.

## What is actually included

The HTML file contains these sections and behaviours:

- **Top information bar** with sample enquiry hours.
- **Header/navigation** with links to Courses, Why Aarohan, Our approach and FAQs.
- **Hero section** with headline, calls to action and a classroom photograph.
- **Learning highlights** showing four numbered learning promises (01–04). These are design highlights, not verified statistics.
- **Courses section** with six sample course cards:
  - School Tuition
  - Maths & Science
  - Competitive Prep
  - English & Communication
  - Computer Basics
  - Test & Revision
- **Why Aarohan section** describing concept-based teaching, doubt support and practice with feedback.
- **Three-step learning process**.
- **Call-to-action banner** linking to the enquiry section.
- **FAQ section** with expandable answers.
- **Contact section** with sample email, location and hours, plus an enquiry form.
- **Footer** and a visible “DEMO TEMPLATE” label.

## Enquiry form: important setup

The form is a **WhatsApp message-draft integration placeholder**, not a server-side form and not a live lead-storage system.

When a visitor submits the form:
1. The browser validates the required name and mobile fields.
2. JavaScript prepares a WhatsApp message containing the visitor's details and selected course.
3. The script checks the sample WhatsApp number.
4. Until you replace the placeholder, it displays a setup alert. After configuration, it opens WhatsApp with the message draft; the visitor must press Send.

### Configure the WhatsApp number

Open `aarohan_academy_coaching_demo.html` in a code editor and find:

```js
const demoNumber='91XXXXXXXXXX';
```

Replace it with the institute's verified WhatsApp number using country code and digits only (no `+`, spaces or hyphens). Example format only: `91` followed by the 10-digit mobile number.

Do not publish a made-up or unverified contact number.

## Technologies used

- HTML5 for page structure and enquiry form
- CSS3 for layout, responsive styling, cards, spacing and visual effects
- Vanilla JavaScript for form handling and WhatsApp message preparation
- Google Fonts (`DM Sans` and `Hind`) loaded from Google Fonts
- Classroom photographs loaded from Unsplash

An internet connection is needed for the externally hosted fonts and photographs. The page itself is a standalone HTML file and does not require a build step.

## Open the demo

1. Extract the ZIP file.
2. Open `aarohan_academy_coaching_demo.html` in a modern browser.
3. For the best preview, keep an internet connection enabled.

## Customise before presenting or publishing

Replace the fictional/sample content in the HTML:

- Academy name and logo mark
- Course names and descriptions
- Teaching approach and FAQs
- Opening hours
- Email, address and other contact details
- WhatsApp number in the JavaScript
- Images, if the institute has approved photographs

Also review every claim before publishing. The numbers `01`–`04` are section labels/highlights, **not student counts, results, ratings or success statistics**.

## Limitations

- No admin panel, database, login, student dashboard or payment system is included.
- Enquiries are not stored on a server or emailed automatically.
- WhatsApp opens only after a valid institute number is configured; the visitor still has to send the message.
- Sample course information and contact details are fictional placeholders.
- This is a front-end demo template, not a finished, verified website for a real institute.

## License

Demo template for presentation and customisation. Replace all sample details and confirm rights/permissions for any images and content before commercial publication.
