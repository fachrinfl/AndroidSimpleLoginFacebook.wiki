## Setup Project Before Running

- Fix Error Google Services

```
Execution failed for task ':app:processDebugGoogleServices'
```
Remove or comments in code at pinjam-modal-mobile\android\app\build.gradle
```aidl
apply plugin: 'com.google.gms.google-services'
```

- Fix Error dex merge when build the apps
Update version in: node_modules/react-native-android-geolocation/build.gradle as below (version must be same)
```aidl
dependencies {
  ...
  compile 'com.google.android.gms:play-services-location:9.2.1'
  ...
}
```

- Fix Error `npm install`

```
npm ERR! path C:\Users\fedria\Documents\ReactNative-Projects\pinjam-modal\node_modules\react-native-facebook-login
```
Remove folder .git at pinjam-modal\node_modules\react-native-facebook-login



- Fix Error apps crash in push notification configure
Update version in: node_modules/react-native-push-notification/android/build.gradle as below (version must be same)
```aidl
dependencies {
  ...
    compile 'com.google.android.gms:play-services-gcm:9.2.1'
  ...
}
```

- Fix Warning PERMISSIONS.READ_CALL_LOG
Add a line of code to file: node_modules/react-native-permissions/lib/permissions.android.js as below
```aidl
const permissionTypes = {
  ...
  callLogs: PermissionsAndroid.PERMISSIONS.READ_CALL_LOG,
  eventWrite: PermissionsAndroid.PERMISSIONS.WRITE_CALENDAR,
  ...
}
```

- Add Read All Fintech App and MsOffice Apps
Add a line of code to file: node_modules/react-native-check-app-install/app-list.js as below
```aidl
export const APP_LIST = {
  ...
    "danarupiah": {pkgName: "id.danarupiah.weshare.jiekuan", urlScheme: "xxx", urlParams: ""},
    "indodana": {pkgName: "com.indodana.app", urlScheme: "xxx", urlParams: ""},
    "tunaiku": {pkgName: "com.tunaikumobile.app", urlScheme: "xxx", urlParams: ""},
    "tokomodal": {pkgName: "id.co.tokomodal.mobile", urlScheme: "xxx", urlParams: ""},
    "rupiahplus": {pkgName: "com.yinshan.program.banda", urlScheme: "xxx", urlParams: ""},
    "finmas": {pkgName: "com.oriente.finmas", urlScheme: "xxx", urlParams: ""},
    "karapoto": {pkgName: "com.geanydev.karapoto", urlScheme: "xxx", urlParams: ""},
    "ammana": {pkgName: "id.ammana.app", urlScheme: "xxx", urlParams: ""},
    "cashwagon": {pkgName: "ph.cashwagon.mobile", urlScheme: "xxx", urlParams: ""},
    "danamerdeka": {pkgName: "com.danamerdeka.android", urlScheme: "xxx", urlParams: ""},

    "cicil": {pkgName: "id.co.cicil", urlScheme: "xxx", urlParams: ""},
    "qreditt": {pkgName: "com.qreditt2", urlScheme: "xxx", urlParams: ""},
    "doit": {pkgName: "com.qy.doit", urlScheme: "xxx", urlParams: ""},
    "rupiahcepat": {pkgName: "com.loan.cash.credit.easy.kilat.cepat.pinjam.uang.dana.rupiah", urlScheme: "xxx", urlParams: ""},
    "danabijak": {pkgName: "com.wDanaBijak_7670798", urlScheme: "xxx", urlParams: ""},
    "cashcepat": {pkgName: "com.ecreditpal.cashloan.indo", urlScheme: "xxx", urlParams: ""},
    "danamas": {pkgName: "id.co.danamas.v5", urlScheme: "xxx", urlParams: ""},
    "investree": {pkgName: "id.investree", urlScheme: "xxx", urlParams: ""},
    "modalkuinvestment": {pkgName: "id.co.modalku.investor", urlScheme: "xxx", urlParams: ""},
    "modalkudanausaha": {pkgName: "id.co.modalku.danacepat", urlScheme: "xxx", urlParams: ""},

    "awantunai": {pkgName: "com.awantunai.app", urlScheme: "xxx", urlParams: ""},
    "klikacc": {pkgName: "com.klikacc.android", urlScheme: "xxx", urlParams: ""},
    "crowdo": {pkgName: "com.crowdo.p2pconnect", urlScheme: "xxx", urlParams: ""},
    "uangteman": {pkgName: "com.dai.uangteman", urlScheme: "xxx", urlParams: ""},
    "dompetkilat": {pkgName: "com.dompetkilat.pinjaman", urlScheme: "xxx", urlParams: ""},
    "invoila": {pkgName: "com.solmitrafintec.solmitramobile", urlScheme: "xxx", urlParams: ""},
    "kimo": {pkgName: "kimo.pinjaman.cma", urlScheme: "xxx", urlParams: ""},
    "tunaikita": {pkgName: "com.tunaikita.cashloan", urlScheme: "xxx", urlParams: ""},
    "winwin": {pkgName: "metis.winwin", urlScheme: "xxx", urlParams: ""},
    "igrow": {pkgName: "id.igrow.sponsor", urlScheme: "xxx", urlParams: ""},

    "pinjamango": {pkgName: "com.pinjamango", urlScheme: "xxx", urlParams: ""},
    "kreditpintar": {pkgName: "com.kreditpintar", urlScheme: "xxx", urlParams: ""},
    "kredito": {pkgName: "com.kredito.id", urlScheme: "xxx", urlParams: ""},
    "kuredi": {pkgName: "com.kuredi.cash", urlScheme: "xxx", urlParams: ""},
    "pinjamuang": {pkgName: "com.pinjamuang.loan", urlScheme: "xxx", urlParams: ""},
    "danapinjaman": {pkgName: "com.finlabtech.danapinjaman", urlScheme: "xxx", urlParams: ""},
    "cashbon": {pkgName: "com.finlabtech.cashbon", urlScheme: "xxx", urlParams: ""},
    "utunai": {pkgName: "com.wecash.app", urlScheme: "xxx", urlParams: ""},
    "pasarpinjam": {pkgName: "com.pasarpinjam.android", urlScheme: "xxx", urlParams: ""},
    "pinjamplus": {pkgName: "com.cd.pinjamplus", urlScheme: "xxx", urlParams: ""},

    "alipinjaman": {pkgName: "com.alipinjaman.storm", urlScheme: "xxx", urlParams: ""},
    "supercash": {pkgName: "com.credit.vcard", urlScheme: "xxx", urlParams: ""},
    "danaflash": {pkgName: "com.danaflash.VNXOd", urlScheme: "xxx", urlParams: ""},
    "pinjamduit": {pkgName: "com.stanfordtek.pinjamduit", urlScheme: "xxx", urlParams: ""},
    "tangbull": {pkgName: "com.tangbull.phonerepayment", urlScheme: "xxx", urlParams: ""},
    "danaindonesia": {pkgName: "com.wDanaIndonesia_7493489", urlScheme: "xxx", urlParams: ""},
    "halocash": {pkgName: "id.halocash", urlScheme: "xxx", urlParams: ""},
    "uangbagus": {pkgName: "com.uangbagus.ub", urlScheme: "xxx", urlParams: ""},
    "flashrupiah": {pkgName: "com.lbz.flash.rupiah", urlScheme: "xxx", urlParams: ""},
    "uangtunai": {pkgName: "com.uangtu.uangtunai", urlScheme: "xxx", urlParams: ""},

    "ayorupiah": {pkgName: "com.ipogroup.ayorupiah", urlScheme: "xxx", urlParams: ""},
    "godana": {pkgName: "com.ps.godana", urlScheme: "xxx", urlParams: ""},
    "pnjmnpetir": {pkgName: "com.rpnowtunai.pnjmnpetir", urlScheme: "xxx", urlParams: ""},
    "minirupiah": {pkgName: "com.minirupiah.mr", urlScheme: "xxx", urlParams: ""},
    "goduit": {pkgName: "com.ps.goduit", urlScheme: "xxx", urlParams: ""},
    "pinjaminuang": {pkgName: "id.easytechno.pinjamanonline", urlScheme: "xxx", urlParams: ""},
    "tunaiplus": {pkgName: "com.tunaiplus.uang", urlScheme: "xxx", urlParams: ""},
    "sakudanarupiah": {pkgName: "com.cashkilatindustri.sakudanarupiah", urlScheme: "xxx", urlParams: ""},
    "pinjamyuk": {pkgName: "com.kkii", urlScheme: "xxx", urlParams: ""},
    "wecash": {pkgName: "com.tunaikita.id.wecash", urlScheme: "xxx", urlParams: ""},

    "cashdanakilat": {pkgName: "com.cashkilatindustri.cashdanakilat", urlScheme: "xxx", urlParams: ""},
    "gocard": {pkgName: "com.creditloan.gocard", urlScheme: "xxx", urlParams: ""},
    "uangonline": {pkgName: "com.uangonline.borrowmoney.indonesia", urlScheme: "xxx", urlParams: ""},
    "danaku": {pkgName: "com.raja.danaku", urlScheme: "xxx", urlParams: ""},
    "easycash": {pkgName: "com.fintopia.idnEasycash.google", urlScheme: "xxx", urlParams: ""},
    "danasukses": {pkgName: "com.pratama.danasukses", urlScheme: "xxx", urlParams: ""},
    "superuang": {pkgName: "com.pinjam.rupiah", urlScheme: "xxx", urlParams: ""},
    "pinjamanuang": {pkgName: "com.pinjaman.uangdana", urlScheme: "xxx", urlParams: ""},
    "kreditmini": {pkgName: "com.uangtech.kreditmini", urlScheme: "xxx", urlParams: ""},
    "kamidanarupiah": {pkgName: "com.sakucepiatindustri.kamirdanarupiah", urlScheme: "xxx", urlParams: ""},

    "creditsmart": {pkgName: "com.quant.creditsmart", urlScheme: "xxx", urlParams: ""},
    "bostunai": {pkgName: "com.tl.bostunai", urlScheme: "xxx", urlParams: ""},
    "mitraku": {pkgName: "com.bprmk.mitraku.sl4v4r4o7i3", urlScheme: "xxx", urlParams: ""},
    "gopinjaman": {pkgName: "la.dahuo.app.android.xiaojia.in.beikeqianbao", urlScheme: "xxx", urlParams: ""},
    "dori": {pkgName: "com.hariarta.sedana.dori", urlScheme: "xxx", urlParams: ""},
    "rupiahkita": {pkgName: "com.haiqian.kita", urlScheme: "xxx", urlParams: ""},
    "tplus": {pkgName: "com.tl.tplus", urlScheme: "xxx", urlParams: ""},
    "kreditpas": {pkgName: "explorindo.id.kreditpas", urlScheme: "xxx", urlParams: ""},
    "tunaitunai": {pkgName: "com.tunaitunai.uang", urlScheme: "xxx", urlParams: ""},
    "pinjamanbostunai": {pkgName: "id.pinjaman.bostunai", urlScheme: "xxx", urlParams: ""},

    "investku": {pkgName: "com.investku.app", urlScheme: "xxx", urlParams: ""},
    "easypinjaman": {pkgName: "com.easypinjaman.easy", urlScheme: "xxx", urlParams: ""},
    "pinjamsaja": {pkgName: "com.pinjamsaja.pinjamsaja", urlScheme: "xxx", urlParams: ""},
    "tunaiwallet": {pkgName: "com.ps.tunaiwallet", urlScheme: "xxx", urlParams: ""},
    "pinjamanonlinecepat": {pkgName: "id.alvus.pinjamanonlinecepat", urlScheme: "xxx", urlParams: ""},
    "pcash": {pkgName: "com.pcash.inda", urlScheme: "xxx", urlParams: ""},
    "cashhp": {pkgName: "com.zzcm.overseas.mobileloan", urlScheme: "xxx", urlParams: ""},
    "pcashpinjamuang": {pkgName: "com.pcash.ind", urlScheme: "xxx", urlParams: ""},
    "gettunai": {pkgName: "com.gettunai.gettunai", urlScheme: "xxx", urlParams: ""},
    "sobatsaku": {pkgName: "com.increibleapps.app_117504_131311", urlScheme: "xxx", urlParams: ""},

    "fastrupiah": {pkgName: "weiju.FastRupiah.android", urlScheme: "xxx", urlParams: ""},
    "bambuloan": {pkgName: "com.bambushop", urlScheme: "xxx", urlParams: ""},
    "crowde": {pkgName: "com.crowde.investor", urlScheme: "xxx", urlParams: ""},
    "pinjamgampang": {pkgName: "com.kpt.android", urlScheme: "xxx", urlParams: ""},
    "julofinance": {pkgName: "com.julofinance.juloapp", urlScheme: "xxx", urlParams: ""},
    "asetku": {pkgName: "com.silvrr.finance", urlScheme: "xxx", urlParams: ""},
    "uangme": {pkgName: "com.cmcm.uangme", urlScheme: "xxx", urlParams: ""},
    "finlabtechpinjaman": {pkgName: "com.finlabtech.pinjaman", urlScheme: "xxx", urlParams: ""},
    "uangraja": {pkgName: "mobi.uangraja.android", urlScheme: "xxx", urlParams: ""},
    "kreditsolution": {pkgName: "id.compro.kreditsolutions", urlScheme: "xxx", urlParams: ""},

    "agentpinjam": {pkgName: "com.project.pinjam.agentpinjam", urlScheme: "xxx", urlParams: ""},
    "andarupiah": {pkgName: "com.luckysky.ucashind", urlScheme: "xxx", urlParams: ""},
    "pnjmncepat": {pkgName: "com.tunainowrp.pnjmncepat", urlScheme: "xxx", urlParams: ""},
    "uangrupiah": {pkgName: "com.pratama.uangrupiah", urlScheme: "xxx", urlParams: ""},
    "pinjamanonlinedenganktp": {pkgName: "com.susandev.pinjamanonlinedenganktp", urlScheme: "xxx", urlParams: ""},
    "robocash": {pkgName: "id.robocash.mobile", urlScheme: "xxx", urlParams: ""},
    "easykta": {pkgName: "com.wPinjamanOnlineEasyKta_6013953", urlScheme: "xxx", urlParams: ""},
    "danauang": {pkgName: "com.zxkj.loanshop", urlScheme: "xxx", urlParams: ""},
    "letsgorupiah": {pkgName: "com.letsgorupiah.letsgorupiah", urlScheme: "xxx", urlParams: ""},
    "akulaku": {pkgName: "io.silvrr.installment", urlScheme: "xxx", urlParams: ""},
    
    "myhomecredit": {pkgName: "id.co.myhomecredit", urlScheme: "xxx", urlParams: ""}
  ...
}
```

- Fix Error Build freshchat-sdk @Override
Remove a line of code to file: node_modules\react-native-android-library-freshchat-sdk\android\src\main\java\com\android\freshchatSdk\FreshChatReactPackage.java as below
```aidl
    // @Override
    public List<Class<? extends JavaScriptModule>> createJSModules() {
        return Collections.emptyList();
    }
```
- Fix Error Freshchat Missing/Bad FileProvider for Freshchat.(Error Code : 354)
add code below in file pinjam-modal-mobile\node_modules\react-native-android-library-freshchat-sdk/manifests/AndroidManifest.xml
```aidl
<?xml version="1.0" encoding="utf-8"?>
 <manifest
     xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.android.freshchatSdk">
     <application>
         <provider
             android:name="android.support.v4.content.FileProvider"
             android:authorities="com.example.demoapp.provider"
             android:exported="false"
             android:grantUriPermissions="true">
             <meta-data
                 android:name="android.support.FILE_PROVIDER_PATHS"
                 android:resource="@xml/freshchat_file_provider_paths" />
         </provider>
     </application>
 </manifest>
```

- Fix Error freshchat-sdk notification Provider
replace this file: node_modules\react-native-android-library-freshchat-sdk\android\src\main\AndroidManifest.xml
```aidl
<?xml version="1.0" encoding="utf-8"?>
<manifest
  xmlns:android="http://schemas.android.com/apk/res/android"
  package="com.android.freshchatSdk"
  >
    <application>
      <provider
            android:name="android.support.v4.content.FileProvider"
            android:authorities="com.example.demoapp.provider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/freshchat_file_provider_paths" />
        </provider>
    </application>
</manifest>
```

- Fix Error image picker 
replace this file: node_modules\react-native-image-picker\android\src\main\AndroidManifest.xml
```aidl
<?xml version="1.0" encoding="utf-8"?>
<manifest
  xmlns:android="http://schemas.android.com/apk/res/android"
  package="com.imagepicker"
  >
    <application>
      <provider
            android:name="com.imagepicker.FileProvider"
            android:authorities="${applicationId}.provider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/provider_paths" />
        </provider>
    </application>
</manifest>
```

- Fix Error Google Place Picker
Update version in: node_modules/react-native-google-place-picker/android/build.gradle as below (version must be same)
```aidl
dependencies {
    compile 'com.facebook.react:react-native:+'
    compile 'com.google.android.gms:play-services-location:9.2.1'
    compile 'com.google.android.gms:play-services-places:9.2.1'
}
```
Remove a line of code to file: node_modules\react-native-google-place-picker\android\src\main\java\com\reactlibrary\RNGooglePlacePickerPackage.java as below
```aidl
    // @Override  
    public List<Class<? extends JavaScriptModule>> createJSModules() {
        return Collections.emptyList();
    }
```

## If Setup above have been done
```
react-native run-android
```