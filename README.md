<div align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-c9a35a?style=for-the-badge&labelColor=1c1410" alt="Version">
  <img src="https://img.shields.io/badge/Vanilla_JS-Pure-efe6d6?style=for-the-badge&labelColor=171210" alt="JS">
  <img src="https://img.shields.io/badge/License-MIT-c9a35a?style=for-the-badge&labelColor=1c1410" alt="License">
  
  <br />
  <br />

  <h1 style="color: #c9a35a; font-weight: 900;">🖤 قاب‌ساز آنلاین عکس ویژه محرم</h1>
  <p style="font-size: 16px; max-width: 500px; direction: rtl; line-height: 1.8;">
    یک ابزار وب تک‌صفحه‌ای (SPA)، بسیار سریع و کاملاً کلاینت‌ساید برای شخصی‌سازی، تنظیم و تزیین تصاویر پروفایل با قاب‌های تذهیب سنتی و مذهبی.
  </p>

  <text>📊 <b><a href="#-پیش‌نمایش-پروژه">مشاهده پیش‌نمایش تصاویر</a></b> | 🚀 <b><a href="#-ویژگی‌های-برجسته">ویژگی‌های فنی</a></b></text>
</div>

---

## 📸 پیش‌نمایش پروژه (Gallery)

<div align="center" table-layout="fixed">
  <table style="border: 1px solid rgba(201,163,90,0.3); border-collapse: collapse; text-align: center;">
    <tr>
      <th style="padding: 10px; color: #c9a35a; background-color: #171210;">📱 محیط برنامه (UI)</th>
      <th style="padding: 10px; color: #c9a35a; background-color: #171210;">🖼 خروجی نهایی (Output)</th>
    </tr>
    <tr>
      <td style="padding: 10px; width: 50%;">
        <img src="3.png" alt="محیط برنامه قاب ساز" style="border-radius: 8px; border: 1px solid #1c1410; max-height: 400px; width: auto;">
      </td>
      <td style="padding: 10px; width: 50%;">
        <img src="4.png" alt="خروجی نهایی تصویر محرم" style="border-radius: 8px; border: 1px solid #1c1410; max-height: 400px; width: auto;">
      </td>
    </tr>
  </table>
</div>

---

## 🚀 ویژگی‌های برجسته پروژه

<div dir="rtl" style="line-height: 2;">

* 🔒 **امنیت و حریم خصوصی ۱۰۰٪ (Client-Side):** تمام فرآیند بارگذاری، جابه‌جایی و رندر تصاویر مستقیماً در مرورگر کاربر انجام شده و هیچ داده‌ای به سرور ارسال نمی‌شود.
* ⚡ **تجربه کاربری یکپارچه (Pointer Events):** بهینه‌سازی شده برای موبایل و دسکتاپ؛ پشتیبانی همزمان از ژست‌های حرکتی لمسی و ماوس برای جابه‌جایی (`Drag & Pan`) و زوم تصاویر.
* 📐 **سیستم قفل کادر (Smart Clamping):** محاسبه هوشمند ابعاد تصویر بارگذاری شده و محدود کردن حرکت آن جهت جلوگیری از خالی ماندن بک‌گراند و لبه‌های قاب.
* 🖨 **خروجی با رزولوشن دو برابر (2X Scale):** در هنگام دانلود، تصویر روی یک کانواس مجازی با ابعاد دو برابر رندر می‌شود تا فایل `PNG` نهایی بالاترین کیفیت را برای چاپ و اشتراک‌گذاری داشته باشد.
* 🪶 **بدون هیچ وابستگی (Zero Dependencies):** کدنویسی خالص با Vanilla JS بدون استفاده از کتابخانه‌های سنگین، که سرعت لود پروژه را به زیر ۱ ثانیه رسانده است.

</div>

---

## 🛠 جزئیات فنی و بوم (Canvas Architecture)

<div dir="rtl" style="line-height: 1.8;">

این برنامه بر پایه مدیریت لایه‌ها در **HTML5 Canvas API** توسعه یافته است:
1. **لایه زیرین (تصویر کاربر):** پس از بارگذاری، بر اساس مختصات از پیش تعیین‌شده قاب (`Area Specs`)، توسط متد `ctx.clip()` برش خورده و در کادر قرار می‌گیرد.
2. **لایه رویین (محیط تذهیب):** تصویر قاب اصلی (دارای بخش‌های شفاف/Transparent) روی عکس کاربر رسم می‌شود تا لبه‌ها و کادربندی سنتی شکل بگیرد.

</div>

---

## 📦 راهنمای راه‌اندازی محلی (Local Setup)

<div dir="rtl">

برای اجرای این مینی‌پروژه، نیازی به نصب هیچ ابزار یا پکیجی ندارید:

</div>

```bash
# ۱. کلون کردن مخزن
git clone https://github.com/SeyyedSajjadFazeli/muharram-photo-frame.git

# ۲. ورود به پوشه پروژه
cd muharram-photo-frame
