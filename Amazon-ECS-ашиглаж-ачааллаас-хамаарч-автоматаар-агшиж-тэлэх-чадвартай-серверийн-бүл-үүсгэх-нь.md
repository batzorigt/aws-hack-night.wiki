**Зорилго**

Amazon ECS ашиглаж ачааллаас хамаарч автоматаар өргөсөж-нарийсдаг*<br> 
серверийн бүл буюу кластер үүсгэж үзнэ.

[[/images/goal.png]]

_\* Тооцоолох хүчин чадлыг ихэсгэж багасгах талаар бичсэн болно. <br>Scalable: агшиж тэлэх чадвартай; Horizontal scaling (scale out/in): өргөсгөж/нарийсгах; <br>Vertical scaling (scale up/down): өндөрсгөж/намсгах<br><br>_

**Агуулга** 
1. Amazon ECS-ийн талаар товчхон
2. Серверийн бүл үүсгэх
3. Автоматаар агшиж тэлэх чадвар нэмэх<br><br>

**1. Amazon ECS-ийн талаар товчхон**

AWS дээр докержуулсан (чингэлэгжүүлсэн) апиликэишнийг ажиллуулах, docker container-ийн бүл үүсгэж, удирдах-скэил хийх ажиллагааг хөнгөвчилсөн сервис юм. Докер контэинерийг дараах 2 янзаар ажиллуулж (launch type) болно:
* Fargate (энэ удаад зөвхөн fargate ашиглана)
* EC2<br><br>

**1.1 Ажиллах зарчим**

![](https://d1.awsstatic.com/diagrams/product-page-diagrams/product-page-diagram_ECS_1.86ebd8c223ec8b55aa1903c423fbe4e672f3daf7.png)

**2. Серверийн бүл үүсгэх**

[[/images/outline.png]]

**2.1 Нэгдүгээр алхам: Container болон Task тодорхойлох**

Get started товчийг дарж докер иймэж, санах ойн хэмжээ, тооцоолох хүчин чадал, хаана байршуулахыг зааж өгнө. 

[[/images/get-started.png]]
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

3.4 Зохистой тохиргоо хийсэн үед доорх шиг ачааллаас хамаарч таскийн тоо өсч буурна.

[[/images/adjust-auto-scaling.png]][[/images/provisioning.png]][[/images/peak-load.png]][[/images/medium-load.png]][[/images/min-load.png]][[/images/cloudwatch-alarm.png]]

**Тус викид байгаа зургийг доорхоос авч ашигласан болно:**
1. https://aws.amazon.com/ecs/
2. https://github.com/awslabs/aws-cloudformation-templates/tree/master/aws/services/ECS

**Хэрэг болох холбоос**
1. https://github.com/Calliari/docker-intro
2. https://github.com/awslabs/aws-cloudformation-templates/tree/master/aws/services/ECS
3. https://docs.aws.amazon.com/AmazonECS/latest/developerguide/example_task_definitions.html
4. https://docs.docker.com/get-started/
5. https://aws.amazon.com/ecs/getting-started/
6. https://cloudonaut.io/eks-vs-ecs-orchestrating-containers-on-aws/