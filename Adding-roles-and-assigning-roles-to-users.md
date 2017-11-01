This is the way to manually add roles & assign roles to users using PostgreSQL (but any SQL database will work, the syntax might be different for other programs). 
------------------------
We will implement this feature on the website, but for now you can use these commands for testing purposes

INSERT INTO public."AspNetUserRoles" VALUES ('<<user_id>>', '<<role_id>>');

***user_id can be found in the user table after a user is created**
-----------------------------------
INSERT INTO public."AspNetUserRoles" VALUES (<<role_id>, '<<role_name>>', '<<role_name>>', '<<role_name>>');

-------------------------------------
