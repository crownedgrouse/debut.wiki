## `debris` Users management with `debut`
For several reasons, `debris`' users administration is not available remotely via ssh connection, but is only available via usual Erlang node connection with same cookie.     
As the cookie is not secret in relx release (a simple `ps -edf` show it), administration need a secret password declared in `debris` configuration. Password will be interactively asked for permissions changes and cannot be given in the command line for obvious security reasons.

### Show informations on user
Informations on users can be shown with arguments `-A -i` and optional arguments restricting results.

Show information on any repository
```
debut -A -i
```
Show information on any repository for user `johndoe`
```
debut -A -i -u johndoe
```
Show information on repository `myrepo` for user `johndoe`
```
debut -A -i -u johndoe -r myrepo
```
