# راه‌اندازی نسخه نهایی ملکینو

این نسخه ظاهر فعلی را حفظ می‌کند و ورود و داده‌های تجاری را به Firebase منتقل می‌کند. پرداخت آنلاین عمداً غیرفعال است.

## مراحل یک‌بار برای انتشار

1. Node.js 20 و Firebase CLI را نصب کنید.
2. در پوشه پروژه اجرا کنید:

```bash
npm install
cd functions
npm install
cd ..
firebase login
firebase use melkino-app-a4727
```

3. سه Secret قوی و متفاوت ثبت کنید:

```bash
firebase functions:secrets:set MELKINO_CODE_PEPPER
firebase functions:secrets:set MELKINO_CODE_ENCRYPTION_KEY
firebase functions:secrets:set MELKINO_BOOTSTRAP_SECRET
```

4. پروژه را Deploy کنید:

```bash
npm run deploy
```

5. ادمین اولیه را فقط یک‌بار بسازید. در PowerShell:

```powershell
$body = @{
  data = @{
    bootstrapSecret = "SECRET-مرحله-3"
    code = "یک-کد-ادمین-قوی-حداقل-8-کاراکتر"
    name = "مدیر ملکینو"
  }
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri "https://europe-west1-melkino-app-a4727.cloudfunctions.net/bootstrapAdmin" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

پس از آن با همان کد از صفحه اصلی وارد شوید و از پنل ادمین برای بنگاه‌دار، بازاریاب و کارمند کد اختصاصی بسازید.

## نکات امنیتی

- کدهای ورود در فایل‌های سایت ذخیره نمی‌شوند.
- کدها با HMAC جست‌وجو و به‌صورت رمز‌شده نگهداری می‌شوند.
- Firestore برای مرورگر کاملاً بسته است و عملیات از Cloud Functions انجام می‌شود.
- اطلاعات تجاری در LocalStorage ذخیره نمی‌شوند؛ LocalStorage فقط از طریق یک حافظه موقت سازگار شبیه‌سازی شده و با بستن صفحه از بین می‌رود.
- Firebase Auth فقط نشست امن کاربر را در Session مرورگر نگه می‌دارد.
- قبل از فروش عمومی، Firebase App Check را نیز برای دامنه نهایی فعال کنید.
