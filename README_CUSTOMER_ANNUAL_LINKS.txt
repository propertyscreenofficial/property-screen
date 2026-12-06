PROPERTY SCREEN — CUSTOMER ANNUAL MEMBERSHIP LINK UPDATE

Updated files:
1. public-site/customer-services.html
   Adds a visible Annual Membership card linking to the existing Apps Script route:
   ?view=annual-payment

2. CustomerDashboard.html
   Adds an Annual Membership Payment Page button below the annual membership status panel.
   The button is shown only after customer OTP login because it is inside the dashboard section.

INSTALLATION:
A. GitHub Pages website:
   Upload customer-services.html into the existing public-site folder, replacing the prior version.
   Keep index.html and all other website files unchanged. Commit to the same branch used for Pages.

B. Google Apps Script:
   In the existing PROPERTY SCREEN – 05 Customer Booking Portal project, replace only the contents of the existing CustomerDashboard HTML file with the updated CustomerDashboard.html.
   Do not create a duplicate HTML file. Save, then Deploy > Manage deployments > Edit existing deployment > New version > Deploy.
   Keep the existing deployment and access settings.

IMPORTANT:
- These changes add navigation links only. They do not create annual membership records or payment requests.
- Customers must pay only against an official request showing their correct details, amount and payee.
- Admin must verify actual bank credit before activating membership.
