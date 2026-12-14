# Planner

Моё первое Android-приложение на Kotlin. Пользователь добавляет план на дату и может открыть **два списка** — все записи или только планы на сегодня.

## Как устроена выборка

[DbHelper.kt](app/src/main/java/com/example/englishwordsapp/DbHelper.kt) хранит записи в одной таблице SQLite `plans`. Метод `getTodayItems()` форматирует текущую дату как `dd.MM.yyyy` и передаёт её параметром в запрос:

```sql
SELECT * FROM plans WHERE date = ?
```

[AddActivity.kt](app/src/main/java/com/example/englishwordsapp/AddActivity.kt) отвечает за ввод плана, [ItemsActivity.kt](app/src/main/java/com/example/englishwordsapp/ItemsActivity.kt) и [AllItemsActivity.kt](app/src/main/java/com/example/englishwordsapp/AllItemsActivity.kt) — за экраны списков. Элементы отображает [ItemsAdapter.kt](app/src/main/java/com/example/englishwordsapp/ItemsAdapter.kt).

**Проверка.** Создайте два плана — на сегодня и на завтра. В общем списке должны быть обе записи, в сегодняшнем — только первая. Для сравнения дат важно сохранять ведущие нули дня и месяца.

## Запуск на Android

Откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Выберите модуль `app` и устройство с Android 7.0 (API 24) или новее. [Конфигурация сборки](app/build.gradle.kts).

Сборка debug APK из корня проекта в Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

В macOS и Linux используйте `sh gradlew :app:assembleDebug`.
