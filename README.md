# Arabic OCR Model using Deep Learning (CNN + RNN)
# نموذج التعرف الضوئي على النصوص العربية باستخدام التعلم العميق
وصف المشروع (Description)

هذا المشروع يقدم نموذجاً متكاملاً للتعرف على النصوص العربية المطبوعة (OCR). يعتمد النموذج على دمج طبقات الشبكات العصبية التلافيفية (CNN) لاستخراج الميزات، والشبكات المتكررة (RNN/LSTM) لتحليل التسلسل الزمني للحروف، مع استخدام دالة الخسارة CTC Loss للتدريب.

المميزات (Features)

Architecture: CNN + Bidirectional LSTM.

Language: يدعم اللغة العربية بشكل كامل.

Metrics: يتضمن حساب دقة النموذج باستخدام مسافة ليفنشتاين (Levenshtein Distance) ونسبة تطابق الكلمات.

كيفية التشغيل (How to Use)

قم بتحميل المستودع (Clone) أو تنزيل الملفات.

ملاحظة هامة: قم بفك ضغط ملف data.zip في المجلد الرئيسي للمشروع.

تأكد من تثبيت المكتبات اللازمة:

Bash
pip install tensorflow opencv-python numpy matplotlib arabic-reshaper python-bidi Levenshtein
افتح ملف OCR_Model_with_metrics6.ipynb باستخدام Jupyter Notebook أو Google Colab.



هيكلية المجلدات (Project Structure)

OCR_Model_with_metrics6.ipynb: ملف الكود الأساسي.

data.zip: يحتوي على صور التدريب وملفات النصوص (Labels).

README.md: ملف شرح المشروع.



لمتطلبات (Requirements)

Python 3.x

TensorFlow 2.x

OpenCV

Arabic Reshaper & Bidi (للتعامل مع عرض النصوص العربية)
