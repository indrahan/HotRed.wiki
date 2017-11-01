Edit these lines in Startup.cs to create a connection with your database. This example is used with PostgreSQL

> opt => opt.UseNpgsql(@"Host=<<host>>;Database=<<<db_name>>>;Username=<<<username>>>;Password=<<<password>>>")
