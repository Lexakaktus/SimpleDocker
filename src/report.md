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

  ## Part 2. Операции с контейнером

+ `docker exec container_id cat /etc/nginx/nginx.conf`
    ![Alt text](picts/1.8.png)
+ `Создай на локальной машине файл nginx.conf` + Настрой в нем по пути /status отдачу страницы статуса сервера nginx
    ![Alt text](picts/1.9.png)
+ Перезапусти nginx внутри докер-образа через команду exec
    ![Alt text](picts/2.3.png)

+ Проверь, что по адресу `localhost:80/status `отдается страничка со статусом сервера nginx
    ![Alt text](picts/1.10.png)

+ Экспортируй контейнер в файл container.tar через команду export
    ![Alt text](picts/2.4.export.png)


+ Останови контейнер
    ![Alt text](picts/2.5.stop.png)

+ Удали образ через docker rmi [image_id|repository], не удаляя перед этим контейнеры
    ![Alt text](picts/2.6.removeImages.png)

+ Удали остановленный контейнер
    ![Alt text](picts/2.7.rmContainer.png)

+ Импортируй контейнер обратно через команду import
    ![Alt text](picts/2.8.import.png)
+ Запусти импортированный контейнер
    
    
+ Проверь, что по адресу localhost:80/status отдается страничка со статусом сервера nginx




## Part 3. Мини веб-сервер
