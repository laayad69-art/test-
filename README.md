# test-# قاعدة بيانات نظام إدارة مدرسة

## نظرة عامة على المشروع
هذا المستودع يحتوي على تصميم قاعدة بيانات بسيطة لنظام إدارة مدرسة (School Management System). الهدف من القاعدة هو تخزين وإدارة بيانات الطلاب، المعلمين، الفصول، المواد الدراسية، الدرجات، والحضور بطريقة منظمة وفعالة.

القاعدة مبنية على نموذج علاقي (Relational Database) باستخدام MySQL أو أي نظام إدارة قواعد بيانات مشابه.

## مخطط الكيانات والعلاقات (ER Diagram)
إليك بعض الأمثلة على مخططات ER شائعة لقواعد بيانات المدارس:<grok:render card_id="e36543" card_type="image_card" type="render_searched_image">
<argument name="image_id">0</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="ec6ca4" card_type="image_card" type="render_searched_image">
<argument name="image_id">1</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="816eef" card_type="image_card" type="render_searched_image">
<argument name="image_id">3</argument>
<argument name="size">"LARGE"</argument>
</grok:render><grok:render card_id="e2619e" card_type="image_card" type="render_searched_image">
<argument name="image_id">4</argument>
<argument name="size">"LARGE"</argument>
</grok:render>

## هيكل القاعدة (Schema)
القاعدة تتكون من الجداول التالية الرئيسية:

1. **students** (الطلاب)
   - student_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - name (VARCHAR(100))
   - email (VARCHAR(100), UNIQUE)
   - phone (VARCHAR(20))
   - address (TEXT)
   - birth_date (DATE)
   - class_id (INT, FOREIGN KEY إلى classes)

2. **teachers** (المعلمين)
   - teacher_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - name (VARCHAR(100))
   - email (VARCHAR(100), UNIQUE)
   - phone (VARCHAR(20))
   - subject_id (INT, FOREIGN KEY إلى subjects)

3. **classes** (الفصول)
   - class_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - class_name (VARCHAR(50))  // مثل: الصف الأول الثانوي
   - teacher_id (INT, FOREIGN KEY إلى teachers)  // معلم الفصل

4. **subjects** (المواد الدراسية)
   - subject_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - subject_name (VARCHAR(100))  // مثل: رياضيات، عربي

5. **enrollments** (التسجيل في المواد - علاقة many-to-many بين الطلاب والمواد)
   - enrollment_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - student_id (INT, FOREIGN KEY)
   - subject_id (INT, FOREIGN KEY)
   - grade (DECIMAL(5,2))  // الدرجة النهائية

6. **attendance** (الحضور)
   - attendance_id (INT, PRIMARY KEY, AUTO_INCREMENT)
   - student_id (INT, FOREIGN KEY)
   - date (DATE)
   - status (ENUM('present', 'absent', 'late'))

## سكريبت إنشاء القاعدة (SQL Script)
```sql
CREATE DATABASE school_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE school_db;

CREATE TABLE classes (
    class_id INT AUTO_INCREMENT PRIMARY KEY,
    class_name VARCHAR(50) NOT NULL
);

CREATE TABLE teachers (
    teacher_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    class_id INT,
    FOREIGN KEY (class_id) REFERENCES classes(class_id)
);

CREATE TABLE subjects (
    subject_id INT AUTO_INCREMENT PRIMARY KEY,
    subject_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    birth_date DATE,
    class_id INT,
    FOREIGN KEY (class_id) REFERENCES classes(class_id)
);

CREATE TABLE enrollments (
    enrollment_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT,
    subject_id INT,
    grade DECIMAL(5,2),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (subject_id) REFERENCES subjects(subject_id)
);

CREATE TABLE attendance (
    attendance_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT,
    date DATE,
    status ENUM('present', 'absent', 'late') DEFAULT 'present',
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);
```

## كيفية الاستخدام
1. قم بتشغيل السكريبت أعلاه في MySQL Workbench أو phpMyAdmin.
2. أضف بيانات تجريبية باستخدام INSERT statements.
3. يمكن توسيع القاعدة بإضافة جداول مثل parents، exams، fees إلخ حسب الحاجة.

## ملاحظات
- هذا تصميم أساسي يمكن توسيعه ليشمل ميزات إضافية مثل الرسوم الدراسية أو الجدول الزمني.
- تأكد من دعم UTF-8 للغة العربية.

إذا كنت بحاجة إلى تعديلات أو إضافات، أخبرني!
