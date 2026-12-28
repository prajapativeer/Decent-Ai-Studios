DECENT AI STUDIO — शुरुआती Android-friendly वेब ऐप

इस ZIP में एक शुरुआती PWA (मोबाइल में ऐप जैसी चलने वाली वेबसाइट) है।
अभी इसमें वीडियो सेटिंग चुनकर AI वीडियो जनरेशन के लिए prompt बनता और कॉपी होता है।
यह अभी असली वीडियो रेंडर नहीं करता। असली Text-to-Video / Image-to-Video के लिए
सर्वर और किसी AI वीडियो API या अपने GPU backend को जोड़ना होगा।

फोन पर टेस्ट:
1. ZIP को extract करें।
2. index.html खोलने से UI दिखेगा (कुछ फोन में PWA install के लिए hosting जरूरी होगी)।
3. PWA install करने के लिए HTTPS hosting पर फाइलें डालें, Chrome में साइट खोलें,
   फिर मेन्यू > Add to Home screen / Install app चुनें।

अगला विकास:
- Secure backend + video generation provider integration
- Job queue / progress status
- User login, project gallery, download/export
- Usage limits और API cost controls

API keys को कभी भी app.js या किसी public frontend file में न रखें।
