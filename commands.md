boot2docker is for non-Linux OS

boot2docker init - for initial setup

boot2docker up - start docker vm
boot2docker restart - are things weird? try again...
boot2docker reinit - wipe VM and start over

$(boot2docker shellinit) - run in every shell, every time you want to use docker - sets environment variable needed to use Docker

docker [command] - runs the command that comes after docker (without brackets) in the VM.  run docker --help to see options/commands.