Project Acebook            
    -by Team Runtime TError

**Project Step and initial installation:**
***

1. We started with forking the below repository on our github account and thne cloning it to our local repositories

https://github.com/makersacademy/acebook-rails-template

2. After cloning the following commands were run on the command line:
> bundle install # to install all of the gems in gemfiles
> bin/rails db:create # to create a rails db
> bin/rails db:migrate # to migrate the db
> bundle exec rspec # Run the tests to ensure it works
> bin/rails server # Start the server at localhost:3000

3. Because we were short on time so we wanted a starting point to jump start our development process and therefore we decided use rails' "Scaffold Functionality" to generate a starting point for our project. With the scaffold action, Rails generates all the code it needs dynamically. By running scaffold as a script, we can get all the code written to disk, where we can investigate it and then start tailoring it to our requirements.
command for generating a scaffold: rails generate scaffold modelname

Scaffolding automatically creates methods to list, show, delete and create data etc. It will generate the code in the controller and the views. When you run the rails server the page will have functionalities to add, delete, edit etc the entries and when you add a new entry or delete an existing one it will automatically update the db tables.

4. Run rails db:migrate 
   the above command will run the migration file, make the changes to our database, and update our schema.
   then run >> rails server
5. Then we played around with the design of the page and added and deleted few things in the views folder to update the design of the page as per our liking.