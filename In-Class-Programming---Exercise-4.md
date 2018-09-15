# TranslateApp
## Objective
Create an Android app that translates English to multiple languages. The app must include a login screen.

## Approach

The provided source code was mostly complete. I changed the existing credentials from **username** `Admin`, **password** `Admin` to a more secure **username** `foo`, **password** `bar`, and added a dropdown [Spinner](https://developer.android.com/guide/topics/ui/controls/spinner) to let the user pick the result language.

I then focused on updating the project. Gradle and Build Tools were updated to the latest version, `compile` was replaced with `implementation`, and the Android Support library's were updated to 27.

The code and UI also had some subtle changes.

## Screenshots and Video

**Watch the login/translate flow in action on [youtube](https://youtu.be/DP9U7DR6LfY).**

### Login

The App Bar is extended the entire height of the screen with input fields for username and password.

<img src="Screenshots/ICP4/Login.png" alt="Login" width="360" height="640">

### Login Failed

An incorrect (or empty) username and password causes the error text to appear.

<img src="Screenshots/ICP4/LoginFailed.png" alt="Failed" width="360" height="640">

### Ready to Translate

The user is presented with a text field and language picker. The UI is coordinated with a Constraint Layout.

<img src="Screenshots/ICP4/Blank.png" alt="Ready" width="360" height="640">

### Results

The results of the translation appear below the convert button.

<img src="Screenshots/ICP4/Translated.png" alt="Results" width="360" height="640">

The user can the tap the `LOGOUT` action to return to the login screen.

## Code Explanation

### TranslateActivity.java

Most of the new code facilitates language selection.

```java
// Language Names are used by the UI
@SuppressWarnings("SpellCheckingInspection")
private final String[] languageNames = {"Ukrainian", "Norwegian", "Belarusian", … };

// Language Codes are used by the API
@SuppressWarnings("SpellCheckingInspection")
private final String[] languageCodes = {"uk", "no", "be", … };

// Holds the index of the currently selected language.
private Integer spinnerPosition;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_translate);

    Toolbar toolbar = findViewById(R.id.toolbar);
    setSupportActionBar(toolbar);

    ArrayAdapter<String> arrayAdapter = new ArrayAdapter<>(this, R.layout.support_simple_spinner_dropdown_item, languageNames);

    Spinner languageSpinner = findViewById(R.id.spn_Language);
    languageSpinner.setOnItemSelectedListener(this);
    languageSpinner.setAdapter(arrayAdapter);
}

@Override
public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
    // Update the selected language index
    spinnerPosition = position;
}

```

The hardcoded url was replace with a `URLBuilder`.

```java
1234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890
@SuppressWarnings("SpellCheckingInspection")
String key = "trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2";
String text = sourceTextView.getText().toString();
String lang = "en-" + languageCodes[spinnerPosition];

@SuppressWarnings("SpellCheckingInspection")
String getURL = new Uri.Builder()
        .scheme("https")                         // "https://"
        .path("translate.yandex.net")            // "https://translate.yandex.net"
        .appendPath("api")                       // "https://translate.yandex.net/api"
        .appendPath("v1.5")                      // "https://translate.yandex.net/api/v1.5"
        .appendPath("tr.json")                   // "https://translate.yandex.net/api/v1.5/tr.json"
        .appendPath("translate")                 // "…anslate.yandex.net/api/v1.5/tr.json/translate"
        .appendQueryParameter("key", key)        // "…/tr.json/translate?key=1.1.2015102…f891ed90d2"
        .appendQueryParameter("text", text)      // "…/tr.json/translate?key=1…d2&text=Some%20Words"
        .appendQueryParameter("lang", lang)      // "…/translate?key=…&text=Some%20Words&lang=en-fr"
        .appendQueryParameter("format", "plain") // "…/translate?key=…&text=…&lang=…&format=plain"
        .appendQueryParameter("options", "1")    // "…?key=…&text=…&lang=…&format=…&options=1"
        .toString(); // "https://translate.yandex.net/api/v1.5/tr.json/translate?key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=Some%20Words&lang=en-fr&format=plain&options=1
```

Finally, the logout action bar item will trigger an intent to show the LoginActivity.

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();
    
    //noinspection SimplifiableIfStatement
    if (id == R.id.action_logout) {
        AppBarLayout appBar = findViewById(R.id.appBar);
        Intent intent = new Intent(TranslateActivity.this, LoginActivity.class);
        ActivityOptions options = ActivityOptions.makeSceneTransitionAnimation(TranslateActivity.this, appBar, "appBar");

        // Animate the appear by modifying the bounds of the app bar.
        startActivity(intent, options.toBundle());

        return true;
    }

    return super.onOptionsItemSelected(item);
}
```

### LoginActivity.java

The code changes to LoginActivity mostly modified the User Experience

```java
public void checkCredentials(@SuppressWarnings("unused") View v) {
    hideKeyboard(v); // Dismiss the soft keyboard
    EditText usernameCtrl = findViewById(R.id.txt_username);
    EditText passwordCtrl = findViewById(R.id.txt_Pwd);
    TextView errorText = findViewById(R.id.lbl_Error);
    String userName = usernameCtrl.getText().toString();
    String password = passwordCtrl.getText().toString();

    boolean validationFlag = false;
    // Verify if the username and password are not empty.
    if (!userName.isEmpty() && !password.isEmpty()) {
        if (userName.equals("foo") && password.equals("bar")) {
            validationFlag = true;
        }
    }
    if (!validationFlag) {
        errorText.setVisibility(View.VISIBLE);
    } else {
        // This code redirects from the login page to the home page.
        AppBarLayout appBar = findViewById(R.id.appBar);
        Intent intent = new Intent(LoginActivity.this, TranslateActivity.class);
        ActivityOptions options = ActivityOptions
                .makeSceneTransitionAnimation(LoginActivity.this, appBar, "appBar");

        // The app bar shrinks as the translate content appears.
        startActivity(intent, options.toBundle());
    }
}

// To simply dismissing the keyboard, allow the activity to take the focus.
// Add the following attributes to root xml layout element:
//  - android:clickable="true"
//  - android:focusable="true"
//  - android:focusableInTouchMode="true"
public void hideKeyboard(View view) {
    InputMethodManager inputMethodManager = (InputMethodManager) getSystemService(AppCompatActivity.INPUT_METHOD_SERVICE);
    if (inputMethodManager != null) {
        inputMethodManager.hideSoftInputFromWindow(view.getWindowToken(), 0);
    }
}
```

## Questions

1. How do the main UI Layouts differ?
    
    > - **LinearLayout:** View are positioned sequentially, in either a horizontal or vertical orientation.
    > - **FrameLayout:** View are stacked on top of each other (e.g. text label on an image).
    > - **RelativeLayout:** View are positioned by fixed sizes adpositionally to each other (e.g 'position *button* 10dp below *label*').
    > - **ConstraintLayout:** Extends relative layout to support more advance positional 'phrases' (e.g. 'Align *button*, *label*, and *field* with *vertical center axis*') Built upon the Cassowary layout engine.
    
2. What's the difference between implicit and explicit intents?

    > Implicit intents are like asking, and explicit intents are like telling.
    > An explicit intent specifies the activity/application/service that should handle the intent.
    > While an implicit intent simply requests any handler.
    
3. Do the android apps have main()? Justify your answer in either case.

    > Yes, Android apps absolutely have a main method, it starts the main loop 🙂.
    > It can be found in the ActivityThread class (`android.app.ActivityThread.main`),
    > which in turn is called by `com.android.internal.os.ZygoteInit.main`. 
    >
    > You can verify its existing by causing an unchecked exception (like dividing by zero):
    >    
    >```
    > 09-15 00:29:44.305 4898-4898/tutorial.cs5551.com.translateapp E/AndroidRuntime: FATAL EXCEPTION: main
    > Process: tutorial.cs5551.com.translateapp, PID: 4898
    > java.lang.RuntimeException: Unable to start activity ComponentInfo{tutorial.cs5551.com.translateapp/tutorial.cs5551.com.translateapp.LoginActivity}: java.lang.ArithmeticException: divide by zero
    >    at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2778)
    >    at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2856)
    >    at android.app.ActivityThread.-wrap11(Unknown Source:0)
    >    at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1589)
    >    at android.os.Handler.dispatchMessage(Handler.java:106)
    >    at android.os.Looper.loop(Looper.java:164)
    >    at android.app.ActivityThread.main(ActivityThread.java:6494)
    >    at java.lang.reflect.Method.invoke(Native Method)
    >    at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438)
    >    at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:807)
    > Caused by: java.lang.ArithmeticException: divide by zero
    >    at tutorial.cs5551.com.translateapp.LoginActivity.onCreate(LoginActivity.java:25)
    >    at android.app.Activity.performCreate(Activity.java:7009)
    >    at android.app.Activity.performCreate(Activity.java:7000)
    >    at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1214)
    >    at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2731)
    >    at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:2856) 
    >    at android.app.ActivityThread.-wrap11(Unknown Source:0) 
    >    at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1589) 
    >    at android.os.Handler.dispatchMessage(Handler.java:106) 
    >    at android.os.Looper.loop(Looper.java:164) 
    >    at android.app.ActivityThread.main(ActivityThread.java:6494) <----- Main!
    >    at java.lang.reflect.Method.invoke(Native Method) 
    >    at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:438) 
    >    at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:807)  <----- Also, Main!
    > ```
    > 
    > Fortunately, the Android framework abstracts the underlying complexity.
    > To and Android developer, the closest thing to a main method is the `Application()` constructor.

## References

- [Material Design](https://material.io/design/)
- [Android Documentation](https://developer.android.com/docs/)
- [The Zygote Process](https://medium.com/masters-on-mobile/the-zygote-process-a5d4fc3503db)
