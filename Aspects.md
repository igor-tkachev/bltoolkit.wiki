> _[[Home]]_

All BLToolkit aspects are implemented as attributes and have to be applied to abstract or virtual members of an abstract class. You need to use **TypeAccessor.CreateInstance()** method to create an instance of the class. BLToolkit class builder creates an actual class and applies aspects to abstract and virtual members by overriding the members and emitting (see **System.Reflection.Emit** namespace) additional code around them.

* [Async Aspect](Aspects.Async)
* [Counter Aspect](Aspects.Counter)
* [Logging Aspect](Aspects.Log)
* [Mixin Aspect](Aspects.Mixin)
* [NotNull Attribute](Aspects.NotNull)
* [Overload Aspect](Aspects.Overload)

Cache aspect

* [Cache Aspect](Aspects.Cache)
* [NoCache Attribute](Aspects.NoCache)
* [ClearCache Aspect](Aspects.ClearCache)
