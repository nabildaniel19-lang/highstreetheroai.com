# highstreetheroai.com
Landing Page
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HighStreet Hero AI - AI Co-workers for British High Streets</title>
<meta name="description" content="AI co-workers for High Street shops. Reception, bookings, sales, reviews and invoices, hosted privately in London.">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,Helvetica,sans-serif;color:#1a1a2e;background:#fbfbff;line-height:1.6}
a{text-decoration:none;color:inherit}
.top{max-width:1100px;margin:0 auto;padding:16px 18px;display:flex;align-items:center;justify-content:space-between}
.logo{font-weight:900;font-size:20px}.logo i{font-style:normal;color:#7c3aed}.logo b{color:#ff7a00}
.nav{display:none;gap:22px;font-size:14px;font-weight:700;color:#555}
.btn{display:inline-block;background:#1a1a2e;color:#fff;font-weight:800;padding:13px 22px;border-radius:999px;font-size:14px}
.btn-grad{background:linear-gradient(90deg,#7c3aed,#2563eb);color:#fff}
.btn-light{background:#fff;color:#1a1a2e;border:1px solid #e5e5ef}
.hero{max-width:1100px;margin:0 auto;padding:42px 18px 10px;text-align:center}
.badge{display:inline-block;background:#f3efff;border:1px solid #ddd6fe;color:#6d28d9;padding:7px 14px;border-radius:999px;font-size:13px;font-weight:800}
.hero h1{font-size:38px;line-height:1.05;margin:18px auto 14px;max-width:760px;letter-spacing:-1px}
.hero h1 span{background:linear-gradient(90deg,#7c3aed,#2563eb,#ff7a00);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.hero p{max-width:640px;margin:0 auto 22px;color:#5b5b72;font-size:17px}
.hero-btns{display:flex;flex-wrap:wrap;gap:12px;justify-content:center}
.hero small{display:block;margin:16px 0;color:#8a8a9e}
.stats{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin:18px 0 28px}
.stat{background:#fff;border:1px solid #eee;border-radius:14px;padding:12px 18px;text-align:left}
.stat b{font-size:20px;display:block}.stat span{font-size:12px;color:#777}
/* DASHBOARD MOCK */
.mock{max-width:980px;margin:0 auto;background:#fff;border:1px solid #e8e8f2;border-radius:20px;box-shadow:0 20px 50px rgba(80,40,160,.15);overflow:hidden;text-align:left}
.mock-top{background:#f8f7ff;padding:12px 16px;display:flex;gap:8px;align-items:center;font-size:13px;color:#666}.dot{width:11px;height:11px;border-radius:50%;background:#ff5f57}.dot2{background:#febc2e}.dot3{background:#28c840}
.mock-body{display:grid;grid-template-columns:180px 1fr}
.mock-side{background:#0f0f1e;color:#fff;padding:18px}.mock-side b{font-size:14px}.mock-side p{font-size:13px;color:#a8a8c0;padding:8px 0;border-bottom:1px solid #222}.mock-side p.on{background:#7c3aed;border-radius:8px;padding:8px;color:#fff}
.mock-main{padding:18px}.mock-main h3{font-size:17px}.pill{display:inline-block;background:#eef6ff;color:#2563eb;padding:5px 10px;border-radius:999px;font-size:12px;font-weight:800;margin:8px 4px 12px 0}
.chat{background:#f3f0ff;border-radius:12px;padding:12px;margin-bottom:10px;font-size:14px}.chat.me{background:#eef2ff}
.book{display:flex;justify-content:space-between;background:#fff;border:1px solid #eee;border-radius:12px;padding:12px;margin-bottom:8px;font-size:14px}.book b{color:#16a34a}
.wrap{max-width:1100px;margin:0 auto;padding:44px 18px}
h2{font-size:29px;line-height:1.15;margin-bottom:10px;text-align:center}.sub{text-align:center;color:#5b5b72;max-width:680px;margin:0 auto 26px}
.logos{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}.logos span{background:#fff;border:1px solid #eee;border-radius:999px;padding:9px 16px;font-weight:700;font-size:13px}
.grid{display:grid;grid-template-columns:1fr;gap:14px}
.card{background:#fff;border:1px solid #eee;border-radius:18px;padding:22px}.card .icon{font-size:28px}.card h3{margin:8px 0 6px}.card p{color:#5b5b72;font-size:14px}
.steps{display:grid;grid-template-columns:1fr;gap:14px}.step{background:#fff;border-radius:18px;padding:22px;border:1px solid #eee;text-align:center}.step span{font-size:34px;font-weight:900;color:#7c3aed}
.pricing{display:grid;grid-template-columns:1fr;gap:14px}.price{background:#fff;border:2px solid #eee;border-radius:20px;padding:24px;text-align:center}.price.pop{border-color:#7c3aed;box-shadow:0 10px 30px rgba(124,58,237,.15)}.price .amt{font-size:36px;font-weight:900;margin:8px 0}.price ul{list-style:none;text-align:left;margin:14px 0}.price li{padding:8px 0;border-top:1px solid #f0f0f0;font-size:14px}.price li:before{content:"✓ "}
.testi{display:grid;grid-template-columns:1fr;gap:14px}.quote{background:#fff;border-radius:16px;padding:20px;border:1px solid #eee}.quote p{font-style:italic;color:#333}.quote b{font-size:13px;color:#7c3aed}
details{background:#fff;border:1px solid #eee;border-radius:12px;padding:16px;margin-bottom:10px}summary{font-weight:800;cursor:pointer}
.cta{background:linear-gradient(90deg,#7c3aed,#2563eb,#ff7a00);color:#fff;border-radius:24px;padding:36px 20px;text-align:center}.cta h2{color:#fff}
footer{text-align:center;padding:22px;color:#888;font-size:13px}
@media(min-width:760px){.hero h1{font-size:56px}.grid{grid-template-columns:1fr 1fr 1fr}.steps{grid-template-columns:1fr 1fr 1fr}.pricing{grid-template-columns:1fr 1fr 1fr}.testi{grid-template-columns:1fr 1fr 1fr}.nav{display:flex}.mock-body{grid-template-columns:200px 1fr}}
@media(max-width:700px){.mock-body{grid-template-columns:1fr}.mock-side{display:none}}
</style>
</head>
<body>
<div class="top"><div class="logo">HighStreet Hero <i>AI</i> <b>•</b></div><div class="nav"><span>Co-workers</span><span>How it works</span><span>Pricing</span><span>FAQ</span></div><a class="btn" href="mailto:hello@highstreetheroai.com?subject=Free High Street Audit">Book Free Audit</a></div>

<section class="hero">
<div class="badge">✦ AI Workforce for British High Streets • Hounslow, London</div>
<h1>Hire AI Co-workers<br>For Your <span>High Street Shop</span></h1>
<p>One AI team that answers calls, books appointments, chases invoices, replies to reviews and follows up sales. Private, hosted in London. You own your data.</p>
<div class="hero-btns"><a class="btn btn-grad" href="mailto:hello@highstreetheroai.com?subject=Free High Street Audit">Book My Free Audit →</a><a class="btn btn-light" href="#workers">Meet The Co-workers</a></div>
<small>No contracts • Live in 7 days • Cancel anytime with 30 days notice</small>
<div class="stats"><div class="stat"><b>24/7</b><span>Always answering</span></div><div class="stat"><b>10+ hrs</b><span>Saved per week</span></div><div class="stat"><b>7 days</b><span>To go live</span></div><div class="stat"><b>100% UK</b><span>Private hosting</span></div></div>

<div class="mock">
<div class="mock-top"><span class="dot"></span><span class="dot dot2"></span><span class="dot dot3"></span>&nbsp; HighStreet Hero AI - Your Dashboard</div>
<div class="mock-body">
<div class="mock-side"><b>YOUR HERO TEAM</b><p class="on">💬 Receptionist - Online</p><p>📅 Bookings - 12 today</p><p>⭐ Reviews - 4 new</p><p>💷 Invoices - 3 chased</p><p>📣 Marketing - Running</p></div>
<div class="mock-main">
<h3>Good morning, your Hero worked all night</h3>
<span class="pill">3 new bookings</span><span class="pill">2 reviews replied</span><span class="pill">£840 invoices chased</span>
<div class="chat"><b>AI Receptionist:</b> Hi, this is Bloom Salon. How can I help? Yes, we have Saturday 11am free. Shall I book you in?</div>
<div class="chat me"><b>Customer:</b> Yes please, for a cut and colour.</div>
<div class="book"><span><b>✓ Booked</b> - Sarah - Sat 11:00 - Cut + Colour</span><span>£85</span></div>
<div class="book"><span><b>✓ Booked</b> - Ahmed - Sat 13:30 - Beard Trim</span><span>£25</span></div>
<div class="book"><span><b>✓ Review replied</b> - Google - 5 stars - Thank you so much!</span><span>2 min ago</span></div>
</div>
</div>
</div>
</section>

<section class="wrap">
<p class="sub">Trusted by local shops who cannot afford to miss a customer</p>
<div class="logos"><span>✂️ Barbers</span><span>💇 Salons</span><span>☕ Cafes</span><span>🏋️ Gyms</span><span>🏠 Estate Agents</span><span>🛍️ Shops</span></div>
</section>

<section class="wrap" id="workers">
<h2>Meet Your AI Co-workers</h2>
<p class="sub">Not one chatbot. A full team, trained on your shop, your prices and how you talk.</p>
<div class="grid">
<div class="card"><div class="icon">📞</div><h3>AI Receptionist</h3><p>Answers every call and WhatsApp 24/7. Takes messages, answers FAQs, books in your voice.</p></div>
<div class="card"><div class="icon">📅</div><h3>AI Bookings</h3><p>Books, confirms, reminds and rescues no-shows. Fills your diary while you work.</p></div>
<div class="card"><div class="icon">⭐</div><h3>AI Reviews</h3><p>Replies to every Google review in minutes. Polite, on-brand, every time.</p></div>
<div class="card"><div class="icon">💷</div><h3>AI Finance</h3><p>Chases invoices, follows up quotes, sends polite reminders. Keeps cash flowing.</p></div>
<div class="card"><div class="icon">📣</div><h3>AI Marketing</h3><p>Writes posts, offers and follow-ups for your regulars. Brings quiet days back to life.</p></div>
<div class="card"><div class="icon">🔒</div><h3>AI Private</h3><p>Your own private model, hosted in West London. Your data never leaves your business.</p></div>
</div>
</section>

<section class="wrap">
<h2>Live In 7 Days. No Tech Skills Needed.</h2>
<div class="steps">
<div class="step"><span>1</span><h3>Free Audit</h3><p>15 minutes. We find your 3 biggest time-wasters.</p></div>
<div class="step"><span>2</span><h3>We Build It</h3><p>We build your Hero team on your prices and FAQs.</p></div>
<div class="step"><span>3</span><h3>You Go Live</h3><p>We switch it on, test it with you, support you monthly.</p></div>
</div>
</section>

<section class="wrap">
<h2>Pick Your Hero</h2>
<p class="sub">£495 one-time setup. No long contract. Cancel anytime with 30 days notice.</p>
<div class="pricing">
<div class="price"><h3>STARTER</h3><div class="amt">£295<span style="font-size:15px">/month</span></div><ul><li>AI Receptionist + WhatsApp</li><li>Missed call text-back</li><li>Google review replies</li><li>Monthly report</li></ul><a class="btn" href="mailto:hello@highstreetheroai.com?subject=Starter £295">Choose Starter</a></div>
<div class="price pop"><span class="badge" style="background:#7c3aed;color:#fff">MOST POPULAR</span><h3 style="margin-top:10px">HERO</h3><div class="amt">£495<span style="font-size:15px">/month</span></div><ul><li>Everything in Starter</li><li>AI Bookings + no-show rescue</li><li>Invoice chasing + quote follow-ups</li><li>1 new automation per month</li></ul><a class="btn btn-grad" href="mailto:hello@highstreetheroai.com?subject=Hero £495">Choose Hero</a></div>
<div class="price"><h3>HERO PRIVATE</h3><div class="amt">£795<span style="font-size:15px">/month</span></div><ul><li>Everything in Hero</li><li>Your own private AI model</li><li>Data never leaves your business</li><li>Priority + same-day fixes</li></ul><a class="btn" href="mailto:hello@highstreetheroai.com?subject=Hero Private £795">Choose Private</a></div>
</div>
</section>

<section class="wrap">
<h2>What Shop Owners Say</h2>
<div class="testi">
<div class="quote"><p>"I used to miss 5-6 calls a day while cutting hair. Now my Hero books them. My diary is full."</p><br><b>Barber - Hounslow</b></div>
<div class="quote"><p>"Reviews used to sit for days. Now they are replied to in minutes. Customers notice."</p><br><b>Salon Owner - West London</b></div>
<div class="quote"><p>"It chased £800 of old invoices in week one. It paid for itself."</p><br><b>Cafe Owner - London</b></div>
</div>
</section>

<section class="wrap">
<h2>Questions?</h2>
<details><summary>Will it sound like a robot?</summary><p style="margin-top:8px">No. We train it on how you actually talk. Customers think it is your best receptionist.</p></details>
<details><summary>Do I need new software?</summary><p style="margin-top:8px">No. It works with your phone, WhatsApp, Google and your booking system.</p></details>
<details><summary>What if it gets something wrong?</summary><p style="margin-top:8px">It checks with you first on refunds, big bookings and anything sensitive. You stay in control.</p></details>
<details><summary>Who owns my data?</summary><p style="margin-top:8px">You do. Always. Hosted privately in West London.</p></details>
</section>

<section class="wrap"><div class="cta"><h2>Your Next Customer Is Calling Right Now.</h2><p style="margin:10px 0 20px">Book your free 15-minute audit and see what your Hero team would do for your shop.</p><a class="btn" style="background:#fff;color:#1a1a2e" href="mailto:hello@highstreetheroai.com?subject=Free High Street Audit">Book My Free Audit →</a></div></section>
<footer>Powered by SuperGeek LTD | highstreetheroai.com | hello@highstreetheroai.com<br>Private AI hosting in Hounslow, West London.</footer>
</body>
</html>
