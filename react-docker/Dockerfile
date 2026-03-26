#set base image to create react app image
FROM node:23-alpine

#create a user with permissions to run the app
# -S -> create a system user
# -G -> add the user to a group
# we do this to avoid running the app as root 
# running app as root allows vulnerabilities to be exploited which may gain access to the host system
# good practice not to run app as a root 

RUN addgroup app && adduser -S -G app app

# set the user to run the app 

USER app

# set the working directory to /app

WORKDIR /app

# copy package.json and package-lock.json to the working directory
# This is done before copying the rest of the files to take advantage of Docker's cache
# If package.json and package-lock.json have not changed, Docker will use cached dependencies

COPY package*.json ./

# sometimes the ownership of working directory is changed to root
# the app will deny access and throw an error -> EACCES: permission denied
# this changes ownership to the user so that we avoid access errors

USER root

# change the ownerhip of the /app directory to the app user
# chown -R<user>:<group> <directory>
# chown command changes the user and/or group ownership for a specified file.
RUN chown -R app:app .

# change the user back to the app user
USER app


# install dependencies
RUN npm install

# copy the rest of the files to the working directory
COPY .  .

# allow access to this specified port so Docker can listen on this port
EXPOSE 5173


# command to run the app
CMD npm run dev