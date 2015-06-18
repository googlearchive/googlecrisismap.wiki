#summary How to deploy your own instance of Google Crisis Map.

=== Step 1. Create a new app ===

Go to http://appspot.com/ and click "Create Application".  Choose an *application ID* for your application and fill out the form.

<br>
=== Step 2. Get the App Engine SDK ===

On the [https://developers.google.com/appengine/downloads App Engine Downloads] page, download and install the SDK package for your platform.

<br>
=== Step 3. Get the code ===

Download the latest zip file from the [https://drive.google.com/#folders/0Bx3lspqM75QyUm45VjAzal83N0E Downloads] folder for this project.  Unzip the file.

<br>
=== Step 4. Deploy the code to your app ===

Open a terminal window and use the `cd` command to go into the `googlecrisismap-`<var>NNN</var> directory that was just unzipped.  Then type:

<code>appcfg.py update . -A APP_ID</code>

(Replace APP_ID with your application ID.)

<br>
=== Step 5. Wait for indexes to build ===

Visit http://appspot.com/, select your app, and click "Datastore Indexes" on the left.  Wait until all the indexes have "Serving" in the "Status" column before proceeding.

<br>
=== Step 6. Grant yourself administrator access ===

In order to create maps or allow other users to create maps, you'll need to execute some commands in the console.  Type:

<code>tools/console APP_ID.appspot.com</code>

(Replace APP_ID with your application ID.)

and then log in with the e-mail address and password of the Google Account that you used to create the application in step 1.  Once you are logged in, enter these two commands:

<code>domains.Domain.Create('gmail.com')</code>

<code>Grant(users.GetForEmail('YOUR_EMAIL').id, 'DOMAIN_ADMIN', 'gmail.com')</code>

Replace YOUR_EMAIL with the e-mail address of your Google Account.

<br>
=== Step 7. Try your app ===

To get started, go to: http://APP_ID.appspot.com/.maps

(Replace APP_ID with your application ID.)

You should now be able to create, edit, and publish maps, as long as you are logged in using the same Google Account that you used in Step 6.