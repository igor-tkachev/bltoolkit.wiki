> _[[Home]]_ / _[[Data]]_ / _[Linq](Data.Linq)_

### How to configure a data provider 

BLToolkit Linq provider supports the following list of databases:

| Data Provider        | Provider Name | Namespace                       | Vendor                  |
|----------------------|---------------|---------------------------------|-------------------------|
| AccessDataProvider   | Access        | System.Data.OleDb               | Microsoft               |
| DB2DataProvider      | DB2           | IBM.Data.DB2                    | [IBM](http://www-01.ibm.com/software/data/db2/linux-unix-windows/downloads.html) |
| InformixDataProvider | Informix      | IBM.Data.Informix               | [IBM](http://www-01.ibm.com/software/data/informix/downloads.html) |
| FdpDataProvider      | Fdp           | FirebirdSql.Data.FirebirdClient | [Firebird](http://firebirdsql.org/en/net-provider/) |
| MySqlDataProvider    | MySql         | MySql.Data.MySqlClient          | [Sun Microsystems](http://dev.mysql.com/downloads/connector/net/6.0.html) |
| OdpDataProvider      | ODP           | Oracle.DataAccess.Client        | [Oracle](http://www.oracle.com/technetwork/database/windows/downloads/index-101290.html) |
| PostgreSQLProvider   | PostgreSQL    | Npgsql                          | [PostgreSQL.org](http://www.npgsql.org/) |
| SqlCeDataProvider    | SqlCe         | System.Data.SqlServerCe         | [Microsoft](https://www.microsoft.com/en-us/download/details.aspx?id=17876) |
| SQLiteDataProvider   | SQLite        | System.Data.SQLite              | [SQLite.org](https://system.data.sqlite.org/index.html/doc/trunk/www/downloads.wiki) |
| SqlDataProvider      | Sql           | System.Data.SqlClient           | Microsoft (MS SQL 2005) |
| Sql2008DataProvider  | MsSql2008     | System.Data.SqlClient           | Microsoft (MS SQL 2008) |
| SybaseDataProvider   | Sybase ASE    | Sybase.Data.AseClient           | [Sybase](http://scn.sap.com/community/developer-center/oltp-db) |

By default BLToolkit contains only data providers included in .NET Framework: MS SQL 2005, MS SQL 2008, and Microsoft Access. All other providers require additional components provided by the vendors.

To add support for those providers perform the following steps:

* Download and install a 3rd party data provider.
* Add a reference to the provider assembly in your project.
* Add a corresponding C# file with a BLToolkit data provider implementation in your project. All providers are located in the Data\DataProvider folder of the BLToolkit project or in the same folder of the bltoolkit_bin archive if you use compiled version of the library.
* Register the data provider using one of the following method:

```c#
using System;

using NUnit.Framework;

using BLToolkit.Data;
using BLToolkit.Data.DataProvider;

namespace HowTo.Data.DataProvider
{
    [TestFixture]
    public class AddDataProvider
    {
        const string connectionString = 
            "Data Source=DBHost;Port=5000;Database=BLToolkitData;Uid=sa";

        [Test]
        public void Test()
        {
            // 3rd party data provider registration.
            //
            DbManager.AddDataProvider(new SybaseDataProvider());

            // It can be configured by App.config.
            // We use this way for the demo purpose only.
            //
            DbManager.AddConnectionString(
                "Sybase",          // Provider name
                "Sybase",          // Configuration
                connectionString); // Connection string

            using (var db = new DbManager("Sybase"))
            {
            }
        }
    }
}
```

Or by using app.config file:

```xml
<?xml version="1.0"?>
<configuration>
    <configSections>
        <section name="bltoolkit" type="BLToolkit.Configuration.BLToolkitSection, BLToolkit.3"/>
    </configSections>
    <bltoolkit>
        <dataProviders>
            <add type="BLToolkit.Data.DataProvider.SybaseDataProvider, MyProjectName" />
        </dataProviders>
    </bltoolkit>
    <connectionStrings>
        <add name="Sybase" connectionString="Data Source=DBHost;Port=5000;Database=BLToolkitData;Uid=sa" providerName="Sybase.Data.AseClient"/>
    </connectionStrings>
</configuration>
```

See [DbManager](Data.DbManager) documentation for more details. 