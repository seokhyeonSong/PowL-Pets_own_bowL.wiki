
# Getting started

## Installation

Clone the git repository. <br>
We will call the cloned repository as ***$home***<br>

    git clone https://github.com/seokhyeonSong/PowL-Pets_own_bowL.git
    cd PowL-Pets_own_bowL.git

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

## Run (How to register the pet's photo)