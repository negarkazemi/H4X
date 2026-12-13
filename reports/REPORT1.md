# گزارش پروژه اول: پیاده‌سازی فراخوانی سیستمی `getppid`

اصول سیستم‌های عامل

**نام:** نگار کاظمی 40223064

## ۱. هدف پروژه

هدف این پروژه، افزودن فراخوانی سیستمی `getppid` به سیستم‌عامل آموزشی H4X است. این فراخوانی شناسه پردازه والد (Parent Process ID) پردازه جاری را برمی‌گرداند.

همچنین دستور `getppid` به Shell اضافه شده است تا کاربر بتواند شناسه پردازه والد Shell جاری را مستقیماً مشاهده کند.

## ۲. فایل‌های تغییریافته

- **فایل [`kernel/syscall.h`](https://github.com/negarkazemi/H4X/blob/main/kernel/syscall.h)**: تعریف شماره `SYS_getppid` با مقدار ۲۴ و افزایش `NSYSCALL` به ۲۵.
- **فایل [`kernel/syscall.c`](https://github.com/negarkazemi/H4X/blob/main/kernel/syscall.c)**: افزودن prototype تابع `sys_getppid` و ثبت آن در جدول `handlers`.
- **فایل [`kernel/sysproc.c`](https://github.com/negarkazemi/H4X/blob/main/kernel/sysproc.c)**: پیاده‌سازی تابع `sys_getppid` برای خواندن PID والد پردازه جاری.
- **فایل [`user/user.h`](https://github.com/negarkazemi/H4X/blob/main/user/user.h)**: افزودن اعلان تابع `getppid`.
- **فایل [`user/ulib.c`](https://github.com/negarkazemi/H4X/blob/main/user/ulib.c)**: افزودن wrapper سمت کاربر برای فراخوانی system call.
- **فایل [`user/sh.c`](https://github.com/negarkazemi/H4X/blob/main/user/sh.c)**: افزودن دستور `getppid` به Shell و معرفی آن در خروجی دستور `help`.


## ۳. جزئیات پیاده‌سازی

### ۳.۱. تعریف شماره فراخوانی سیستمی

در فایل `kernel/syscall.h` شماره ۲۴ به فراخوانی جدید اختصاص داده شد:

```c
#define SYS_getppid 24
#define NSYSCALL 25
```

با توجه به اینکه شماره فراخوانی جدید برابر ۲۴ است، مقدار `NSYSCALL` به ۲۵ افزایش یافت تا آرایه جدول handler ظرفیت دسترسی به اندیس ۲۴ را داشته باشد.
### ۳.۲. اتصال فراخوانی به Dispatcher

در فایل `kernel/syscall.c`، تابع `sys_getppid` معرفی و در جدول `handlers` ثبت شد:

```c
[SYS_getppid] = sys_getppid,
```

به این ترتیب، هنگام دریافت شماره ۲۴، Dispatcher تابع مربوطه را اجرا می‌کند.

### ۳.۳. پیاده‌سازی تابع در هسته

در فایل `kernel/sysproc.c` تابع زیر اضافه شد:

```c
int sys_getppid(struct trapframe *tf) {
  (void)tf;
  struct proc *p = myproc();
  return p ? p->parent_pid : -1;
}
```

این تابع با استفاده از `myproc()` به پردازه جاری دسترسی پیدا می‌کند و مقدار `parent_pid` آن را برمی‌گرداند. در صورت نبود پردازه جاری، مقدار `-1` بازگردانده می‌شود.

از آنجا که فیلد `parent_pid` از قبل در ساختار `struct proc` وجود داشت و هنگام ایجاد پردازه مقداردهی می‌شد، نیازی به تعریف فیلد جدید نبود.
![تغییرات syscall.h و syscall.c و sysproc.c](https://raw.githubusercontent.com/negarkazemi/H4X/main/screenshots/project1/part3.png)


### ۳.۴. پیاده‌سازی wrapper سمت کاربر

در فایل `user/user.h` اعلان زیر اضافه شد:

```c
int getppid(void);
```

سپس در فایل `user/ulib.c` تابع wrapper پیاده‌سازی شد:

```c
int getppid(void) {
  return (int)usyscall(SYS_getppid, 0, 0, 0, 0, 0);
}
```

این تابع با استفاده از `usyscall` شماره فراخوانی سیستمی را به هسته ارسال می‌کند.

### ۳.۵. افزودن دستور به Shell

در فایل `user/sh.c` دو تغییر انجام شد:

1. افزودن دستور `getppid` به فهرست دستورات نمایش داده‌شده توسط `help`.
2. افزودن شاخه مربوط به دستور در بخش پردازش دستورات Shell:

```c
} else if (!ustrcmp(argv[0], "getppid")) {
  uprintf("%d\n", getppid());
}
```

بنابراین اجرای دستور `getppid` در Shell باعث فراخوانی wrapper و چاپ مقدار بازگشتی آن می‌شود.

![دستور getppid و خط help در sh.c](https://raw.githubusercontent.com/negarkazemi/H4X/main/screenshots/project1/part3.5.png)


## ۴. مسیر اجرای فراخوانی سیستمی

مسیر کلی اجرای دستور به شکل زیر است:

```text
Shell command: getppid
        |
        v
user/sh.c
        |
        v
user/ulib.c: getppid()
        |
        v
usyscall(SYS_getppid, ...)
        |
        v
قرار دادن شماره syscall در رجیستر a7
        |
        v
اجرای دستور ecall
        |
        v
uservec / usertrap
        |
        v
syscall(tf)
        |
        v
handlers[SYS_getppid]
        |
        v
sys_getppid(tf)
        |
        v
myproc()->parent_pid
        |
        v
بازگرداندن نتیجه از مسیر Dispatcher
        |
        v
قرار گرفتن نتیجه در tf->a0
        |
        v
بازگشت به برنامه کاربر
        |
        v
چاپ نتیجه در Shell
```

در این مسیر، دستور `ecall` موجب ورود به مسیر trap می‌شود. سپس Dispatcher با استفاده از شماره موجود در رجیستر `a7`، handler متناظر را پیدا و اجرا می‌کند. مقدار بازگشتی تابع در رجیستر `a0` قرار می‌گیرد و پس از بازگشت به فضای کاربر، توسط Shell چاپ می‌شود.

## ۵. مراحل آزمایش

آزمایش‌ها در محیط Ubuntu و با استفاده از شبیه‌ساز QEMU انجام شدند.

### ۵.۱. ساخت پروژه

دستورات زیر اجرا شدند:

```bash
make clean
make
```

فرآیند کامپایل و لینک پروژه با موفقیت انجام شد و فایل‌های کرنل و فایل‌سیستم ساخته شدند.

### ۵.۲. آزمایش Shell اصلی

پس از اجرای دستور `make qemu`، سیستم‌عامل اجرا شد و دستورات `help`، `getppid`، `ps` و `history` در Shell اصلی آزمایش شدند.

خروجی دستور `getppid`:

```text
H4X[1]:/$ getppid
1
```

خروجی دستور `ps`:

```text
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    RUNNING  sh  1
```

با توجه به خروجی، پردازه Shell دارای PID برابر ۲ و PPID برابر ۱ است. مقدار بازگردانده‌شده توسط `getppid` نیز برابر ۱ بود؛ بنابراین با مقدار نمایش‌داده‌شده در ستون PPID مطابقت دارد.

![خروجی شل اصلی](https://raw.githubusercontent.com/negarkazemi/H4X/main/screenshots/project1/part5.2.png)


### ۵.۳. آزمایش Shell تودرتو

ابتدا با اجرای دستور `shell` یک Shell فرزند ایجاد شد.

خروجی سطح دوم:

```text
Entering shell level 2 (pid 3). Type exit to return.

H4X[2]:/$ getppid
2
```

خروجی `ps` در سطح دوم:

```text
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    SLEEPING  sh  1
3    RUNNING  sh  2
```

در این سطح، Shell دارای PID برابر ۳ است و مقدار `getppid` برابر ۲ گزارش شده است. این مقدار با ستون PPID در خروجی `ps` مطابقت دارد.

### ۵.۴. آزمایش Shell در سطح سوم

با اجرای مجدد دستور `shell`، یک Shell دیگر ایجاد شد:

```text
Entering shell level 3 (pid 4). Type exit to return.

H4X[3]:/$ getppid
3
```

خروجی دستور `history`:

```text
Active shell levels: 3
  level 1  shell pid 2
  level 2  shell pid 3
  level 3  shell pid 4
```

نتیجه نشان می‌دهد Shell سطح سوم با PID برابر ۴، مقدار ۳ را به‌عنوان PID والد خود گزارش می‌کند. این نتیجه با سلسله‌مراتب Shellهای نمایش‌داده‌شده در `history` سازگار است.



### ۵.۵. بررسی عملکرد دستورات قبلی

برای اطمینان از حفظ عملکرد Shell پس از اعمال تغییرات، چند دستور قبلی نیز آزمایش شدند:

```text
H4X[3]:/$ ls
README  welcome  tmp/

H4X[3]:/$ cat /welcome
Welcome to H4X!

H4X[3]:/$ uptime
4087 ticks
```

این دستورات بدون مشکل اجرا شدند.

![اجرای شل‌های تودرتو و دستورهای قبلی](https://raw.githubusercontent.com/negarkazemi/H4X/main/screenshots/project1/part5.3.png)

### ۵.۶. اجرای تست‌های خودکار

در پایان، تست‌های پروژه اجرا شدند:

```bash
make test
```

خروجی:

```text
[H4X] build smoke test passed
[H4X] assignment hooks present
```

سپس:

```bash
make qemu-smoke
```

خروجی:

```text
[H4X] QEMU smoke test passed
```

هر دو تست با موفقیت به پایان رسیدند.

![نتیجه‌ی تست‌های خودکار](https://raw.githubusercontent.com/negarkazemi/H4X/main/screenshots/project1/part5.6.png)

## ۶. تحلیل نتایج

نتایج آزمایش دستی در جدول زیر خلاصه شده‌اند:

| سطح Shell | PID پردازه | خروجی `getppid` | نتیجه                   |
| --------- | ---------: | --------------: | ----------------------- |
| سطح اول   |          ۲ |               ۱ | PID والد، init          |
| سطح دوم   |          ۳ |               ۲ | PID والد، Shell سطح اول |
| سطح سوم   |          ۴ |               ۳ | PID والد، Shell سطح دوم |

نتایج نشان می‌دهند که `getppid` در Shell اصلی و Shellهای تودرتو مقدار صحیح PID والد را برمی‌گرداند.

در Shell اصلی، پردازه Shell فرزند پردازه `init` است. در Shellهای تودرتو نیز هر Shell به‌عنوان فرزند Shell سطح قبلی ایجاد می‌شود. بنابراین مقدار `parent_pid` برای هر سطح، PID پردازه سازنده آن است.

همچنین اجرای موفق دستورهای قبلی و تست‌های خودکار نشان می‌دهد تغییرات جدید باعث اختلال در عملکرد بخش‌های آزمایش‌شده سیستم‌عامل نشده‌اند.

## ۷. استفاده از ابزارهای هوش مصنوعی

در مراحل بررسی ساختار پروژه، شناخت مسیر اجرای فراخوانی‌های سیستمی، عیب‌یابی، بررسی تغییرات و نوشتن گزارش، از ابزارهای هوش مصنوعی Claude و ChatGPT به‌عنوان ابزارهای کمکی استفاده شد.

پیاده‌سازی و آزمایش تغییرات در محیط پروژه انجام شد و خروجی‌ها و نتایج با اجرای دستورات کامپایل، تست و اجرای سیستم‌عامل در QEMU بررسی شدند.

## ۸. جمع‌بندی

در این پروژه، فراخوانی سیستمی `getppid` به سیستم‌عامل H4X اضافه شد و دستور متناظر آن در Shell پیاده‌سازی شد.

عملکرد این فراخوانی در سه سطح Shell آزمایش شد و نتایج با اطلاعات پردازه‌ها و سلسله‌مراتب Shellها تطبیق داده شدند. همچنین دستورات قبلی و تست‌های خودکار پروژه با موفقیت اجرا شدند.

در مجموع، پیاده‌سازی و آزمایش قابلیت موردنظر با موفقیت انجام شد.
