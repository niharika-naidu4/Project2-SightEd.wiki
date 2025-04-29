<html>
<body>
<!--StartFragment--><h1 data-start="181" data-end="190" class="">Sighted</h1>
<h2 data-start="192" data-end="211" class="">👥 Group Members</h2>
<ul data-start="212" data-end="314">
<li data-start="212" data-end="237" class="">
<p data-start="214" data-end="237" class="">Niharika Naidu Immadi</p>
</li>
<li data-start="238" data-end="276" class="">
<p data-start="240" data-end="276" class="">Venkata Sai Krishna Aditya Vatturi</p>
</li>
<li data-start="277" data-end="298" class="">
<p data-start="279" data-end="298" class="">Nandini Vemuganti</p>
</li>
<li data-start="299" data-end="314" class="">
<p data-start="301" data-end="314" class="">Akhil Aitha</p>
</li>
</ul>
<h2 data-start="316" data-end="332" class="">📌 Overview</h2>
<p data-start="333" data-end="808" class=""><strong data-start="333" data-end="344">Sighted</strong> is an intelligent photo analysis web application developed as part of the <strong data-start="419" data-end="434">Web Systems</strong> course. It allows users to sign in using Google, upload images from their Google Photos, and receive detailed descriptions of those images powered by <strong data-start="585" data-end="606">Google Vision API</strong> and <strong data-start="611" data-end="625">Gemini API</strong>. The system also generates an interactive quiz based on the recognized image, displays the user's score, and stores both the image and its metadata in the user's personal collection.</p>
<hr data-start="810" data-end="813" class="">
<h2 data-start="815" data-end="833" class="">🔑 Key Features</h2>
<h3 data-start="835" data-end="872" class="">📤 Image Upload and Recognition</h3>
<ul data-start="873" data-end="1202">
<li data-start="873" data-end="975" class="">
<p data-start="875" data-end="975" class="">After logging in with a Google account, users can access and upload photos from their Google Photos.</p>
</li>
<li data-start="976" data-end="1082" class="">
<p data-start="978" data-end="1082" class="">The image is processed using the <strong data-start="1011" data-end="1032">Google Vision API</strong> to detect objects, landmarks, and other elements.</p>
</li>
<li data-start="1083" data-end="1202" class="">
<p data-start="1085" data-end="1202" class="">Recognized labels and entities are passed to the <strong data-start="1134" data-end="1148">Gemini API</strong> to generate meaningful natural-language descriptions.</p>
</li>
</ul>
<h3 data-start="1204" data-end="1237" class="">📝 AI-Generated Description</h3>
<ul data-start="1238" data-end="1470">
<li data-start="1238" data-end="1335" class="">
<p data-start="1240" data-end="1335" class="">Sighted uses <strong data-start="1253" data-end="1267">Gemini API</strong> to produce detailed descriptions based on the content of the image.</p>
</li>
<li data-start="1336" data-end="1470" class="">
<p data-start="1338" data-end="1470" class="">For example: Uploading a photo of the <em data-start="1376" data-end="1387">Taj Mahal</em> results in a summary describing its architecture, history, and cultural relevance.</p>
</li>
</ul>
<h3 data-start="1472" data-end="1499" class="">❓ Auto-Generated Quiz</h3>
<ul data-start="1500" data-end="1683">
<li data-start="1500" data-end="1589" class="">
<p data-start="1502" data-end="1589" class="">The app generates short quizzes based on the identified image using the <strong data-start="1574" data-end="1588">Gemini API</strong>.</p>
</li>
<li data-start="1590" data-end="1683" class="">
<p data-start="1592" data-end="1612" class="">Example questions:</p>
<ul data-start="1615" data-end="1683">
<li data-start="1615" data-end="1652" class="">
<p data-start="1617" data-end="1652" class="">“Where is the Taj Mahal located?”</p>
</li>
<li data-start="1655" data-end="1683" class="">
<p data-start="1657" data-end="1683" class="">“Who built the Taj Mahal?”</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1685" data-end="1722" class="">🗃️ Save to Personal Collection</h3>
<ul data-start="1723" data-end="1893">
<li data-start="1723" data-end="1835" class="">
<p data-start="1725" data-end="1835" class="">Each user’s photo, description, and quiz score are stored in a personal collection using <strong data-start="1814" data-end="1834">Google Firestore</strong>.</p>
</li>
<li data-start="1836" data-end="1893" class="">
<p data-start="1838" data-end="1893" class="">The user can view previously saved entries at any time.</p>
</li>
</ul>
<hr data-start="1895" data-end="1898" class="">
<h2 data-start="1900" data-end="1922" class="">🧰 Technology Stack</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Component | Tool/Service
-- | --
Frontend | React.js
Backend | Firebase (Authentication + Firestore)
Cloud Platform | Google App Engine (GAE)
APIs | Google Vision API, Gemini API

</div></div>
<hr data-start="2279" data-end="2282" class="">
<h2 data-start="2284" data-end="2302" class="">🔁 Example Flow</h2>
<ol data-start="2304" data-end="2544">
<li data-start="2304" data-end="2336" class="">
<p data-start="2307" data-end="2336" class=""><strong data-start="2307" data-end="2336">User signs in with Google</strong></p>
</li>
<li data-start="2337" data-end="2376" class="">
<p data-start="2340" data-end="2376" class=""><strong data-start="2340" data-end="2376">Selects image from Google Photos</strong></p>
</li>
<li data-start="2377" data-end="2419" class="">
<p data-start="2380" data-end="2419" class=""><strong data-start="2380" data-end="2419">Image analyzed by Google Vision API</strong></p>
</li>
<li data-start="2420" data-end="2469" class="">
<p data-start="2423" data-end="2469" class=""><strong data-start="2423" data-end="2469">Description + quiz generated by Gemini API</strong></p>
</li>
<li data-start="2470" data-end="2509" class="">
<p data-start="2473" data-end="2509" class=""><strong data-start="2473" data-end="2509">Quiz attempted → Score displayed</strong></p>
</li>
<li data-start="2510" data-end="2544" class="">
<p data-start="2513" data-end="2544" class=""><strong data-start="2513" data-end="2544">All data saved to Firestore</strong></p>
</li>
</ol>
<hr data-start="2546" data-end="2549" class="">
<h2 data-start="2551" data-end="2580" class="">📊 Deployment &amp; Monitoring</h2>
<ul data-start="2582" data-end="2685">
<li data-start="2582" data-end="2625" class="">
<p data-start="2584" data-end="2625" class="">Deployed on <strong data-start="2596" data-end="2623">Google App Engine (GAE)</strong></p>
</li>
<li data-start="2626" data-end="2685" class="">
<p data-start="2628" data-end="2685" class="">Usage statistics and logs available via <strong data-start="2668" data-end="2685">GAE Dashboard</strong></p>
</li>
</ul>
<hr data-start="2687" data-end="2690" class="">
<h2 data-start="2692" data-end="2731" class="">🔐 Database Usage (Google Firestore)</h2>
<ul data-start="2733" data-end="2921">
<li data-start="2733" data-end="2835" class="">
<p data-start="2735" data-end="2742" class="">Stores:</p>
<ul data-start="2745" data-end="2835">
<li data-start="2745" data-end="2770" class="">
<p data-start="2747" data-end="2770" class="">Uploaded image metadata</p>
</li>
<li data-start="2773" data-end="2800" class="">
<p data-start="2775" data-end="2800" class="">AI-generated descriptions</p>
</li>
<li data-start="2803" data-end="2835" class="">
<p data-start="2805" data-end="2835" class="">Quiz questions and user scores</p>
</li>
</ul>
</li>
<li data-start="2836" data-end="2921" class="">
<p data-start="2838" data-end="2921" class="">Data is written after each upload/quiz attempt and displayed on the Collection page</p>
</li>
</ul>
<hr data-start="2923" data-end="2926" class="">
<h2 data-start="2928" data-end="2958" class="">🚧 Challenges &amp; Future Work</h2>
<h3 data-start="2960" data-end="2982" class="">❌ What Didn’t Work</h3>
<ul data-start="2983" data-end="3114">
<li data-start="2983" data-end="3040" class="">
<p data-start="2985" data-end="3040" class="">Some latency issues during API response under high load</p>
</li>
<li data-start="3041" data-end="3114" class="">
<p data-start="3043" data-end="3114" class="">Initial bugs in integrating Google Photos API and setting access scopes</p>
</li>
</ul>
<h3 data-start="3116" data-end="3142" class="">✅ Improvements Planned</h3>
<ul data-start="3143" data-end="3314">
<li data-start="3143" data-end="3191" class="">
<p data-start="3145" data-end="3191" class="">Add support for speech-based photo description</p>
</li>
<li data-start="3192" data-end="3245" class="">
<p data-start="3194" data-end="3245" class="">Enable image categorization and tag-based filtering</p>
</li>
<li data-start="3246" data-end="3314" class="">
<p data-start="3248" data-end="3314" class="">Expand quiz format with multiple question types (MCQs, true/false)</p>
</li>
</ul>
<h3 data-start="3316" data-end="3338" class="">💡 What We Learned</h3>
<ul data-start="3339" data-end="3569">
<li data-start="3339" data-end="3397" class="">
<p data-start="3341" data-end="3397" class="">Integrating Vision + Gemini APIs into a full-stack app</p>
</li>
<li data-start="3398" data-end="3455" class="">
<p data-start="3400" data-end="3455" class="">Deploying and managing services via Google Cloud PaaS</p>
</li>
<li data-start="3456" data-end="3513" class="">
<p data-start="3458" data-end="3513" class="">Structuring Firestore for dynamic, user-specific data</p>
</li>
<li data-start="3514" data-end="3569" class="">
<p data-start="3516" data-end="3569" class="">Building real-time, quiz-driven interfaces with React</p></li></ul><!--EndFragment-->
</body>
</html>