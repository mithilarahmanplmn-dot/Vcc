
name: HTTP Custom Android Build

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    name: Build HTTP Custom APK
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK
        run: sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Create Android project
        shell: bash
        run: |
          mkdir -p app/src/main/java/com/httpcustom/app

          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "HTTP Custom"
          include ':app'
          EOF

          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.6.1' apply false
          }
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
          }

          android {
              namespace 'com.httpcustom.app'
              compileSdk 35

              defaultConfig {
                  applicationId 'com.httpcustom.app'
                  minSdk 23
                  targetSdk 28
                  versionCode 6
                  versionName '6.0'
              }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:theme="@android:style/Theme.Material.NoActionBar"
                  android:label="HTTP Custom"
                  android:allowBackup="false">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > app/src/main/java/com/httpcustom/app/MainActivity.java <<'EOF'
          package com.httpcustom.app;

          import android.app.Activity;
          import android.os.Bundle;
          import android.graphics.Color;
          import android.view.Gravity;
          import android.widget.*;

          public class MainActivity extends Activity {
              @Override
              public void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);

                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setGravity(Gravity.CENTER);
                  root.setPadding(28, 28, 28, 28);
                  root.setBackgroundColor(Color.rgb(9, 17, 34));

                  TextView title = new TextView(this);
                  title.setText("HTTP CUSTOM");
                  title.setTextSize(30);
                  title.setTextColor(Color.WHITE);
                  title.setGravity(Gravity.CENTER);

                  TextView version = new TextView(this);
                  version.setText("VERSION 6.0");
                  version.setTextSize(14);
                  version.setTextColor(Color.rgb(80, 190, 255));
                  version.setGravity(Gravity.CENTER);

                  TextView status = new TextView(this);
                  status.setText("DISCONNECTED");
                  status.setTextSize(18);
                  status.setTextColor(Color.LTGRAY);
                  status.setGravity(Gravity.CENTER);

                  Button connect = new Button(this);
                  connect.setText("CONNECT");
                  connect.setOnClickListener(v ->
                      status.setText("VPN ENGINE NOT CONFIGURED")
                  );

                  root.addView(title);
                  root.addView(version);
                  root.addView(status);
                  root.addView(connect);

                  setContentView(root);
              }
          }
          EOF

      - name: Build APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: HTTP-Custom-6.0-APK
          path: app/build/outputs/apk/debug/app-debug.apk
          
