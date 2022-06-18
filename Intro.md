1. container ( a package of code and dependencies to run that code eg: nodejs code + nodejs runtime) is a unit of software.Docker is a tool to build containers and manages.
2. Why containers -> to build and test in exactly the same env as out local env.so there will be no clashes between version of softwares in local and server.
3. basic nodejs project dockerfile
* **FROM node:14**
* **WORKDIR /app**
* **COPY package.json .**
* **RUN npm install**
* **COPY . .**
* **EXPOSE 3000**
* **CMD ["node", "app.mjs"]**
* **-----------------------**
* **then you can start the command |  docker build . (it downloads nodejs from dockerhub and keeps all the files in vm)**
* **then you can run the project using |  docker run (random id generated after build)**
* **we exposed 3000 port, so inorder to connect container port to our machine port we need to map them using | docker run -p 3000:3000 (random id generated after build)**