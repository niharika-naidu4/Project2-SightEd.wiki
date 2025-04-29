<html>
<body>
<!--StartFragment--><h1 data-start="173" data-end="182" class="">Sighted</h1>
<h2 data-start="184" data-end="200" class="">Group Members</h2>
<ul data-start="201" data-end="303">
<li data-start="201" data-end="226" class="">
<p data-start="203" data-end="226" class="">Niharika Naidu Immadi</p>
</li>
<li data-start="227" data-end="265" class="">
<p data-start="229" data-end="265" class="">Venkata Sai Krishna Aditya Vatturi</p>
</li>
<li data-start="266" data-end="287" class="">
<p data-start="268" data-end="287" class="">Nandini Vemuganti</p>
</li>
<li data-start="288" data-end="303" class="">
<p data-start="290" data-end="303" class="">Akhil Aitha</p>
</li>
</ul>
<hr data-start="305" data-end="308" class="">
<h2 data-start="310" data-end="321" class="">Overview</h2>
<p data-start="322" data-end="769" class=""><strong data-start="322" data-end="333">Sighted</strong> is an intelligent photo analysis web application developed for the <strong data-start="401" data-end="416">Web Systems</strong> course. It allows users to sign in using Google, upload images from their Google Photos, and receive AI-generated descriptions and quizzes. The system leverages <strong data-start="578" data-end="599">Google Vision API</strong> for image recognition and <strong data-start="626" data-end="640">Gemini API</strong> for natural language descriptions and quiz generation. All results are saved to the user’s personal collection in <strong data-start="755" data-end="768">Firestore</strong>.</p>
<hr data-start="771" data-end="774" class="">
<h2 data-start="776" data-end="791" class="">Key Features</h2>
<h3 data-start="793" data-end="825" class="">Image Upload and Recognition</h3>
<ul data-start="826" data-end="1070">
<li data-start="826" data-end="896" class="">
<p data-start="828" data-end="896" class="">Users sign in via Google and upload images from their Google Photos.</p>
</li>
<li data-start="897" data-end="988" class="">
<p data-start="899" data-end="988" class="">Images are analyzed using <strong data-start="925" data-end="946">Google Vision API</strong> to detect landmarks, objects, and labels.</p>
</li>
<li data-start="989" data-end="1070" class="">
<p data-start="991" data-end="1070" class="">Recognized labels are sent to <strong data-start="1021" data-end="1035">Gemini API</strong> to generate detailed descriptions.</p>
</li>
</ul>
<h3 data-start="1072" data-end="1100" class="">AI-Generated Description</h3>
<ul data-start="1101" data-end="1271">
<li data-start="1101" data-end="1164" class="">
<p data-start="1103" data-end="1164" class="">Descriptions are generated contextually using <strong data-start="1149" data-end="1163">Gemini API</strong>.</p>
</li>
<li data-start="1165" data-end="1271" class="">
<p data-start="1167" data-end="1271" class="">Example: An image of <em data-start="1188" data-end="1199">Taj Mahal</em> returns a description highlighting its history and cultural importance.</p>
</li>
</ul>
<h3 data-start="1273" data-end="1296" class="">Auto-Generated Quiz</h3>
<ul data-start="1297" data-end="1464">
<li data-start="1297" data-end="1374" class="">
<p data-start="1299" data-end="1374" class="">The app creates quizzes using <strong data-start="1329" data-end="1343">Gemini API</strong> based on the identified image.</p>
</li>
<li data-start="1375" data-end="1464" class="">
<p data-start="1377" data-end="1395" class="">Example Questions:</p>
<ul data-start="1398" data-end="1464">
<li data-start="1398" data-end="1433" class="">
<p data-start="1400" data-end="1433" class="">“Where is the Taj Mahal located?”</p>
</li>
<li data-start="1436" data-end="1464" class="">
<p data-start="1438" data-end="1464" class="">“Who built the Taj Mahal?”</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1466" data-end="1497" class="">Save to Personal Collection</h3>
<ul data-start="1498" data-end="1630">
<li data-start="1498" data-end="1578" class="">
<p data-start="1500" data-end="1578" class="">User images, descriptions, and quiz scores are stored in <strong data-start="1557" data-end="1577">Google Firestore</strong>.</p>
</li>
<li data-start="1579" data-end="1630" class="">
<p data-start="1581" data-end="1630" class="">Saved entries can be viewed and accessed anytime.</p>
</li>
</ul>
<hr data-start="1632" data-end="1635" class="">
<h2 data-start="1637" data-end="1656" class="">Technology Stack</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Component | Tool/Service
-- | --
Frontend | React.js
Backend | Firebase (Authentication + Firestore)
Cloud Platform | Google App Engine (GAE)
APIs Used | Google Vision API, Gemini API

</div></div>
<hr data-start="2021" data-end="2024" class="">
<h2 data-start="2026" data-end="2041" class="">Example Flow</h2>
<ol data-start="2043" data-end="2284">
<li data-start="2043" data-end="2073" class="">
<p data-start="2046" data-end="2073" class="">User signs in with Google</p>
</li>
<li data-start="2074" data-end="2114" class="">
<p data-start="2077" data-end="2114" class="">Selects an image from Google Photos</p>
</li>
<li data-start="2115" data-end="2161" class="">
<p data-start="2118" data-end="2161" class="">Image is analyzed using Google Vision API</p>
</li>
<li data-start="2162" data-end="2208" class="">
<p data-start="2165" data-end="2208" class="">Gemini API generates description and quiz</p>
</li>
<li data-start="2209" data-end="2249" class="">
<p data-start="2212" data-end="2249" class="">User attempts quiz → Score is shown</p>
</li>
<li data-start="2250" data-end="2284" class="">
<p data-start="2253" data-end="2284" class="">All data is stored in Firestore</p>
</li>
</ol>
<hr data-start="2286" data-end="2289" class="">
<h2 data-start="2291" data-end="2317" class="">Deployment &amp; Monitoring</h2>
<ul data-start="2319" data-end="2431">
<li data-start="2319" data-end="2365" class="">
<p data-start="2321" data-end="2365" class="">Deployed using <strong data-start="2336" data-end="2363">Google App Engine (GAE)</strong></p>
</li>
<li data-start="2366" data-end="2431" class="">
<p data-start="2368" data-end="2431" class="">App usage and performance tracked through the <strong data-start="2414" data-end="2431">GAE Dashboard</strong></p>
</li>
</ul>
<hr data-start="2433" data-end="2436" class="">
<h2 data-start="2438" data-end="2474" class="">Database Usage (Google Firestore)</h2>
<p data-start="2476" data-end="2501" class=""><strong data-start="2476" data-end="2501">Data stored includes:</strong></p>
<ul data-start="2502" data-end="2591">
<li data-start="2502" data-end="2529" class="">
<p data-start="2504" data-end="2529" class="">Uploaded image metadata</p>
</li>
<li data-start="2530" data-end="2556" class="">
<p data-start="2532" data-end="2556" class="">Generated descriptions</p>
</li>
<li data-start="2557" data-end="2591" class="">
<p data-start="2559" data-end="2591" class="">Quiz questions and user scores</p>
</li>
</ul>
<p data-start="2593" data-end="2677" class="">Firestore is updated in real-time when a new image is uploaded or quiz is completed.</p>
<hr data-start="2679" data-end="2682" class="">
<h2 data-start="2684" data-end="2711" class="">Challenges &amp; Future Work</h2>
<h3 data-start="2713" data-end="2733" class="">What Didn’t Work</h3>
<ul data-start="2734" data-end="2860">
<li data-start="2734" data-end="2801" class="">
<p data-start="2736" data-end="2801" class="">Occasional delays in Vision/Gemini API responses during high load</p>
</li>
<li data-start="2802" data-end="2860" class="">
<p data-start="2804" data-end="2860" class="">Initial integration issues with Google Photos API scopes</p>
</li>
</ul>
<h3 data-start="2862" data-end="2885" class="">Future Enhancements</h3>
<ul data-start="2886" data-end="3011">
<li data-start="2886" data-end="2923" class="">
<p data-start="2888" data-end="2923" class="">Add voice input for querying images</p>
</li>
<li data-start="2924" data-end="2968" class="">
<p data-start="2926" data-end="2968" class="">Support image category filtering by labels</p>
</li>
<li data-start="2969" data-end="3011" class="">
<p data-start="2971" data-end="3011" class="">Introduce MCQs and True/False quiz types</p>
</li>
</ul>
<h3 data-start="3013" data-end="3032" class="">What We Learned</h3>
<ul data-start="3033" data-end="3240">
<li data-start="3033" data-end="3094" class="">
<p data-start="3035" data-end="3094" class="">Integrating multiple Google APIs into a full-stack system</p>
</li>
<li data-start="3095" data-end="3142" class="">
<p data-start="3097" data-end="3142" class="">Real-time user data handling with Firestore</p>
</li>
<li data-start="3143" data-end="3191" class="">
<p data-start="3145" data-end="3191" class="">Deployment and monitoring using Google Cloud</p>
</li>
<li data-start="3192" data-end="3240" class="">
<p data-start="3194" data-end="3240" class="">Collaborative development using Git and GitHub</p></li></ul><!--EndFragment-->
</body>
</html>