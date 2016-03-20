# Лабораторная работа 5. Абстрактные классы и интерфейсы

## Порядок выполнения работы

Определить класс __ObjectSorter__:
```
class ObjectSorter
{
    // универсальная сортировка, слабая типизация
    
    private void Swap(object[] arr, int s, int t)
    {
        object tmp = arr[s]; arr[s] = arr[t]; arr[t] = tmp;
    }

    private void Sort(IComparable[] arr, int a, int b)
    {
        // [a..b] - границы сортировки
        if (a < b)
        {
            int i = a, j = b;
            IComparable x = arr[(i + j) / 2];
            do
            {
                while (arr[i].CompareTo(x) < 0) i++;
                while (x.CompareTo(arr[j]) < 0) j--;
                if (i <= j)
                {
                    Swap(arr, i, j);
                    i++; j--;
                }
            } while (i <= j);
            Sort(arr, a, j);
            Sort(arr, i, b);
        }
    }

    public void Sort(IComparable[] arr)
    {
        Sort(arr, 0, arr.Length - 1);
    }

    public void CheckSorted(IComparable[] arr)
    {
        // для проверки сортировки
        for (int i = 1; i < arr.Length; i++)
            if (arr[i].CompareTo(arr[i - 1]) < 0)
                throw new Exception("ObjectSorter.Check");
    }
}
```

Определить класс __IntSorter__:
```
class IntSorter
{
    // не универсальная сортировка, сильная типизация

    private void Swap(int[] arr, int s, int t)
    {
        // реализовать самостоятельно
    }

    private void Sort(int[] arr, int a, int b)
    {
        // реализовать самостоятельно
    }

    public void Sort(int[] arr)
    {
        Sort(arr, 0, arr.Length - 1);
    }

    public void Check(int[] arr)
    {
        // для проверки сортировки
        for (int i = 1; i < arr.Length; i++)
            if (arr[i] < arr[i - 1])
                throw new Exception("IntSorter.Check");
    }
}
```

Определить класс __GenericSorter__:
```
class GenericSorter<T> where T : IComparable<T>
{
    // универсальная сортировка, сильная типизация

    // методы Swap, Sort, Check реализовать самостоятельно
    // ключевое слово where накладывает ограничения на применимые типы
}
```

> Значения, возвращаемые IComparable.CompareTo(object obj):
> * < 0 предшествует obj
> * = 0 на той же позиции, что и obj
> * > 0 следует за obj

На главной форме реализовать интерфейс для сравнения времени выполнения трех реализаций сортировки для массива случайных чисел. Размер массива должен задаваться с помощью элемента управления на форме. Для измерения времени выполнения метода использовать класс __System.Diagnostics.Stopwatch__.