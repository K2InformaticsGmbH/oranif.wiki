# Travis Stuff

[travis/](https://github.com/K2InformaticsGmbH/oranif/wiki/travis)
```sh
oranif.wiki/travis/ $ ll
db-sample-schemas-12.2.0.1/
db-sample-schemas-12.2.0.1.tgz
oracle-instantclient19.3-basic_19.3.0.0.0-2_amd64.deb
oracle-instantclient19.3-sqlplus_19.3.0.0.0-2_amd64.deb
```
## `db-sample-schemas-12.2.0.1.tgz`
`tar cvf db-sample-schemas-12.2.0.1.tgz db-sample-schemas-12.2.0.1/`

## `*.deb`
1. [oracle-instantclient19.3-sqlplus-19.3.0.0.0-1.x86_64.rpm](http://yum.oracle.com/repo/OracleLinux/OL7/oracle/instantclient/x86_64/getPackage/oracle-instantclient19.3-basic-19.3.0.0.0-1.x86_64.rpm)
1. [oracle-instantclient19.3-sqlplus-19.3.0.0.0-1.x86_64.rpm](http://yum.oracle.com/repo/OracleLinux/OL7/oracle/instantclient/x86_64/getPackage/oracle-instantclient19.3-sqlplus-19.3.0.0.0-1.x86_64.rpm)
1. `sudo alien --scripts *.rpm`