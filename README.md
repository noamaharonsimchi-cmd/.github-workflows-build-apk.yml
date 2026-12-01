# תזונה יומית – פרויקט Android

הפרויקט עוטף את קובץ ה-HTML המקורי באפליקציית Android מסוג WebView.
הנתונים נשמרים מקומית באמצעות localStorage של הדפדפן המוטמע; אין צורך בחיבור לאינטרנט.

## בניית APK ב-Android Studio
1. פתחו את התיקייה הזו ב-Android Studio.
2. ודאו שמותקנים Android SDK Platform 35 ו-JDK 17.
3. בחרו Build > Build Bundle(s) / APK(s) > Build APK(s).
4. קובץ ה-APK יופיע בנתיב:
   `app/build/outputs/apk/debug/app-debug.apk`

## בנייה אוטומטית ב-GitHub
אפשר להעלות את הפרויקט למאגר GitHub ולהפעיל את הפעולה
Actions > Build Android APK > Run workflow.
ה-APK יישמר כ-artifact להורדה.

הערה: זהו APK מסוג debug להתקנה אישית. להפצה בחנות Google Play יש ליצור חתימת release.
