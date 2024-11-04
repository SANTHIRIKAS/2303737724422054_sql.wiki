1)
create table student(
  id int primary key,
  name varchar(30),
  gpa decimal(2,2));
![1000068818](https://github.com/user-attachments/assets/8d863714-7260-4ec4-8871-268000ef276e)
2)
ALTER table student add department varchar(10);
![1000068821](https://github.com/user-attachments/assets/3bd4e39b-f42b-4a9b-a0d5-1ece6df4c6e9)
3)
ALTER table student drop department;
![1000068823](https://github.com/user-attachments/assets/352c833c-d934-460c-a0bf-09ce7f569b6d)
4)
insert into student values(1,"Abi",8.05);
 insert into student values(2,"Anand",8.90);
 insert into student values(3,"Santhiya",8.42);
![1000068825](https://github.com/user-attachments/assets/a578d615-9908-4e68-ad47-d8ab674749f6)
5)
insert into student values(4,"venu",9.0),(5,"Rathika",7.1),(6,"Durka",8.2);
![1000068827](https://github.com/user-attachments/assets/61763c75-feda-4527-be54-5c8bc43496b1)
6)
insert into student(id,name) values(9,"Sneka
![1000068829](https://github.com/user-attachments/assets/b2dea35a-b529-49e3-8e4b-69b91c184b2c)
");
7)
select *from student;
![1000068832](https://github.com/user-attachments/assets/03f0b25a-0e83-4a6e-b4b6-25df42cbca2b)
8)
create table employee(
emp_id int,
ename varchar(20),
job varchar(30),
salary int);
insert into employee values(1,'Anb','Teacher',55000);
insert into employee values(2,'Deepika','Engineer',80000);
insert into employee values(3,'Santhiriks','HR',90000);
insert into employee values(4,'Roja','CEO',95000);
insert into employee values(5,'Priyanka,'Manager',58000);
insert into employee values(6,'Dharshini','Dentist',60000);
insert into employee values(7,'Srimathi','HR',85000);
insert into employee values(8,'Rithanya,'Professor',92000);
insert into employee values(9,'Karthika
![1000068834](https://github.com/user-attachments/assets/c17f1087-dddc-45b1-a227-b51a9aaa0dca)
','Manager',57000);
insert into employee values(10,'Sweetha','CEO',95000);
![1000068834](https://github.com/user-attachments/assets/79434efe-84f6-419f-aafb-db3b99f6954a)
9)
select * from employee
where ename="Karthika";
![1000068837](https://github.com/user-attachments/assets/befe9082-a37b-4f60-b461-b51f979b2f0a)
10)
select * from employee
where ename<>"Karthika";
![1000068839](https://github.com/user-attachments/assets/a44f9644-3689-49af-bd30-252947cc1162)
11)
select emp_id,ename from employee
where ename<>"Karthika";
![1000068841](https://github.com/user-attachments/assets/a8c434aa-5d41-4d69-9dcb-8d46bea6595c)
12)
select * from employee
where salary>80000;
![1000068843](https://github.com/user-attachments/assets/b3d4f11e-f0d6-43d4-bb9a-6a67b8c3ca50)
13)
select * from employee
where salary<60000 and job="Manager";
![1000068845](https://github.com/user-attachments/assets/7b250246-c31a-4507-b1a7-f9b6bee056d0)
14)
select * from employee
where job="Teacher"or job="Manager";
![1000068847](https://github.com/user-attachments/assets/9c6f6697-659e-42fc-b6c0-b3a0a1678a13)
15)
select * from employee
where job in ("Teacher","HR");
![1000068849](https://github.com/user-attachments/assets/010181ba-9668-4138-952c-eee8b9fc2a97)
16)
select * from employee
where job NOT IN ("CEO","HR");
![1000068851](https://github.com/user-attachments/assets/4542fb4e-1af3-46d2-891d-5937f06351f0)
17)
select * from employee
where salary between 50000 and 80000;
![1000068853](https://github.com/user-attachments/assets/43ac75ba-f182-4b9a-bf95-cc57af5d15aa)
18)
select * from employee
limit 8;
![1000068855](https://github.com/user-attachments/assets/eab944bd-fa1d-404e-8b84-079bf14c1b59)
19)
select * from employee
where ename like 'D%';
![1000068855](https://github.com/user-attachments/assets/c86eb414-c99e-4455-8851-2d2d9878c6e7)
20)
select * from employee
where ename not like 'D%';
![1000068857](https://github.com/user-attachments/assets/78c0ab56-874d-4e33-b280-a716761055d7)
21)
select * from employee
where ename  like 'A%S';
![1000068855](https://github.com/user-attachments/assets/eab0d59a-8bc1-4cef-9605-b693a150bd86)
22)
select * from employee
where ename  like '%i%';
![1000068859](https://github.com/user-attachments/assets/13984548-453b-4568-a3bd-03b3b2a4706d)
23)
select * from employee
where ename  like '__i%';
![1000068855](https://github.com/user-attachments/assets/222e1198-8a73-42ba-808c-67c24da05126)
24)
update employee set job="scientist";
![1000068855](https://github.com
![1000068851](https://github.com/user-attachments/assets/3b2d2bcd-1b86-46fc-b3bb-3371509097f5)
/user-attachments/assets/e46d543e-6443-4818-9d7d-46348087fe1c)
25)
update employee set job="Scientist" where job="Dentist";
![1000068851](https://github.com/user-attachments/assets/99897172-1b2e-4587-b50b-194a5c8fda42)
26)
delete from employee where emp_id=10;
![1000068851](https://github.com/user-attachments/assets/5cfe26e8-1447-4b81-a361-1dbd27d4565f)
27)
select distinct job from employee;
![1000068861](https://github.com/user-attachments/assets/c40a1d60-67f1-4e48-9777-fde974856f71)
28)
select * from employee
order by ename;
![1000068863](https://github.com/user-attachments/assets/df59dd7c-d95e-44c0-914a-35835deb9c4f)
29)
select * from employee
order by salary desc;
![1000068865](https://github.com/user-attachments/assets/58d33e79-434e-4a1c-83a9-bb5399a1a321)
30)
select * from employee
order by job ,salary;
![1000068867](https://github.com/user-attachments/assets/6817bee2-3a11-42f0-b5df-504773f89107)
31)
select * from employee
where job="HR"
order by salary;
![1000068863](https://github.com/user-attachments/assets/4fc7d51d-f637-400c-b5d9-f22b52656d39)
32)
select * from employee
order by job;
![1000068867](https://github.com/user-attachments/assets/314cc58d-e235-4eb1-8e54-79141cb202e0)
33)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END);
![1000068867](https://github.com/user-attachments/assets/bb30f8c6-08bc-4a7b-984b-0b1f719bc3f2)
34)
select * from employee
order by (case job
         when "CEO" THEN 1
         WHEN "HR" THEN 2
         WHEN "Scientist" THEN 3
         WHEN "Engineer" THEN 4
         WHEN "Professor" THEN 5
         WHEN "Manager" THEN 6
         ELSE 10
         END),ename;
![1000068867](https://github.com/user-attachments/assets/752467ed-f732-4ce0-a660-c22d8259fe37)
35)
select count(*) from employee;
![1000068869](https://github.com/user-attachments/assets/82cdb82b-a2ef-49e7-bd21-e0f8782b3138)
36)
select count(*)total_employees from employee;
![1000068871](https://github.com/user-attachments/assets/288dae8f-7760-4e22-8932-bd2774154377)
37)
select COUNT(*)TOTAL_HR from employee
where job="HR";
![1000068873](https://github.com/user-attachments/assets/8fdd7ea2-f780-4ed3-8532-d8fcd7201728)
38)
select avg(salary) from employee 
where job="HR";
![1000068875](https://github.com/user-attachments/assets/10195cb9-6ad6-4394-9b4e-cf0522c3f585)
39)
select sum(salary) from employee 
where job="Manager";
![1000068878](https://github.com/user-attachments/assets/8e3c4379-09be-440e-b90e-64fa3b7a6557)
40)
select max(salary) from employee;
![1000068880](https://github.com/user-attachments/assets/eec5af16-4199-486e-ae8a-54bbc01b2c17)
41)
select min(salary) from employee;
![1000068882](https://github.com/user-attachments/assets/ed2a13af-3793-4cd8-b7a8-e70ace9fc6b5)
42)
select ename,format(salary,0) salary from employee;
![1000068884](https://github.com/user-attachments/assets/e95bc44a-c167-448f-856b-8d9e782916a6)
43)
select ucase(ename) name,salary from employee;
44)select ename,char_length(ename) char_count from employee;
45)
select ename,concat("Rs",salary) from employee;
46)
select ename,left(job,3) from employee;
47)
alter table employee add column hire_date date;
![1000068867](https://github.com/user-attachments/assets/06f9a308-b15d-43ab-b0b8-a9a3bd96f29e)
48)
update employee set hire_date="2005-03-25";
![1000068887](https://github.com/user-attachments/assets/9ab8a028-1116-42cf-9dc4-eca20582be7a)
49)
update employee set hire_date="2012-02-17"
where job="Manager";
![1000068889](https://github.com/user-attachments/assets/209992b5-d702-47f8-be10-2adc1e98f8e3)
50)
select now();
to display current time
51)
select date();
![1000068891](https://github.com/user-attachments/assets/7872080f-1790-4a95-a9b8-7d1ddb8c78d4)
52)
select date_format(date(),"%d/%m/%y");
to format the date as date/month/year
53)
select datediff(curdate(),"2017-01-11");
54)
select date_add(curdate(),interval 1 day)as"After one day";
select date_add(curdate(),interval 1 week)as"After one week";
55)
select job,avg(salary) from employee group by job;
![1000068893](https://github.com/user-attachments/assets/d0218c37-598f-4105-a5e6-7f91233d90dd)
56)
select job,count(emp_id) from employee group by job;
![1000068895](https://github.com/user-attachments/assets/a3ffdc22-41ef-49b9-9710-7329a95504b8)
57)
select job,salary from employee group by job;
![1000068897](https://github.com/user-attachments/assets/ddaad7a1-611f-4e0a-bbac-93e523a27bc2)
58)
select job,ename from employee group by job;
![1000068899](https://github.com/user-attachments/assets/40f03469-d140-470d-8488-4a6a3b19caef)
59)
select job,count(emp_id) from employee group by job
having count(emp_id)>1;
![1000068901](https://github.com/user-attachments/assets/9c1f19e9-0c4c-4c3e-8ccb-7d813b3760a0)
60)
select job,count(emp_id) from employee group by job
having count(emp_id)>1
order by job;
![1000068903](https://github.com/user-attachments/assets/8b92beb2-31b1-4d01-b99a-0a977e603f85)
61)
select job,count(emp_id) from employee where salary>80000 group by job
having count(emp_id)>1
order by job;
![1000068903](https://github.com/user-attachments/assets/465c48e7-3fe8-4461-99b0-37aa54ee7df2)
62)
create table employee(
emp_id int AUTO_INCREMENT,
ename varchar(20) not null,
job varchar(30) default 'unassigned',
salary int,
pan varchar(30) unique,
check (salary>50000)
);
![1000068905](https://github.com/user-attachments/assets/c58874c8-fc2b-47e9-afbd-ac2aac76f1d3)
63)
alter table employee
modify ename varchar(30) not null;
64)
alter table employee
alter job set default 'unassigned';

65)
alter table employee
alter job drop default;

66)
alter table employee
add constraint check_salary check (salary>50000);

**FOREIGN KEY**
67)
CREATE table branch(
  branch_id int primary key,
  br_name varchar(30) not null,
  addr varchar(150));
insert into Branch values(1,'Salem','17,AST COMPLEX'),(2,'Namakkal','7,Nehru stree'),(3,'Theni','28,Rajaji colony');
![1000068907](https://github.com/user-attachments/assets/80c9eb60-3a25-4027-bab8-62d84e92923d)
68)
create table employee(
emp_id int ,
ename varchar(20),
job varchar(30),
salary int,
branch_id int,
constraint fr_branchid foreign key(branch_id) references branch(branch_id)
);
insert into employees values(1,'Priya','Teacher',55000,2);
insert into employees values(2,'Boomika','Engineer',80000,3);
insert into employees values(3,'Mathi','HR',90000,1);
insert into employees values(4,'Roja','CEO',95000,2);
insert into employees values(5,'Praga','Manager',58000,3);
insert into employees
values(6,'Deepa','Dentist',60000,1);
insert into employees values(7,'Sandhiya','HR',85000,2);
insert into employees values(8,'Reethu','Professor',92000,3);
insert into employees values(9,'Shree','Manager',57000,2);
insert into employees values(10,'Gopika','CEO',95000,3);
![1000068909](https://github.com/user-attachments/assets/b8ecad0
![1000068909](https://github.com/user-attachments/assets/1bd29cc1-095d-4240-9294-5df9527b42ca)

**INDEX**

69)
create index name_index on employee(ename);
creating index

70)
alter table 
drop index name_index;

**ON DELETE**

71)
delete from Branch where branch_id=2;

**JOINS**
72)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
![1000068909](https://github.com/user-attachments/assets/6a551f67-fe97-455a-9d36-6d5854e53fb5)
73)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee inner join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000068909](https://github.com/user-attachments/assets/d6a45ff9-4c39-4180-b7c0-7878ec9f31ad)
74)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee left join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
75)
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee cross join Branch
on employee.branch_id=branch.branch_id order by employee.emp_id;
![1000068909](https://github.com/user-attachments/assets/4f113cac-9295-4c80-a9f5-9fac23178853)
76)
select b.br_name,count(e.emp_id)
from branch as b join employee as e
on b.branch_id =e.branch_id 
group by e.branch_id;
![1000068897](https://github.com/user-attachments/assets/341aef5a-970c-49b7-a678-7a3e9ff87d50)
77)
select * from employee
where branch_id=(select branch_id from branch where br_name='Salem');
![1000068893](https://github.com/user-attachments/assets/ee83fc61-3bb6-472b-9202-954e5e4d69a7)
78)
select * from employee
where salary=(select min(salary) from employee);
![1000068880](https://github.com/user-attachments/assets/72b0228d-9e0b-4766-a2b8-d1c85cba30aa)
79)
select branch_id,br_name from branch
where exists (select * from employee where job = "Manager" and branch.branch_id=employee.branch_id);
![204455](https://github.com/user-attachments/assets/f8a0fd5c-5d4f-4850-aa41-4861f55af703)
80)
select * from branch 
where branch_id= any(
select branch_id from employee  where salary >60000);

81)
select * from employee
where branch_id<>all(
select * from branch 
where br_name="salem");

**VIEWS**

82)
CREATE VIEW emp_br as 
SELECT employee.emp_id,employee.ename,employee.job,branch.br_name from employee join Branch
on employee.branch_id=branch.branch_id;
select * from emp_br;
![2211105731](https://github.com/user-attachments/assets/b6cd46d6-ea1b-4712-a67e-f716d2038338)
83)
select * from emp_br
where job ="Manager";
![1132205838](https://github.com/user-attachments/assets/8ab1807a-d995-4fbf-ad90-404c3c2e06d5)
84)
drop view emp_br;

