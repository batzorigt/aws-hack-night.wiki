Энэхүү семинараар Amazon ECS ашиглаж ачааллаас хамаарч автоматаар өргөсөж-нарийсдаг* серверийн бүл буюу кластер үүсгэж үзнэ.

\***Тооцоолох хүчин чадлыг ихэсгэж багасгах**: агшиж тэлэх чадвартай: scalable; нарийсгаж-өргөсгөх: scale in-scale out (horizontal scaling); намсгаж-өндөрсгөх: scale down-scale up (vertical scaling)

**Семинарын агуулга** 
1. Amazon ECS-ийн талаар товчхон
2. Серверийн бүл үүсгэх
3. Автоматаар агшиж тэлэх чадвар нэмэх 

**1. Amazon ECS-ийн талаар товчхон**

AWS дээр докержуулсан (чингэлэгжүүлсэн) апиликэишнийг ажиллуулах, docker container-ийн бүл үүсгэж, удирдах-скэил хийх ажиллагааг хөнгөвчилсөн сервис юм. Докер контэинерийг дараах 2 янзаар ажиллуулж (launch type) болно:
* Fargate (энэ удаад зөвхөн fargate ашиглана)
* EC2

**1.1 Ажиллах зарчим**

![](https://d1.awsstatic.com/diagrams/product-page-diagrams/product-page-diagram_ECS_1.86ebd8c223ec8b55aa1903c423fbe4e672f3daf7.png)
[[/images/outline.png]]

**2. Серверийн бүл үүсгэх**

**2.1 Нэгдүгээр алхам: \Container болон Task тодорхойлох**<br>
Докер иймэж, санах ойн хэмжээ, тооцоолох хүчин чадал, 
хаана байршуулахыг зааж өгнө. 
[[/images/step1.png]]

**2.2 Хоёрдугаар алхам: Сервис тодорхойлох**<br>
Хэдэн таск(контэинер) ажиллуулах, ачаалал тэнцвэржүүлэгч ашиглах эсэхийг тодорхойлж өгнө.
[[/images/step2.png]]

**2.3 Гуравдугаар алхам: Бүл тодорхойлох**
[[/images/step3.png]]

**2.4 Дөрөвдүгээр алхам: Хянах**
[[/images/step4.png]]

**2.5 Үүссэний дараа**
[[/images/cluster-view.png]]

**3. Автоматаар агшиж тэлэх чадвар нэмэх**
Сервисийг сонгоод update товчийг дарж дэлгэцэнд г
[[/images/update-cluster.png]]

IAM roles, security groups, load balancers, Amazon CloudWatch Events, AWS CloudFormation templates, and AWS CloudTrail logs.
Гүнзгийрүүлэн үзэх холбоос
* https://aws.amazon.com/ecs/