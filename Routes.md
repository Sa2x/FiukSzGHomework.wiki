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