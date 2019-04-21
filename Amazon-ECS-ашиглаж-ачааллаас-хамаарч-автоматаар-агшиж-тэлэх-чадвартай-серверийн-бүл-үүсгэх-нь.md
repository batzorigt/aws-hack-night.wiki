Энэхүү семинараар Amazon ECS ашиглаж ачааллаас хамаарч автоматаар өргөсөж-нарийсдаг* серверийн бүл буюу кластер үүсгэж үзнэ.

_\* Тооцоолох хүчин чадлыг ихэсгэж багасгах талаар бичсэн болно. Scalable: агшиж тэлэх чадвартай; horizontal scaling (scale out/in): өргөсгөж/нарийсгах; vertical scaling (scale up/down): өндөрсгөж/намсгах<br><br>_

**Семинарын агуулга** 
1. Amazon ECS-ийн талаар товчхон
2. Серверийн бүл үүсгэх
3. Автоматаар агшиж тэлэх чадвар нэмэх<br><br>

**1. Amazon ECS-ийн талаар товчхон**

AWS дээр докержуулсан (чингэлэгжүүлсэн) апиликэишнийг ажиллуулах, docker container-ийн бүл үүсгэж, удирдах-скэил хийх ажиллагааг хөнгөвчилсөн сервис юм. Докер контэинерийг дараах 2 янзаар ажиллуулж (launch type) болно:
* Fargate (энэ удаад зөвхөн fargate ашиглана)
* EC2<br><br>

**1.1 Ажиллах зарчим**

![](https://d1.awsstatic.com/diagrams/product-page-diagrams/product-page-diagram_ECS_1.86ebd8c223ec8b55aa1903c423fbe4e672f3daf7.png)<br><br>

**2. Серверийн бүл үүсгэх**

[[/images/outline.png]]<br><br>
**2.1 Нэгдүгээр алхам: Container болон Task тодорхойлох**

Докер иймэж, санах ойн хэмжээ, тооцоолох хүчин чадал, хаана байршуулахыг зааж өгнө. 

[[/images/step1.png]]

**2.2 Хоёрдугаар алхам: Сервис тодорхойлох**

Хэдэн таск(контэинер) ажиллуулах, ачаалал тэнцвэржүүлэгч ашиглах эсэх, гаднаас ямар портоор хандаж болох зэргийг тодорхойлж өгнө.

[[/images/step2.png]]

**2.3 Гуравдугаар алхам: Бүл тохируулах**

[[/images/step3.png]]

**2.4 Дөрөвдүгээр алхам: Хянах**

Оруулсан утгууд зөв эсэхийг шалгаад, create товчийг дарна.

[[/images/step4.png]]

**2.5 Бүл үүссэний дараа**

Бүл амжилттай үүссэн бол иймэрхүү дэлгэц харагдна. 

[[/images/result.png]]

**3. Автоматаар агшиж тэлэх чадвар нэмэх**

3.1 Сервисийг сонгоод update товчийг дарна.

[[/images/update-cluster.png]]

3.2 **Step 3: Set Auto Scaling (optional)** хүртэл гүйлгэж, зураг дээр үзүүлсэн утгуудыг оруулна.

[[/images/update-service.png]]

3.3 Add scaling policy товчийг дарж, зураг дээрх шигээр тохируулна.

[[/images/scale-out-policy.png]][[/images/scale-out-action.png]][[/images/scale-in-policy.png]][[/images/scale-in-action.png]][[/images/scaling-policy-result.png]][[/images/scaling-policy-review.png]][[/images/update-service-result.png]]

3.4 Зохистой тохиргоо хийсэн үед доорх шиг ачаалал нэмэгдвэл таскийн тоо өсч буурна.

[[/images/adjust-auto-scaling.png]][[/images/provisioning.png]][[/images/peak-load.png]][[/images/medium-load.png]][[/images/min-load.png]][[/images/cloudwatch-alarm.png]]
 
IAM roles, security groups, load balancers, Amazon CloudWatch Events, AWS CloudFormation templates, and AWS CloudTrail logs.
Гүнзгийрүүлэн үзэх холбоос
* https://aws.amazon.com/ecs/