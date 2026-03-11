<html>
<body>
<!--StartFragment--><h1 data-start="470" data-end="506">🛡️ GYSV Shield Wiki Documentation</h1>
<h2 data-start="508" data-end="530">📘 Project Overview</h2>
<p data-start="532" data-end="677"><strong data-start="532" data-end="547">GYSV Shield</strong> is a browser-based security tool designed to detect <strong data-start="600" data-end="676">fraudulent job offers, scam recruitment messages, and fake offer letters</strong>.</p>
<p data-start="679" data-end="811">The system analyzes user-provided text or uploaded PDF documents and detects <strong data-start="756" data-end="810">scam indicators using rule-based pattern detection</strong>.</p>
<p data-start="813" data-end="863">The tool runs completely <strong data-start="838" data-end="853">client-side</strong>, meaning:</p>
<ul data-start="865" data-end="951">
<li data-start="865" data-end="884">
<p data-start="867" data-end="884">No backend server</p>
</li>
<li data-start="885" data-end="911">
<p data-start="887" data-end="911">No personal data storage</p>
</li>
<li data-start="912" data-end="951">
<p data-start="914" data-end="951">No internet transmission of documents</p>
</li>
</ul>
<p data-start="953" data-end="1016">This design ensures <strong data-start="973" data-end="1005">maximum privacy and security</strong> for users.</p>
<hr data-start="1018" data-end="1021">
<h1 data-start="1023" data-end="1050">🎯 Mission of the Project</h1>
<p data-start="1052" data-end="1186">The mission of <strong data-start="1067" data-end="1082">GYSV Shield</strong> is to reduce recruitment fraud by providing a <strong data-start="1129" data-end="1169">fast, accessible verification system</strong> for job seekers.</p>
<p data-start="1188" data-end="1210">Primary goals include:</p>
<ul data-start="1212" data-end="1362">
<li data-start="1212" data-end="1246">
<p data-start="1214" data-end="1246">Protecting students and freshers</p>
</li>
<li data-start="1247" data-end="1290">
<p data-start="1249" data-end="1290">Raising awareness about recruitment scams</p>
</li>
<li data-start="1291" data-end="1326">
<p data-start="1293" data-end="1326">Providing instant risk assessment</p>
</li>
<li data-start="1327" data-end="1362">
<p data-start="1329" data-end="1362">Maintaining complete user privacy</p>
</li>
</ul>
<hr data-start="1364" data-end="1367">
<h1 data-start="1369" data-end="1405">📊 Global Recruitment Scam Problem</h1>
<p data-start="1407" data-end="1480">Recruitment scams have increased rapidly due to digital hiring platforms.</p>
<p data-start="1482" data-end="1513">Common scam techniques include:</p>
<h3 data-start="1515" data-end="1541">1️⃣ Fake Offer Letters</h3>
<p data-start="1542" data-end="1561">Scammers replicate:</p>
<ul data-start="1563" data-end="1616">
<li data-start="1563" data-end="1578">
<p data-start="1565" data-end="1578">Company logos</p>
</li>
<li data-start="1579" data-end="1600">
<p data-start="1581" data-end="1600">Official formatting</p>
</li>
<li data-start="1601" data-end="1616">
<p data-start="1603" data-end="1616">HR signatures</p>
</li>
</ul>
<h3 data-start="1618" data-end="1650">2️⃣ Internship Payment Scams</h3>
<p data-start="1651" data-end="1676">Victims are asked to pay:</p>
<ul data-start="1678" data-end="1745">
<li data-start="1678" data-end="1697">
<p data-start="1680" data-end="1697">registration fees</p>
</li>
<li data-start="1698" data-end="1716">
<p data-start="1700" data-end="1716">training charges</p>
</li>
<li data-start="1717" data-end="1745">
<p data-start="1719" data-end="1745">document verification fees</p>
</li>
</ul>
<h3 data-start="1747" data-end="1778">3️⃣ Fake Recruiter Messages</h3>
<p data-start="1780" data-end="1802">These often appear on:</p>
<ul data-start="1804" data-end="1929">
<li data-start="1804" data-end="1845">
<p data-start="1806" data-end="1845"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">WhatsApp</span></span></p>
</li>
<li data-start="1846" data-end="1887">
<p data-start="1848" data-end="1887"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Telegram</span></span></p>
</li>
<li data-start="1888" data-end="1929">
<p data-start="1890" data-end="1929"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">LinkedIn</span></span></p>
</li>
</ul>
<h3 data-start="1931" data-end="1967">4️⃣ Free Email Domain Recruiters</h3>
<p data-start="1969" data-end="1995">Scam recruiters often use:</p>
<ul data-start="1997" data-end="2034">
<li data-start="1997" data-end="2008">
<p data-start="1999" data-end="2008">gmail.com</p>
</li>
<li data-start="2009" data-end="2020">
<p data-start="2011" data-end="2020">yahoo.com</p>
</li>
<li data-start="2021" data-end="2034">
<p data-start="2023" data-end="2034">outlook.com</p>
</li>
</ul>
<p data-start="2036" data-end="2072">instead of official company domains.</p>
<hr data-start="2074" data-end="2077">
<h1 data-start="2079" data-end="2103">🏗 System Architecture</h1>
<p data-start="2105" data-end="2168">GYSV Shield follows a <strong data-start="2127" data-end="2167">three-layer client-side architecture</strong>.</p>
<h3 data-start="2170" data-end="2187">System Layers</h3>
<pre class="overflow-visible! px-0!" data-start="2189" data-end="2765"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>+------------------------+</span><br><span>|        User Input      |</span><br><span>|------------------------|</span><br><span>|  Text / PDF Upload     |</span><br><span>+-----------+------------+</span><br><span>            |</span><br><span>            v</span><br><span>+------------------------+</span><br><span>|   Processing Engine    |</span><br><span>|------------------------|</span><br><span>|  Keyword Detection     |</span><br><span>|  Pattern Analysis      |</span><br><span>|  Risk Score Engine     |</span><br><span>+-----------+------------+</span><br><span>            |</span><br><span>            v</span><br><span>+------------------------+</span><br><span>|       Output Layer     |</span><br><span>|------------------------|</span><br><span>|  Risk Score            |</span><br><span>|  Scam Indicators       |</span><br><span>|  Final Verdict         |</span><br><span>+------------------------+</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2767" data-end="2770">
<h1 data-start="2772" data-end="2800">🧠 System Workflow Diagram</h1>
<h3 data-start="2802" data-end="2818">Process Flow</h3>
<pre class="overflow-visible! px-0!" data-start="2820" data-end="3308"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>User Uploads Job Description / Offer Letter</span><br><span>                 │</span><br><span>                 ▼</span><br><span>        Text Extraction Module</span><br><span>           (PDF.js Parser)</span><br><span>                 │</span><br><span>                 ▼</span><br><span>        Scam Pattern Detector</span><br><span>       (Keyword + Regex Engine)</span><br><span>                 │</span><br><span>                 ▼</span><br><span>          Risk Scoring System</span><br><span>                 │</span><br><span>                 ▼</span><br><span>        Fraud Risk Classification</span><br><span>      (Low / Medium / High Risk)</span><br><span>                 │</span><br><span>                 ▼</span><br><span>         User Safety Guidance</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3310" data-end="3313">
<h1 data-start="3315" data-end="3341">🔍 Scam Detection Engine</h1>
<p data-start="3343" data-end="3403">The detection system uses <strong data-start="3369" data-end="3402">rule-based heuristic analysis</strong>.</p>
<h3 data-start="3405" data-end="3426">Detection Methods</h3>
<p data-start="3428" data-end="3532">1️⃣ Keyword matching<br data-start="3448" data-end="3451">
2️⃣ Pattern recognition<br data-start="3474" data-end="3477">
3️⃣ Email domain analysis<br data-start="3502" data-end="3505">
4️⃣ Scam phrase detection</p>
<hr data-start="3534" data-end="3537">
<h1 data-start="3539" data-end="3566">📊 Risk Scoring Algorithm</h1>
<p data-start="3568" data-end="3638">The scoring system assigns <strong data-start="3595" data-end="3614">weighted values</strong> to suspicious patterns.</p>
<p data-start="3640" data-end="3648">Example:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Indicator | Score
-- | --
Registration fee request | +25
WhatsApp interview | +15
Free email recruiter | +15
Urgent joining message | +10
No interview promise | +10

</div></div>
<hr data-start="5645" data-end="5648">
<h1 data-start="5650" data-end="5674">📱 Supported Platforms</h1>
<p data-start="5676" data-end="5697">GYSV Shield works on:</p>
<ul data-start="5699" data-end="5752">
<li data-start="5699" data-end="5717">
<p data-start="5701" data-end="5717">Desktop browsers</p>
</li>
<li data-start="5718" data-end="5735">
<p data-start="5720" data-end="5735">Mobile browsers</p>
</li>
<li data-start="5736" data-end="5752">
<p data-start="5738" data-end="5752">Tablet devices</p>
</li>
</ul>
<p data-start="5754" data-end="5782">Compatible browsers include:</p>
<ul data-start="5784" data-end="5818">
<li data-start="5784" data-end="5792">
<p data-start="5786" data-end="5792">Chrome</p>
</li>
<li data-start="5793" data-end="5802">
<p data-start="5795" data-end="5802">Firefox</p>
</li>
<li data-start="5803" data-end="5809">
<p data-start="5805" data-end="5809">Edge</p>
</li>
<li data-start="5810" data-end="5818">
<p data-start="5812" data-end="5818">Safari</p>
</li>
</ul>
<hr data-start="5820" data-end="5823">
<h1 data-start="5825" data-end="5850">🌍 Real World Use Cases</h1>
<h3 data-start="5852" data-end="5864">Students</h3>
<p data-start="5866" data-end="5900">Checking internship opportunities.</p>
<h3 data-start="5902" data-end="5921">Fresh Graduates</h3>
<p data-start="5923" data-end="5970">Validating job offers before sharing documents.</p>
<h3 data-start="5972" data-end="5994">Placement Officers</h3>
<p data-start="5996" data-end="6042">Screening recruitment offers for universities.</p>
<h3 data-start="6044" data-end="6059">HR Learners</h3>
<p data-start="6061" data-end="6097">Studying recruitment fraud patterns.</p>
<hr data-start="6099" data-end="6102">
<h1 data-start="6104" data-end="6119">⚠ Limitations</h1>
<p data-start="6121" data-end="6156">The system currently cannot detect:</p>
<ul data-start="6158" data-end="6244">
<li data-start="6158" data-end="6187">
<p data-start="6160" data-end="6187">advanced AI-generated scams</p>
</li>
<li data-start="6188" data-end="6216">
<p data-start="6190" data-end="6216">deepfake company documents</p>
</li>
<li data-start="6217" data-end="6244">
<p data-start="6219" data-end="6244">forged digital signatures</p>
</li>
</ul>
<p data-start="6246" data-end="6296">Future versions aim to improve detection accuracy.</p>
<hr data-start="6298" data-end="6301">
<h1 data-start="6303" data-end="6322">🚀 Future Roadmap</h1>
<p data-start="6324" data-end="6349">Planned upgrades include:</p>
<h3 data-start="6351" data-end="6372">AI Scam Detection</h3>
<p data-start="6374" data-end="6435">Using NLP models from<br data-start="6395" data-end="6398">
<span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Hugging Face</span></span></p>
<hr data-start="6437" data-end="6440">
<h3 data-start="6442" data-end="6463">Browser Extension</h3>
<p data-start="6465" data-end="6500">Automatic detection on job portals.</p>
<hr data-start="6502" data-end="6505">
<h3 data-start="6507" data-end="6528">Logo Verification</h3>
<p data-start="6530" data-end="6583">Using image recognition to detect fake company logos.</p>
<hr data-start="6585" data-end="6588">
<h3 data-start="6590" data-end="6615">Email Domain Security</h3>
<p data-start="6617" data-end="6649">Detect spoofed recruiter emails.</p>
<hr data-start="6651" data-end="6654">
<h3 data-start="6656" data-end="6680">Global Scam Database</h3>
<p data-start="6682" data-end="6723">Crowdsourced reporting of scam companies.</p>
<hr data-start="6725" data-end="6728">
<h1 data-start="6730" data-end="6767">📈 Future Architecture (AI Version)</h1>
<pre class="overflow-visible! px-0!" data-start="6769" data-end="6967"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>User Input</span><br><span>     │</span><br><span>     ▼</span><br><span>Text Extraction</span><br><span>     │</span><br><span>     ▼</span><br><span>NLP Scam Classifier</span><br><span>     │</span><br><span>     ▼</span><br><span>Rule Engine + AI Model</span><br><span>     │</span><br><span>     ▼</span><br><span>Fraud Probability Score</span><br><span>     │</span><br><span>     ▼</span><br><span>User Verdict + Safety Tips</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6969" data-end="6972">
<h1 data-start="6974" data-end="7012">📂 Recommended GitHub Wiki Structure</h1>
<p data-start="7014" data-end="7033">Create these pages:</p>
<pre class="overflow-visible! px-0!" data-start="7035" data-end="7203"><div class="relative w-full my-4"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Home</span><br><span>Introduction</span><br><span>Problem Statement</span><br><span>Architecture</span><br><span>Detection Engine</span><br><span>Risk Scoring System</span><br><span>PDF Processing</span><br><span>Security Model</span><br><span>Testing</span><br><span>Use Cases</span><br><span>Limitations</span><br><span>Future Roadmap</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<!--EndFragment-->
</body>
</html>