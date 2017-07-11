### Deploying the application with Docker

> French version available on our [blog](http://magrit.hypotheses.org/392)

Be sure docker is installed and the docker service is running and you have a Linux/FreeBSD/MacOSX/Windows 10/... terminal open before following the next steps.
  

##### Easiest case : using the image hosted on [Docker Hub](https://hub.docker.com/r/magrit/magrit/)
```
docker run -d -p "9999:9999" --name magrit magrit/magrit
```
The application is running, you can access it on http://localhost:9999/.
  

##### Other example : building the container yourself (+ nginx for static files)

In this case the application to deploy may consist of two Docker containers:
- one used to serve the `aiohttp` application with `Gunicorn` and to host the Redis service used;
- the second is composed only of nginx, used in front-end of Gunicorn (i.g to buffer long requests, etc.) and to serve the static content.  

This scenario is shown below, exposing publicly `Magrit` on the port 80:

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

Using the flexibility offered by Docker, one may be able to compose it's deployment in a different way to better balance the load of users (i.g. 1 container for Redis, 1 container for Nginx and 2 or 3 others containers, each one running an instance of the `aiohttp` application via `Gunicorn`).
