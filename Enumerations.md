I would like an enumeration to just be a special version of a class. For example, the following definition:

```
enum Color {
  val VIOLET,
  val BLUE,
  val GREEN,
  val YELLOW,
  val ORANGE,
  val RED
};
```

Will simply be transformed into the following class:

```
final class Color {
  public static const var VIOLET = 0;
  public static const var BLUE   = 1;
  public static const var GREEN  = 2;
  public static const var YELLOW = 3;
  public static const var ORANGE = 4;
  public static const var RED    = 5;
}
```
