Local Fish Finder Website
Nick Becksted - IT 301 Project 2

Description
The Fish Finder is a catch log for people who fish around Harrisonburg. Fishers can log each fish they catch, like species, length, date, location, bait, and a photo link, to keep track of what they caught and see what other people are catching in the area. Guests can view and search all catches. Logged-in accounts can add catches and edit or delete only their own.

Ideal Users
Anglers in the Harrisonburg area, like JMU students and people who fish the Shenandoah River and nearby lakes.

Files
fish-finder.html: HTML, CSS, and JavaScript
login.txt: login info

Firebase Database Structure
Firebase project: fishfinder-7c23f
Log-in: Firebase Authentication
Collection: catches
Each document (auto ID) has:
species (string): Smallmouth Bass
date (string): 2026-11-21
length (number): 14.5
location (string): Shenandoah River
bait (string): Ned rig
photoUrl (string): https://i.imgur.com/abc123.jpg
uid (string): ID of the user who added the catch

Firestore Rules
Anyone can read catches.
Logged-in users can add catches.
Users can only edit or delete catches they added.

How to Run
Link: https://diisnwneldoid272984.github.io/IT301_Labs-Projects/fish-finder.html
Sign in with login.txt, or click Continue as Guest to view only.

Testing
Guest: click Continue as Guest, you can only view and search catches.
Logged in: add a catch, then edit and delete it with the buttons on your own rows.
Validation: try saving with no species or date, or a negative length.
Search: type a species, location, or date in the search box.
