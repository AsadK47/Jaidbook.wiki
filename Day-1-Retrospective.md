We started off by looking at sketchboard.me which we thought a useful tool to help us diagram thanks to Jackie! We thought it would be good to create a diagram to get a high level overview of the tasks that we need to complete.

We started off with what the basic functionality our application would have by mapping out a CRUD application which has the components of:

- create
- read
- update
- delete 

After that we looked into authentication which consisted of:

- signup
- login 
- logout

Then we checked whether we wanted to stick SQLite which came with the ``` rails new ``` command and we need to discuss whether we want to:

- Either stick to SQLite
- Or lean heavily towards Postgres (as it seems to be an industry standard)

Then we looked at a mini application that was made by Asad, thanks to the tutorial we set for each team member to look at in during the stand up. It was well received however...

We realised that the application was untested, so we need to look into which testing frameworks we would use such as:
- Rspec (For backend logic)
- Capybara (Front end UI)

We agreed that by Friday, we would ideally have:

1. A Test Driven CRUD application
2. If we are on track to get it finished, we would love to have Test Driven Authorisation system
3. We would additionally want a consistent UI thematically

We created a plan and several diagrams after that which detailed the lifecycle of a post/get request and response. The README will now be subsequently updated with the pictures of the diagrams we made on the white boards.

Finally Jackie and Asad attempted to reiterate on that knowledge at the end by drawing the diagram on draw.io which detailed the classes that we would need such as a user, post and comment class which depended upon one another. We ended by having a list of points to look into further which will help us in the future regarding authorisation and bringing images into the system.

Points to look into 
- 'Devise' gem
- 'paperclip' gem
- 'OAuth' 