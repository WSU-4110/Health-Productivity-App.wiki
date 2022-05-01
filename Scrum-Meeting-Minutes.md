# Scrum Meeting Minutes
## Based on our WhatsApp messages, in person meetings, Discord messages, and Discord meetings.

### Tuesday February 8
Decided to use Java for Reminders application since all 4 had experience with Java – albeit it had been a while since any of us used it so we would have to refresh our skills. Group decided to start project by researching how to get a Java application going – front end and back-end components. Decided to meet up on following Sunday with our findings.

### Sunday February 13
Talked about what our findings so far. For GUI, had to choose between Java Swing and Java FX. Decided to use Eclipse for our IDE. Group decided we still needed to do more research, particularly for what to use for the back end.

### Sunday February 20
Decided on Java Swing for GUI and MySQL for storing information into tables in database since 3 out of 4 of the members were in Database class, using MySQL there. Within the week, start adding to the Github.

### Tuesday February 22
Eclipse project was started and added onto the Github. Implementation of the GUI started with Sign in Dash page. Group has decided to start learning how to use Java Swing and how it works by looking up tutorials and adding small things such as panels and buttons to the Sign in Dash.

### Thursday February 24
Group met up after class at Student Center. Group went over Eclipse project on Github and discussed how to successfully import it from Github into Eclipse.

### Sunday February 27
Login and register pages have been started – added text fields and buttons to get a hang of Java Swing. Group started implementing Database tables such as the Account table. Group also continued work on getting the Sign in Dash GUI segments in their place. This involved reading further into how to use layout managers for Java Swing, particularly with the Grid Bag Layout as it seemed the most responsive out of all the layout managers.

### Tuesday March 8
Group presented the progress made with Sign in Dash GUI, major improvements over the initial GUI set up now that we know how to use the Grid Bag layout and constraints. Implementation of clock has been started and works great, shows up and displays correct time. Group needs to now insert the clock into the Sign in Dash.

### Sunday March 13
Group decided over the week to switch entire team’s focus on finishing the GUI implementation for all the segments. Went over the pieces that are needed to be finished – Sign In Dash page, Register page, Login page. Pieces that need to be started – Account page, create reminders page.

### * Spring Break March 14-19 *

### Sunday March 20
Sign in Dash page nearly done, create reminder button has been added which opens and closes a window. Need to add components within the window to make it functional. After finishing GUI implementation of all necessary pages, group will work on having the application create tables for the database automatically instead of group having to do it manually.

### Sunday March 27
Settings page has been started. Create reminder button has been split into two different types of create reminders – Specific Time and Ranged reminders. Presets have also been added, two different ones: standing break and drinking water. Group will work on connecting the reminders to the database.

### Sunday April 3
Group got together to decide what to tackle next. Primary goals at this point: get reminders to connect to database and store data there and pull data from there, have GUI pieces connect with each other – such as login leading to sign in dash, etc. Clock size changed and date added on dashboard.

### Thursday April 7
Group went over design patterns together because of assignment, discussed how we could implement a design pattern into our own project – we decided abstract factory seemed best for the reminders creation as it could potentially help with the code repetition.

### Sunday April 10
Group went over our priorities for next few weeks. At this point, specific time reminders connect to database. The app checks user input and makes sure it is valid before accepting it and storing it into the database, window closes when the user is done. Need to implement the other reminders in the same way. Group also decided to focus on documentation and figuring out how to view, edit, and delete reminders if possible.

### Thursday April 14
Group started implementation of edit button. Went over how to display current reminders – show them on dashboard or have button that opens another page to them? Group decided on having view reminder button, edit button, and delete button. Database connection successfully added to Ranged Time reminders and Specific Time reminders errors on validation have been fixed.

### Sunday April 17
Group talked over priority of documentation and discussed who needed to add which information to the Github. Group also decided on final layout design – went with the same green color scheme.

### Thursday April 21
All reminders, including the presets, connect to database and input is validated before being added to database. Users can now also change the password to their account.

### Sunday April 24th
Refactored code to abstract factory design pattern to improve code readability, reduce code repetition, less lines of code overall. This was mainly for the reminders creation. Design of all panels has been updated to all be the same. Group decided to name reminders app – Remindly.

### Sunday May 1st
Started adding documentation such as install, readme, userguide. Working on getting other docs together, group will be working on presentation slides tonight for presentation tomorrow.
