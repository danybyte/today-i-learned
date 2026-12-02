A Docker Image is essentially an **immutable template** created using the instructions defined in a `Dockerfile` and the `docker build` command.

If we want to make changes to our project, we first update the source code and then run `docker build` again to create a new Image.

By running an Image with the `docker run` command, a Container is created.

A Container is essentially a **running instance** of an Image that runs our application in an isolated environment, allowing us to view its output and interact with the application.

