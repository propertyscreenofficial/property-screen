PROPERTY SCREEN — SIMPLIFIED CUSTOMER JOURNEY UPDATE

Files included:
1. customer-services.html — public Customer Portal landing page with only two choices.
2. CustomerDashboard.html — adds a Quick Actions section after OTP login; existing dashboard data and functions are preserved.

A. GITHUB PAGES
1. Open the PROPERTY SCREEN GitHub repository.
2. Open public-site/.
3. Replace the existing customer-services.html with this updated file.
4. Commit the change.

B. GOOGLE APPS SCRIPT
1. Open the existing PROPERTY SCREEN Customer Booking Portal Apps Script project.
2. Open the existing CustomerDashboard.html file.
3. Replace its contents with the included CustomerDashboard.html. Do not create a duplicate HTML file.
4. Save, then Deploy > Manage deployments > Edit the existing deployment > select New version > Deploy. Preserve the current deployment access settings.

CUSTOMER FLOW
- New customers: website > Customer Portal > Start a New Request. Login is not required to submit a first request.
- Existing customers: website > Customer Portal > Login to My Account > verify registered email > use Quick Actions and dashboard records.

IMPORTANT
- The Quick Action links reuse the existing Apps Script routes. Verify each route in the deployed web app after deployment.
- Payment must only be made after an official payment request is received and the displayed amount/details are checked.
- This package prepares files only; it does not push to GitHub or deploy Apps Script automatically.
