Note: To use the Edison test features, you will need to reference the `Edison.Framework.dll` library in your project.

## Tests and TestFixtures

Writing tests in Edison is simple.

Let's say we wish to write a test that ensures `1 + 1` does indeed equal `2`. The first thing we have to do is create a normal C# class however, this class will be decorated with the `[TestFixture]` attribute. The `[TestFixture]` attribute allows Edison to locate classes that may contain tests that need running, and can be found in the `Edison.Framework` library:

```c#
[TestFixture]
public class BasicTest
{
}
```

Next we need to create our test. To do this we create a normal method, but we decorate it with the `[Test]` attribute - also found in the `Edison.Framework` library. The `[Test]` attribute signifies to Edison that this method is a test that we wish to have run. Note however, that any method marked with the attribute, but the class is not decorated with the `[TestFixture]` attribute, will not be picked up by Edison.

Furthermore, tests cannot return values. They *must* be void:

```c#
[TestFixture]
public class BasicTest
{
    [Test]
    public void EqualityTest()
    {
    }
}
```

So far we have a class which is a TestFixture, and contains one Test for Edison to run. Now we just need to insert a basic  assert check to see if `1 + 1` does indeed equal `2`.

Edison comes bundled with an assert library, in fact it also allows you to completely override the inbuilt assert library. In Edison, all assert checks are accessed via the `AssertFactory` class. This class is lazily initialised through `AssertFactory.Instance`, and returns an instance of an `IAssert`.

On `AssertFactory.Instance`'s first call, this will create and return and instance of the inbuilt `Assert` class logic. If you wish to use you own custom assert logic, then you can create an new class inheriting from `IAssert` and set it against the `AssertFactory.Instance` property.

However, using just the inbuilt assert logic, this is what our test now looks like:

```c#
[TestFixture]
public class BasicTest
{
    [Test]
    public void EqualityTest()
    {
        AssertFactory.Instance.AreEqual(1 + 1, 2, "Oh noes, they aren't equal!");
    }
}
```

You now have a test that is ready to be run. If the assert passes, then the test will pass. However if the assert fails, then the test will also fail and the error message `"Oh noes, they aren't equal!"` will be displayed. To run tests, see the Console or GUI sections.