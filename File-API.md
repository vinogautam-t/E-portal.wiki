
Common Error:
{"status":"error","msg":"Invalid method"}

![](https://e-portal-api-vinogautam.c9users.io/img/registry.PNG)
![](https://e-portal-api-vinogautam.c9users.io/img/registrydetails.PNG)

##  1) POST: https://e-portal-api-vinogautam.c9users.io?action=create_file
data:

{"title": "ttt", "section": 1, "file_no": "py/3232/erwerw2323", "created_by": 1, "files": [{"name": "file1.png", "encode_data": "encode_data"}]}

O/p:

{"status":"success","data":1}

{"status":"error","msg":"Invalid credentials"}
***

##  2) GET: https://e-portal-api-vinogautam.c9users.io?action=dashboard_files&id=1


***

##  3) POST: https://e-portal-api-vinogautam.c9users.io?action=move_to_csr

Add post param with handle = add

{"notes": "Nfg fgdfgd", "updated_by":1, "id": 1}

O/p:

{"status":"success"}
***
##  4) POST: https://e-portal-api-vinogautam.c9users.io?action=(dr_confirmed/csr_confirmed/csr_rejected/dr_rejected/)

Add post param with handle = add

{"updated_by":1, "id": 1}

O/p:

{"status":"success"}
***
##  4) POST: https://e-portal-api-vinogautam.c9users.io?action=upload_order_copy

Add post param with handle = add

{"updated_by":1, "id": 1, files: [{"name": "file1.png", "encode_data": "encode_data"}]}

O/p:

{"status":"success"}
***

##  4) POST: https://e-portal-api-vinogautam.c9users.io?action=move_to_record_room

Add post param with handle = add

{"updated_by":1, "id": 1, "expiry": "YYYY-MM-DD"}

O/p:

{"status":"success"}
***

##  5) GET: https://e-portal-api-vinogautam.c9users.io?action=register_report&id=1

##  6) GET: https://e-portal-api-vinogautam.c9users.io/?action=single_register&id=1

##  7) GET: https://e-portal-api-vinogautam.c9users.io/?action=record_room_report
***