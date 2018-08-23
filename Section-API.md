Common Error:
{"status":"error","msg":"Invalid method"}

![](https://e-portal-api-vinogautam.c9users.io/img/sections.PNG)

##  1) GET: https://e-portal-api-vinogautam.c9users.io?action=sections


O/p:

{"status":"success","data":[{"id":n, "name": "type"}]}

***

##  3) POST: https://e-portal-api-vinogautam.c9users.io?action=section_action
### A) Add 

Add post param with handle = add

{"handle":"add", "name": "user", "type": "section/recordroom"}

O/p:

{"status":"success","data":1}
***
### B) Add 

Add post param with handle = edit

{"handle":"edit", "name": "user", "type": "section/recordroom", "id": n}

O/p:

{"status":"success","data":1}
***
### C) Delete

Add post param with handle = delete

{"handle":"delete", "id": 1}

O/p:

{"status":"success","data":1}