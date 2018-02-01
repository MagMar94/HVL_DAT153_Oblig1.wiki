# OBLIG 1

## The Name App
This should be a small learning app to get to know your fellow students (and teachers, if you have a bad memory) in the class. Your app should offer the possibility to save a collection of pictures and the corresponding names of the people in class. We have three different use cases:
* List of available names. By choosing a name from the list, we can go to the corresponding picture.
* Picture gallery. Shows all available pictures; upon selection of a picture shows the corresponding name.
* Learning mode. The app presents a random picture, and an empty input field. The user has to guess the name and write it into the input field. Then, the app will show whether you guessed the right name or not. The app also counts your score (successes/mistakes), and if you leave learning mode, shows your score.

Implement the Name App as an Android application in Android studio!
* The main activity should allow you to choose which of the three modes you want to run.
* One of the use cases should contain functionality to add a new name and picture (e.g. from the camera, or a file/the gallery).
* Your app should have at least your names and pictures of the group "built in" (feel free to use cat-photos; not too large files!).
* From each mode, it should be possible to navigate back to the main menu.
* There is no need to save any information (like the score, or the database) between different runs of the app. We will extend our app to store data on the phone next week, in the next oblig.

## Notes
If you use Intent.ACTION_GET_CONTENT to choose an image from the Media Gallery, you can easily open the image through its URI afterwards:

`InputStream is = context.getContentResolver().openInputStream(imageUri);`
`Bitmap bitmap = BitmapFactory.decodeStream(is);`

# OBLIG 2

## Storing local data
In addition to the built-in imagine in your app, we will now add the following functionality:

We will store the name of the owner of the app in the preferences. When the app is launched, check in the preferences if an owner for your app is already registered. If not, launch an activity that asks for his name and stores it in the preferences (e.g. using Settings).
Also allow the new user to select a photo for himself and store/load it using the Internal Storage.

## Testing
### Planning document
Take a look at the Android Developer documentation on testing. Develop a test plan that gives a list of what needs to be tested where in your app, and which type of test (activity, UI, ...). For example, are input fields correctly validated, can you swipe to the next page, does the score get calculated correctly, etc. List the required pre-conditions for each test (if any, e.g. there must be a contact stored in the app already), and your expected result. Focus on so-called "Instrumented unit tests" and integration tests within your app. Can you find out what actually happens when you run the test cases, i.e., how the test environment interacts with the phone?

Specifically, also have at least one test which directly launches the quizz activity, without going through the activity with the main menu first.

### Program the tests
Add the test cases from your plan to your project from the previous oblig, and run them. Note that you should test the app in different states. For this, you need to set up the initial state of your app in different ways (no preferences/set preferences, empty list of people, and some names/photos that your test case must upload through the dialog first). Run the tests.

### Summary
Write the plan up in a single MD (Markdown) or HTML document, or a single PDF! Document where to find the test cases, and how to run them from the command line or from Android Studio! The document should be stored in Git together with Android Studio-project.

Also describe in the document what you discovered — it is not a problem if a test case fails in your submission, if you can explain what the problem is. It is also not a problem if you describe more tests in your document than you actually manage to implement. (The idea is that you show that you understand how testing works, not that we actually find bugs in your code. But there is always some problem somewhere :-)

Did you find any bugs in your app this way? Which ones, and how can/did you fix them?