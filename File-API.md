
Common Error:
{"status":"error","msg":"Invalid method"}

![](https://e-portal-api-vinogautam.c9users.io/img/registry.PNG)
![](https://e-portal-api-vinogautam.c9users.io/img/registry_details.PNG)

##  1) POST: https://e-portal-api-vinogautam.c9users.io?action=create_file
data:

{"title": "ttt", "section": 1, "file_no": "py/3232/erwerw2323", "created_by": 1, "files": [{"name": "file1.png", "encode_data": "encode_data"}]}

O/p:

{"status":"success","data":1}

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