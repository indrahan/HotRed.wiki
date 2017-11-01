If you created a database using a model you can use these commands to add the tables to your database. 

You need:
> dotnet add package Microsoft.EntityFrameworkCore.Design
> dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL

and add in [projectname].csproj
> <ItemGroup>
>   <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version=“2.0.0” />
> </ItemGroup>

after that you can use:

> dotnet ef migrations add InitialCreate<db_name>
> dotnet ef database update
