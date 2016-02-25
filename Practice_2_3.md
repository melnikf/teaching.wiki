# Лабораторная работа 3. Bridge и Flyweight

## Порядок выполнения работы

Определить следующую иерархию классов, описывающую различные типы окон для двух разных платформ (X Window System и Wayland):
```
interface Window {}
class XWindow : Window {}
class WaylandWindow : Window {}
interface IconWindow : Window {}
class XIconWindow : XWindow, IconWindow {}
class WaylandIconWindow : WaylandWindow, IconWindow {}
interface ModalWindow : Window {}
class XModalWIndow : XWindow, ModalWindow {}
class WaylandModalWindow : WaylandWindow, ModalWindow {}
```

Определить класс MessageSender:
```
public class MessageSender
{
    private int Send(byte[] buf)
    {
        return buf.Length;
    }

    public void SendMessage(string msg)
    {
        byte[] buf;
            
        buf = new byte[msg.Length * sizeof(char)];
        Buffer.BlockCopy(msg.ToCharArray(), 0, buf, 0, buf.Length);

        Send(buf);
    }
}
```

#### Задание 1

Используя шаблон Bridge, решить проблему появления большого количества наследников Window при добавлении новых типов окон и платформ.

#### Задание 2

Используя шаблон Flyweight, определить фабрику, с помощью которой экземпляры класса MessageSender могли бы получать буферы данных нужного размера.

> Если существует буфер запрашиваемого размера и он не используется, фабрика должна предоставлять его, а не создавать новый.