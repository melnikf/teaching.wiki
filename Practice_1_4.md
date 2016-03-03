# Лабораторная работа 4. Полиморфизм

## Порядок выполнения работы

Определить класс __Bike__ (Велосипед), который имеет:

- защищенное поле __cadence__ типа _int_ (число оборотов ведущей звезды в минуту);
- защищенное поле __speed__ типа _int_ (скорость);
- защищенное поле __gear__ типа _int_ (передача);
- открытое свойство __Cadence__, возвращающее или задающее значение поля __cadence__;
- открытое свойство __Speed__, возвращающее или задающее значение поля __speed__;
- открытое свойство __Gear__, возвращающее или задающее значение поля __gear__;
- открытый конструктор без параметров, инициализирующий поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий поля указанными значениями;
- виртуальный метод __string GetDescription__, возвращающий информацию о велосипеде.

Определить класс __MountainBike__ (Горный велосипед), который наследует __Bike__ и имеет:

- защищенное поле __suspension__ типа _string_ (тип подвески);
- открытое свойство __Suspension__, возвращающее или задающее значение поля __suspension__;
- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля указанными значениями;
- переопределенный метод __string GetDescription__, возвращающий информацию о велосипеде.

Определить класс __RoadBike__ (Дорожный велосипед), который наследует __Bike__ и имеет:

- защищенное поле __tireWidth__ типа _int_ (ширина шин, мм);
- открытое свойство __TireWidth__, возвращающее или задающее значение поля __tireWidth__;
- открытый конструктор без параметров, инициализирующий все поля значениями по умолчанию;
- открытый конструктор с параметрами, инициализирующий все поля указанными значениями;
- переопределенный метод __string GetDescription__, возвращающий информацию о велосипеде.

> Переопределенные методы __GetDescription__ в классах-наследниках, должны обращаться к базовому классу, для получения общей информации, а затем дополнять эту информацию.

В класс главной формы приложения (MainForm по умолчанию) добавить методы:

```
private List<Bike> CreateBikes()
{
    List<Bike> bikes = new List<Bike>();

    bikes.Add(new Bike());
    bikes.Add(new MountainBike());
    bikes.Add(new RoadBike());
    bikes.Add(new Bike());
    bikes.Add(new Bicycle(22, 16, 1));
    bikes.Add(new MountainBike(20, 10, 5, "Двойная"));
    bikes.Add(new RoadBike(40, 24, 8, 21));

    return bikes;
}

private void TestBikes()
{
    string tmp = "";

    MountainBike mbike1 = new MountainBike();
    RoadBike rbike1 = new RoadBike();

    tmp = mbike1.GetDescription();
    tmp = rbike1.GetDescription();

    Bike bike1 = new Bike();
    Bike bike2 = new MountainBike();
    Bike bike3 = new RoadBike();

    tmp = bike1.GetDescription();
    tmp = bike2.GetDescription();
    tmp = bike3.GetDescription();

    MountainBike mbike2 = (MountainBike)bike2;
    RoadBike rbike2 = (RoadBike)bike3;
    MountainBike mbike3 = (MountainBike)bike3;
    RoadBike rbike3 = (RoadBike)bike2;

    tmp = mbike2.GetDescription();
    tmp = rbike2.GetDescription();
    tmp = mbike3.GetDescription();
    tmp = rbike3.GetDescription();
}
```
Исправить и объяснить ошибки в методе __TestBikes__. Объяснить, почему переменная __tmp__ принимает те или иные значения.

На главной форме приложения:
- создать элемент управления ListBox;
- создать кнопку, после нажатия на которую в ListBox загружается информация об объектах, создаваемых с помощью метода __CreateBikes__.