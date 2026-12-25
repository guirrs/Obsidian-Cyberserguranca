Consulta de usuarios no banco de dados
```sql
SELECT principal_id, name, type_desc, is_disabled
FROM sys.server_principals;
GO
```

Consulta as permissoes de cada usuario
```sql
SELECT * FROM sys.server_permissions;
GO
```
