# Project Overview

مشروع عبارة عن أداة بسيطة باستخدام لغة Python تسمح للمستخدم بإدخال ميزانيته المالية، ثم مقارنتها بأسعار ثلاث مجموعات من المنتجات لمعرفة المنتجات التي يستطيع شراءها والمبلغ المتبقي بعد الشراء.

يعتمد المشروع على استخدام Classes و Objects لتنظيم المنتجات وأسعارها، وتنفيذ عمليات المقارنة والحساب.

# Objective

- تعلم إنشاء Classes و Objects باستخدام Python.
- استخدام Constructor لتحديد خصائص المنتجات.
- التحقق من نوع المدخلات باستخدام isinstance().
- استخدام شروط IF لمقارنة الميزانية بأسعار المنتجات.
- إجراء العمليات الحسابية باستخدام Methods.
- التعامل مع أخطاء إدخال البيانات باستخدام try و except.
- تنظيم الكود وتوزيعه على أكثر من ملف باستخدام import.

# Requirements

- Python 3.
- ملف product.py يحتوي على Class الخاص بالمنتجات.
- ملف main.py لتشغيل البرنامج.
- إدخال ميزانية مالية من المستخدم.

# Concepts Used

- **Class:** إنشاء قالب يحتوي على خصائص المنتجات والوظائف الخاصة بها.
- **Object:** إنشاء كائنات باستخدام Class وتحديد خصائصها.
- **Constructor (init): تحديد اسم المنتج وسعره عند إنشاء Object.
- **self:** الوصول إلى خصائص ووظائف الكائن نفسه.
- **Methods:** إنشاء وظائف داخل Class لتنفيذ مهام محددة.
- **isinstance():** التحقق من نوع البيانات المدخلة.
- **IF / ELIF / ELSE:** مقارنة الميزانية مع سعر المنتج.
- **Try / Except:** التعامل مع أخطاء إدخال البيانات.
- **FOR Loop:** التكرار على مجموعة من Objects.
- **Import:** استدعاء Class من ملف خارجي.
- **Float:** تحويل الميزانية المدخلة إلى رقم عشري.
- **Return:** إرجاع نتيجة عملية حسابية من إحدى الوظائف.

# Project Structure

يتكون المشروع من ملفين رئيسيين:

- **product.py:** يحتوي على Class باسم product، ويتضمن خصائص المنتجات والوظائف الخاصة بفحص الميزانية ومقارنة الأسعار.
- **main.py:** الملف المسؤول عن إنشاء Objects واستقبال ميزانية المستخدم وتشغيل عملية المقارنة.

# Implementation

## 1. Import Class

```
from product import product
```

يستخدم هذا الجزء لاستدعاء Class باسم product من الملف الخارجي product.py حتى يمكن استخدامه في الملف الرئيسي.

## 2. Creating Objects

```
lowprice = product(
    ['Cotten Sweatshirt', 'Baggy Jeans', 'T-shirt Loose Fit'], 10
)

mediumprice = product(
    ['Resort Shirt', 'Loose Fit Shirt', 'Slim Fit Grandad Shirt'], 50
)

highprice = product(
    ['Loose Fit Double-Breasted Jacket'], 100
)
```

يستخدم هذا الجزء لإنشاء ثلاثة Objects تمثل مجموعات من المنتجات، ولكل مجموعة سعر محدد.

يتم تمرير قيمتين عند إنشاء كل Object:

- name: قائمة تحتوي على أسماء المنتجات.
- price: السعر المحدد للمجموعة.

وتُحفظ هذه القيم داخل خصائص الكائن باستخدام Constructor.

## 3. User Budget Input

```
try:
    product_budget = float(input("What Is Your budget: "))

except ValueError:
    exit("Please Enter A Budget")
```

يستخدم هذا الجزء لاستقبال الميزانية من المستخدم وتحويلها إلى رقم عشري باستخدام float().

إذا أدخل المستخدم قيمة لا يمكن تحويلها إلى رقم، يتم التعامل مع الخطأ باستخدام ValueError وإظهار رسالة مناسبة.

## 4. Loop Through Products

```
for pr in [lowprice, mediumprice, highprice]:
    pr.buy(product_budget)
```

يستخدم هذا الجزء حلقة FOR للمرور على قائمة Objects وتنفيذ وظيفة buy() لكل مجموعة.

يتم تمرير ميزانية المستخدم إلى الوظيفة حتى تتم مقارنتها بسعر المجموعة.

# Class Explanation

## 1. Constructor (**init**)

```
class product:
    def __init__(self, name, price):
        self.name = name
        self.price = price
```

يستخدم Constructor لتحديد الخصائص الأساسية لكل Object عند إنشائه.

- name: اسم المنتج أو قائمة المنتجات.
- price: سعر المجموعة.
- self.name و self.price: لتخزين القيم داخل الكائن.

## 2. Check Method

```
def check(self, budget):
    if not isinstance(budget, (int, float)):
        print("Please Enter A Number")
        exit()
```

تستخدم هذه الوظيفة للتحقق من نوع البيانات المدخلة.
يتم استخدام isinstance() للتأكد من أن الميزانية من نوع int أو float.
إذا لم تكن كذلك، تظهر رسالة خطأ وينتهي البرنامج.

## 3. RM Method

```
def rm(self, budget):
    return (budget - self.price)
```

تستخدم هذه الوظيفة لإجراء عملية حسابية عن طريق طرح سعر المجموعة من ميزانية المستخدم وإرجاع الناتج.

## 4. Buy Method

```
def buy(self, budget):
    self.check(budget)

    if budget >= self.price:
        print(f"You Can Buy {self.name}")

        if budget == self.price:
            print("You Have The Exactly Money To This Product")

        else:
            print(f"And But You Have ${self.rm(budget)} After Buy It")

        exit('Thanks For Using Our Store')

    elif budget < self.price:
        print(f"You don`t Have Enough Money And You Have ${self.rm(budget)} Left To Buy It")
```

تعتبر هذه الوظيفة الجزء الرئيسي من Class، حيث تقوم بمقارنة ميزانية المستخدم بسعر المجموعة.

تحتوي على عدة شروط:

- **self.check(budget):** للتحقق من صحة الميزانية.
- **budget >= self.price:** للتأكد من أن الميزانية تكفي لشراء المجموعة.
- **budget == self.price:** للتحقق من أن الميزانية تساوي سعر المجموعة تماماً.
- **self.rm(budget):** لحساب الفرق بين الميزانية وسعر المجموعة.
- **budget < self.price:** إذا كانت الميزانية أقل من سعر المجموعة، تظهر رسالة توضح عدم كفاية المبلغ.

# How to Run

1. التأكد من وجود الملفين product.py و main.py داخل مجلد المشروع نفسه.
2. فتح Terminal داخل مجلد المشروع.
3. تشغيل الأمر التالي:

```
python3 main.py
```

4. إدخال الميزانية المالية عند ظهور الرسالة.

# Testing

الحالات المقترحة لاختبار البرنامج:

- إدخال ميزانية تساوي 10.
- إدخال ميزانية أكبر من 10 وأقل من 50.
- إدخال ميزانية تساوي 50.
- إدخال ميزانية أقل من سعر جميع المجموعات.
- إدخال نص بدلاً من رقم.
- إدخال ميزانية تساوي 100 أو أكثر.

# Challenges

- فهم طريقة إنشاء Classes و Objects.
- فهم كيفية استخدام Constructor لتحديد خصائص الكائن.
- التعامل مع Methods داخل Class.
- فهم كيفية تمرير البيانات بين الملفات باستخدام Import.
- فهم كيفية التحقق من نوع البيانات باستخدام isinstance().
- التعامل مع أخطاء إدخال البيانات باستخدام Try و Except.

# What I Learned

- كيفية إنشاء Class يحتوي على خصائص ووظائف.
- كيفية إنشاء Objects باستخدام Constructor.
- كيفية استخدام self للوصول إلى خصائص الكائن.
- كيفية إنشاء Methods وتنفيذها.
- كيفية استدعاء Class من ملف خارجي.
- كيفية استخدام FOR Loop للتعامل مع مجموعة من Objects.
- كيفية مقارنة الأرقام وإجراء العمليات الحسابية.
- كيفية التعامل مع أخطاء إدخال البيانات.
