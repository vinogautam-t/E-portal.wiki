Common Error:
{"status":"error","msg":"Invalid method"}

![](https://e-portal-api-vinogautam.c9users.io/img/users.png)

##  1) POST: https://e-portal-api-vinogautam.c9users.io?action=login 
data:

{"username": "xxxx", "password": "pppp"}

O/p:

{"status":"success","data":{"id":n, "username": "user", email: "email", "firstname": "FN", "lastname": "N"}}

{"status":"error","msg":"Invalid credentials"}
***

##  2) POST: https://e-portal-api-vinogautam.c9users.io?action=users


2A) data:

{"username": "xxxx", "password": "pppp"}

O/p:

{"status":"success","data":{"id":n, "username": "user", email: "email", "firstname": "FN", "lastname": "N"}

{"status":"error","msg":"Invalid credentials"}
***

##  2) POST: https://e-portal-api-vinogautam.c9users.io?action=user_action
data:

{"username": "xxxx", "password": "pppp"}

O/p:

{"status":"success","data":{"id":n, "username": "user", email: "email", "firstname": "FN", "lastname": "N"}

{"status":"error","msg":"Invalid credentials"}