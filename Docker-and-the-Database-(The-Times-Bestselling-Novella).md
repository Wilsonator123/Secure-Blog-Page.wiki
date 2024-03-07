# Docker am I right...

<img src="https://github.com/Sleepy-Git-User/DSS/assets/106590637/bb488f9e-3e97-443f-8f32-c25c14be7a6c" width="250" height="200">

------

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Create the file `password.txt` with a password inside at location `/server/db/password.txt` [See here](#code-to-create-passwordtxt)
- You need to get the `compose.yaml` file from me.  

> [!CAUTION]
> Please Please do not upload the `compose.yaml` file to GitHub! <br />
> It should be in your GitIgnore already but if not please add these lines to git ignore <br />
> >.gitingnore
> >```.gitignore
> >/db
> >compose.yaml
> >```

-----

## Install and Log in to Docker

- Follow the installation steps of Docker.
- Log in to Docker 
- Return to the terminal

-----


## How to run the code with Docker

#### **Inside `/server`**


> For the initial launch 
> ```
> docker-compose up --build
> ``` 

> For the stopping the server
> ```
> CTRL + C
> ``` 

> For the rebuilding the container
> ```
> docker-compose down
> docker-compose up --build
> ``` 

-------

## Once it is running

When you use the build command you should see:

#### In Docker Desktop
<img width="844" alt="image" src="https://github.com/Sleepy-Git-User/DSS/assets/106590637/7a42de5a-0eda-468b-997e-ddee76225059">

#### In the termnial 
<img width="765" alt="image" src="https://github.com/Sleepy-Git-User/DSS/assets/106590637/58776088-cdf7-453d-8325-901180cf3a22">

------

## How to alter the databases build


<img width="765" alt="image" src="https://github.com/Sleepy-Git-User/DSS/assets/106590637/39022a81-cf63-4802-9d84-412dd96a7981">

This image shows the init.sql where we can put our DDL to be run on launch

#### But why does this work?

Well that due to the `compose.yaml`

>compose.yaml
>```yaml
>  db:
>    ...
>    volumes:
>     - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
>     - db-data:/var/lib/postgresql/data
>```
We can see that within the volume there is our init.sql is being used somewhere

Before the colon is the location of our file, after the colon is the location that the file is copied too

There is a file called `docker-entrypoint-initdb.d` where we can put our initilisation code 


<br />

------

## Useful Commands


### Code to create `password.txt`
**Change <your_password>**
```bash
mkdir db
cd db
touch password.txt 
echo "<your_password>" > password.txt
```

**You can check the file by typing:**

```bash
cat password.txt
```
<br />

### Access the container 
This acts like a normal terminal so normal commands work e.g. `cd`, `ls` etc.
```bash
docker-compose exec <container-name> sh
exit
```
<sub>*My conatiner name is 'server-server-1'*</sub>



<br />

### Access the postgres container 
This allows you to directly query the postgres database 
```bash
docker-compose exec db bash
psql -U postgres -d postgres
SELECT version()
exit
```
| Key | Meaning | Example |
|---|---|---|
| psql | Access the postsql container | See above |
| -U | Specify user | -U postgres |
| -d | database | -d Database |
| -l | List database | -l |

