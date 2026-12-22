<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# سي اس في

**قراءة CSV وكتابتها**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تحلل الحزمة النص المفصول بفواصل إلى سجلات وحقول بترتيبها الأصلي، وتكتبها ثانية بعلامات اقتباس حيث تلزم فقط.

## الميزات

- تتبع RFC 4180: الحقول المقتبسة والعلامات المضاعفة وفواصل الأسطر داخل الاقتباس
- الوصول إلى أي سجل أو حقل بموضعه
- أخطاء واضحة للمدخل المعيب

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add csv
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `سي_اس_في` | `csv` | التحليل والكتابة والوصول إلى الحقول |

## ملاحظات

- الفاصل هو الفاصلة اللاتينية دائما.
- تقرأ الوثيقة كلها في الذاكرة. وصف العناوين سجل أول عادي.

## الترخيص

[MIT](LICENSE)

</div>
