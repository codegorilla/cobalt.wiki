I would like an enumeration to just be a special version of a class. For example, the following definition:

```
enum Color {
  val VIOLET,
  val BLUE,
  val GREEN,
  val YELLOW,
  val ORANGE,
  val RED
}
```

Will simply be transformed to the following class:

```
final class Color {
  public static const val VIOLET = 0;
  public static const val BLUE   = 1;
  public static const val GREEN  = 2;
  public static const val YELLOW = 3;
  public static const val ORANGE = 4;
  public static const val RED    = 5;
}
```
