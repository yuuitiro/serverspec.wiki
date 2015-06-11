# Reason #

I need replace old OS machine to new OS machine. I would like to confirm old machine setting by serverspec.
but specinfra not enough support for old FreeBSD (for example 7.0-RELEASE before).

## getent problem ##

'getent' command problems. 'getent' is sh internal function in FreeBSD 7.0-RELEASE before. '/usr/sbin/getent' exist from FreeBSD 7.0-RELEASE. *** matcher don't success test.

|resourcetype|matcher|FreeBSD 4.x|FreeBSD 5.x|FreeBSD 6.x|FreeBSD 7.x|
|--------|-------|-----------|-----------|-----------|-----------|
|user    |have_home_directory        | ng       | ng        | ng        | ng        |
|user    |have_login_shell            | ng       | ng        | ng        | ng        |


