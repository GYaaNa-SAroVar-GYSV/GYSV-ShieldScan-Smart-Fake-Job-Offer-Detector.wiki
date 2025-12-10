<html>
<body>
<!--StartFragment--><h1 data-start="541" data-end="596"><strong data-start="543" data-end="596">GYSV Shield — Comprehensive Project Documentation</strong></h1>
<hr data-start="598" data-end="601">
<h2 data-start="603" data-end="627"><strong data-start="606" data-end="625">1. Introduction</strong></h2>
<p data-start="629" data-end="1035">Recruitment fraud, especially targeting students and freshers, has become an alarming global concern. With the rise of digital recruitment channels, scammers exploit the eagerness of job seekers to obtain internships or early career positions. Fake job offers, fraudulent offer letters, and deceptive internship announcements have caused financial and emotional harm to thousands of candidates each year.</p>
<p data-start="1037" data-end="1405">Recognizing this challenge, <strong data-start="1065" data-end="1080">GYSV Shield</strong> was conceptualized as a <strong data-start="1105" data-end="1157">privacy-focused, client-side verification system</strong> that empowers candidates to detect potential scams in real time. The tool is designed to provide a <strong data-start="1257" data-end="1313">risk score, a clear verdict, and actionable guidance</strong> to ensure candidates make informed decisions about job offers and internship opportunities.</p>
<p data-start="1407" data-end="1684">The system leverages research-based insights from real-world scam cases and combines them with a <strong data-start="1504" data-end="1535">rule-based detection engine</strong>. The result is a lightweight, fast, and accessible tool that runs entirely in the user's browser, <strong data-start="1634" data-end="1683">requiring no backend or personal data storage</strong>.</p>
<p data-start="1686" data-end="1876">This documentation explores the full journey of GYSV Shield: from research and ideation to development, technical architecture, tools used, features implemented, testing, and future roadmap.</p>
<hr data-start="1878" data-end="1881">
<h2 data-start="1883" data-end="1912"><strong data-start="1886" data-end="1910">2. Problem Statement</strong></h2>
<p data-start="1914" data-end="2036">The need for GYSV Shield arises from the <strong data-start="1955" data-end="2001">increasing prevalence of recruitment scams</strong>, which manifest in multiple forms:</p>
<ol data-start="2038" data-end="2626">
<li data-start="2038" data-end="2179">
<p data-start="2041" data-end="2179"><strong data-start="2041" data-end="2062">Fake Internships:</strong> Students are asked to pay registration fees or provide sensitive information in exchange for internship positions.</p>
</li>
<li data-start="2180" data-end="2321">
<p data-start="2183" data-end="2321"><strong data-start="2183" data-end="2212">Fraudulent Offer Letters:</strong> Scammers replicate company letterheads, logos, and formatting to create convincing but fake offer letters.</p>
</li>
<li data-start="2322" data-end="2460">
<p data-start="2325" data-end="2460"><strong data-start="2325" data-end="2352">Deceptive Job Listings:</strong> Unrealistic promises, vague job descriptions, and suspicious email addresses are used to lure candidates.</p>
</li>
<li data-start="2461" data-end="2626">
<p data-start="2464" data-end="2626"><strong data-start="2464" data-end="2498">Impersonation of HR Personnel:</strong> Scammers often pose as HR representatives on WhatsApp, Telegram, or Gmail, sometimes offering “priority” positions for a fee.</p>
</li>
</ol>
<h3 data-start="2628" data-end="2669"><strong data-start="2632" data-end="2667">Challenges Faced by Job Seekers</strong></h3>
<ul data-start="2670" data-end="2860">
<li data-start="2670" data-end="2730">
<p data-start="2672" data-end="2730">Difficulty differentiating genuine offers from fake ones</p>
</li>
<li data-start="2731" data-end="2806">
<p data-start="2733" data-end="2806">Time-consuming manual verification through LinkedIn or company websites</p>
</li>
<li data-start="2807" data-end="2860">
<p data-start="2809" data-end="2860">High risk for students and first-time job seekers</p>
</li>
</ul>
<p data-start="2862" data-end="3006">By addressing these issues, GYSV Shield <strong data-start="2902" data-end="3005">reduces potential financial losses, builds awareness, and offers a structured verification approach</strong>.</p>
<hr data-start="3008" data-end="3011">
<h2 data-start="3013" data-end="3046"><strong data-start="3016" data-end="3044">3. Research and Analysis</strong></h2>
<h3 data-start="3048" data-end="3082"><strong data-start="3052" data-end="3080">3.1 Research Methodology</strong></h3>
<p data-start="3083" data-end="3207">Extensive research was conducted on <strong data-start="3119" data-end="3149">hundreds of fake job cases</strong> and <strong data-start="3154" data-end="3178">common scam patterns</strong>. The methodology included:</p>
<ol data-start="3209" data-end="3792">
<li data-start="3209" data-end="3394">
<p data-start="3212" data-end="3242"><strong data-start="3212" data-end="3240">Collection of Scam Data:</strong></p>
<ul data-start="3246" data-end="3394">
<li data-start="3246" data-end="3299">
<p data-start="3248" data-end="3299">Job advertisements from multiple online platforms</p>
</li>
<li data-start="3303" data-end="3334">
<p data-start="3305" data-end="3334">Real and fake offer letters</p>
</li>
<li data-start="3338" data-end="3394">
<p data-start="3340" data-end="3394">Recruitment messages shared on Telegram and WhatsApp</p>
</li>
</ul>
</li>
<li data-start="3396" data-end="3570">
<p data-start="3399" data-end="3431"><strong data-start="3399" data-end="3429">Analysis of Scam Patterns:</strong></p>
<ul data-start="3435" data-end="3570">
<li data-start="3435" data-end="3463">
<p data-start="3437" data-end="3463">Payment requests or fees</p>
</li>
<li data-start="3467" data-end="3496">
<p data-start="3469" data-end="3496">Improper company branding</p>
</li>
<li data-start="3500" data-end="3522">
<p data-start="3502" data-end="3522">Free email domains</p>
</li>
<li data-start="3526" data-end="3570">
<p data-start="3528" data-end="3570">Generic or inconsistent job descriptions</p>
</li>
</ul>
</li>
<li data-start="3572" data-end="3792">
<p data-start="3575" data-end="3611"><strong data-start="3575" data-end="3609">Company Verification Research:</strong></p>
<ul data-start="3615" data-end="3792">
<li data-start="3615" data-end="3669">
<p data-start="3617" data-end="3669">Cross-referencing with LinkedIn employee databases</p>
</li>
<li data-start="3673" data-end="3703">
<p data-start="3675" data-end="3703">Domain authenticity checks</p>
</li>
<li data-start="3707" data-end="3735">
<p data-start="3709" data-end="3735">HR identity verification</p>
</li>
<li data-start="3739" data-end="3792">
<p data-start="3741" data-end="3792">Online reviews from Glassdoor or company websites</p>
</li>
</ul>
</li>
</ol>
<h3 data-start="3794" data-end="3820"><strong data-start="3798" data-end="3818">3.2 Key Findings</strong></h3>
<ul data-start="3821" data-end="4069">
<li data-start="3821" data-end="3915">
<p data-start="3823" data-end="3915">Most scams follow predictable textual patterns, making <strong data-start="3878" data-end="3912">rule-based detection effective</strong>.</p>
</li>
<li data-start="3916" data-end="3999">
<p data-start="3918" data-end="3999">Free email domains (e.g., Gmail, Yahoo) are commonly used for fake recruitment.</p>
</li>
<li data-start="4000" data-end="4069">
<p data-start="4002" data-end="4069">Company verification through LinkedIn significantly reduces risk.</p>
</li>
</ul>
<hr data-start="4071" data-end="4074">
<h2 data-start="4076" data-end="4106"><strong data-start="4079" data-end="4104">4. Project Objectives</strong></h2>
<p data-start="4108" data-end="4153">The core objectives of GYSV Shield include:</p>
<ol data-start="4155" data-end="4695">
<li data-start="4155" data-end="4252">
<p data-start="4158" data-end="4252"><strong data-start="4158" data-end="4183">Instant Verification:</strong> Enable users to quickly verify job descriptions and offer letters.</p>
</li>
<li data-start="4253" data-end="4347">
<p data-start="4256" data-end="4347"><strong data-start="4256" data-end="4276">Risk Assessment:</strong> Provide a quantitative risk score based on detected scam indicators.</p>
</li>
<li data-start="4348" data-end="4436">
<p data-start="4351" data-end="4436"><strong data-start="4351" data-end="4379">User-Friendly Interface:</strong> Accessible web interface for students and job seekers.</p>
</li>
<li data-start="4437" data-end="4512">
<p data-start="4440" data-end="4512"><strong data-start="4440" data-end="4460">Privacy-Focused:</strong> Runs entirely in the browser; no backend storage.</p>
</li>
<li data-start="4513" data-end="4596">
<p data-start="4516" data-end="4596"><strong data-start="4516" data-end="4545">Research-Based Detection:</strong> Incorporates real-world patterns from scam data.</p>
</li>
<li data-start="4597" data-end="4695">
<p data-start="4600" data-end="4695"><strong data-start="4600" data-end="4638">LinkedIn Verification Integration:</strong> Offers candidate tools to verify company authenticity.</p>
</li>
</ol>
<hr data-start="4697" data-end="4700">
<h2 data-start="4702" data-end="4744"><strong data-start="4705" data-end="4742">5. System Design and Architecture</strong></h2>
<p data-start="4746" data-end="4848">GYSV Shield employs a <strong data-start="4768" data-end="4805">modular, client-side architecture</strong> ensuring speed, privacy, and simplicity.</p>
<h3 data-start="4850" data-end="4877"><strong data-start="4854" data-end="4875">5.1 System Layers</strong></h3>
<ol data-start="4879" data-end="5235">
<li data-start="4879" data-end="4960">
<p data-start="4882" data-end="4960"><strong data-start="4882" data-end="4898">Input Layer:</strong> Accepts text or PDF upload containing job or offer details.</p>
</li>
<li data-start="4961" data-end="5109">
<p data-start="4964" data-end="5029"><strong data-start="4964" data-end="4985">Processing Layer:</strong> Executes detection algorithms, including:</p>
<ul data-start="5033" data-end="5109">
<li data-start="5033" data-end="5053">
<p data-start="5035" data-end="5053">Keyword analysis</p>
</li>
<li data-start="5057" data-end="5080">
<p data-start="5059" data-end="5080">Pattern recognition</p>
</li>
<li data-start="5084" data-end="5109">
<p data-start="5086" data-end="5109">Scam behavior scoring</p>
</li>
</ul>
</li>
<li data-start="5110" data-end="5235">
<p data-start="5113" data-end="5142"><strong data-start="5113" data-end="5130">Output Layer:</strong> Displays:</p>
<ul data-start="5146" data-end="5235">
<li data-start="5146" data-end="5164">
<p data-start="5148" data-end="5164">Risk score (%)</p>
</li>
<li data-start="5168" data-end="5199">
<p data-start="5170" data-end="5199">Verdict (Low, Medium, High)</p>
</li>
<li data-start="5203" data-end="5235">
<p data-start="5205" data-end="5235">Suggestions for verification</p>
</li>
</ul>
</li>
</ol>
<h3 data-start="5237" data-end="5267"><strong data-start="5241" data-end="5265">5.2 Technology Stack</strong></h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Layer | Technology
-- | --
Frontend | HTML5, CSS3, JavaScript
UI Framework | Bootstrap
PDF Parsing | PDF.js
Hosting | GitHub Pages, HuggingFace Spaces
Version Control | Git & GitHub
Documentation | GitHub Wiki, Markdown

</div></div>
<h3 data-start="5533" data-end="5572"><strong data-start="5537" data-end="5570">5.3 Data Privacy and Security</strong></h3>
<p data-start="5573" data-end="5718">GYSV Shield does not store any user data. All operations run client-side. PDF contents are parsed in the browser and never sent over the network.</p>
<hr data-start="5720" data-end="5723">
<h2 data-start="5725" data-end="5759"><strong data-start="5728" data-end="5757">6. Implementation Details</strong></h2>
<h3 data-start="5761" data-end="5799"><strong data-start="5765" data-end="5797">6.1 Job Description Analyzer</strong></h3>
<ul data-start="5800" data-end="5970">
<li data-start="5800" data-end="5882">
<p data-start="5802" data-end="5882">Scans text for scam keywords (e.g., “registration fee”, “remote no interview”)</p>
</li>
<li data-start="5883" data-end="5925">
<p data-start="5885" data-end="5925">Checks for missing company information</p>
</li>
<li data-start="5926" data-end="5970">
<p data-start="5928" data-end="5970">Analyzes grammar and suspicious patterns</p>
</li>
</ul>
<h3 data-start="5972" data-end="6006"><strong data-start="5976" data-end="6004">6.2 Offer Letter Scanner</strong></h3>
<ul data-start="6007" data-end="6178">
<li data-start="6007" data-end="6046">
<p data-start="6009" data-end="6046">Extracts text from PDF using PDF.js</p>
</li>
<li data-start="6047" data-end="6125">
<p data-start="6049" data-end="6125">Checks for correct formatting, signatures, and company domain authenticity</p>
</li>
<li data-start="6126" data-end="6178">
<p data-start="6128" data-end="6178">Highlights suspicious lines and provides verdict</p>
</li>
</ul>
<h3 data-start="6180" data-end="6213"><strong data-start="6184" data-end="6211">6.3 Risk Scoring Engine</strong></h3>
<ul data-start="6214" data-end="6384">
<li data-start="6214" data-end="6269">
<p data-start="6216" data-end="6269">Assigns weighted points to detected scam indicators</p>
</li>
<li data-start="6270" data-end="6384">
<p data-start="6272" data-end="6308">Aggregates score to classify risk:</p>
<ul data-start="6311" data-end="6384">
<li data-start="6311" data-end="6331">
<p data-start="6313" data-end="6331">0–40% → Low risk</p>
</li>
<li data-start="6334" data-end="6358">
<p data-start="6336" data-end="6358">41–70% → Medium risk</p>
</li>
<li data-start="6361" data-end="6384">
<p data-start="6363" data-end="6384">71–100% → High risk</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="6386" data-end="6433"><strong data-start="6390" data-end="6431">6.4 LinkedIn Verification Integration</strong></h3>
<ul data-start="6434" data-end="6559">
<li data-start="6434" data-end="6497">
<p data-start="6436" data-end="6497">Allows one-click search for company name and HR on LinkedIn</p>
</li>
<li data-start="6498" data-end="6559">
<p data-start="6500" data-end="6559">Provides direct access to employee lists for verification</p>
</li>
</ul>
<hr data-start="6561" data-end="6564">
<h2 data-start="6566" data-end="6595"><strong data-start="6569" data-end="6593">7. Features Overview</strong></h2>
<h3 data-start="6597" data-end="6621"><strong data-start="6601" data-end="6619">Core Features:</strong></h3>
<ol data-start="6622" data-end="6814">
<li data-start="6622" data-end="6658">
<p data-start="6625" data-end="6658">Job Description Fraud Detection</p>
</li>
<li data-start="6659" data-end="6685">
<p data-start="6662" data-end="6685">Offer Letter Analyzer</p>
</li>
<li data-start="6686" data-end="6709">
<p data-start="6689" data-end="6709">PDF Upload Support</p>
</li>
<li data-start="6710" data-end="6735">
<p data-start="6713" data-end="6735">Instant Risk Scoring</p>
</li>
<li data-start="6736" data-end="6767">
<p data-start="6739" data-end="6767">LinkedIn Verification Tool</p>
</li>
<li data-start="6768" data-end="6814">
<p data-start="6771" data-end="6814">User-Friendly Mobile-Compatible Interface</p>
</li>
</ol>
<h3 data-start="6816" data-end="6846"><strong data-start="6820" data-end="6844">Additional Features:</strong></h3>
<ul data-start="6847" data-end="6958">
<li data-start="6847" data-end="6882">
<p data-start="6849" data-end="6882">Highlighting suspicious content</p>
</li>
<li data-start="6883" data-end="6923">
<p data-start="6885" data-end="6923">Clear recommendations and next steps</p>
</li>
<li data-start="6924" data-end="6958">
<p data-start="6926" data-end="6958">Lightweight and fast execution</p>
</li>
</ul>
<hr data-start="6960" data-end="6963">
<h2 data-start="6965" data-end="6999"><strong data-start="6968" data-end="6997">8. Testing and Validation</strong></h2>
<h3 data-start="7001" data-end="7025"><strong data-start="7005" data-end="7023">8.1 Test Cases</strong></h3>
<ul data-start="7026" data-end="7165">
<li data-start="7026" data-end="7083">
<p data-start="7028" data-end="7083">Real job descriptions (verified companies) → Low risk</p>
</li>
<li data-start="7084" data-end="7130">
<p data-start="7086" data-end="7130">Known fake internship messages → High risk</p>
</li>
<li data-start="7131" data-end="7165">
<p data-start="7133" data-end="7165">Ambiguous offers → Medium risk</p>
</li>
</ul>
<h3 data-start="7167" data-end="7188"><strong data-start="7171" data-end="7186">8.2 Results</strong></h3>
<ul data-start="7189" data-end="7369">
<li data-start="7189" data-end="7257">
<p data-start="7191" data-end="7257">High accuracy in detecting scam keywords and suspicious patterns</p>
</li>
<li data-start="7258" data-end="7300">
<p data-start="7260" data-end="7300">Fast response (&lt;1 second per analysis)</p>
</li>
<li data-start="7301" data-end="7369">
<p data-start="7303" data-end="7369">Positive user feedback from beta testers (students and freshers)</p>
</li>
</ul>
<hr data-start="7371" data-end="7374">
<h2 data-start="7376" data-end="7397"><strong data-start="7379" data-end="7395">9. Use Cases</strong></h2>
<ol data-start="7399" data-end="7684">
<li data-start="7399" data-end="7444">
<p data-start="7402" data-end="7444"><strong data-start="7402" data-end="7442">Students verifying internship offers</strong></p>
</li>
<li data-start="7445" data-end="7502">
<p data-start="7448" data-end="7502"><strong data-start="7448" data-end="7500">Freshers validating job offers before submission</strong></p>
</li>
<li data-start="7503" data-end="7567">
<p data-start="7506" data-end="7567"><strong data-start="7506" data-end="7565">Placement officers screening student recruitment offers</strong></p>
</li>
<li data-start="7568" data-end="7617">
<p data-start="7571" data-end="7617"><strong data-start="7571" data-end="7615">HR trainees learning about scam patterns</strong></p>
</li>
<li data-start="7618" data-end="7684">
<p data-start="7621" data-end="7684"><strong data-start="7621" data-end="7682">Job seekers globally checking legitimacy of remote offers</strong></p>
</li>
</ol>
<hr data-start="7686" data-end="7689">
<h2 data-start="7691" data-end="7715"><strong data-start="7694" data-end="7713">10. Limitations</strong></h2>
<ul data-start="7717" data-end="7968">
<li data-start="7717" data-end="7812">
<p data-start="7719" data-end="7812">Only detects textual patterns; cannot detect highly sophisticated AI-generated scam letters</p>
</li>
<li data-start="7813" data-end="7910">
<p data-start="7815" data-end="7910">Limited to client-side analysis; cannot verify server-side or email domain authenticity fully</p>
</li>
<li data-start="7911" data-end="7968">
<p data-start="7913" data-end="7968">PDF text extraction depends on correct PDF formatting</p>
</li>
</ul>
<hr data-start="7970" data-end="7973">
<h2 data-start="7975" data-end="7998"><strong data-start="7978" data-end="7996">11. Conclusion</strong></h2>
<p data-start="8000" data-end="8384">GYSV Shield is a research-driven, practical tool that empowers job seekers to avoid recruitment fraud. By combining <strong data-start="8116" data-end="8144">real-world scam research</strong>, <strong data-start="8146" data-end="8170">rule-based detection</strong>, and <strong data-start="8176" data-end="8199">client-side privacy</strong>, the system offers <strong data-start="8219" data-end="8243">instant verification</strong> and actionable insights. The project bridges the gap between awareness and protection for students, freshers, and professional candidates.</p>
<hr data-start="8386" data-end="8389">
<h2 data-start="8391" data-end="8418"><strong data-start="8394" data-end="8416">12. Future Roadmap</strong></h2>
<ol data-start="8420" data-end="8773">
<li data-start="8420" data-end="8487">
<p data-start="8423" data-end="8487">AI/NLP-powered text classification for advanced scam detection</p>
</li>
<li data-start="8488" data-end="8540">
<p data-start="8491" data-end="8540">Browser extension for automatic portal scanning</p>
</li>
<li data-start="8541" data-end="8597">
<p data-start="8544" data-end="8597">Logo authenticity detection using image recognition</p>
</li>
<li data-start="8598" data-end="8634">
<p data-start="8601" data-end="8634">Email domain spoofing detection</p>
</li>
<li data-start="8635" data-end="8666">
<p data-start="8638" data-end="8666">Mobile application support</p>
</li>
<li data-start="8667" data-end="8722">
<p data-start="8670" data-end="8722">Integration with crowdsourced global scam database</p>
</li>
<li data-start="8723" data-end="8773">
<p data-start="8726" data-end="8773">Signature verification using machine learning</p></li></ol><!--EndFragment-->
</body>
</html>