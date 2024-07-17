## Part 1. Готовый докер 

+  `docker pull nginx`
     ![Alt text](picts/1.0.png)
+ `docker images`
    ![Alt text](picts/1.1.png)
+ `docker run -d [image_id|repository]`
    ![Alt text](picts/1.2.png)
+ `docker ps`
    ![Alt text](picts/1.3.png)
+ `docker inspect [container_id|container_name]`  
    ![Alt text](<picts/Снимок экрана 2024-07-17 в 18.05.37.png>)

+ По выводу команды определи и помести в отчёт размер контейнера, список замапленных портов и ip контейнера



+ `docker stop [container_id|container_name]` + `docker ps`
    ![Alt text](picts/1.4.png)

+ `по адресу localhost:80 доступна стартовая страница nginx`
    ![Alt text](picts/1.6.png)
+ `docker restart [container_id|container_name]`
    ![Alt text](picts/1.7.png)



![Alt text](picts/1.000.png)























































































 "ShmSize": 67108864,
  "ExposedPorts": {
                "80/tcp": {}
            }


  "IPAddress": "172.17.0.2",