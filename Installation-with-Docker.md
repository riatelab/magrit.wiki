### Deploying the application with Docker
##### Using the latest version of the application (+ nginx for static files)

The application to deploy may consist of two Docker containers:
- one used to serve the `aiohttp` application with `Gunicorn` and to host the Redis service used;
- the second is composed only of nginx, used in front-end of Gunicorn (i.g to buffer long requests, etc.) and to serve the static content.  

This scenario is shown below, exposing publicly `Magrit` on the port 80. Be sure the docker service is running then open a Linux/FreeBSD/MacOSX terminal and type the following commands:

```` bash
cd /tmp/
mkdir magritapp
# Clone the latest stable version :
## You may replace this line by the adress of you're repository,
## containing the changes/customization you have made :
git clone http://github.com/riatelab/magrit
# Copy the two Dockerfile :
cp -r magrit/misc/Docker/ magritapp/Docker
# Copy the static files on nginx side:
cp -r magrit/magrit_app/static/ magritapp/Docker/nginx/static
# Move the whole repo on the application side :
mv magrit/ magritapp/Docker/app/
# Setting up the magrit image:
cd magritapp/Docker
cd app/
docker build -t "magrit_app:latest" --build-arg CACHEBUST=$(date +%s) .
# Setting up the nginx image:
cd ..
cd nginx/
docker build -t "nginx:latest" .
cd ..
# Starting the application (will be accessible on port 80) :
docker run -dP --name magritapp "magrit_app:latest"
docker run --publish "80:80" -dP --name nginx --link magritapp:magritapp nginx
````

You can now access your own instance of the application on http://localhost/.

It is also possible to build only the 'Magrit' image, containing the `aiohttp` application; static files are then directly served by `aiohttp`.  

Using the flexibility offered by Docker, one may be able to compose it's deployement in a different way to better balance the load of users (i.g. 1 container for Redis, 1 container for Nginx and 2 or 3 others containers, each one running an instance of the `aiohttp` application via `Gunicorn`). If any interest we can releases the image of the main container on *Docker Hub*.
