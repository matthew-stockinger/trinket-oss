**Author:** Matt Stockinger
**Date:** 4.2026

A log of setup steps I took to get Trinket deployed for my classroom.

- forked and cloned repo
- copied local.yaml
- submitted PR for make-admin.js fix
- created login for matthew.stockinger@isd742.org. Made admin. Password in manager.
- updated local.yaml to add html and console trinkets.
- default settings changed so that python will run in browser.
    - app: embed: skulpt: local: true
    - app: embed: skulpt: min: true
- created new logo images and updated branding settings
- commented out all occurrences of 'sign up' buttons and the /signup endpoint
    - I only want to allow students to log in with google, and join courses with a join link.
    - NO public signups allowed.
- Set up Google OAuth
    - used cloud console mstockin@apps.isd742.org login.
    - Instructions at [https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid?authuser=1](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid?authuser=1)
    - Uncommented local.yaml settings and copied in client ID and secret **git ignored**
    - Updated plugins: session: cookieOptions: password in local.yaml. Stored in password manager.
- Got google login working on https://trinket-647187954071.us-central1.run.app/login. Updated production.yaml and default.yaml with auth section and url. Updated deploy command to use new url seen here. Updated gcloud console APIs section with this URL and callback URL.
- removed cookieOptions secret and google auth from production.yaml because these values are passed in via the deploy command, environment vars, and gcloud secrets.
- hooked up custom domain. See DEVOPS_OVERVIEW.md for steps taken.
- made matthew.stockinger@isd742.org admin on trinket742.org. Steps to do this are in GETTING_STARTED.md.
- decision: no email needed because all logins with be Google OAuth.
    - side note: could probably set up smtp settings to send through matthew.stockinger@isd742.org in the future if needed.
- file storage.  Implemented with Google Cloud Storage.  See DEVOPS_OVERVIEW.md for steps taken.
- removed email + password login from the frontend.  Google OAuth only.  8.27.2026
    - kept a copy of the old login page at lib/views/login-original.html.  It is not routed, so it never renders.
- fixed a bug that broke the *first* Google sign-in for every new user.  8.27.2026
- fixed 10.6.2026: students can create new courses.
- fix autosave not working on assignments.  10.6.2026
- feature assignment submissions before teacher feedback now create a new submission with datestamp instead of overwriting the prior submission.
- move My Courses above recent trinkets on dashboard.  done 10.6.2026
- add horizontal drag bar to code/preview divider and embedded-content iframes in courses.  10.22.2026
- make horizontal dragbar hitbox bigger.  It's easy to use with touch emulation, but difficult to use with an actual touchscreen. 10.22.2026
- make timestamps on submissions more precise than e.g. "four days ago".  Done 11.2.2026
- Change "Go to my trinkets" button to say "Home" with the house icon.  Done 11.2.2026

## TODO

- I terminated the MongoDB Atlas Cluster0 on 12.3.2026 because it was charging my $7.20 a month.  The backup snapshot of the DB is in the db-backup folder.  Need to create a new free-tier cluster to get site up and running again.
- get tests working.
- Watch production build output for other errors and deprecation notices.
- Add code.org game lab trinkets.  See existing .md plan.
- Add animation library?

## Maintenance TODO

- upgrade to aws-sdk v3. One thing I noticed but didn't touch: aws-sdk v2 is end-of-support (it prints a deprecation warning on load). Not urgent, and migrating to v3 would touch all 8 call sites — but worth knowing it's on the clock.

## Shelved TODO

Deemed unimportant for now.

- See student code before they submit.