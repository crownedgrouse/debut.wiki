# Repository management

## `debris` Package management with `debut`

## `debris` Repositories management with `debut`

## `debris` Users management with `debut`
For several reasons, `debris`' users administration is not available remotely via ssh connection, but is only available via usual Erlang node connection with same cookie.     
As the cookie is not secret in relx release (a simple `ps -edf` show it), administration need a secret password declared in `debris` configuration. 
