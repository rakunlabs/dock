# db/multi

Base image with unixODBC and ODBC drivers, used by
[dataport](https://github.com/rakunlabs/dataport).

```sh
docker pull ghcr.io/rakunlabs/dock/db/multi:v0.3.0
```

Drivers registered in `/etc/odbcinst.ini`:

| Database | Driver name | Source |
| --- | --- | --- |
| IBM DB2 | `DB2` | IBM Data Server Driver for ODBC and CLI |
| SQL Server | `ODBC Driver 18 for SQL Server` | Microsoft `msodbcsql18` |
| PostgreSQL | `PostgreSQL Unicode`, `PostgreSQL ANSI` | Debian `odbc-postgresql` |
| MySQL / MariaDB | `MariaDB Unicode` | Debian `odbc-mariadb` |

Use them in a connection string, e.g. `Driver={DB2};Hostname=db2;Port=50000;Database=sample;Protocol=TCPIP`.

## Adding Ingres

The Actian Client (Ingres ODBC driver) is not part of this image, as its
license does not allow redistribution. If you have an Actian license, add it
in your own image on top of `ghcr.io/rakunlabs/dataport` (or on top of this one,
without the `USER` lines).

Put the installed Actian Client as `ingres/ingres.tar.gz` (it unpacks to
`ingres/...`, the `$II_SYSTEM/ingres` tree) next to this Dockerfile, with the
driver template `ingres/ingres.driver.template`:

```ini
[Ingres]
Driver=/driver/ingres/lib/libiiodbcdriver.1.so
DriverODBCVer=3.50
DriverReadOnly=N
DriverType=Ingres
Vendor=Actian Corporation
DontDlClose=1
```

```dockerfile
FROM ghcr.io/rakunlabs/dataport:v0.5.0

USER root

ADD ingres/ingres.tar.gz /driver/
COPY ingres/ingres.driver.template /driver/ingres.driver.template

# required by Ingres ODBC
ENV II_SYSTEM=/driver \
    II_ODBC_WCHAR_SIZE=2 \
    LD_LIBRARY_PATH=/driver/ingres/lib:$LD_LIBRARY_PATH

# register the Ingres driver in /etc/odbcinst.ini
RUN odbcinst -i -d -f /driver/ingres.driver.template

USER dataport
```

The image is x86_64 only, so set the platform when building on ARM (e.g. Apple Silicon):

```sh
docker build --platform linux/amd64 -t my/dataport-ingres .
```

Check that the driver is registered:

```sh
docker run --rm --platform linux/amd64 --entrypoint odbcinst my/dataport-ingres -q -d
```

Connect with `Driver={Ingres};Server=<host>;Port=II7;Database=<db>`
(`Port` is the instance id, `II7` by default).
