## Comando instalar la librería  de ORM y de MySQL:
Dentro de la carpeta raíz
```sh
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package MySql.Data.EntityFrameworkCore;
```

## Comando para crear una migración nueva: 
Dentro de la carpeta raíz
```sh
dotnet ef migrations add MigracionInitial
```

## Comando para actualizar la base de datos con la migración:
Dentro de la carpeta raíz
```sh
 dotnet ef database update
```