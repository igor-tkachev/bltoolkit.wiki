> _[[Home]]_ / _[[Data]]_

ExecuteDataSet.cs

```c#
using System;
using System.Data;

using NUnit.Framework;

using BLToolkit.Data;

namespace HowTo.Data
{
    [TestFixture]
    public class ExecuteDataSet
    {
        [Test]
        public void Test()
        {
            using (DbManager db = new DbManager())
            {
                DataSet ds = db
                    .SetCommand("SELECT * FROM Person")
                    .ExecuteDataSet();

                Assert.AreNotEqual(0, ds.Tables[0].Rows.Count);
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