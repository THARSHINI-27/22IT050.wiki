STEP 1 : Checking Docker Version 

`docker version`

![Screenshot 2025-03-01 102120](https://github.com/user-attachments/assets/780aadd1-f4ef-4a29-9e0a-6b9e5be08eb6)

STEP 2 : Checking Docker Images

`docker images`

![Screenshot 2025-03-01 104620](https://github.com/user-attachments/assets/3ea69ab8-6ddf-476e-bd49-d81ca3a567c4)

if we have an docker image it will display .If it is not available it will not display any image.

STEP 3 : Docker Image Pulling 

`docker pull nginx`

![Screenshot 2025-03-01 111055](https://github.com/user-attachments/assets/60e0d178-1564-447e-97e8-b3be3660b94b)


`docker pull hello-world`

![Screenshot 2025-03-01 111359](https://github.com/user-attachments/assets/2ec67f19-74c1-4b4c-8056-325b2ff39a72)

Checking Docker Images

![Screenshot 2025-03-01 112012](https://github.com/user-attachments/assets/826793a9-06f4-45a3-916a-82a18dc751ec)

STEP 4 : Docker Image Deletion

`docker rmi nginx`

![Screenshot 2025-03-01 112338](https://github.com/user-attachments/assets/80273200-453e-4505-a770-c73e8c3a6e78)

After Deleting Docker Image

![Screenshot 2025-03-01 112801](https://github.com/user-attachments/assets/6e6baff1-1d8e-4c4a-985b-40203e696ccf)


STEP 5 : Docker Run

`docker run hello-world`

![Screenshot 2025-03-01 113037](https://github.com/user-attachments/assets/cdc2c412-3041-45c2-8821-a606b5007c10)

STEP 6 : Checking Whether the Container Is Created or Not

`docker container ls`

`docker container ps`

![Screenshot 2025-03-01 114058](https://github.com/user-attachments/assets/d9850fde-a946-45bd-a5d4-73843107fa5a)

`docker container ps -a`

![image](https://github.com/user-attachments/assets/32dc2490-8bb6-4f53-9305-87b0074628c9)

STEP 7 : Docker Deletion

`docker rm <container_id>`

![image](https://github.com/user-attachments/assets/7590556f-571c-4083-b2dc-b8249a548a1c)

STEP 8 : To pull Image from another source

`docker pull docker/getting-started`

![image](https://github.com/user-attachments/assets/296a7f0c-12e7-4b0c-91ae-444c9b90e548)

STEP 9 : Another comment to check Docker Images

`docker image ls`

![image](https://github.com/user-attachments/assets/d2131e71-4341-46b5-8d61-5edf5068a336)

`docker run docker/getting-started`

![image](https://github.com/user-attachments/assets/5df624c2-f469-4394-9cc6-3549861023c4)

ANOTHER WAY TO RUN THE DOCKER :

`docker run -d docker/getting-started`

![image](https://github.com/user-attachments/assets/2c0a084c-eda6-4032-9d6c-2685a3a92408)

`docker ps`

![image](https://github.com/user-attachments/assets/84a1d3d7-7949-4c5a-a876-d1ff8609bd14)

STEP 9 : Run a Web Application inside the Docker

`docker run -d -p 80:80 docker/getting-started`

`-p` means Publish or Port 

![image](https://github.com/user-attachments/assets/bbb5994d-e6dc-4d38-aa0e-d92f572e1739)

STEP 10 : To change Port

`-p host_port:container_port`

![image](https://github.com/user-attachments/assets/a864e7b5-348a-4e23-b3e9-5ffccaef4b35)

To run the Application on Browser

`localhost:50`

![image](https://github.com/user-attachments/assets/2ff15f4c-5f1a-4fba-91d1-c851b77db29a)

STEP 11 : Docker Login 

`docker login`

![image](https://github.com/user-attachments/assets/27473050-372f-41fd-9acc-7f3e33cf44c0)

STEP 12 : Docker Logout

`docker logout`

![image](https://github.com/user-attachments/assets/806eee84-4675-4079-9e22-ca47f58242a2)

STEP 13 : Writing python code

![image](https://github.com/user-attachments/assets/56c04421-e2d6-4045-964d-10d0e0c361f5)

Python Version Checking:

`python -V`

![image](https://github.com/user-attachments/assets/bc3246d1-6f24-4202-a51e-c6bc5beb9b20)

created simple python file and executed:

created `hello-world.py` file

Install `pip install flask` extension to execute

To execute file `python file-name`

BROWSER EXECUTION :

`localhost:5000`

![image](https://github.com/user-attachments/assets/ef763764-d8b3-4294-ae19-76b8b4e9c5bc)

`localhost:5000\getdetails`

![image](https://github.com/user-attachments/assets/f37cf568-dc7f-4279-9422-12d11c032994)








