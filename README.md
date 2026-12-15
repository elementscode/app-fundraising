![Fundraising: The featured campaigns and the other campaigns. Each card shows the amount raised, the goal and the number of donors.](.github/fundraising.png)

# Fundraising

An open source fundraising site for community groups, with campaign pages, a live list of donations, card payments through Stripe and updates emailed to donors. Use the fundraising site as it is, or ask an AI agent such as Claude Code for each change your group needs.

**[Run the fundraising site on your machine](https://elements.dev/apps/fundraising)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Campaign pages.** Each campaign has a cover photo, a story written in markdown, a goal and a progress bar. Visitors search the campaigns by topic from the home page.
- **Live donations.** A new donation appears in the list of recent donations on the campaign page as soon as it is paid. Visitors with the page open see it without leaving the page.
- **Card payments.** A donor gives any amount by card through Stripe and gets an emailed receipt. Donors do not need an account.
- **Organizer dashboard.** An organizer signs in to see each campaign's total raised, donor count, average gift and the amount still to go.
- **Updates to donors.** An organizer posts an update that shows on the campaign page and is emailed to every person who gave.
- **Donor export.** An organizer downloads a campaign's donations as a CSV file, and starts a new campaign from the dashboard with a cover photo upload.

## Elements

You continue building the fundraising site with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This fundraising site is built with these parts of Elements:

- **Live tables.** The recent donations on a campaign page and the donation table on the manage page add each new donation for everyone with the page open.
- **Sign-in and sessions.** Organizers sign in to run campaigns and see their dashboard. Donors give without an account.
- **Jobs.** A background job sends each receipt, and another sends each update to every donor of the campaign.
- **Email.** The receipt email for a donation and the email that carries an organizer's update.
- **RPC functions.** The browser calls server functions directly, such as the functions that search campaigns and start a checkout.
- **File uploads.** An organizer uploads the cover photo when starting a campaign.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
