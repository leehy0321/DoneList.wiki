### 2023-08-08
- Project created
- Background color changed
- Changed to full screen
### 2023-08-09
- Uploaded to Git
- Screen Transition Implementation Practice

### 2023-08-10 Example source
- Found sample source. Currently reviewing to understand the sample source first.
[Link to sample source](https://androidexample365.com/todo-application-made-with-jetpack-compose/)

### 2023-08-11
- I want to implement transitioning to the list screen when a button is pressed, but I don't know how to perform screen transition... Found a sample code using Jetpack. It's so difficult...
[Sample code using Jetpack](https://androidexample365.com/a-simple-android-application-containing-login-and-registration-built-using-jetpack-compose/)
- Following along with [this tutorial](https://developer.android.com/codelabs/basic-android-kotlin-compose-navigation?hl=ko#3).
  - Required Paths
    - ShowTaskList: Move to the screen with a list of items.
    - CreateNewTask: Create a new DoneList item.
    - SignUp: Sign-up screen

### 2023-08-28
- Still searching hard through code lab to understand screen transition when clicking buttons...
- Found something good for UI - Completely basic Compose for making UI!!
   → If you need expansion behavior when clicking on list items, it's good to refer to this!
[Link to the UI basics codelab](https://developer.android.com/codelabs/jetpack-compose-basics?hl=ko#6)

### 2023-11-05 Screen transition test successful..!
- Finally succeeded in screen transition... Can't believe it... Phew
- At least the transition works when clicking the login button/
- But should I just remove the login screen………………….. Is it too much to do the login. Sigh..
- For now, decided like this!

## SetNumber Screen
Set the number of items to add per day
Range: 1~5
Warning message if exceeding the range

<img src="https://github.com/leehy0321/DoneList/blob/main/README/ScreenShot/set_number.png" width="200" height="400"/>


### 2023-11-06 Changed to default setting for SetNumber screen
- Changed the main screen to setting the number.
- Removing the login screen for now and proceeding!
- Need to find how to make triangle-shaped buttons!

### 2023-11-07 Set number screen implementation completed
- Triangle button shape set
- Functionality for each button set
- Completed displaying Toast message and disabling buttons when exceeding the range (1-5)

## List Screen
Displays saved lists
Clicking on an item in the list transitions to a page where it can be edited
Clicking on the + button transitions to a page where a new item can be added

<img src="https://github.com/leehy0321/DoneList/blob/main/README/ScreenShot/main.png" width="200" height="400"/>

### 2023-11-14 About halfway done with List screen implementation

### 2023-11-15 List screen structure completed / Create, Show screens created
- Implementation completed.
- It seems like the composable function is executed twice when creating the screen.
```
@Composable
fun ContentsScreen(
    content: DoneListData,
    modifier: Modifier = Modifier) {
    Log.d("Hayoung", "content = " + content.date);
    ...
```
- I logged like above, and it's executed twice when the screen starts and once when it goes back.
- I don't understand even after reading the reason.

  <aside>
  💡 If you are seeing the "In" log message appearing twice in your **`ContentsScreen`** composable, it could be due to recomposition or re-execution of the composable. Compose re-executes composable functions when there are changes in the state or other composables that it depends on.
  </aside>
- The reason as mentioned in ChatGPT.
- Need to look for some samples for saving data in local storage..

## Content Screen
Show saved data

<img src="https://github.com/leehy0321/DoneList/blob/main/README/ScreenShot/content.png" width="200" height="400"/>

### 2023-11-18
- content screen implementation completed
- Changed List Structure to ArrayList → Easier to modify data

### 2023-11-22
- Using Kotlin Database = ROOM
- Blog: https://jminie.tistory.com/171
- Codelab: https://developer.android.com/codelabs/basic-android-kotlin-training-persisting-data-room?hl=ko#3
   → [https://developer.android.com/codelabs/basic-android-kotlin-training-update-data-room](https://developer.android.com/codelabs/basic-android-kotlin-training-update-data-room#2)

### 2023-11-26
- Implemented using ROOM for storing data
- UI modification for Content screen (Fixed TextView to function properly)

### 2023-12-04
- Implemented feature to show saved data using ROOM
- Fixed bug where the content count on the List screen was always modified to show all count (5/5) when transitioning from the Content screen to the list screen
- Save button now disabled when saving empty data
- LiveData

### 2023-12-08
- Wanted to implement showing a menu when long-pressing on an item in the list, but failed ㅠㅠ Couldn't find anything no matter how hard I searched
- Don't know how to set the position. Even if I set the OffSet, it keeps showing at the bottom.
- If the position is set correctly, the number of menu items expands according to the number of lazyColumns...

### 2023-12-09
- Solved!! It was simpler than I thought.
- After using what I did yesterday for the second time, I just need to set the variable for the expanding menu whenever a card is created.
- Commit done!

### 2023-12-10
- Remove feature implemented!
- When data is already saved on the same date and the create button is pressed, show the saved data
- Issue: There's an issue where the screen flickers when transitioning. Don't know since when it started..ㅠㅠ

### 2023-12-17 (Data Store)
- Set the screen to only run the count configuration screen on initial execution
- Initially, I wanted to handle all creation and storage in [DoneListScreen.kt](https://github.com/leehy0321/DoneList/blob/main/app/src/main/java/com/hy/donelist/DoneListScreen.kt).
- When the list screen is created, modify the DataStore to save changes...
⇒ This caused an issue where the count configuration screen always appeared and transitioned to the list screen.
- The reason is that the DataStore value is accessed whenever it changes, and since the list screen is created, the value changes every time.
- So, I changed the part where it saves to when the Setting button is clicked
- To make this change, I had to separate the part that sets the value into the viewModel because directly doing it in the composer caused issues (due to context changing).
⇒ Works as expected!
- When creating data, there is a part where it searches in the database, and there was an issue because I didn't perform a null check.
⇒ Added null check to the part performing database search.