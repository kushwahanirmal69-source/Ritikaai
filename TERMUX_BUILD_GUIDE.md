# RITIKA AI — Termux Build Guide

Termux (ARM phone) par Android app build karne ke liye ek problem hai: Google ke official
`aapt2` / `zipalign` x86 Linux ke liye bane hain, ARM par nahi chalte. Isliye hum Termux ka apna
`aapt2` use karte hain aur ek aarch64 Android SDK use karte hain.

> Zaroori: Termux **F-Droid** se install karein (Play Store wala purana hai).
> Free storage: kam se kam 5 GB. RAM: 4 GB+ better.

## 1. Termux setup

```bash
pkg update -y && pkg upgrade -y
termux-setup-storage          # storage permission "Allow" karein
pkg install -y git wget unzip zip curl
```

## 2. Build dependencies

```bash
pkg install -y openjdk-17 gradle kotlin aapt2 apksigner
java -version                 # 17.x aana chahiye
```

## 3. Android SDK configure karna

Aarch64 SDK (build-tools + platform-tools) chahiye. Community build
`lzhiyong/termux-ndk` ke releases page par milti hai
(https://github.com/lzhiyong/termux-ndk/releases) — wahan se latest **android-sdk** aarch64 zip
download karein. Neeche file name apne download ke hisaab se badal dein.

```bash
mkdir -p ~/android-sdk && cd ~/android-sdk
wget <ANDROID_SDK_AARCH64_ZIP_URL> -O sdk.zip
unzip -q sdk.zip && rm sdk.zip
ls                            # build-tools, platform-tools dikhne chahiye
```

Platform 35 ka `android.jar` chahiye (compileSdk = 35):

```bash
mkdir -p ~/android-sdk/platforms
cd ~/android-sdk
wget https://dl.google.com/android/repository/platform-35_r01.zip -O p35.zip
unzip -q p35.zip -d platforms && mv platforms/android-15 platforms/android-35 2>/dev/null
rm p35.zip
ls platforms/android-35/android.jar
```

> Agar `platforms/android-35` folder ka naam alag nikle, to usse rename karke `android-35` kar dein.
> Agar URL kaam na kare, Google ke repository XML me naya naam dekhein.

Environment variables (permanent):

```bash
cat >> ~/.bashrc <<'EOF'
export JAVA_HOME=$PREFIX/lib/jvm/java-17-openjdk
export ANDROID_HOME=$HOME/android-sdk
export ANDROID_SDK_ROOT=$HOME/android-sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
EOF
source ~/.bashrc
```

## 4. Project ready karna

```bash
# zip ko storage se Termux me nikalein
cp ~/storage/downloads/RitikaAI-phase1.zip ~/
cd ~ && unzip -q RitikaAI-phase1.zip && cd RitikaAI

# SDK path batana
echo "sdk.dir=$HOME/android-sdk" > local.properties

# Termux wala aapt2 use karna (ZAROORI)
echo "android.aapt2FromMavenOverride=$PREFIX/bin/aapt2" >> gradle.properties

# Gradle wrapper banana (jar file yahin generate hoti hai)
gradle wrapper --gradle-version 8.9
chmod +x gradlew
```

## 5. Debug APK build

```bash
./gradlew assembleDebug --no-daemon -Dorg.gradle.jvmargs="-Xmx1536m"
```

Pehli build 10–25 minute le sakti hai (dependencies download hoti hain). Phone ko charging par
rakhein aur screen on rakhein.

APK yahan milegi:

```
app/build/outputs/apk/debug/app-debug.apk
```

## 6. APK install karna

```bash
cp app/build/outputs/apk/debug/app-debug.apk ~/storage/downloads/RitikaAI.apk
```

Phir File Manager se `Downloads/RitikaAI.apk` kholein → "Install unknown apps" allow karein → Install.

Ya Termux se direct:

```bash
termux-open ~/storage/downloads/RitikaAI.apk
```

## Common errors

| Error | Fix |
|---|---|
| `aapt2 ... Syntax error: "(" unexpected` | `android.aapt2FromMavenOverride` line gradle.properties me add karein |
| `SDK location not found` | `local.properties` me `sdk.dir=` sahi path ke saath |
| `Failed to find Build Tools revision 34.0.0` | SDK zip ke `build-tools/` ka folder naam dekhein; `app/build.gradle.kts` ke `android {}` me `buildToolsVersion = "<wahi version>"` likhein |
| `Failed to find target android-35` | `platforms/android-35/android.jar` check karein |
| `OutOfMemoryError` / Gradle kill ho jaye | `-Xmx1024m` try karein, baaki apps band karein, `--no-daemon` rakhein |
| `Unsupported Java version` | `java -version` 17 hona chahiye |

## Alternative (agar Termux me dikkat aaye)

- **AndroidIDE** app (phone par Android Studio jaisa IDE) — project open karke Build → Run.
- Ya project ko PC par Android Studio me kholein: *Build → Build APK(s)*.

> Note: SDK download links aur naam samay ke saath badal sakte hain; maine yahan se unhe
> test nahi kiya, isliye agar koi step fail ho to error ka text bhej dein, main fix bata dunga.
