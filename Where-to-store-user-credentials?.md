The authentication server has to check user credentials to validate, that they're entitled to get an access to the content.

So there are three possible options where the credentials will be stored:
1. The authentication server holds its own database and stores only the credentials of the users (other user-related information are not needed). Other services with its own database have no knowledge about the credentials.
2. The datastore service holds its database, where also the user credentials will be stored. For every sign in request, the authentication server has to get credentials from the datastore service.
3. The datastore service and the authentication server both hold their own database. Whenever a user is created or change its password, the datastore service and the authentication server exchanges their data, whenever a change is made. 