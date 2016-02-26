# Лабораторная работа 0. Наследование и полиморфизм

## Порядок выполнения работы

Определить абстрактный класс __Shape__, обозначающий фигуру, который имеет:

- защищенное поле __color__ типа _string_, обозначающее цвет фигуры;
- защищенное поле __filled__ типа _bool_, обозначающее, что фигура закрашена;
- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля указанными значениями;
- открытое свойство __Color__, возвращающее или задающее значение поля __color__;
- открытое свойство __IsFilled__, возвращающее или задающее значение поля __filled__;
- открытый абстрактный метод GetArea для получения площади фигуры;
- открытый абстрактный метод GetPerimeter для получения площади фигуры;
- открытый переопределенный метод ToString, возвращающий строку с описанием фигуры.

Определить класс __Circle__, обозначающий окружность и наследующий __Shape__, который имеет:

- защищенное поле __radius__ типа _double_, обозначающее радиус окружности;
- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с параметром, инициализирующий поле __radius__ указанным значением, а остальные поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля значениями по умолчанию;
- открытое свойство __Radius__, возвращающее или задающее значение поля __radius__;
- открытый переопределенный метод GetArea, возвращающий площадь круга, описываемого окружностью;
- открытый переопределенный метод GetPerimeter, возвращающий длину окружности;
- открытый переопределенный метод ToString, возвращающий строку с описанием окружности.

Определить класс __Rectangle__, обозначающий прямоугольник и наследующий __Shape__, который имеет:

- защищенное поле __width__ типа _double_, обозначающее ширину прямоугольника;
- защищенное поле __height__ типа _double_, обозначающее высоту прямоугольника;
- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с двумя параметрами, инициализирующий поля __width__ и __height__ указанными значениями, а остальные поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля значениями по умолчанию;
- открытое свойство __Width__, возвращающее или задающее значение поля __width__;
- открытое свойство __Height__, возвращающее или задающее значение поля __height__;
- открытый переопределенный метод GetArea, возвращающий площадь прямоугольника;
- открытый переопределенный метод GetPerimeter, возвращающий периметр прямоугольника;
- открытый переопределенный метод ToString, возвращающий строку с описанием прямоугольника.

Определить класс __Square__, обозначающий квадрат и наследующий __Rectangle__, который имеет:

- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с _одним_ параметром, инициализирующий поля __width__ и __height__ указанными значениями, а остальные поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля значениями по умолчанию;
- открытое свойство __Side__, возвращающее или задающее размер стороны квадрата;
- открытый переопределенный метод GetArea, возвращающий площадь квадрата;
- открытый переопределенный метод GetPerimeter, возвращающий периметр квадрата;
- открытый переопределенный метод ToString, возвращающий строку с описанием квадрата.

Определить интерфейс

```
public interface IMovable
{
    void MoveUp();
    void MoveDown();
    void MoveLeft();
    void MoveRight();
}
```

Определить класс __MovablePoint__, обозначающий точку и _реализующий_ интерфейс __IMovable__, который имеет:

- защищенное поле __x__ типа _int_, обозначающее координату точки на оси Х'Х;
- защищенное поле __y__ типа _int_, обозначающее координату точки на оси Y'Y;
- защищенное поле __xSpeed__ типа _int_, обозначающее скорость движения точки по оси Х'Х;
- защищенное поле __ySpeed__ типа _int_, обозначающее скорость движения точки по оси Y'Y;
- конструктор с параметрами, инициализирующий все поля класса;
- переопределенный (override) метод ToString возвращающий строку с описанием точки.

Определить класс __MovableCircle__, обозначающий окружность и _реализующий_ интерфейс __IMovable__, который имеет:

- закрытое поле __radius__ типа _int_, обозначающее радиус окружности;
- закрытое поле __center__ типа _MovablePoint_, обозначающее центр окружности;
- конструктор с параметрами, инициализирующий все поля класса;
- переопределенный (override) метод ToString возвращающий строку с описанием окружности.

Определить класс __MovableRectangle__, обозначающий прямоугольник и _реализующий_ интерфейс __IMovable__, который имеет:

- закрытое поле __topLeft__ типа _MovablePoint_, обозначающее верхнюю левую точку прямоугольника;
- закрытое поле __bottomRight__ типа _MovablePoint_, обозначающее нижнюю правую точку прямоугольника;
- конструктор с параметрами, инициализирующий все поля класса;
- переопределенный (override) метод ToString возвращающий строку с описанием окружности.

В метод __Main()__ добавить следующий код:

```
Shape s1 = new Circle(5.5, "RED", false);
System.Console.WriteLine(s1);
System.Console.WriteLine(s1.GetArea());
System.Console.WriteLine(s1.GetPerimeter());
System.Console.WriteLine(s1.Color);
System.Console.WriteLine(s1.IsFilled);
System.Console.WriteLine(s1.Radius);
   
Circle c1 = (Circle)s1;
System.Console.WriteLine(c1);
System.Console.WriteLine(c1.GetArea());
System.Console.WriteLine(c1.GetPerimeter());
System.Console.WriteLine(c1.Color);
System.Console.WriteLine(c1.IsFilled);
System.Console.WriteLine(c1.Radius);
   
Shape s2 = new Shape();
   
Shape s3 = new Rectangle(1.0, 2.0, "RED", false);
System.Console.WriteLine(s3);
System.Console.WriteLine(s3.GetArea());
System.Console.WriteLine(s3.GetPerimeter());
System.Console.WriteLine(s3.Color);
System.Console.WriteLine(s3.Width);
   
Rectangle r1 = (Rectangle)s3;
System.Console.WriteLine(r1);
System.Console.WriteLine(r1.GetArea());
System.Console.WriteLine(r1.Color);
System.Console.WriteLine(r1.Width);
   
Shape s4 = new Square(6.6);
System.Console.WriteLine(s4);
System.Console.WriteLine(s4.GetArea());
System.Console.WriteLine(s4.Color);
System.Console.WriteLine(s4.Side);

Rectangle r2 = (Rectangle)s4;
System.Console.WriteLine(r2);
System.Console.WriteLine(r2.GetArea());
System.Console.WriteLine(r2.Color);
System.Console.WriteLine(r2.Side);
System.Console.WriteLine(r2.Height);

Square sq1 = (Square)r2;
System.Console.WriteLine(sq1);
System.Console.WriteLine(sq1.GetArea());
System.Console.WriteLine(sq1.Color);
System.Console.WriteLine(sq1.Side);
System.Console.WriteLine(sq1.Height);


Movable m1 = new MovablePoint(5, 6, 10);
System.Console.WriteLine(m1);
m1.MoveLeft();
System.Console.WriteLine(m1);
   
Movable m2 = new MovableCircle(2, 1, 2, 20);
System.Console.WriteLine(m2);
m2.MoveRight();
System.Console.WriteLine(m2);


System.Console.ReadLine();
```

Скомпилировать и запустить программу. Объяснить и исправить ошибки в методе __Main__.