## Part 1. Готовый докер 

+  Возьми официальный докер-образ с nginx и выкачай его при помощи docker pull.
     ![Alt text](picts/1.0.png)
+ Проверь наличие докер-образа через docker images.
    ![Alt text](picts/1.1.png)
+ Запусти докер-образ через docker run -d [image_id|repository].
    ![Alt text](picts/1.2.png)
+ Проверь, что образ запустился через docker ps.
    ![Alt text](picts/1.3.png)
+ Посмотри информацию о контейнере через docker inspect [container_id|container_name].  
    ![Alt text](<picts/Снимок экрана 2024-07-17 в 18.05.37.png>)

+ По выводу команды определи и помести в отчёт размер контейнера , список замапленных портов и ip контейнера
    "ShmSize": 67108864,
    ![Alt text](picts/1.000.png)
    "IPAddress": "172.17.0.2",

+ Останови докер контейнер через docker stop [container_id|container_name]. Проверь, что контейнер остановился через docker ps.
    ![Alt text](picts/1.4.png)

+ Проверь, что в браузере по адресу localhost:80 доступна стартовая страница nginx.
    ![Alt text](picts/1.6.png)
+ Перезапусти докер контейнер через docker restart [container_id|container_name].
    ![Alt text](picts/1.7.png)


  ## Part 2. Операции с контейнером

+ Прочитай конфигурационный файл nginx.conf внутри докер контейнера через команду exec.`docker exec [container_id] cat /etc/nginx/nginx.conf`
    ![Alt text](picts/1.8.png)
+ Создай на локальной машине файл nginx.conf + Настрой в нем по пути /status отдачу страницы статуса сервера nginx
    ![Alt text](picts/1.9.png)

+ Скопируй созданный файл nginx.conf внутрь докер-образа через команду docker cp.
    ![Alt text](picts/cp.png)

+ Перезапусти nginx внутри докер-образа через команду exec
    ![Alt text](picts/2.3.png)

+ Проверь, что по адресу `localhost:80/status `отдается страничка со статусом сервера nginx
    ![Alt text](picts/1.10.png)

+ Экспортируй контейнер в файл container.tar через команду export
    ![Alt text](picts/2.4.export.png)

+ Останови контейнер `docker stop [container id]`
    ![Alt text](picts/2.5.stop.png)

+ Удали образ через docker rmi [image_id|repository], не удаляя перед этим контейнеры
    ![Alt text](picts/2.6.removeImages.png)

+ Удали остановленный контейнер
    ![Alt text](picts/2.7.rmContainer.png)

+ Импортируй контейнер обратно через команду import
    ![Alt text](picts/2.8.import.png)
+ Запусти импортированный контейнер
    ![Alt text](picts/run_it.png)
    
+ Проверь, что по адресу `localhost:80/status` отдается страничка со статусом сервера nginx
    ![Alt text](picts/1.10.png)



## Part 3. Мини веб-сервер

+ Напиши мини-сервер на C и FastCgi, который будет возвращать простейшую страничку с надписью Hello World!. 
    ![Alt text](picts/miniserv.png)

+ Запусти написанный мини-сервер через spawn-fcgi на порту 8080. 
    ![Alt text](picts/3.2.png)

+ Напиши свой nginx.conf, который будет проксировать все запросы с 81 порта на 127.0.0.1:8080.
    ![Alt text](picts/part3.ws1.3.1nginx.nano.png)

+ Проверь, что в браузере по localhost:81 отдается написанная тобой страничка.
    ![Alt text](picts/part3.ws1.4.Localhost.png)
+ Положи файл nginx.conf по пути ./nginx/nginx.conf (это понадобится позже).



## Part 4. Свой докер

+ Напиши свой докер-образ.
    ![Alt text](picts/part4.ws1.1Dockerfile(ssh).png)

+ Собери написанный докер-образ через docker build при этом указав имя и тег. 
    ![Alt text](picts/part4.ws1.2build-t.png)

+ Проверь через docker images, что все собралось корректно.
    ![Alt text](picts/part4.ws1.3.images.png)

+ Запусти собранный докер-образ с маппингом 81 порта на 80 на локальной машине и маппингом папки ./nginx внутрь контейнера по адресу, где лежат конфигурационные файлы nginx'а (см. Часть 2).
    ![Alt text](picts/4.4.png)
+ Проверь, что по localhost:80 доступна страничка написанного мини сервера.
![Alt text](<picts/Снимок экрана 2024-07-22 в 02.37.27.png>)

+ Допиши в ./nginx/nginx.conf проксирование странички /status, по которой надо отдавать статус сервера nginx.
    ![Alt text](picts/part4.ws1.6.conf.nano.png)

+ Перезапусти докер-образ.
+ Проверь, что теперь по localhost:80/status отдается страничка со статусом nginx.
    ![Alt text](<picts/Снимок экрана 2024-07-22 в 02.39.15.png>)


## Part 5. Dockle

+ Просканируй образ из предыдущего задания через dockle [image_id|repository]. 
    ![Alt text](picts/5.1.png)

+ Исправь образ так, чтобы при проверке через dockle не было ошибок и предупреждений.
    ![Alt text](picts/5.2.png)


## Part 6. Базовый Docker Compose

+ Напиши файл docker-compose.yml
+ Замапь 8080 порт второго контейнера на 80 порт локальной машины.
    ![Alt text](picts/6.1.nano.png)

+ Останови все запущенные контейнеры.
    ![Alt text](picts/6.2.sudodockerps.png)

+ Собери и запусти проект с помощью команд `docker-compose build` и `docker-compose up`.

    + ![Alt text](picts/6.3.build.png)
    + ![Alt text](picts/6.5.png)

+ Проверь, что в браузере по localhost:80 отдается написанная тобой страничка, как и ранее.
  + ![Alt text](picts/6.6.png)


