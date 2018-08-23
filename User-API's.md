Common Error:
{"status":"error","msg":"Invalid method"}

![](https://e-portal-api-vinogautam.c9users.io/img/users.PNG)

##  1) POST: https://e-portal-api-vinogautam.c9users.io?action=login 
data:

{"username": "xxxx", "password": "pppp"}

O/p:

{"status":"success","data":{"id":n, "username": "user", "email": "email", "firstname": "FN", "lastname": "N"}}

{"status":"error","msg":"Invalid credentials"}
***

##  2) GET: https://e-portal-api-vinogautam.c9users.io?action=users


O/p:

{"status":"success","data":[{"id":n, "username": "user", "email": "email", "firstname": "FN", "lastname": "N"}]}

***

##  3) POST: https://e-portal-api-vinogautam.c9users.io?action=user_action
### A) Add 

Add post param with handle = add

{"handle":"add", "username": "user", email: "email", "firstname": "FN", "lastname": "N", "password": "pppp"}

O/p:

{"status":"success","data":1}
***
### B) Add 

Add post param with handle = edit

{"handle":"edit", "username": "user", email: "email", "firstname": "FN", "lastname": "N", "password": "pppp", "id": n}

O/p:

{"status":"success","data":1}
***
### C) Delete

Add post param with handle = delete

{"handle":"delete", "id": 1}

O/p:

{"status":"success","data":1}