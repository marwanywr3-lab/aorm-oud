# AORM OUD // عود الهواء

موقع مستقل لعزف العود في الهواء، بهوية هاكر خضراء وسوداء خاصة بـ AORM.
تنفيذ أصلي بالكامل، لا ينسخ كود أو تصميم أي موقع آخر.

## المزايا

- **وضع الكاميرا**: تتبع يدين بـ MediaPipe Hands. اليد اليسرى ترفع وتنزّل درجة النغمة، واليمنى تمر عبر الأوتار كريشة. هيكل اليد يظهر بالأخضر فوق صورة الكاميرا.
- **وضع الشاشة**: أوتار متوهجة على خلفية داكنة، العزف بالمسح باللمس أو الماوس، أو مفاتيح `1–6`. موضع ضرب الوتر يغيّر درجته داخل المقام.
- **صوت عود مولّد**: محاكاة وتر مقطوف Karplus-Strong عبر WebAudio، بدون ملفات صوت.
- **ستة مقامات**: بياتي، حجاز، نهاوند، راست، كرد، صبا، مع أرباع نغمات حيث يلزم.
- **أوتار عود حقيقية التسمية والضبط**: كردان، نوا، دوكاه، عشيران، جهاركاه، يكاه.
- **مقاطع تلقائية بتوزيع مبسط**: «من عذابي» لعبادي الجوهر، «في سحابة» لمحمد عبده، و«لما بدا»، مع تحكم بالسرعة وإيقاف.
- **إيقاع** دروبكة مولّد (دم/تك) قابل للتشغيل مع العزف الحر أو المقاطع.
- **تسجيل** العزف وتنزيله ملفًا صوتيًا من المتصفح.
- تصميم هاكر: أخضر `#00ff41` على أسود، مطر أكواد Matrix، خطوط مسح CRT، سجل طرفية، واجهة عربية RTL وأهداف لمس كبيرة للجوال.
- إذا رُفضت الكاميرا أو لم تتوفر مكتبة التتبع، يرجع الموقع لوضع الشاشة تلقائيًا.

## التشغيل محليًا

```bash
python3 -m http.server 8000
# افتح http://localhost:8000
```

الكاميرا تحتاج سياقًا آمنًا: `localhost` أو HTTPS عند النشر.

## النشر المقترح

مستودع جديد باسم `aorm-oud` على GitHub Pages من فرع `main`، بدون دومين خاص حاليًا، فيكون الرابط:

`https://marwanywr3-lab.github.io/aorm-oud/`

## ملاحظات صريحة

- المقاطع التلقائية توزيعات مبسطة بروح الأغاني، ليست النوتة الأصلية ولا تسجيلات.
- تتبع اليد والصوت يحتاجان تجربة حقيقية بالكاميرا والمتصفح لضبط الحساسية.

---

## English

**AORM OUD** is an original air-oud web instrument with its own green-on-black
hacker identity. Play virtual oud strings with camera hand tracking (left hand
sets pitch degree, right hand strums) or by swiping on screen / keys 1–6.
Karplus-Strong synthesized oud sound, six maqamat with quarter-tones,
simplified auto-play arrangements, synthesized beat, and performance recording.
Serve statically; camera requires localhost or HTTPS. Suggested repo: `aorm-oud`.
