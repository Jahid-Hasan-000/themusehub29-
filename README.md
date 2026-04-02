<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Muse Hub 29th (Section-1)</title>
    <style>
        :root {
            --primary: #1a1a2e;
            --accent: #e94560;
            --gold: #ffd700;
            --glass: rgba(255, 255, 255, 0.1);
            --text: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, sans-serif;
            margin: 0;
            background: var(--primary);
            color: var(--text);
            display: flex;
        }

        /* Sidebar */
        nav {
            width: 280px;
            height: 100vh;
            background: #16213e;
            position: fixed;
            overflow-y: auto;
            border-right: 2px solid var(--accent);
            padding: 20px;
        }

        nav h2 { color: var(--gold); font-size: 1.2rem; text-align: center; border-bottom: 2px solid var(--accent); padding-bottom: 10px; }

        .nav-link {
            display: block;
            padding: 12px;
            color: #ccc;
            text-decoration: none;
            border-radius: 8px;
            margin-bottom: 5px;
            font-size: 0.9rem;
            transition: 0.3s;
            cursor: pointer;
        }

        .nav-link:hover, .active-nav { background: var(--accent); color: white; }

        /* Main Content */
        main { margin-left: 320px; padding: 40px; width: 100%; }

        .page { display: none; }
        .page.active { display: block; animation: fadeIn 0.5s; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* UI Cards */
        .card {
            background: #0f3460;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        /* Teacher Boxes (Extra Large & Colorful) */
        .teacher-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        
        .t-box { padding: 20px; border-radius: 12px; border: none; min-height: 100px; }
        .box-name { background: #4ecca3; color: #000; }
        .box-phone { background: #45b7d1; color: #000; }
        .box-mail { background: #ff8066; color: #000; }
        .box-desc { background: #a29bfe; color: #000; grid-column: span 2; }

        .t-box h4 { margin: 0 0 10px 0; font-size: 1.2rem; text-transform: uppercase; }
        .t-box input, .t-box textarea {
            width: 95%; border: none; background: rgba(255,255,255,0.3); 
            padding: 10px; font-size: 1.1rem; border-radius: 5px; color: #000;
        }

        /* File Upload Areas */
        .upload-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
        .upload-item { 
            background: var(--glass); padding: 15px; border: 2px dashed var(--gold); 
            text-align: center; border-radius: 10px; 
        }

        .btn {
            background: var(--accent); color: white; border: none; 
            padding: 10px 20px; border-radius: 5px; cursor: pointer; font-weight: bold;
        }

        /* Home Feed Update */
        #update-feed { background: #1a1a2e; padding: 15px; border-radius: 10px; }
        .feed-note { border-left: 4px solid var(--gold); padding: 10px; margin: 10px 0; background: #16213e; }
    </style>
</head>
<body>

<nav>
    <h2>The Muse Hub 29th</h2>
    <div class="nav-link" onclick="showPage('home')">🏠 হোম ড্যাশবোর্ড</div>
    <div class="nav-link" onclick="showPage('routine')">📅 ক্লাস রুটিন</div>
    <div class="nav-link" onclick="showPage('bus')">🚌 বাস আপডেট</div>
    <div class="nav-link" onclick="showPage('gallery')">🖼️ স্মৃতি গ্যালারি</div>
    <div class="nav-link" onclick="showPage('notice')">📢 নোটিশ বোর্ড</div>
    <hr>
    <div id="course-menu"></div>
</nav>

<main>
    <div id="home" class="page active">
        <h1>সেন্ট্রাল ফিড</h1>
        <div class="card">
            <h3>সাম্প্রতিক আপডেটসমূহ (Auto-Feed)</h3>
            <div id="update-feed">আপডেট করার জন্য যেকোনো কোর্স পেজে ফাইল আপলোড করুন।</div>
        </div>
    </div>

    <div id="routine" class="page">
        <h1>ক্লাস রুটিন এডিট</h1>
        <div class="card">
            <textarea id="routine-data" rows="15" style="width: 100%; font-size: 1.2rem;">শনি: ... রবি: ...</textarea>
            <br><button class="btn" onclick="pushUpdate('ক্লাস রুটিন আপডেট করা হয়েছে')">রুটিন সেভ করুন</button>
        </div>
    </div>

    <div id="bus" class="page">
        <h1>বাস শিডিউল</h1>
        <div class="card">
            <textarea id="bus-data" rows="10" style="width: 100%; background: #000; color: #0f0; padding: 15px;">সকাল ৭:৩০ - ক্যাম্পাস টু টাউন...</textarea>
            <br><button class="btn" onclick="pushUpdate('বাসের সময়সূচী পরিবর্তন হয়েছে')">শিডিউল সেভ করুন</button>
        </div>
    </div>

    <div id="gallery" class="page">
        <h1>স্মৃতি গ্যালারি</h1>
        <div class="card">
            <input type="file" accept="image/*,video/*" multiple id="gal-input">
            <button class="btn" onclick="pushUpdate('গ্যালারিতে নতুন ছবি যোগ করা হয়েছে')">আপলোড</button>
        </div>
    </div>

    <div id="course-viewer" class="page">
        <h1 id="c-title" style="color: var(--gold);">Course Title</h1>
        
        <div class="card">
            <h3>👨‍🏫 টিচার ডিটেইলস</h3>
            <div class="teacher-grid">
                <div class="t-box box-name"><h4>নাম</h4><input type="text" placeholder="শিক্ষকের নাম"></div>
                <div class="t-box box-phone"><h4>ফোন</h4><input type="text" placeholder="মোবাইল নম্বর"></div>
                <div class="t-box box-mail"><h4>ইমেইল</h4><input type="email" placeholder="ইমেইল এড্রেস"></div>
                <div class="t-box box-desc"><h4>ডেসক্রিপশন</h4><textarea rows="4" placeholder="শিক্ষক সম্পর্কে বিস্তারিত..."></textarea></div>
            </div>
            <p>শিক্ষকের ছবি: <input type="file" accept="image/*"></p>
        </div>

        <div class="card">
            <h3>📂 কোর্স মেটেরিয়াল ও ফাইলস</h3>
            <div class="upload-grid">
                <div class="upload-item"><h4>পিডিএফ/নোটস</h4><input type="file" multiple><br><button class="btn" onclick="fileNote('Notes')">Save</button></div>
                <div class="upload-item"><h4>ক্লাস টেস্ট</h4><input type="file"><br><button class="btn" onclick="fileNote('Class Test')">Save</button></div>
                <div class="upload-item"><h4>প্রেজেন্টেশন</h4><input type="file"><br><button class="btn" onclick="fileNote('Presentation')">Save</button></div>
                <div class="upload-item"><h4>কুইজ ও প্রশ্ন</h4><input type="file"><br><button class="btn" onclick="fileNote('Quiz')">Save</button></div>
            </div>
        </div>
    </div>
</main>

<script>
    const courses = [
        "ENG 113 – Remedial Grammar", "ENG 115 – Spoken English & Basic Presentation Skills",
        "ENG 122 – Writing Essays and Letters", "ENG 123 – Introduction to Linguistics",
        "ENG 124 – Introduction to Poetry", "ENG 214 – Introduction to Prose",
        "BNG 111 – Bangla Language & Literature", "ENG 112 – Basic Computer Skills",
        "BAN 121 – History of Emergence of Bangladesh", "ENG 121 – Environmental Science",
        "ENG 211 – Introduction to Sociology and Anthropology", "ENG 322 – Language and Media",
        "ENG 212 – Phonetics & Phonology", "ENG 215 – Romantic Poetry",
        "ENG 221 – English for Professional Purposes", "ENG 223 – Introduction to Sociolinguistics",
        "ENG 224 – Old and Middle English Literature", "ENG 311 – Introduction to ELT",
        "ENG 312 – The English Novel from Austen to Hardy", "ENG 313 – Victorian Prose and Poetry",
        "ENG 314 – Renaissance Poetry and Prose", "ENG 315 – 17th Century Literature",
        "ENG 321 – Basic Philosophical Concepts", "ENG 323 – Restoration and 18th Century Literature",
        "ENG 324 – Elizabethan and Jacobean Drama", "ENG 325 – Literary Criticism",
        "ENG 411 – Teaching Language through Literature", "ENG 412 – 20th Century Literature",
        "ENG 413 – South Asian Literature in English", "ENG 414 – Western Classics in Translation",
        "ENG 415 – American Literature", "ENG 416 – Asian Classics in Translation",
        "ENG 421 – Discourse Analysis", "ENG 422 – 20th Century Literature (Poetry & Drama)",
        "ENG 423 – African and Caribbean Literature", "ENG 424 – Translation Studies",
        "ENG 425 – Research Methodology", "Viva 121 – Viva Voce I", "Viva 221 – Viva Voce II",
        "Viva 321 – Viva Voce III", "Viva 421 – Viva Voce IV"
    ];

    const menu = document.getElementById('course-menu');
    courses.forEach(c => {
        let div = document.createElement('div');
        div.className = 'nav-link';
        div.innerText = c;
        div.onclick = () => openCourse(c);
        menu.appendChild(div);
    });

    function showPage(id) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        document.getElementById(id).classList.add('active');
    }

    function openCourse(title) {
        document.getElementById('c-title').innerText = title;
        showPage('course-viewer');
    }

    function pushUpdate(msg) {
        const feed = document.getElementById('update-feed');
        const time = new Date().toLocaleTimeString();
        feed.innerHTML = `<div class="feed-note"><b>[${time}]</b> ${msg}</div>` + feed.innerHTML;
        alert("সফলভাবে সেভ হয়েছে এবং হোমপেজে আপডেট করা হয়েছে!");
    }

    function fileNote(type) {
        const title = document.getElementById('c-title').innerText;
        pushUpdate(`${title} কোর্সে নতুন ${type} ফাইল আপলোড করা হয়েছে।`);
    }
</script>

</body>
</html>