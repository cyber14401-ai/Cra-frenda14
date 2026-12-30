# Cra-frenda14

## إدارة الأعضاء والصلاحيات

- فعّل مزود **Email/Password** في Firebase Authentication. التسجيل العام ينشئ حساب Firebase Auth وملف `members/{UID}` بحالة `pending` وصلاحيات فارغة فقط.
- يجب نشر `firestore.rules` إلى مشروع Firebase قبل إتاحة التسجيل؛ القواعد هي الحماية الفعلية، وإخفاء عناصر الواجهة ليس بديلًا عنها.
- لا توجد ترقية ذاتية أو مسؤول افتراضي. لإنشاء أول مسؤول، أنشئ حسابه من Firebase Authentication، ثم أنشئ يدويًا من Firebase Console وثيقة `admins/{UID}` باستخدام UID ذلك الحساب معرّفًا للوثيقة. وثائق `admins` القائمة تُعامل كصلاحية كاملة، ولا يستطيع العميل إنشاءها أو تعديلها.
- بعد وجود مسؤول، يستطيع صاحب صلاحية إدارة الأعضاء مراجعة ملفات `members` وإسناد `appeals` أو `donors` أو `members`. صلاحية `full` لا يستطيع منحها إلا حساب لديه صلاحية كاملة. لا يستطيع المدير تعديل عضويته بنفسه.
- قراءة مجموعة `donors` تبقى مقصورة على `donors` أو `full`؛ إنشاء تسجيل المتبرع العام يظل مقيدًا بالحقول والتحقق في قواعد Firestore.

من checkout موثوق ومصادق عليه، انشر القواعد والاستضافة كلًا على حدة:

```sh
firebase deploy --project cra-frenda --only firestore:rules
firebase deploy --project cra-frenda --only hosting
```