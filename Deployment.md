## Hosting Platform

The hosting platform chosen for this project is the AWS server provided by my college. The hosting domain is [https://pmenezes.imgd.ca/](https://pmenezes.imgd.ca/).

### Steps for Deployment and Testing
[Assignment 10: Deployment and (Usability) Testing](https://mycourses.nic.bc.ca/d2l/lms/dropbox/user/folder_submit_files.d2l?db=28452&grpid=0&isprv=0&bp=0&ou=30993)

**To deploy the project, follow these steps:**

1. Create a zip package of the system.
2. Export the database from phpMyAdmin.
3. Login to the cloud server.
4. Unpack the project zip into the server space.
5. Create a database in the hosting server.
6. Import SQL query file into the hosting database.
7. Update the database details (database name, password, and username) in the backend database file.
8. Run the project by visiting the login-view page under frontend/pages.

## User Testing

1. Participant 1 on Android phone.
2. Participant 2 on iOS Phone.
3. Participant 3 on Windows System.

### Issues Encountered:

**ITERATION 1:**

- Database connection issue upon deployment.
  - **Solution:** Corrected database issue by updating database details to new database details and linking a new user to the database and updating those details.

**ITERATION 2:**

- Users on Windows Chrome browser saw warning messages on all actions and pages.
- Users on Windows Chrome were not able to upload media to folder.
  - **Solution:** Disabled error reporting on all backend pages by commenting error reporting file and created a folder outside the project folder to hold uploaded assets.

**ITERATION 3:**

- Upon deployment, while a new user can register, when they do login, their name doesn't automatically get fed into the session.
- Post uploading or deleting, even though the action is successful, the page doesn't automatically redirect to the dashboard view.
- Images on mobile view on Safari do not maintain image ratio.
- Videos do not play on mobile view on Safari.
  - **Solution:** Fixing in progress.

**Supporting Heatmaps for the Issues Attached.**
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-pmenezes3094/assets/113142516/aa2e42f8-59fe-49ec-af40-c0896227671e)

