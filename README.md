# أدوات صغيرة · Small tools

مجموعة أدوات بنيتها لنفسي ولشغلي. كل أداة هنا ظاهرة بشكلها ومحتواها، من غير كود.

السجل ده **صور وشاشات بس**: مفيش كود هنا، والكود في ريبوهات خاصة. الحالة اللي تحت مأخوذة من الريبو اللي فيه الكود، وآخر مراجعة لها ١٩ ديسمبر ٢٠٢٦. فهرس الأدوات كلها في [tools](https://github.com/momo-designs/tools).

| الأداة | بتعمل إيه | الحالة |
|---|---|---|
| النشر على صفحة فيسبوك | قائمة بوستات، مراجعة وموافقة، نشر وجدولة على الصفحة | شغالة |
| معايرة الملعب | تعاير ملعب كورة من الموبايل بأربع دوسات، والبرنامج يستخدم المعايرة دي على كل فيديو جاي من الملعب | نسخة أولى شغالة |
| ملاحظات العميل على الفيديو | العميل يعلّق على الفيديو في الثانية بتاعتها ويوافق أو يطلب تعديل | شغالة — النسخة الأولى اسمها Timecode (ريبو خاص) |

---

## ١) أداة النشر على فيسبوك

بوستات بتتحط في قائمة، كل بوست بيتشاف ويتوافق عليه الأول، وبعد كده ينشر على الصفحة من خلال Graph API الرسمي أو يتجدول لميعاد.

- النشر مش بيحصل لوحده: زرار «انشر على الصفحة» بيظهر بعد الموافقة بس، والجدولة كمان مش بتشتغل قبلها.
- سجل نشر فيه كل محاولة بالوقت والنتيجة ورقم البوست، ومكتوب إذا كانت من الزرار ولا من الجدولة.
- حالة الأداة (القائمة والسجل) بتتخزن في ملف JSON في ريبو، فمش بتضيع لو الاستضافة نامت أو عملت إعادة تشغيل.
- الأداة مقفولة بباسورد، وتوكن الصفحة بيتدخل من الواجهة مش من الكود.

<p align="center"><img src="images/fb-queue.png" width="470" alt="قائمة الانتظار"></p>

<p align="center"><img src="images/fb-summary.png" width="520" alt="ملخص النشر"></p>

<p align="center"><img src="images/fb-log.png" width="620" alt="سجل النشر"></p>

## ٢) معايرة الملعب

أداة على الموبايل بتعاير ملعب كورة مرة واحدة، والبرنامج بيستخدم المعايرة دي لوحده على كل فيديو جاي من الملعب ده.

الخطوات: تشوف العميل عايز يشوف إيه، تختار الكادر بالأرقام على مقاس الملعب، تركّب الكاميرا، تفحص إن مفيش حاجة بينها وبين الملعب، وبعدين أربع دوسات على نقط الملعب.

- الحساب حقيقي وبيتم على الموبايل نفسه: الهوموجرافي من الأربع نقط، وخطأ الدوس محسوب بمحاكاة ٦٠ محاولة، والتغطية بتتحسب من الكادر الفعلي.
- لو النقط مش متطابقة أو التغطية أقل من ١٠٪، مفيش حفظ ومفيش أرقام.
- كل ملعب بسجله، والزيارة التانية بتقارن الصورة بالمرجع وتقول «الكادر زي ما هو» في ثواني.
- ملف واحد بيفتح في كروم على الموبايل، بيشتغل من غير نت، وبيحفظ على الجهاز.

اللي لسه مش حقيقي، ويتقال صريح: مفيش تتبع لاعبين (الأداة بتعاير بس)، والكاميرا الحية اتجربت على محاكي مش على موبايل حقيقي، وتشويه العدسة مش متصلحح.

<p align="center"><img src="images/calib-screens-1.png" width="520" alt="شاشات المعايرة"></p>

<p align="center"><img src="images/calib-program.png" width="680" alt="شاشات البرنامج"></p>

## ٣) ملاحظات العميل على الفيديو (Timecode)

اتبنت ١٨ ديسمبر ٢٠٢٦ في ريبو `timecode` (خاص) واسمها **Timecode**. ملف HTML واحد بيتبعت للعميل، بيشتغل من الموبايل من غير نت ولا سيرفر: العميل يفتح الفيديو من جهازه، يوقف عند الثانية ويكتب الملاحظة، وكل ملاحظة بتفضل مربوطة بالتوقيت. يصدّر CSV أو نص ويرجّعهولك، وإنت بتستورده عندك على نفس الفيديو، مع منع التكرار.

اللي مش موجود فيها، ويتقال صريح: مفيش لينك ولا مزامنة ولا موافقة موثقة — الموافقة اللي ليها معنى محتاجة سيرفر بيسجّل مين ضغط إمتى. الشاشات في الريبو نفسه.

---

# Small tools (English)

Small tools I built for my own work. Each one is shown here by what it looks like and what it does, with no code.

| Tool | What it does | Status |
|---|---|---|
| Facebook page publisher | A queue of posts, review and approval, then publish or schedule to the page | Working |
| Pitch calibration | Calibrate a football pitch from a phone with four taps, and the program reuses that calibration for every video from that pitch | First working version |
| Client video notes | The client comments on a video at the exact second and approves or asks for changes | Working, first version (Timecode, private repo) |

**Facebook page publisher.** Posts go into a queue, each one is reviewed and approved, then published to the page through the official Graph API or scheduled. Publishing never happens on its own: the publish button only appears after approval, and scheduling is blocked until then too. Every publish attempt is logged with time, result and post ID. The tool's state lives in a JSON file inside a repository, so a hosting restart does not lose the queue. The tool is password locked, and the page token is entered through the UI, never stored in code.

**Pitch calibration.** One calibration per pitch, done on a phone, then reused automatically for every video from that pitch. The flow: what the client wants to see, choose the camera position using real numbers for that pitch size, mount the camera, check that nothing blocks the view, then four taps on pitch points. The homography and the tap-error estimate are computed on the phone, coverage is computed from the actual frame, and a calibration is rejected if the points do not agree or coverage is under 10%. Each pitch keeps its own record, and a later visit compares the current frame to the reference and reports that the framing is unchanged. It is a single HTML file that runs offline in mobile Chrome. What is not real yet: no player tracking (calibration only), the live camera was tested on a simulator rather than a real phone, and lens distortion is not corrected.

**Client video notes (Timecode).** Built on 18 December 2026 in the private `timecode` repository: one HTML file sent to the client, working from the phone with no network and no server. The client opens the video from their own device, pauses at the second and writes the note, and every note stays pinned to its second. They export CSV or text and send it back, and you import it on the same video, with duplicates blocked. Not there yet: no link, no sync, and no signed approval — an approval that means anything needs a server that records who pressed it and when. Screens are in the repository.

---

Screens only. No source code in this repository; the code lives in private repositories. Statuses last checked 19 December 2026.

