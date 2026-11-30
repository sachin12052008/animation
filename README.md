**Ex.No: 11 Develop a application to add animations to ImageView,Move,blink,fade,clockwise,zoom,slide operations are perform in android studio.**

**AIM**
To develop an Android application to perform different animation operations on an ImageView, such as Move, Blink, Fade, Clockwise Rotation, Zoom, and Slide using Android Studio.

**EQUIPMENTS REQUIRED**
- Computer or Laptop
- Android Studio (Latest Version)
- Android Emulator or Android Mobile
- Java Programming Language

**ALGORITHM**
1. Open Android Studio and create a new project.
2. Select Empty Views Activity and choose Java as the programming language.
3. Design the user interface with an ImageView and seven Buttons.
4. Load an image into the ImageView.
5. Initialize the ImageView and buttons in the Java program.
6. Implement TranslateAnimation to perform Move and Slide operations.
7. Implement AlphaAnimation to perform Blink and Fade operations.
8. Implement RotateAnimation to perform Clockwise rotation.
9. Implement ScaleAnimation to perform Zoom operation.
10. Set animation duration and start the animation when the corresponding button is clicked.
11. Run the application and verify all animation operations.

**PROGRAM**

1. activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:gravity="center"
        android:padding="20dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="ImageView Animation"
            android:textSize="24sp"
            android:textStyle="bold"
            android:layout_marginBottom="20dp"/>

        <ImageView
            android:id="@+id/imageView"
            android:layout_width="200dp"
            android:layout_height="200dp"
            android:src="@drawable/sample"
            android:scaleType="fitCenter"
            android:contentDescription="Animation Image"
            android:layout_marginBottom="20dp"/>

        <Button
            android:id="@+id/btnMove"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Move Animation"/>

        <Button
            android:id="@+id/btnBlink"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Blink Animation"/>

        <Button
            android:id="@+id/btnFade"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Fade Animation"/>

        <Button
            android:id="@+id/btnRotate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Clockwise Rotation"/>

        <Button
            android:id="@+id/btnZoom"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Zoom Animation"/>

        <Button
            android:id="@+id/btnSlide"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Slide Animation"/>

        <Button
            android:id="@+id/btnAll"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="All Animations"/>

    </LinearLayout>
</ScrollView>
```


2. MainActivity.java
```
package com.example.imageanimation;

import android.os.Bundle;
import android.view.animation.AlphaAnimation;
import android.view.animation.Animation;
import android.view.animation.AnimationSet;
import android.view.animation.RotateAnimation;
import android.view.animation.ScaleAnimation;
import android.view.animation.TranslateAnimation;
import android.widget.Button;
import android.widget.ImageView;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    ImageView imageView;
    Button btnMove, btnBlink, btnFade;
    Button btnRotate, btnZoom, btnSlide, btnAll;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        imageView = findViewById(R.id.imageView);

        btnMove = findViewById(R.id.btnMove);
        btnBlink = findViewById(R.id.btnBlink);
        btnFade = findViewById(R.id.btnFade);
        btnRotate = findViewById(R.id.btnRotate);
        btnZoom = findViewById(R.id.btnZoom);
        btnSlide = findViewById(R.id.btnSlide);
        btnAll = findViewById(R.id.btnAll);

        // Move Animation
        btnMove.setOnClickListener(v -> {
            TranslateAnimation move = new TranslateAnimation(
                    0, 200, 0, 0);
            move.setDuration(1000);
            move.setFillAfter(true);
            imageView.startAnimation(move);
        });

        // Blink Animation
        btnBlink.setOnClickListener(v -> {
            AlphaAnimation blink = new AlphaAnimation(1.0f, 0.0f);
            blink.setDuration(500);
            blink.setRepeatMode(Animation.REVERSE);
            blink.setRepeatCount(Animation.INFINITE);
            imageView.startAnimation(blink);
        });

        // Fade Animation
        btnFade.setOnClickListener(v -> {
            AlphaAnimation fade = new AlphaAnimation(1.0f, 0.0f);
            fade.setDuration(2000);
            fade.setFillAfter(true);
            imageView.startAnimation(fade);
        });

        // Clockwise Rotation
        btnRotate.setOnClickListener(v -> {
            RotateAnimation rotate = new RotateAnimation(
                    0, 360,
                    Animation.RELATIVE_TO_SELF, 0.5f,
                    Animation.RELATIVE_TO_SELF, 0.5f);

            rotate.setDuration(2000);
            rotate.setRepeatCount(Animation.INFINITE);
            imageView.startAnimation(rotate);
        });

        // Zoom Animation
        btnZoom.setOnClickListener(v -> {
            ScaleAnimation zoom = new ScaleAnimation(
                    1.0f, 2.0f,
                    1.0f, 2.0f,
                    Animation.RELATIVE_TO_SELF, 0.5f,
                    Animation.RELATIVE_TO_SELF, 0.5f);

            zoom.setDuration(1000);
            zoom.setRepeatMode(Animation.REVERSE);
            zoom.setRepeatCount(1);
            imageView.startAnimation(zoom);
        });

        // Slide Animation
        btnSlide.setOnClickListener(v -> {
            TranslateAnimation slide = new TranslateAnimation(
                    Animation.RELATIVE_TO_PARENT, 1.0f,
                    Animation.RELATIVE_TO_PARENT, 0.0f,
                    0, 0);

            slide.setDuration(1000);
            imageView.startAnimation(slide);
        });

        // All Animations
        btnAll.setOnClickListener(v -> {
            imageView.clearAnimation();

            AnimationSet set = new AnimationSet(true);

            TranslateAnimation move = new TranslateAnimation(
                    0, 100, 0, 0);
            move.setDuration(2000);

            RotateAnimation rotate = new RotateAnimation(
                    0, 360,
                    Animation.RELATIVE_TO_SELF, 0.5f,
                    Animation.RELATIVE_TO_SELF, 0.5f);
            rotate.setDuration(2000);

            ScaleAnimation zoom = new ScaleAnimation(
                    1.0f, 1.5f,
                    1.0f, 1.5f,
                    Animation.RELATIVE_TO_SELF, 0.5f,
                    Animation.RELATIVE_TO_SELF, 0.5f);
            zoom.setDuration(2000);

            set.addAnimation(move);
            set.addAnimation(rotate);
            set.addAnimation(zoom);

            imageView.startAnimation(set);
        });
    }
}
```

**OUTPUT**
The application displays an image with seven buttons. When each button is clicked, the corresponding animation is performed.
<img width="1917" height="1078" alt="Screenshot 2026-11-30 140014" src="https://github.com/user-attachments/assets/92a91c0f-bfd0-4dca-b57e-406ed4b585b5" />
<img width="1917" height="1078" alt="Screenshot 2026-11-30 135958" src="https://github.com/user-attachments/assets/5de5c74d-ed1d-4162-a5c7-fa02f7fc323f" />
<img width="1917" height="1078" alt="Screenshot 2026-11-30 135950" src="https://github.com/user-attachments/assets/5aa0e3e9-012a-4a79-ab2a-385119637ab0" />

**RESULT**
Thus, the Android application to perform different animations on ImageView, such as Move, Blink, Fade, Clockwise Rotation, Zoom, and Slide, was successfully developed and executed using Java in Android Studio.
