## How to change the project language level in Android Studio

Add compile options to build.gradle inside android { ... }:  

    compileOptions {  
        sourceCompatibility JavaVersion.VERSION_1_8 
        targetCompatibility JavaVersion.VERSION_1_8
     }

