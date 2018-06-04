# Decorate Your Template Data

In the recently released [Trimou 2.5.0](https://github.com/trimou/trimou/releases/tag/2.5.0.Final) two nice features were added. Both features were inspired by a [user contribution](https://github.com/trimou/trimou/issues/124) - thanks [muryoh](https://github.com/muryoh)!

In short, a **context converter** can be used to convert data objects before they are processed by resolvers and **decorator util class** can be used to decorate a data object, for example to add a computed property. In this article, we're going to explore the **decorator converter** which combines the aforementioned features into an elegant solution for tasks similar to the following example.

## Learning by Example

NOTE: The full example can be found [here](https://github.com/trimou/trimou/tree/master/examples/decorator).

Assume that our task is to render the list of users. A `User` class may look like this:

````java
// Note that the class is final and so it's not possible to extend it
public final class User {

   private final String name;
   private final Year yearOfBirth;

   public User(String name, Year yearOfBirth) {
       this.name = name;
       this.yearOfBirth = yearOfBirth;
   }
   public String getName() {
       return name;
   }
   public Year getYearOfBirth() {
       return yearOfBirth;
   }
}
````

First add the dependency to you pom.xml:

````xml
<dependency>
  <groupId>org.trimou</groupId>
  <artifactId>trimou-core</artifactId>
  <version>2.5.0.Final</version>
</dependency>
````
And now the java code:

````java
public static void main(String[] args) {
    // Build the engine
    MustacheEngine engine = MustacheEngineBuilder.newBuilder().build();

    // Compile the template
    Mustache template = engine.compileMustache("{{#each}}{{iterIndex}}. {{name}} / {{yearOfBirth}}{{/each}}");

    // Prepare some data
    List<User> users = new ArrayList<>();
    users.add(new User("Bob", Year.of(1980)));
    users.add(new User("Susan", Year.of(1985)));
    users.add(new User("Perry", Year.of(1970)));

    System.out.println(template.render(users));
}
````

The output will be something like:

````
1. Bob / 1980
2. Susan / 1985
3. Perry / 1970
````

But what if we want to render the age instead of the year of birth? As usually, we have multiple options:

1. We could preprocess the data before we start to render the template
2. We can register a custom helper
3. We can use decorator conveter

### 1. Preprocessing Data

* it might not be always possible to wrap the data, especially in case of complex structures
* a property computation may be expensive and in the end a property doesn't have to be used at all
* for final objects (like our example) you need additional data structures to wrap the original data (e.g. `java.util.Map`); this is ineffective, less performant and also complicates templates

### 2. We can register a custom helper.

````java
public static void main(String[] args) {
    // Build the engine
    MustacheEngine engine = MustacheEngineBuilder.newBuilder().registerHelper("userAge", options -> {
      User user = (User) options.pop(); // We expect the object at the top of the context stack is an instance of User
      options.append(Year.now().minusYears(user.getYearOfBirth().getValue()));
    }).build();

    // Compile the template
    Mustache template = engine.compileMustache("{{#each}}{{iterIndex}}. {{name}} / {{userAge}}{{/each}}");

    // Prepare some data
    List<User> users = new ArrayList<>();
    users.add(new User("Bob", Year.of(1980)));
    users.add(new User("Susan", Year.of(1985)));
    users.add(new User("Perry", Year.of(1970)));

    System.out.println(template.render(users));
}
````

This works well and renders:

````
1. Bob / 38
2. Susan / 33
3. Perry / 48
````

What are the advantages over the "pre-processing" approach?

* property is computed lazily
* no need to wrap the original data

## 3. Using Decorator Converter

However, even more elegant solution is to use the `org.trimou.engine.convert.DecoratorConverter`:

````java
public static void main(String[] args) {
    // Build the engine
    MustacheEngine engine = MustacheEngineBuilder.newBuilder()
                // Register context converter that decorates all instances of User
                .addContextConverter(decorate(User.class)
                        .compute("age", user -> Year.now().minusYears(user.getYearOfBirth().getValue())).build())
                .build();

    // Compile the template
    Mustache template = engine.compileMustache("{{#each}}{{iterIndex}}. {{name}} / {{age}}{{/each}}");

    // Prepare some data
    List<User> users = new ArrayList<>();
    users.add(new User("Bob", Year.of(1980)));
    users.add(new User("Susan", Year.of(1985)));
    users.add(new User("Perry", Year.of(1970)));

    System.out.println(template.render(users));
}
````

What are the advantages over the "helper" approach?

* decorator properties can be computed both eagerly (`DecoratorConverter.Builder.put()`) and lazily (`DecoratorConverter.Builder.compute()`)
* more type-safety - decorator is only applied to an instance of `User`, whereas helpers can be used anywhere in any template (this can lead to unexpected errors)
* a helper needs a more descriptive name so that it doesn't clash with other names (helpers are registered globally)
* helpers API is quite complex and thus each helper execution is more expensive than converter invocation

## Conclusion

The new APIs provide an elegant solution if you need to enhance the data passed to the engine. Try it out and let us know about your experience!