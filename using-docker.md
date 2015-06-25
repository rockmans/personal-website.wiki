boot2docker is for non-Linux OS

**boot2docker init** - for initial setup

**boot2docker up** - start docker vm

**boot2docker restart** - are things weird? try again...

**boot2docker reinit** - wipe VM and start over

**$(boot2docker shellinit)** - run in every shell with parenthesis, every time you want to use docker - sets environment variable needed to use Docker

**docker [command]** - runs the command that comes after docker (without brackets) in the VM.  run docker --help to see options/commands.

**sudo pip install docker-compose** - installs a wrapper for the docker command line interface.  Once you install this you run commands by "docker-compose" instead of just "docker".  Under the hood it's generating a bunch of docker commands so you don't have to do them manually.  You can add --verbose if you want to see everything it's doing.

**docker-compose build** - run this every time the docker/app/Dockerfile or requirements.txt change.  It's safe to just run it every time you pull changes or you make changes to those files.

**docker-compose run --service-ports dev** - equivalent to python manage.py runserver

**docker-compose run dev bash** - drops you into the bash shell to be able to run django commands (ie, migrate)
* app = python manage.py

**boot2docker ip** - returns ip address

Every so often you'll want to run this cleanup command

    docker rmi $(docker images --quiet --filter "dangling=true")