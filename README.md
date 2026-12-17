#name: Build Stride
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Create project
        run: |
          mkdir -p app/src/main/java/com/example/stride

          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = 'Stride'
          include ':app'
          EOF

          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
              namespace 'com.example.stride'
              compileSdk 34
              defaultConfig {
                  applicationId 'com.example.stride'
                  minSdk 29
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.ACTIVITY_RECOGNITION"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_HEALTH"/>
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
              <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
              <application android:label="Stride" android:theme="@android:style/Theme.DeviceDefault.DayNight">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
                  <service android:name=".StepService" android:foregroundServiceType="health" android:exported="false"/>
                  <receiver android:name=".BootReceiver" android:exported="false">
                      <intent-filter><action android:name="android.intent.action.BOOT_COMPLETED"/></intent-filter>
                  </receiver>
              </application>
          </manifest>
          EOF

          cat > app/src/main/java/com/example/stride/Store.java <<'EOF'
          package com.example.stride;
          import android.content.Context;
          import android.content.SharedPreferences;
          import java.text.SimpleDateFormat;
          import java.util.Calendar;
          import java.util.Locale;

          class Store {
              static SharedPreferences get(Context c) {
                  return c.getSharedPreferences("steps", Context.MODE_PRIVATE);
              }
              static String day(int ago) {
                  Calendar cal = Calendar.getInstance();
                  cal.add(Calendar.DATE, -ago);
                  return new SimpleDateFormat("yyyy-MM-dd", Locale.US).format(cal.getTime());
              }
          }
          EOF

          cat > app/src/main/java/com/example/stride/StepService.java <<'EOF'
          package com.example.stride;
          import android.app.*;
          import android.content.*;
          import android.content.pm.ServiceInfo;
          import android.hardware.*;
          import android.os.*;
          import android.provider.Settings;

          public class StepService extends Service implements SensorEventListener {
              private boolean listening;

              @Override public int onStartCommand(Intent intent, int flags, int id) {
                  NotificationManager nm = getSystemService(NotificationManager.class);
                  nm.createNotificationChannel(new NotificationChannel("steps", "Step counting", NotificationManager.IMPORTANCE_LOW));
                  PendingIntent open = PendingIntent.getActivity(this, 0, new Intent(this, MainActivity.class), PendingIntent.FLAG_IMMUTABLE);
                  Notification n = new Notification.Builder(this, "steps")
                          .setContentTitle("Stride is counting your steps")
                          .setSmallIcon(android.R.drawable.ic_menu_directions)
                          .setContentIntent(open)
                          .build();
                  if (Build.VERSION.SDK_INT >= 34) startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_HEALTH);
                  else startForeground(1, n);
                  if (!listening) {
                      SensorManager sm = getSystemService(SensorManager.class);
                      Sensor s = sm.getDefaultSensor(Sensor.TYPE_STEP_COUNTER);
                      if (s != null) listening = sm.registerListener(this, s, SensorManager.SENSOR_DELAY_NORMAL);
                  }
                  return START_STICKY;
              }

              @Override public void onSensorChanged(SensorEvent e) {
                  SharedPreferences p = Store.get(this);
                  long now = (long) e.values[0];
                  long last = p.getLong("last", -1);
                  int boot = Settings.Global.getInt(getContentResolver(), Settings.Global.BOOT_COUNT, 0);
                  long delta = 0;
                  if (last >= 0) delta = (boot != p.getInt("boot", boot) || now < last) ? now : now - last;
                  SharedPreferences.Editor ed = p.edit().putLong("last", now).putInt("boot", boot);
                  ed.putLong("raw", p.getLong("raw", 0) + delta);
                  if (!p.getBoolean("paused", false)) {
                      String today = Store.day(0);
                      ed.putLong(today, p.getLong(today, 0) + delta);
                  }
                  ed.apply();
              }

              @Override public void onAccuracyChanged(Sensor s, int a) {}
              @Override public IBinder onBind(Intent i) { return null; }
              @Override public void onDestroy() {
                  getSystemService(SensorManager.class).unregisterListener(this);
                  super.onDestroy();
              }
          }
          EOF

          cat > app/src/main/java/com/example/stride/BootReceiver.java <<'EOF'
          package com.example.stride;
          import android.Manifest;
          import android.content.*;
          import android.content.pm.PackageManager;

          public class BootReceiver extends BroadcastReceiver {
              @Override public void onReceive(Context c, Intent i) {
                  if (!Intent.ACTION_BOOT_COMPLETED.equals(i.getAction())) return;
                  if (c.checkSelfPermission(Manifest.permission.ACTIVITY_RECOGNITION) == PackageManager.PERMISSION_GRANTED)
                      c.startForegroundService(new Intent(c, StepService.class));
              }
          }
          EOF

          cat > app/src/main/java/com/example/stride/MainActivity.java <<'EOF'
          package com.example.stride;
          import android.Manifest;
          import android.app.*;
          import android.content.*;
          import android.content.pm.PackageManager;
          import android.hardware.*;
          import android.os.*;
          import android.text.InputType;
          import android.view.Gravity;
          import android.widget.*;

          public class MainActivity extends Activity {
              private TextView big, info, history;
              private Button pause, test;
              private ProgressBar bar;
              private final Handler handler = new Handler(Looper.getMainLooper());
              private final Runnable tick = new Runnable() {
                  public void run() { refresh(); handler.postDelayed(this, 1000); }
              };

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setGravity(Gravity.CENTER_HORIZONTAL);
                  root.setPadding(48, 96, 48, 48);
                  big = text(root, 64);
                  info = text(root, 18);
                  bar = new ProgressBar(this, null, android.R.attr.progressBarStyleHorizontal);
                  root.addView(bar, new LinearLayout.LayoutParams(-1, -2));
                  pause = button(root, "");
                  pause.setOnClickListener(v -> {
                      SharedPreferences p = Store.get(this);
                      p.edit().putBoolean("paused", !p.getBoolean("paused", false)).apply();
                      refresh();
                  });
                  button(root, "Set daily goal").setOnClickListener(v -> askGoal());
                  test = button(root, "");
                  test.setOnClickListener(v -> toggleTest());
                  history = text(root, 18);
                  ScrollView scroll = new ScrollView(this);
                  scroll.addView(root);
                  setContentView(scroll);
                  requestPermissions(new String[]{Manifest.permission.ACTIVITY_RECOGNITION, "android.permission.POST_NOTIFICATIONS"}, 1);
              }

              private TextView text(LinearLayout root, int size) {
                  TextView t = new TextView(this);
                  t.setTextSize(size);
                  t.setGravity(Gravity.CENTER);
                  t.setPadding(0, 16, 0, 16);
                  root.addView(t);
                  return t;
              }

              private Button button(LinearLayout root, String label) {
                  Button btn = new Button(this);
                  btn.setText(label);
                  root.addView(btn, new LinearLayout.LayoutParams(-1, -2));
                  return btn;
              }

              private boolean allowed() {
                  return checkSelfPermission(Manifest.permission.ACTIVITY_RECOGNITION) == PackageManager.PERMISSION_GRANTED;
              }

              private void start() {
                  if (allowed()) startForegroundService(new Intent(this, StepService.class));
              }

              @Override public void onRequestPermissionsResult(int code, String[] perms, int[] results) { start(); }
              @Override protected void onResume() { super.onResume(); start(); handler.post(tick); }
              @Override protected void onPause() { super.onPause(); handler.removeCallbacks(tick); }

              private void askGoal() {
                  EditText input = new EditText(this);
                  input.setInputType(InputType.TYPE_CLASS_NUMBER);
                  new AlertDialog.Builder(this).setTitle("Daily goal").setView(input)
                          .setPositiveButton("Save", (d, w) -> {
                              try {
                                  int g = Integer.parseInt(input.getText().toString());
                                  if (g > 0) Store.get(this).edit().putInt("goal", g).apply();
                              } catch (NumberFormatException ignored) {}
                              refresh();
                          }).show();
              }

              private void toggleTest() {
                  SharedPreferences p = Store.get(this);
                  long start = p.getLong("testStart", -1);
                  if (start < 0) {
                      p.edit().putLong("testStart", p.getLong("raw", 0)).apply();
                  } else {
                      long counted = p.getLong("raw", 0) - start;
                      p.edit().remove("testStart").apply();
                      new AlertDialog.Builder(this).setTitle("Test result")
                              .setMessage("Counted " + counted + " steps. Compare with the number you walked.")
                              .setPositiveButton("OK", null).show();
                  }
                  refresh();
              }

              private void refresh() {
                  SharedPreferences p = Store.get(this);
                  long today = p.getLong(Store.day(0), 0);
                  int goal = p.getInt("goal", 8000);
                  big.setText(String.valueOf(today));
                  if (getSystemService(SensorManager.class).getDefaultSensor(Sensor.TYPE_STEP_COUNTER) == null)
                      info.setText("This phone has no step counter sensor.");
                  else if (!allowed())
                      info.setText("Allow Physical activity in Settings > Apps > Stride > Permissions.");
                  else info.setText("steps today, goal " + goal);
                  bar.setMax(goal);
                  bar.setProgress((int) Math.min(today, goal));
                  pause.setText(p.getBoolean("paused", false) ? "Resume counting" : "Pause (e.g. while driving)");
                  long start = p.getLong("testStart", -1);
                  test.setText(start < 0 ? "Start step test" : "Finish test (" + (p.getLong("raw", 0) - start) + ")");
                  StringBuilder sb = new StringBuilder("Last 7 days\n");
                  for (int i = 0; i < 7; i++) sb.append("\n").append(Store.day(i)).append(":  ").append(p.getLong(Store.day(i), 0));
                  history.setText(sb);
              }
          }
          EOF
      - name: Build APK
        run: gradle assembleDebug --no-daemon
      - name: Publish APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cp app/build/outputs/apk/debug/app-debug.apk Stride.apk
          gh release create "build-${{ github.run_number }}" Stride.apk --repo "${{ github.repository }}" --title "Stride build ${{ github.run_number }}" --notes "Tap Stride.apk to download."
 Strid
