Welcome to the Javascript wiki!

Download and install the Heroku CLI.

If you haven't already, log in to your Heroku account and follow the prompts to create a new SSH public key.

`$ heroku login
Clone the repository`

Use Git to clone rocky-mesa-61413's source code to your local machine.

`$ heroku git:clone -a rocky-mesa-61413
$ cd rocky-mesa-61413`
Deploy your changes

Make some changes to the code you just cloned and deploy them to Heroku using Git.

`$ git add .
$ git commit -am "make it better"
$ git push heroku master`
