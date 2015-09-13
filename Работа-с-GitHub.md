# Перед началом работы

Сперва необходимо установить [git](http://git-scm.com/download/win) и, по желанию, графический клиент, например [GitHub Desktop](https://desktop.github.com/) или [GitHub Extension for Visual Studio](https://visualstudio.github.com/). После установки необходимых инструментов нужно зарегистрироваться на [GitHub](https://github.com).

После установки git, необходимо запустить Git Bash, который устанавливается вместе с git, и выполнить следующие команды:

```
git config --global user.name "Имя и Фамилия"
git config --global user.email "Адрес электронной почты"
git config --global push.default simple
```

> Не забывайте про кавычки!

# Создание репозитория

Обычно, сперва создается удаленный репозиторий, а затем этот репозиторий клонируется на компьютер. Однако ничего не мешает подключить уже существующий локальный репозитоий к удаленному.

Далее будут рассмотрены два способа создания репозитория:

* [C помощью веб-интерфейса GitHub](https://github.com/melnikf/teaching/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-GitHub#c-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D1%8C%D1%8E-%D0%B2%D0%B5%D0%B1-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81%D0%B0-github)
* [C помощью GitHub Desktop](https://github.com/melnikf/teaching/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-GitHub#c-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D1%8C%D1%8E-github-desktop)

## C помощью веб-интерфейса GitHub

После логина открывается стандартная страница (см. скриншот). Для создания нового репозитория нужно нажать на ссылку __Create repository__ или зеленую кнопку с надписью __New repository__.

![screen-1](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-1.png)

На новой странице указывются настройки репозитория:
* Repository name - имя репозитория, например _melnik-oop_
* Description - описание репозитория (необязательно)
* Прочие настройки - выставить как на скриншоте.

![screen-2](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-2.png)

После нажатия на кнопку __Create Repository__ откроется заглавная страница нового репозитория (см. скриншот). Справа внизу можно увидеть поле __HTTPS clone URL__ со ссылкой на этот репозиторий. Эту ссылку можно использовать для клонирования репозитория на компьютер.

![screen-3](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-3.png)

После того, как репозиторий готов, нужно создать каталог на компьютере, где предполагается его сохранить, например, C:\Sources\myrepo\, и клонировать репозиторий. Для этого необходимо запустить Git Bash и выполнить следующие команды:

```
cd /c/Sources/myrepo/
git clone https://github.com/myname/myrepo.git
```

> Не забудьте заменить ссылку из примера ссылкой на свой репозиторий.

После клонирования можно создать новое решение в каталоге C:\Sources\myrepo\ и добавить проект.

## C помощью GitHub Desktop

После первого запуска GitHub Desktop будет предложено ввести данные учетной записи. Необходимо ввести имя и пароль, которые были указаны при регистрации.

![screen-1](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-desk-1.png)

> Шаги __Configure__ и __Repositories__ можно пропустить.

Далее, в главном окне программы нужно нажать кнопку в виде знака "плюс", и выбрать вкладку __Create__. Кнопка находится сверху слева.

На вкладке __Create__ необходимо указать настройки репозитория:

* Name - имя репозитория, например melnik-oop
* Local path - локальный путь к репозиторию
* Git ignore - здесь необходимо выбрать пункт _VisualStudio_

![screen-2](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-desk-2.png)

После нажатия на кнопку __Create Repository__ будет создан новый репозиторий. Теперь можно создать новое решение в каталоге репозитория и добавить проект.

# Фиксация изменений

После создания решения, проекта и выполнения задания необходимо зафиксировать изменения и синхронизировать локальный и удаленный репозиторий.

Далее будут рассмотрены два способа фиксации изменений:

* [C помощью Git Bash](https://github.com/melnikf/teaching/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-GitHub#c-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D1%8C%D1%8E-%D0%B2%D0%B5%D0%B1-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81%D0%B0-github)
* [C помощью GitHub Desktop](https://github.com/melnikf/teaching/wiki/%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-GitHub#c-%D0%BF%D0%BE%D0%BC%D0%BE%D1%89%D1%8C%D1%8E-github-desktop)

## C помощью Git Bash

Необходимо запустить Git Bash выполнить следующие команды:

```
cd /c/Sources/myrepo/
git pull
git add .
git commit -m "Краткое сообщение, описывющее изменения"
git push
```

## C помощью GitHub Desktop

Необходимо запустить GitHub Desktop, выбрать нужный репозиторий, на графе выбрать последний узел (самый правый), ввести необходимые данные и нажать __Commit to master__.

![screen-1](https://raw.githubusercontent.com/melnikf/teaching/master/sreens/github-desk-3.png)