<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>هاتفي - Abdelkader</title>
<style>
*{box-sizing:border-box;font-family:Arial}body{margin:0;background:#111;display:flex;justify-content:center}
.phone{width:390px;max-width:100%;min-height:100vh;background:linear-gradient(180deg,#6a11cb,#2575fc);color:#fff;padding:14px}
.top{display:flex;justify-content:space-between;font-weight:bold}.time{font-size:42px;margin:22px 0 4px}
.apps{display:grid;grid-template-columns:repeat(4,1fr);gap:11px;margin-top:20px}
.app{background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.3);border-radius:20px;padding:12px 3px;text-align:center;cursor:pointer}
.app span{font-size:26px;display:block}.app b{font-size:11px}
.screen{display:none;background:#fff;color:#111;border-radius:22px;padding:13px;min-height:540px;margin-top:12px}
button{border:0;border-radius:12px;padding:12px;background:#2575fc;color:#fff;font-weight:bold;cursor:pointer;width:100%;margin-top:8px}
.back{background:#eee;color:#111}input,textarea{width:100%;padding:12px;border:1px solid #ddd;border-radius:12px;margin-top:8px}
video{width:100%;border-radius:16px;background:#000}img{width:100%;border-radius:12px;margin-top:8px}
.chat{height:260px;overflow:auto;background:#e5ddd5;padding:10px;border-radius:12px}.msg{background:#fff;padding:8px 10px;border-radius:12px;margin:6px 0;max-width:85%}.me{background:#dcf8c6;margin-right:auto}
.post{border:1px solid #ddd;border-radius:14px;padding:10px;margin-top:10px}
.card{background:#111;color:#fff;border-radius:16px;padding:10px;margin-top:10px;text-align:center}
.card video{height:280px;object-fit:cover}
iframe{width:100%;height:200px;border:0;border-radius:14px;margin-top:10px}
.calc{display:grid;grid-template-columns:repeat(4,1fr);gap:7px}.calc button{background:#eee;color:#111}
#calcOut{background:#111;color:#fff;padding:14px;border-radius:12px;text-align:left;font-size:24px;min-height:52px}
.note{background:#fff3a3;padding:10px;border-radius:12px;margin-top:8px}.small{font-size:12px;opacity:.8}
</style></head>
<body>
<div class="phone" id="phone">
<div class="top"><span>Abdelkader 📱</span><span>📶 🔋 87%</span></div>
<div id="home">
<div class="time" id="clock">14:00</div><div>الجمعة 25 ديسمبر 2026 • Mascara</div>
<div class="apps">
<div class="app" onclick="openApp('wa')"><span>💚</span><b>واتساب</b></div>
<div class="app" onclick="openApp('fb')"><span>📘</span><b>فيسبوك</b></div>
<div class="app" onclick="openApp('yt')"><span>▶️</span><b>يوتيوب</b></div>
<div class="app" onclick="openApp('tg')"><span>✈️</span><b>تيليغرام</b></div>
<div class="app" onclick="openApp('tk')"><span>🎵</span><b>تيك توك</b></div>
<div class="app" onclick="openApp('camera')"><span>📸</span><b>كاميرا</b></div>
<div class="app" onclick="openApp('gallery')"><span>🖼️</span><b>المعرض</b></div>
<div class="app" onclick="openApp('calc')"><span>🧮</span><b>حاسبة</b></div>
<div class="app" onclick="openApp('notes')"><span>📝</span><b>ملاحظات</b></div>
<div class="app" onclick="openApp('game')"><span>🎮</span><b>لعبة</b></div>
<div class="app" onclick="openApp('settings')"><span>⚙️</span><b>إعدادات</b></div>
<div class="app" onclick="shot()"><span>📸</span><b>سكرين</b></div>
</div>
<p class="small">هاتف Abdelkader • كل التطبيقات لداخل 🇩🇿🔥</p>
</div>

<div class="screen" id="wa"><h2>💚 واتساب</h2><p><b>أمي ❤️</b> • متصل الآن</p><div class="chat" id="chat"><div class="msg">واش راك يا وليدي؟ 😍</div></div><input id="waIn" placeholder="اكتب رسالة..."><button style="background:#25d366" onclick="sendWA()">إرسال ➤</button><button class="back" onclick="goHome()">رجوع</button></div>

<div class="screen" id="fb"><h2>📘 فيسبوك</h2><textarea id="fbIn" placeholder="بماذا تفكر؟"></textarea><button style="background:#1877f2" onclick="postFB()">نشر</button><div id="fbFeed"><div class="post"><b>Abdelkader Beladam</b><p>📱 موقعي الجديد! جرب هاتفي 🔥</p><p>❤️ 128 • 💬 45</p></div></div><button style="background:#1877f2" onclick="window.open('https://facebook.com')">فيسبوك الحقيقي 📘</button><button class="back" onclick="goHome()">رجوع</button></div>

<div class="screen" id="yt"><h2>▶️ يوتيوب</h2><input id="ytIn" placeholder="ابحث في يوتيوب..."><button style="background:red" onclick="searchYT()">بحث 🔍</button>
<iframe src="https://www.youtube.com/embed/jfKfPfyJRdk" allowfullscreen></iframe><p><b>موسيقى هادئة للدراسة 🎧</b><br>Abdelkader Music • 1M مشاهدة</p>
<iframe src="https://www.youtube.com/embed/5qap5aO4i9A" allowfullscreen></iframe><p><b>بث مباشر هادئ 🌙</b><br>Lofi Girl • 20K يشاهدون</p>
<button style="background:red" onclick="window.open('https://youtube.com')">يوتيوب الحقيقي ▶️</button><button class="back" onclick="goHome()">رجوع</button></div>

<div class="screen" id="tg"><h2>✈️ تيليغرام</h2><p><b>قناة Abdelkader 🔥</b> • 1.2K مشترك</p><div class="chat" id="tgChat"><div class="msg">أهلا بيكم في قناتي! 🎉</div><div class="msg">اليوم درت هاتف داخل الموقع 📱</div><div class="msg">الرابط في البايو 👆</div></div><input id="
