## תיאור הפרוייקט

פרויקט Laravel לדוגמה המכיל מודלי `User` ו-`Task` יחד עם מבנה בסיסי להרצה ופיתוח.

## הוראות הרצה

1. התקנת תלותיות:

	- `composer install`
	- `npm install`

2. העתקת קובץ ההגדרות ויצירת מפתח אפליקציה:

	- `cp .env.example .env`
	- `php artisan key:generate`

3. הרצת מיגרציות:

	- `php artisan migrate`

4. הרצת סביבת פיתוח:

	- להריץ שרת PHP: `php artisan serve`
	- או להריץ Vite עבור assets: `npm run dev`

הערה: יש לעדכן פרטי חיבור בסיס הנתונים בקובץ `.env` לפי הצורך (MySQL/SQLite).