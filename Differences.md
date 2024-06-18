Difference between docker image save & docker container export
Ans-
Both commands produce tar files, but the information included is different. The save command preserves the image layer information, including all history and metadata. This allows us to fully import the tar file into any Docker registry and use it to start new containers

Difference between docker image rm and prune
Ans-
The docker rmi command is used to delete one or more specific Docker images based on their name or identifier. The docker image prune command, on the other hand, is used to clean up all unused Docker images including dangling ones.


Difference between docker container stop and kill
Ans-
Docker stop gracefully stops a container by sending a SIGTERM signal followed by a SIGKILL signal after a grace period. Docker kill immediately stops the container by sending a SIGKILL signal, without waiting for it to shut down gracefully.

Difference between docker container pause and stop
Ans-
The container can be out into a stopped or paused state. If a container is stopped, all its allocated resources are released, while a container that is paused does not release memory, but the CPU is released. In that case, the process is suspended


Difference between docker container unpause and start
Ans-
when we use run command then new process starts and memory for current process released when we use start it acquires the memory and start the process
when we unpause the process which holds for sometime is released in this case the memory is also allocated all the time.