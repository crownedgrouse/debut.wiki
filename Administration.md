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
### Set access and rights
Access can be enabled with arguments `-A -e ` and disabled with `-A -d` .

Rights can be set with arguments `-A -l x` where `x` can be `a`, `w`, `r` for respectively administration, write access and read-only access.

Other arguments `-u user` and ` -r repository` let you apply those credentials on one or several targets.

If `-u` is omitted, credentials are applied on each users of given repository.
If `-r` is omitted, credentials are applied on any repository for given user. 
Note that, in  such case, user is created if missing in a repository. 
If `-u` and `-r` are omitted, credentials are applied on each existing users of all repositories.

Create a user `johndoe` with read-only rights and access denied on any repositories
```
debut -A -u johndoe -d -l r
```
Enable access to user `johndoe` on one repository only, and change rights to write access
```
debut -A -u johndoe -e -r myrepo -l w
```
Set read-only access to any user of repository `myrepo`
```
debut -A -r myrepo -l r
```