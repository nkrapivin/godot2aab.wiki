# Настройка Android SDK

Привет!

Сначала, пожалуйста, прочтите этот гайд на сайте Godot: https://docs.godotengine.org/ru/stable/getting_started/workflow/export/android_custom_build.html

После того как вы закончили с тем гайдом, вернитесь сюда.

Окей, этот гайд будет считать что вы установили Android SDK, выбрали его в настройках редактора, и установили пример экспорта в свой проект. (НЕ меняйте его!)

Теперь вам нужно настроить парочку переменных среды, `ANDROID_HOME` и `JAVA_HOME`.

Зайдите в Панель Управления (или если вы на Windows 10, в СТАРУЮ Панель Управления), потом в Система, Дополнительные параметры системы, Переменные среды, и под "Системные переменные" нажмите "Создать...". У вас появится окно, создайте две переменные

Имя переменной: ANDROID_HOME

Значение переменной: Путь к папке Android SDK, его можно найти открыв Android Studio -> SDK Manager -> и посмотрев куда указано на скрине ниже.

![](https://i.imgur.com/yJn8o7m.png)


Имя переменной: JAVA_HOME

Значение переменной: "Ваш путь к Android Studio"\jre (пример: `D:\SDKs\Android\Studio\jre`)

("Ваш путь к Android Studio" это путь к Android Studio, ЭТО НЕ ПУТЬ К Android SDK!)

Теперь проверьте что джаву можно запустить из коммандной строки, откройте её и вбейте `java -version`, если вы видите подобное:
```
Microsoft Windows [Version 10.0.17763.1158]
(c) 2018 Microsoft Corporation. All rights reserved.

C:\Users\Nik>java -version
openjdk version "1.8.0_212-release"
OpenJDK Runtime Environment (build 1.8.0_212-release-1586-b04)
OpenJDK 64-Bit Server VM (build 25.212-b04, mixed mode)

C:\Users\Nik>
```
то значит всё окей, и вы можете запустить godot2aab, если нет то выберите переменную `Path`, нажмите `Изменить...`, в открывшимся окне нажмите `Создать`, и в конец впишите то что вы вписали в JAVA_HOME но добавьте `\bin` в конце, и попробуйте ещё раз.

(пример: `D:\SDKs\Android\Studio\jre\bin`)

После того как вы запустили godot2aab посмотрите вниз на textbox, если вы видите там что-то такое:
```
Trying to find SDKs and Java...
Found Java at: D:\SDKs\Android\Studio\jre\bin\java.exe
Java version: openjdk version "1.8.0_212-release"
Android SDK Path: D:\SDKs\Android\Sdk

godot2aab version 1.1 is ready for you, user! meow.
```

Где после Found Java at: ваш путь к джаве (они могут быть разные, если у вас уже стоит джава не от Android Studio, это нормально, самому godot2aab нужна джава только для запуска apktool, а ему всё равно какая джава)

и Android SDK Path: то что вы указали в ANDROID_HOME

то значит всё окей. Если вы видите `CANNOT FIND JAVA!!` то значит инструмент всё равно не может найти джаву, попробуйте поставить джаву заного, или напишите мне в дискорде `nik#5351` :).

Теперь вам нужно в `A. Studio Path:` выбрать ваш exe файл Android Studio,

в `Project Path:` выбрать файл `project.godot`,

в `Built APK Path:` выбрать экспортированый apk игры (он нужен для того чтобы из него достать ресурсы),

ну и в `apktool Path:` выбрать jar файл apktool, скачать можно здеся (спасибо iBotPeaches за инструмент!): https://bitbucket.org/iBotPeaches/apktool/downloads/

После этого можете поставить галочки по желанию, не советую вам убирать вторую галку, т.к. если инструмент вдруг запорет ваш пример экспорта его нужно будет поставить заного, а так инструмент всегда будет его копировать и все операции делать в копии.

Первая галочка просто означает как собрать проект, если она стоит то будет открыт Android Studio (ему нужно некоторое время чтобы подгрузить проект), а если не поставлена, то откроется окошко командной строки с Gradle который попробует собрать ваш проект без студии.

Так или иначе у вас должен появится файл `buildaab.aab` который вы можете выложить в Гоголь Плей.



Удачи!