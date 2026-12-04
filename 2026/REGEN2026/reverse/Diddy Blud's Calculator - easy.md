# Diddy Blud's Calculator | easy

```
Albert: What kind of calc (short for calculator) is this?
Einstein: This is a Diddy Blud Calc, the sussiest calc that has a mystery hidden behind it.
Gurt: Yo
```

**Attachment:** `diddy-calculator.apk`
**Author:** LONEL

**Solution:**

I analyzed the APK with JADX and opened `AndroidManifest.xml`. There are 2 activities: `MainActivity` and `DiddyCage`.

```xml
<activity
    android:name="com.example.diddy_calculator.MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>
<activity
    android:name="com.example.diddy_calculator.DiddyCage"
    android:exported="true"/>
```

Then I analyzed the `DiddyCage` class. `obtainAgartha()` is implemented natively in the `ctfcore` library:

```java
public class DiddyCage extends AppCompatActivity {
   public native String obtainAgartha();
   static {
       System.loadLibrary("ctfcore");
   }
```

Then I opened `libctfcore.so` in IDA and jumped to `Java_com_example_diddy_1calculator_DiddyCage_obtainAgartha`. There are several blobs from `.rodata`, and each byte is decrypted with `xor cl, 0AAh`. Then I ran `objdump` on `.rodata`:

![](../assets/regen_7d8bf104e7.png)

Then I decrypted it with XOR key `0xAA`:

![](../assets/regen_da55029068.png)

**Flag:** `PETIR{adb_stands_for_A_DIDDY_BLUD!!11!}`
