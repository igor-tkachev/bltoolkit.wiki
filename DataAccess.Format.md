> _[[Home]]_ / _[[DataAccess]]_

The **Format** indicates that the specified parameter is used to construct the stored procedure name or SQL statement:

Format.cs
```c#
using System;
using System.Collections.Generic;

using NUnit.Framework;

using BLToolkit.DataAccess;

namespace HowTo.DataAccess
{
    [TestFixture]
    public class Format
    {
        public abstract class PersonAccessor : DataAccessor
        {
            [SqlQuery("SELECT TOP {0} * FROM Person")]
            public abstract List<Person> GetPersonList([Format] int top);
        }

        [Test]
        public void Test()
        {
            PersonAccessor pa   = DataAccessor.CreateInstance<PersonAccessor>();
            List<Person>   list = pa.GetPersonList(2);

            Assert.That(list,       Is.Not.Null);
            Assert.That(list.Count, Is.LessThanOrEqualTo(2));
        }
    }
}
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
