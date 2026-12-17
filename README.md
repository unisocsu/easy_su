# universal easy su

אפליקציית Android (חבילה `kernel.unisocsu.easysu`, שם תצוגה "universal easy su") שנועדה לעזור בבדיקת הרשאות root במכשירי אנדרואיד.

## מה האפליקציה מציעה

במסך הראשי שלושה כפתורים:

| כפתור | פעולה |
|---|---|
| **בדוק** | בודק את המכשיר: מציג מידע על החומרה (`Build.HARDWARE`), גרסת אנדרואיד ו-API, וקורא `getprop` לבדיקת סביבת ה-root |
| **הצג build.prop** | מציג את תוכן קובץ המאפיינים של המערכת |
| **הרץ ופתח מסוף** | מריץ את מנגנון ה-root ופותח מסוף |

במסך מופיע גם מידע על המפתח: האפליקציה פותחה על ידי `@kernel` (ממתמחי טופ) ונמצאת בשלבי פיתוח.

## מבנה

| קובץ | תפקיד |
|---|---|
| `app/src/main/java/kernel/unisocsu/easysu/MainActivity.java` | המסך הראשי והפעולות |
| `app/src/main/res/layout/activity_main.xml` | פריסת המסך |
| `app/src/main/res/values/strings.xml` | המחרוזות בעברית |

## דרישות

- Android 4.1 ומעלה (`minSdk 16`, `targetSdk 31`)
- מכשיר עם הרשאות root

## בנייה

פרויקט Android/Gradle סטנדרטי – פתחו ב-Android Studio ובנו APK.
