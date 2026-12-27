# CarePlus Clinic Website

A responsive multi-page clinic website demo built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — homepage
- `about.html` — clinic story and values
- `services.html` — service overview
- `doctors.html` — doctor profiles
- `appointment.html` — appointment request form
- `contact.html` — contact details and message form
- `privacy.html` — privacy notice template
- `admin.html` — local-only admin demonstration

## Run locally
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Install the **Live Server** extension if needed.
4. Right-click `index.html` → **Open with Live Server**.

## Important before publishing
This is a front-end demonstration, not a production medical system:
- Replace CarePlus branding, clinic address, phone, email, hours, services and sample doctors.
- Verify all clinician qualifications, registration details and services.
- Appointment requests are saved only in the visitor's browser `localStorage`; they are not sent to the clinic.
- Contact form is a demo and does not send messages.
- `admin.html` has no authentication and must not be used as a real admin portal.
- Do not collect patient health information until you have a secure backend, access controls, appropriate consent and a legally reviewed privacy notice.
- Add real hosting, HTTPS, backups, security monitoring and a tested booking workflow.
- The demo uses remote Unsplash images; replace with licensed clinic photography for production.

## Technologies
HTML5, CSS3, responsive layout, JavaScript, browser localStorage.
