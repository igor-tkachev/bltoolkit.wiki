> _[[Home]]_ / _[[Data]]_

ExecuteDataTable.cs

```c#
using System;
using System.Data;

using NUnit.Framework;

using BLToolkit.Data;

namespace HowTo.Data
{
    [TestFixture]
    public class ExecuteDataTable
    {
        [Test]
        public void Test()
        {
            using (DbManager db = new DbManager())
            {
                DataTable dt = db
                    .SetCommand("SELECT * FROM Person")
                    .ExecuteDataTable();

                Assert.AreNotEqual(0, dt.Rows.Count);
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