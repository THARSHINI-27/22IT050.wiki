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

