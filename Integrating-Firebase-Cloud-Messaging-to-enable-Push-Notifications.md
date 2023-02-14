# Configuring Laravel Backend

1. Install /laravel-notification-channels/fcm using Composer

```sh
composer require laravel-notification-channels/fcm:~2.0
```

2. Install /kreait/laravel-firebase using Composer

```sh
composer require kreait/laravel-firebase
```
3. Publish the configuration for firebase

```sh
php artisan vendor:publish --provider="Kreait\Laravel\Firebase\ServiceProvider" --tag=config
```

4. Create (or open) a Firebase project from [Firebase](https://console.firebase.google.com)


# Configuring Flutter

Set up Flutterfire in the flutter root (see https://firebase.flutter.dev/docs/overview/).

Note: Before the following instructions, make sure you 1) create a firebase project and 2) login to the CLI with `firebase login`.

1. Add the firebase_core to the project

```bash
flutter pub add firebase_core
```

2. Install flutterfire_cli

```bash
dart pub global activate flutterfire_cli
```

3. Run configure

```bash
flutterfire configure
```

Note: When trying to build apps using xcode, open the `.xcworkspace` instead of the `.xcodeproj` file.