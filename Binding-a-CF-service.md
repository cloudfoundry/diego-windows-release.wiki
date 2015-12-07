To bind a [CF service](https://docs.cloudfoundry.org/devguide/services/) to your .NET application, you currently have to create a [User-Provided Service](https://docs.cloudfoundry.org/devguide/services/user-provided.html). For example, the format for the User-Provided Service should be:

```
cf cups my-new-database-service -p '{
  "connectionString": "Server=myServerAddress;Database=myDataBase;Uid=myUsername;Pwd=myPassword;",
  "name": "ConnectionName",
  "providerName": "MySql.Data.MySqlClient"
}'
```

- If any User-Provided Services are configured, any connectionStrings that are already in your Web.config will be removed and replaced with the ones specified by your User-Provided Services.
- Your User-Provided Services must specify all three of `connectionString`, `name`, and `providerName`.