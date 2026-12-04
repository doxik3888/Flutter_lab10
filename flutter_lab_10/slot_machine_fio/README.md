# Лабораторная работа №10. Слот-машина

Автор: Демочкин Дмитрий Александрович. 
Группа: ИСП-241. 
Преподаватель: Леонтьев Денис Александрович.

## Запуск

```bash
git clone <[URL_вашего_репозитория](https://github.com/doxik3888/Flutter_lab10/edit/main/flutter_lab_10/slot_machine_fio)>
cd slot_machine_lab10
flutter pub get
flutter run -d chrome
```

Для запуска на Android-устройстве или эмуляторе:

```bash
flutter run -d ID_устройства
```

Звук включается отдельной кнопкой; до её нажатия приложение молчит.

## Сборка Android

```bash
flutter build apk --release
```

Готовый файл: `build/app/outputs/flutter-apk/app-release.apk`.
Проверенные Flutter/Dart: Flutter 3.47.9 (channel stable), Dart 3.13.7.
Изучено: состояние и анимация; локальные ресурсы; аудиофокус; жизненный цикл и освобождение плееров; иконки; Web и Android release-сборки.
