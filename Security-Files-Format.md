The security files are saved in a directory called 'Security' on each database directory. Each database contains a Security directory with 2 (or more) files in it.

***

> Admin is global, and it has all the privileges for all the tables in de DB. If the user is admin, no privileges will be cheked and the user will be able to do any action in the DB.


***

### **File:**
NovaBD/DB/_DB_Name_/**Security**

## **_security_profile_name_.txt**
* _security_profile_name
* _Privilege_Name_, _table_name_;
* DELETE, Table1;
* DELETE, Table2;
* INSERT, Table1;
* ...


## **users.txt**
* _users_
* _User_Name_, _Password_, _security_profile_;
* user1, 1234, admin;
* user2, 4321, security_profile_1;
* ...
