## Easy Method (Using Git Action)
* Fork this respository <a href="https://github.com/anandnet/build-HM">build HM</a> 
* Go to Actions Tab 
* You will find following workflows
  - Build all app at once
  - Build Android apk
  - Build linux deb
  - Build Windows exe
* Choose whatever you want to build
* Click "Run workflow" and let it be completed (you can also check building logs by clicking on running workflow)
* Once completed open workflow logs and find required app bin in Artifacts section.

<b>(Note: For android if you have already installed that may causes conflict in package while installing due to signing key mismatch(automatically it will be signed using debug singing key). so, app will not be updated in that case)</b>


## Manual Method
* Install flutter in your machine , check <a href= "https://docs.flutter.dev/get-started/install">here</a> for installation instruction according to your requirement
* Open your terminal/cmd and clone Harmony music repository
```git clone https://github.com/anandnet/Harmony-Music.git```
* Go to Harmony music dir ```cd Harmony-Music```

### For Android apk
* Run following command
```
flutter clean
flutter build apk --split-per-abi --release
```
Apk will be found at Harmony-Music/build/app/outputs/flutter-apk/

### For Windows exe
* install <a href="https://jrsoftware.org/isinfo.php">inno setup 6</a>
* Run following command
```
echo "const updateCheckFlag = true;" > update_check_flag_file.dart
dart pub global activate flutter_distributor
flutter_distributor package --platform windows --targets exe
```
Exe will be found at Harmony-Music/dist/

### For linux
* Run following command
```
sudo apt-get install libmpv-dev mpv libayatana-appindicator3-dev ninja-build libgtk-3-dev
dart pub global activate flutter_distributor
flutter_distributor package --platform linux --targets deb
```
deb file will be found at Harmony-Music/dist/

#### To enable update check run ``` echo "const updateCheckFlag = true;" > update_check_flag_file.dart ``` in terminal/cmd or manually edit file ```Harmony-Music\lib\utils\update_check_flag_file.dart``` and set ```updateCheckFlag``` to ```true```
#### To update localization file run ``` dart localization/generator.dart ```