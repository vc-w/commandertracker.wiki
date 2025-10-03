Clone this project to your local system.

Change directories to folder application is downloaded to.

Optional - Create a persistent folder to hold the sqlite database and mount to the docker container. This is required if you would like your database to be persistent.

Build the dockerfile

Example: 

docker build -t commandertracker .

Run the docker project:

docker run -d -p 8000:8000 -v <local-folder-path>:/app/db --name ComanderTracker commandertracker