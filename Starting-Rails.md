### Commands
When starting (or whenever a gem is added/updated), you probably want to `bundle install`. This command allows you to install/update all necessary gems. 

To run the console (a place where you can debug or play around with the application through a console), run `rails console` or `rails c`. 

To run the application on your local machine, run `rails server` or `rails s`. Then go to your web browser and go to `localhost:3000`. Your default port for the server should be 3000. To change the port, add the -p flag with the port number `rails s -p 3030`. 
SIDE NOTE: When you edit only the view files, you can just reload the page when running the server. But when changing other files, and nothing changes, then just re-run the server.