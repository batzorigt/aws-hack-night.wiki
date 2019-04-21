Өнөөдрийн семинараар хамтдаа Amazon ECS ашиглаж ачааллаас хамаарч автоматаар агшиж-тэлдэг серверийн бүл буюу кластер үүсгэж үзнэ.

**Семинарын агуулга** 
* Amazon ECS-ийн талаар товч ойлголт авах
* Amazon ECS-ээр серверийн бүл үүсгэх
* Үүсгэсэн бүлээ автоматаар агшиж тэлэх боломжтой болгох 

**Amazon ECS**

AWS дээр контэинержуулсан апиликэишнийг ажиллуулах, docker container-ийн бүл үүсгэж, скэил хийх ажиллагааг хөнгөвчилсөн сервис юм. Докер контэинерийг дараах 2 янзаар ажиллуулж (launch type) болно:
* Fargate (энэ удаад зөвхөн fargate ашиглах болно)
* EC2

**Ажиллах зарчим**

![](https://d1.awsstatic.com/diagrams/product-page-diagrams/product-page-diagram_ECS_1.86ebd8c223ec8b55aa1903c423fbe4e672f3daf7.png)
[[/images/outline.png]]

Эхний алхам: Container & Task
[[/images/step2.png]]

Гүнзгийрүүлэн үзэх холбоос
* https://aws.amazon.com/ecs/