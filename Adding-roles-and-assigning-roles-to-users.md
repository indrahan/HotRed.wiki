This is the way to manually add roles & assign roles to users using PostgreSQL (but any SQL database will work, the syntax might be different for other programs). 

We will implement this feature on the website, but for now you can use these commands for testing purposes
***
**First create a user following the steps on the website, after doing that find your user_id in the AspNetUsers table**

> INSERT INTO public."AspNetRoles" VALUES ('role_id', 'role_name', 'role_name', 'role_name');

> INSERT INTO public."AspNetUserRoles" VALUES ('user_id', 'role_id');

**You may need to relog after creating roles and assigning roles**