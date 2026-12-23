# Laravel 12 Book & Author CRUD Application

A Laravel-based Program that allows you to manage books and their authors.

The application provides functionality for organizing book records, managing author information, and maintaining relationships between books and authors.

It uses SQLite for database management and Docker for containerization, making the application easier to set up and run across different environments.


---


## Tech stack

- Backend: PHP, Laravel 12
- Database: SQLite
- Frontend: HTML, CSS, Bootstrap
- Containerization: Docker, Docker Compose
- Version Control: Git, GitHub


---


## Setup Instructions

### 1. Clone the Repository

- In Terminal, run:
git clone https://github.com/rootktb-del/Book-Authot-App.git
cd Book-Author-App


### 2. Build Docker image

- In Terminal, run:
docker build -t book-author-app .


### 3. Environment Configuration

1- Create ".env" using a copy of ".env.example":

- In Terminal, run:

cp .env.example .env


2- Generate the application key:

- In Terminal, run:

php artisan key:generate


### 4. Initialize Database & Run Migrations with Seeders

1- Create the SQLite database file if it does not exist:

- In Terminal, run:

touch database/database.sqlite


2- Run database migrations and seed realistic sample data:

- In Terminal, run:

php artisan migrate:fresh --seed


### 5. Run Container server

- In Terminal, run:

docker run -p 8000:8000 book-author-app


- Visit the application in your web browser:
[http://127.0.0.1:8000]




### Note: While making the program I couldn't run the server normally.

When I ran it normally it kept giving me an error saying that "sessions" DB doesn't exist, when it does exist in the migrations, I tried wiping the database fresh and running it again but it didn't work, I tried looking for a solution but I couldnt find any, I ran it with persistent data, and it worked.

So I ran it with a persistent database using:

> docker run -p 8000:8000 -v "${PWD}/database:/var/www/database" book-author-app

I'm not sure if the problem is in my laptop or what, but it's the only way it worked.


---


## Stopping the container and cleaning up

Note: All steps are done in the Terminal


### 1. Get the Container ID

docker ps -a

### 2. Stop and Remove the Container

docker stop <container-id>

docker rm <container-id>

(the container ID is from the previous section)

### 3. Remove the Docker Image

docker rmi book-author-app

### 4. Delete the Project Directory

>- On Linux/macOS:

rm -rf Book-Author-App

>- On Windows PowerShell:

Remove-Item -Recurse -Force .\Book-Author-Ap


---


## Configuration Notes

- Port: Docker maps the container's port "8000" to your computer's port "8000", and it is accessible through http://localhost:8000

- Database: The application uses SQLite

- Environment: Laravel environment configuration is handled inside the Docker image

- Persistent Storage (Optional): Mounting `./database` to `/var/www/database` keeps the SQLite database on your computer between container runs


---


## VPS  Deployment

Note: these commands are in the VPS terminal



### 1. Open the VPS
([https://labs.iximiuz.com/playgrounds/ubuntu-26-04] was used by me)


### 2. Install Git and Docker

sudo apt install -y git docker.io


### 3. Start Docker

sudo systemctl start docker


### 4. Clone the project

git clone https://github.com/rootktb-del/Book-Author-App


### 5. Build the Docker Image

sudo docker build -t book-author-app .


### 6. Run the Docker Container

sudo docker run -d -p 8000:8000 --name book-author-app-container book-author-app


### 7. Open the project

Go to:
[http://localhost:8000/]
I was using a free version and it doesn't allow you to make a production URL, only a local enviornment that only lasts an hour.




- ## Production URL

I used the free version of iximiuz Ubuntu Playground, it gave me a temporary local environment for one hour, and the application can only be accessed locally while the playground is running.

There is no Externally accessible server and no public production URL



---


## Testing the Application

1- Create a few Authors and books

2-  Verify that the authors and books lists loads correctly

3- Check that books are associated with the correct author

4- Try adding or deleting a record and verify that the changes are saved

---


## Attribution:

Program cloned from: https://github.com/JamesBacas/Book-Author-App