> _[[Home]]_ / _[[DataAccess]]_

SelectByKey.cs
```c#
using System;

using NUnit.Framework;

using BLToolkit.Data;
using BLToolkit.DataAccess;

namespace HowTo.DataAccess
{
    [TestFixture]
    public class SelectByKey
    {
        [Test]
        public void Test1()
        {
            SprocQuery<Person> query = new SprocQuery<Person>();

            Person person = query.SelectByKey(1);

            Assert.IsNotNull(person);
        }

        [Test]
        public void Test2()
        {
            using (DbManager db = new DbManager())
            {
                SprocQuery<Person> query = new SprocQuery<Person>();

                Person person = query.SelectByKey(db, 1);

                Assert.IsNotNull(person);
            }
        }
    }
}
```
DataAccessor.SelectByKet method generates and executes the following SQL statement:
```sql
exec Person_SelectByKey @id=1
```
Person.cs
```c#
using System;

using BLToolkit.DataAccess;
using BLToolkit.Mapping;

namespace HowTo.DataAccess
{
    public class Person
    {
        [MapField("PersonID"), PrimaryKey, NonUpdatable]
        public int    ID;

        public string LastName;
        public string FirstName;
        public string MiddleName;
        public Gender Gender;
    }
}
```
Gender.cs
```c#
using System;

using BLToolkit.Mapping;

namespace HowTo.DataAccess
{
    public enum Gender
    {
        [MapValue("F")] Female,
        [MapValue("M")] Male,
        [MapValue("U")] Unknown,
        [MapValue("O")] Other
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
[[CreateSql]]