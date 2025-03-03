STEP 1:Created a `ml-model-file`

![image](https://github.com/user-attachments/assets/68769b86-9163-4b58-b668-29def3b0ea9d)

STEP 2: created a `personal-api.py`file

![Screenshot 2025-03-03 204932](https://github.com/user-attachments/assets/c70313d7-9fcf-4814-b28e-18d25fed693f)

STEP 3: Docker Build 

`docker build -t 22it050-personal-api .`

![Screenshot 2025-03-03 201859](https://github.com/user-attachments/assets/e81d208d-8e9e-4a13-be49-97f9f8c15953)

STEP 4 : To check docker login

`docker login`

![Screenshot 2025-03-03 201907](https://github.com/user-attachments/assets/eb77271d-9fd5-419a-b151-bbf02cbe4420)

STEP 5 : To check docker images

`docker images`

![Screenshot 2025-03-03 201916](https://github.com/user-attachments/assets/50566a1d-8a44-4616-abb2-c9789ea8b239)

STEP 6 :

`docker tag 22it050-personal-api tharshini27/22it050-personal-api:latest`

![Screenshot 2025-03-03 201925](https://github.com/user-attachments/assets/883de5a7-1c73-4aea-a1ed-d0d8b456dd05)

With using Image Id


docker tag <existing-image-id> tharshini27/22it050-personal-api:latest


![Screenshot 2025-03-03 201932](https://github.com/user-attachments/assets/ffcfc05b-e4e5-40c8-b08d-395eb6c6cef1)

SSTEP 7 : DOCKER PUSH - personal-api

`docker push tharshini27/22it050-personal-api:latest`

![Screenshot 2025-03-03 202126](https://github.com/user-attachments/assets/04ca8ceb-965c-463d-9aba-6a282533eee2)

STEP 8 : Building ml-model

`docker build -t 22it050-ml-model.`

![Screenshot 2025-03-03 202150](https://github.com/user-attachments/assets/6f030f38-95d0-46ee-a4ab-17f29b43c98f)

STEP 9 : DOCKER PUSH - ml-model

`docker push tharshini27/22it050-ml-model`

![Screenshot 2025-03-03 202217](https://github.com/user-attachments/assets/1ee6cac0-ca2b-4dbc-8455-df827b33277b)

STEP 10 : Docker compose

`docker compose up`

`docker compose up -d`

![Screenshot 2025-03-03 202342](https://github.com/user-attachments/assets/c0e3bc37-4b1d-4639-87be-695bf3a8000f)

STEP 11 : OUTPUT SCREENSHOTS 

Testing my docker image and my friend docker image 

![Screenshot 2025-03-03 201524](https://github.com/user-attachments/assets/9268ca71-7da8-46d6-a60e-d9d8aee01754)

![Screenshot 2025-03-03 201549](https://github.com/user-attachments/assets/9fb44fe3-397e-4882-988d-dcaf92fbb9ba)

![Screenshot 2025-03-03 201702](https://github.com/user-attachments/assets/8e7934d1-0c1a-4c81-b986-d1d2920f65e5)

![Screenshot 2025-03-03 201200](https://github.com/user-attachments/assets/d6588b41-e100-4f62-a639-2fcb8f003f01)


![Screenshot 2025-03-03 201255](https://github.com/user-attachments/assets/a87f0f6f-5f8f-4cb7-a019-4b707bb5268d)


![Screenshot 2025-03-03 201737](https://github.com/user-attachments/assets/6627120a-adea-487d-8b93-d3a456dc4bed)


![Screenshot 2025-03-03 194901](https://github.com/user-attachments/assets/dd701420-5316-4322-87d7-b0dc64a529df)















``