# Application

## Gradle

We add below codes to root build.gradle file (not module build.gradle file).

    allprojects {
        repositories {
            jcenter()
        }
    }

And we add a dependency code to module's build.gradle file.

    dependencies {
        implementation "com.github.skydoves:elasticviews:2.0.5"
        implementation "gun0912.ted:tedpermission:2.1.0"
        implementation 'com.soundcloud.android:android-crop:1.0.1@aar'
        implementation "com.github.skydoves:flourish:1.0.0"
        implementation "com.github.skydoves:expandablelayout:1.0.3"
        implementation "com.google.android.material:material:1.0.0"
        implementation "com.github.skydoves:baserecyclerviewadapter:0.1.3"
        implementation 'de.hdodenhof:circleimageview:3.0.0'
        implementation 'com.github.bumptech.glide:glide:4.9.0'
        implementation "com.github.skydoves:progressview:1.0.5"
    }

Also, it uses permission to use function

       <manifest xmlns:android="http://schemas.android.com/apk/res/android"
           package="com.powl.graduation">

           <uses-permission android:name="android.permission.INTERNET" />
           <uses-permission android:name="android.permission.CAMERA" />
           <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
           <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
       </manifest>

# Python Server