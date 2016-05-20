> _[[Home]]_ / _[[Data]]_

Transaction.cs

```c#
using System;
using System.Data;

using NUnit.Framework;

using BLToolkit.Data;

namespace HowTo.Data
{
    [TestFixture]
    public class Transaction
    {
        [Test]
        public void Test1()
        {
            using (DbManager db = new DbManager())
            {
                db.BeginTransaction();

                // ...

                db.CommitTransaction();
            }
        }

        [Test]
        public void Test2()
        {
            using (DbManager db = new DbManager())
            {
                db.BeginTransaction(IsolationLevel.ReadCommitted);

                // ...

                db.CommitTransaction();
            }
        }
    }
}
```

App.config

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <connectionStrings>
        <add
            name             = "DemoConnection"
            connectionString = "Server=.;Database=BLToolkitData;Integrated Security=SSPI"
            providerName     = "System.Data.SqlClient" />
    </connectionStrings>
</configuration>
```