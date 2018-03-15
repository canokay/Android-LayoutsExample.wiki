Soru: activity_main ekranında buton'a basıldığında activity_go'ekranına giden Android kodunu yazın.

### activity_main.xml

 ```xml
 <Button
            android:id="@+id/button"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:onClick="goOnClick"
            android:text="Frame Layout" 
/>
 ``` 
### MainActivity.java

``` java
public void goOnClick(View view){
        Intent intent = new Intent (this,GoActivity.class );

        startActivity(intent);
    }

```