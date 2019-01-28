In order for the user to use the CMYK-UI frameworks components, it is necessary to make a simple installation. After creating a project (the latest version of API 26 Android 8.0 Oreo), it is necessary to implement the CMYK-UI library. 


Instaling CMYK UI is easy. All you need to do is add a few lines into your root build.gradle and modul bulid.gradle.<br>
1. Add maven repo to root bulid.gradle: 
```gradle
repositories {
        google()
        jcenter()
        maven {
            url  "https://cmykui.bintray.com/maven"
        }
    }  
  ```

2. Add two dependencies into module build.gradle:
```gradle
  dependencies {
    implementation 'com.android.support:percent:28.0.0'
    implementation 'hr.foi.air.cmykui:cmykui:0.3.8'
}
```

there you go! you are ready to use CMKY UI.