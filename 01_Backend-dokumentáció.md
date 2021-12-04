| **Rest Method**      | **EndPoint**       | **Comment** |
| -----------          | -----------    |-----------|
| GET              | /images      | list of images |
| GET       | /images/{imageid}     | image by id  |
| POST        | /images/new | add new image |
| PUT        | /images/edit/{imageid} | update image details by id  |
| DELETE | /images/del/{imageid} | delete image by id  |
| | | |
| GET | /images/{imageid}/comments | list of comments of image by id |
| POST | /images/{imageid}/comments/new | add new comment |
| DELET | /images/{imageid}/comments/del/{commentid} | delete comment by id |
| | | |
| GET | /profiles | list of profiles |
| GET | /profiles/{profileid} | profile by id |
| PUT | /profiles/edit/{profileid} | update profile by id |
| DELETE | /profiles/del/{profileid} | delete profile by id |
| | | |
| POST | /login | login | 
| POST | /register| register | 
| POST | /logout | logout | 


## Models

### Profile

* id : long   -> BE
* email : string   -> FE
* password : string  -> FE
* admin : bool  -> BE (hard code admin: email: admin@admin.com ; pw: password)

### Image

* id : long  -> BE
* name : string  -> FE
* caff_file : string -> FE (BE preview képet eltárolja, csak egy link a db-ben a frontend ezt a linket hívja) 
* uploaded_by : Profile -> FE
* created_by : string -> Parser
* created_at : date -> Parser
* comments : Array[Comment] -> FE

### Comment

* id : long  -> BE
* comment : string  -> FE
* created_by : Profile -> FE
* created_at : date -> BE
