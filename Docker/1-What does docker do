
Docker is used to solve the problem of **"It works on my computer, but not on my friend's computer."**
an example that why sometimes same project have problem in just one computer:

|technalogy|Your computer|friend's computer  |
|--|--|--|
|node js |version 26  |version 20
|next js |version 15.5 |version 16.4 

It works by creating a file called `Dockerfile`, where you define the steps required to build your application using Docker instructions.

After understanding these instructions and preparing a `Dockerfile`, you can build it to create a Docker **image**, which is a read-only, immutable file containing the result of your build.

You can run these images, and by running them, you get a **container**, which is an isolated environment for running your applications.

These containers run your application along with its dependencies, using the configurations you specify during the build process.

Now that we understand this, let's look at a simple use case.

For example, you have built an application and want to share it with your friend so they can use it too. However, when you send them the code using different methods and they try to run it, they will most likely run into problems, especially if the project is relatively large.

This is where Docker comes in. You build a Docker image from your project and send the resulting image to your friend. Your friend can then run the image, and your application will be built and run  according to the instructions you previously defined in your `Dockerfile`.

Why? Because you have already defined the build steps in the `Dockerfile`, so everything follows the same process.
