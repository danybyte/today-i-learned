## Dockerfile Instructions

We already had the `Dockerfile`, and its purpose was to define an order of steps for building an application completely and correctly.

But what is the format and syntax used to write commands inside a `Dockerfile`?

We have several **instructions** inside a `Dockerfile`, and we need to understand what each of them does.

Each instruction creates its own layer. Every layer is cached, which is why the order of instructions matters.

The most common instructions:

- `FROM`: The starting point, what existing image are we building on?
- `WORKDIR`: Where inside the container we'll put our stuff
- `COPY`/`ADD`: Bring files from our computer into the image
- `RUN`: Execute commands during the build process
- `ENV`: Set environment variables
- `EXPOSE`: Document what ports the container will use
- `CMD`/`ENTRYPOINT`: What to run when the container starts

### Key Concepts

- **Immutable:** Once an Image is built, it cannot be changed. If something needs to change, the Image must be built again.
    
- **Layered:** Each instruction inside a `Dockerfile` creates a layer in the Image. These layers are cached and reused when needed.
    
- **Tagged:** Images are identified using tags (e.g., `node:14` or `app:2.5`).
    

### An Example

```
FROM node:14
# Start with this base foundation

WORKDIR /app
# Create a dedicated space for our stuff

COPY package*.json ./
# First bring in the shopping list

RUN npm install
# Get all the furniture and appliances

COPY . .
# Now bring in everything else

CMD ["npm", "start"]
# When someone visits, greet them this way
```

### Additional Resource

[The One Docker Tutorial Every Beginner Developer Actually Needs](https://medium.com/@nomannayeem/the-one-docker-tutorial-every-beginner-developer-actually-needs-f94a5774da27)