# Hi, I'm James
Welcome to MySQL Project!




Relational Database Management System

Operating system used: Linux Ubuntu
RDBMS type: MySQL

Before I proceed, let’s open the terminal from the Linux machine and type the following command to update the Ubuntu operating system:

1).  sudo apt update and hit enter

<img width="1361" height="381" alt="image" src="https://github.com/user-attachments/assets/25c91a14-f67b-47a4-af55-45df40d47ec0" />

2). Install MySQL by running the following command:
sudo apt install mysql-server  -y and hit enter
<img width="1129" height="668" alt="image" src="https://github.com/user-attachments/assets/f4a3d0c0-3995-4674-a1f7-06a645dbcbee" />





3). To ensure MySQL is running, type the command:
    sudo systemctl status mysql. Hit enter. We should see that MySQL is active and running.
    <img width="1120" height="359" alt="image" src="https://github.com/user-attachments/assets/d40edf12-00ed-4d21-a66d-0d816d60e0c9" />




4) Type clear to clear the terminal.
<img width="516" height="48" alt="image" src="https://github.com/user-attachments/assets/4c2a59f5-8c6a-46b1-963c-a9a6ecb63856" />



5). Run the Command sudo mysql and hit enter.

<img width="877" height="330" alt="image" src="https://github.com/user-attachments/assets/ea819d7d-a690-489d-9397-06bec2625997" />







6). Run the command show databases and hit enter. MySQL will show some default databases.

<img width="731" height="227" alt="image" src="https://github.com/user-attachments/assets/a66c4f16-fb19-49a0-8796-a4652e98a1f7" />



7). I will create the Companyxyz database that will store its users' data.
     Run Command create database Companyxyz; and press enter ( This command creates the companyxyz database).
     <img width="633" height="56" alt="image" src="https://github.com/user-attachments/assets/27227fda-3773-439e-acac-21c42633a995" />


8). Run the command "show database" and press Enter. This will display the company database (Companyxyz).

<img width="451" height="256" alt="image" src="https://github.com/user-attachments/assets/799caa2a-f0c8-40fb-9043-2d5ca37576d9" />




9). Now run the command use Companyxyz; and press enter.

<img width="451" height="53" alt="image" src="https://github.com/user-attachments/assets/5605d8ec-a537-4e4f-a0e3-1c0fcb3246d6" />





10). Now, let's create the table with fields and rows for the users' table by typing the following command below:

create table Users (
User_ID  Int
First_name varchar(50),
Last_Name varchar(50),
Computer_number int
);

<img width="559" height="165" alt="image" src="https://github.com/user-attachments/assets/a12d279a-82f1-4b10-9348-9a64911d0804" />







11) Let’s describe the users’ table.
      Describe Users;

<img width="633" height="232" alt="image" src="https://github.com/user-attachments/assets/4221e2d8-e565-486f-9890-c7f7618a9707" />





12). Now I will enter one record into the users’ table
run command insert into Users values  (123, “Jade”, “Doe”, “522145”);
<img width="633" height="73" alt="image" src="https://github.com/user-attachments/assets/e1c0b058-f5fe-4fa2-ab39-629b863e9962" />


13). Querying the database to retrieve records from the Users’ table
select * from Users;
<img width="633" height="171" alt="image" src="https://github.com/user-attachments/assets/ba12f053-340d-4f27-be62-1de01e143c30" />


14). Let’s add other records to the users’ table.
     insert into Users values (124, “John”,  “Doe”,  “523114”);

15). Select *from Users; 

<img width="633" height="143" alt="image" src="https://github.com/user-attachments/assets/84c9f28b-f077-4ae0-9760-90544790c521" />



















