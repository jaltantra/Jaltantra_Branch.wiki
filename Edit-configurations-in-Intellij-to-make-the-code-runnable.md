* Go to the file, invalidate caches, check all the checkboxes, and invalidate caches
* Make sure IntelliJ can access the Tomcat folder by typing the following command in the terminal : 

        sudo chmod -R 777 /opt/tomcat

* Now add configuration for tomcat in Intellij : 

![Screenshot from 2023-05-29 14-36-59](https://github.com/jaltantra/Jaltantra_Branch/assets/37910424/b0410f14-392f-4d8b-a413-cdb66e2b9114)

* In the above drop-down, go to edit configurations (Top right of screen).
* Go to add configuration by clicking on the + button on the top left of the screen and add Tomcat local server.
* Name it anything eg. Jaltantra
* Now go to configure in the application server section. 
* For tomcat home select /opt/tomcat as indicated in the below image
* For the tomcat base select /opt/tomcat  as indicated in the below image

![Screenshot from 2023-05-16 22-22-44](https://github.com/jaltantra/Jaltantra_Branch/assets/37910424/464a4158-9202-4edd-87a4-cdd252425be7)

* Now in the URL section write: localhost:8091/jaltantra
* In the port section write 8091, Tomcat runs on 8080, so pick any other valid port.
* Now in the Before Launch section click on +, select build artifacts and select Jaltantra(refer to the below image).
* Click on ok and go to edit configuration again and select JalTantra.
* Go to the Deployment section, click on the + button, and select Jaltantra.
* In the application context tab write: /jaltantra. (Refer to the below images)

![Screenshot from 2023-05-23 22-33-47](https://github.com/jaltantra/Jaltantra_Branch/assets/37910424/6064a9d5-2489-49f4-85c2-9d9552079669)

![Screenshot from 2023-05-16 22-24-36](https://github.com/jaltantra/Jaltantra_Branch/assets/37910424/e9df4ac5-7efd-4dcc-8466-c0f1145be0b2)

![Screenshot from 2023-05-23 22-36-04](https://github.com/jaltantra/Jaltantra_Branch/assets/37910424/e496507f-e141-4524-bdff-ea3cc94e8fe7)


