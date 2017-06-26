apply plugin: 'com.android.application'
//apply plugin: 'android-apt'
apply plugin: 'me.tatarka.retrolambda'

android {
    signingConfigs {
        signKey {
            keyAlias 'halove'
            keyPassword 'halove@hz'
            storeFile file('../platform.keystore')
            storePassword 'halove@hz'
        }
    }
    lintOptions{
        checkReleaseBuilds false
        abortOnError false
    }
    publishNonDefault true
    compileSdkVersion COMPILE_SDK_VERSION
    buildToolsVersion BUILD_TOOL_VERSION
    defaultConfig {
        minSdkVersion MIN_SDK_VERSION
        targetSdkVersion TARGET_SDK_VERSION
        signingConfig signingConfigs.signKey
        applicationId "com.halove.photostream"
        multiDexEnabled true
       ndk {
//            // halove手机是这个架构
//            abiFilters 'arm64-v8a'
//            //喜马拉雅只支持32位
            abiFilters  'armeabi'
       }
        dexOptions {
            jumboMode true
        }
        int major = 0
        int minor = 0
        int revision = 27
        versionCode major * 10000 + minor * 100 + revision
        versionName major + "." + minor + "." + revision
    }
    buildTypes {
        release {
            //是否混淆
            minifyEnabled true
            //是否zip对齐
            zipAlignEnabled true
            //是否去除无用资源
            shrinkResources true
            //签名配置
            signingConfig signingConfigs.signKey
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            applicationVariants.all { variant ->
                variant.outputs.each { output ->
                    def outputFile = output.outputFile
                    if (outputFile != null && outputFile.name.endsWith('.apk')) {
                        def fileName = "HalovePhotostream_${versionName}_${variant.productFlavors[0].name}_${variant.buildType.name}.apk"
                        output.outputFile = new File(outputFile.parent, fileName)
                    }
                }
            }
        }

        debug {
            minifyEnabled false
            shrinkResources false
            signingConfig signingConfigs.signKey
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    productFlavors {
        prd {
            dimension "server"
            buildConfigField('String', 'SERVER', '"https://prd.halove.com"')
            applicationId "com.halove.photostream"

        }
        beta {
            dimension "server"
            buildConfigField('String', 'SERVER', '"https://beta.halove.com"')
            applicationId "com.halove.photostream"

        }
        betatest {
            dimension "server"
            buildConfigField('String', 'SERVER', '"https://beta.halove.com"')
            applicationId "com.halove.photostream.test"

        }
        betaapp {
            dimension "server"
            buildConfigField('String', 'SERVER', '"https://beta.halove.com"')
            applicationId "com.halove.photostream"

        }
        api {
            dimension "server"
            buildConfigField('String', 'SERVER', '"https://api.halove.com"')
            applicationId "com.halove.photostream"

        }

    }
    dataBinding {
        enabled = true
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    //    apt APT_DAGGER
    compile fileTree(include: ['*.jar'], dir: 'libs')
    testCompile 'junit:junit:4.12'
    compile project(':view_model')
    compile project(':capture')
    compile project(':album')
    // 支持fresco的图片放大缩小
    compile 'me.relex:photodraweeview:1.1.1'
    //裁剪图片 2.1.1 会导致崩溃
    compile 'com.yalantis:ucrop:2.2.0'
    //二维码扫描
    compile 'com.google.zxing:core:3.2.1'
    compile 'cn.bingoogolapple:bga-qrcodecore:1.1.0@aar'
    compile 'cn.bingoogolapple:bga-zxing:1.1.0@aar'
    //支持库
    compile 'com.android.support:gridlayout-v7:' + SUPPORT_VERSION
    compile 'com.android.support:design:' + SUPPORT_VERSION
    // 视频播放控件
    compile 'com.google.android.exoplayer:exoplayer:r2.0.4'
    //子女端
    //老人端
    compile 'com.halove.android.service:HalovePush:0.4.0@aar'
    compile 'com.halove.android.service:HaloveLocation:0.4.4@aar'
    compile('com.halove.android.service:HaloveSSO:0.4.21@aar') {
        transitive = true
    }
    compile 'com.android.support:cardview-v7:' + SUPPORT_VERSION
    compile 'com.daasuu:EasingInterpolator:1.0.0'
    // 开启multiDexEnabled所需
    compile('com.halove.android:HaloveFramework:0.4.23@aar') {
        transitive = true
    }
    compile 'com.github.orhanobut:logger:1.12'
    compile 'com.qiniu:qiniu-android-sdk:7.2.0'
    compile 'org.greenrobot:greendao:3.1.0'
    compile 'com.facebook.fresco:fresco:0.14.1'
    compile 'com.halove.android:HaloveUpdater:0.5.6@aar'
    compile 'jp.wasabeef:recyclerview-animators:2.2.6'
    // 图片加载
    annotationProcessor 'com.google.dagger:dagger-compiler:2.+'

    compile ("com.halove.guide:experiencebinder:1.0"){
        transitive = true
    }

}
task customBuild(dependsOn: ['assemblePrdDebug', 'assembleBetaDebug', 'assembleApiDebug', 'assembleApiRelease']) {
}


task cloudBuild(dependsOn: ['clean', 'customBuild']) {
}