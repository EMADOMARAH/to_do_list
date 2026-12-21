# Flutter task list

Create, edit and delete tasks with a name and priority in a local SQLite database.

## Screen previews

These previews were reconstructed from the Flutter widgets and bundled assets. Spacing and typography may differ on a device. The task names are examples.

| [Add task](lib/database_screen.dart) |
| :---: |
| <img src="docs/screens/database_screen.png" width="235" alt="Add task"> |

## How it works

The database screen inserts a task through a transaction, reads the Tasks table and targets an individual row by ID for updates and deletion. The dialog collects the values used by these operations.

**Flutter / Dart** · [main.dart](lib/main.dart) · [database_screen.dart](lib/database_screen.dart)

## Run locally

Use a Flutter release that bundles Dart `>=2.7.0 <3.0.0`, as specified in [pubspec.yaml](pubspec.yaml). Run these commands from the project root with an emulator or device connected.

```sh
flutter pub get
flutter run
```

## Try it

Create two tasks with the same name and different priorities. Edit one, delete the other and reopen the app to check that the intended row survived.
