最近学习C++，看了一个课程里面有一个练习项目是用控制台实现机房预约管理系统，我用Qt+Sqlite对这个项目进行了实现，一方面是练习刚学习的Qt，另一方面是用这个小型项目练习完整开发一个系统的能力。开发环境是Qt+VS2015，实现步骤如下：
# 1. 功能设计
首先分析需求，画出草图，其中大部分都已实现，小部分在具体实现的过程中有所改动。
![image](https://user-images.githubusercontent.com/13534121/174048469-64944580-46a1-4f90-8bf4-acf0f8da4f58.png)
# 2. 界面设计
根据分析出的功能进行界面设计，只是画出了大部分的构思，细节根据具体情况仍然有所修改。
![image](https://user-images.githubusercontent.com/13534121/174049739-b0f60764-6bb6-4b5a-80bf-a7ec499be7a8.png)
![image](https://user-images.githubusercontent.com/13534121/174049777-1e53c463-6654-47f2-8c36-cbef8577b19b.png)
![image](https://user-images.githubusercontent.com/13534121/174049834-994f8589-fa9a-4b78-9506-4cd62eac43a5.png)

管理员界面：

![image](https://user-images.githubusercontent.com/13534121/174049990-e2dfc813-43c4-4982-92da-d0378751413c.png)

管理学生帐户（管理教师帐户与此相同）：

![image](https://user-images.githubusercontent.com/13534121/174051670-6f154f94-bb4d-4c41-8601-d431fef48355.png)

管理预约清单界面：

![image](https://user-images.githubusercontent.com/13534121/174053201-43f87443-0dbc-4e8f-bb7e-c273b35fc824.png)

管理机房界面（简化处理，仅显示）：

![image](https://user-images.githubusercontent.com/13534121/174053300-e17911fd-444d-497d-9508-a56ec52c8f58.png)

# 3.数据库设计
![image](https://user-images.githubusercontent.com/13534121/174053752-e69c7dfb-f97a-41cc-ad04-1b5eccbc89da.png)
![image](https://user-images.githubusercontent.com/13534121/174053919-7c841177-1d3c-4e9b-bc72-be3c0b0d8047.png)

在这些表的基础上创建了一个视图，用来显示预约信息给用户：

![image](https://user-images.githubusercontent.com/13534121/174054149-422034fe-90e6-4ade-8e70-fd1ae1cd973a.png)
![image](https://user-images.githubusercontent.com/13534121/174054369-5cc86fa8-d8d4-4a50-ba76-ff653efb0bbd.png)

# 4.类图

用StarUml画出类图，然后自动生成代码

![image](https://user-images.githubusercontent.com/13534121/174054974-0967f808-1efa-4c2b-ad32-36f6f6cdf898.png)

