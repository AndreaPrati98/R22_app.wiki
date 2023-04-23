Welcome to the R22_app wiki!

For the installation of flutter I suggest to look at the [official documentation](https://docs.flutter.dev/get-started/install).\
As an text editor I used VS code because it's lighter than Android Studio.

Here a useful [Flutter Course](https://fluttercrashcourse.com/), in case you need. \
Other courses offered directly by Google are [here](https://codelabs.developers.google.com/?text=flutter).

# R22_app

The idea behind this application is to make possible to record live the data recorded and streamed by the **WIO Terminal**. 

Therefore, the application is logically splitted in 3 sections:
- Bluetooth connection: this section is used to handle the connection with the device
- Recording: it is used to handle the recordings on the phones. Start and Stop the recording
- Share: this section is the less developed, it is meant to be the screem from which is possible to share in different ways the recordings.

## Organization of the repository

The repository has 2 branches:
- master
- master-2 (this one has is more **advanced**)

The first one is the **older**, it's using a bluetooth library that is not actually working on real smartphone (don't know why) but it's simpler the structure of the project. Therefore, I preferred to keep the older version, I suggest to start understanding the project on that _master_ and, after when the developer will be more confident on the project, it can move to the branch _master-2_, which is more complicated on the bluetooth side and use a more complex library.

About the libraries, here the explanation on the ones about bluetooth: \
In order to enable the bluetooth on a real smartphone, firstly the [flutter_blue](https://pub.dev/packages/flutter_blue) and [flutter_blue_plus](https://pub.dev/packages/flutter_blue_plus) packages have been tried, but they seemed to not work. Then, [flutter_reactive_ble](https://pub.dev/packages/flutter_reactive_ble) package has been found, considerated that it's maintained by [Philips](https://pub.dev/publishers/meethue.com/packages) company it's been more logical to try to develop the application around this last package, since it's at the 5th version and it is, again, backed by Philips. 

# Create the documentation (Available only for branch _master-2_)

For documentation [dartdoc](https://pub.dev/packages/dartdoc) has been used. \
It's a super easy and super useful package that allow to create html pages automatically out of a flutter application (or dart code).

In order to create the doc you have to write in the cmd from the root of the **Flutter** project: \
```bash
$ dart doc .
```

Then, you can type: \
```bash
$ dart pub global activate dhttpd
$ dhttpd --path doc/api
```