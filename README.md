DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Portal of the Coders of New Generation!</title>
    <style>
        * { margin:0; padding:0; box-sizing:border-box; font-family: 'Courier New', monospace; }
        body { color:#0afb45; background-color:#0a0e14; overflow:hidden; height:100vh; transition:opacity 0.5s ease; }
        #binary-canvas { position:fixed; top:0; left:0; width:100%; height:100%; z-index:-1; filter: blur(2px); }
        .container { width:100%; height:100vh; display:flex; justify-content:center; align-items:center; position:relative; overflow:hidden; }
        .page { width:100%; height:100%; position:absolute; top:0; left:0; opacity:0; pointer-events:none; transition:opacity 0.8s ease; display:flex; flex-direction:column; justify-content:center; align-items:center; padding:20px; }
        .page.active { opacity:1; pointer-events:all; }
        .logo { font-size:2.2rem; margin-bottom:1rem; text-align:center; font-weight:bold; text-shadow:0 0 10px rgba(10,251,69,0.5); animation:glow 2s infinite alternate; }
        @keyframes glow { from{ text-shadow:0 0 10px rgba(10,251,69,0.5);} to{ text-shadow:0 0 20px rgba(10,251,69,0.8),0 0 30px rgba(10,251,69,0.6);} }
        .auth-form { background-color: rgba(16,22,30,0.85); padding:1.5rem; border-radius:10px; box-shadow:0 0 20px rgba(10,251,69,0.25); width:100%; max-width:420px; backdrop-filter: blur(5px); }
        .form-group { margin-bottom:1rem; }
        label { display:block; margin-bottom:0.4rem; font-weight:bold; }
        input { width:100%; padding:0.8rem; border:1px solid rgba(10,251,69,0.3); background-color:rgba(10,14,20,0.7); color:#0afb45; border-radius:5px; outline:none; }
        input:focus { border-color:#0afb45; box-shadow:0 0 10px rgba(10,251,69,0.25); }
        .btn { padding:0.8rem 1.2rem; background:transparent; color:#0afb45; border:2px solid #0afb45; border-radius:6px; cursor:pointer; font-weight:bold; width:100%; }
        .btn:hover { background:#0afb45; color:#0a0e14; }
        .switch-form { text-align:center; margin-top:0.6rem; font-size:0.9rem; }
        .switch-form a { color:#0afb45; cursor:pointer; }

        .dashboard { width:100%; max-width:1100px; display:flex; flex-direction:column; align-items:center; }
        .welcome-message { text-align:center; margin-bottom:1rem; }
        .language-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(180px,1fr)); gap:1rem; width:100%; }
        .language-card { background-color: rgba(16,22,30,0.85); padding:1rem; border-radius:10px; cursor:pointer; transition:all 0.25s; text-align:center; box-shadow:0 0 15px rgba(10,251,69,0.12); }
        .language-card:hover { transform:translateY(-6px); box-shadow:0 0 22px rgba(10,251,69,0.28); }
        .language-card h3 { margin-bottom:0.4rem; }

        .file-viewer { position:fixed; top:0; left:0; width:100%; height:100%; display:flex; justify-content:center; align-items:center; pointer-events:none; opacity:0; transition:opacity 0.4s; z-index:120; }
        .file-viewer.active { pointer-events:all; opacity:1; }
        .file-content { width:90%; max-width:900px; max-height:85vh; background:rgba(8,12,16,0.98); border-radius:10px; padding:1rem; box-shadow:0 10px 40px rgba(0,0,0,0.7); transform:translateY(20px); transition:transform 0.35s; overflow:auto; }
        .file-viewer.active .file-content { transform:translateY(0); }
        .file-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:0.6rem; }
        .file-header h3 { font-size:1.1rem; }
        .file-actions button { margin-left:0.5rem; }
        textarea.file-text { width:100%; height:60vh; background:transparent; color:#0afb45; border:1px solid rgba(10,251,69,0.15); padding:0.8rem; border-radius:6px; resize:vertical; }

        .logout-btn { position:fixed; top:18px; right:18px; padding:0.5rem 0.8rem; background:transparent; color:#0afb45; border:1px solid #0afb45; border-radius:6px; cursor:pointer; z-index:130; }
        .tip { font-size:0.9rem; margin-top:0.6rem; color:rgba(10,251,69,0.9); }

        @media (max-width:768px) { .language-grid { grid-template-columns:repeat(auto-fill,minmax(140px,1fr)); } .logo{ font-size:1.6rem; } }
    </style>
</head>
<body>
    <canvas id="binary-canvas"></canvas>
    <div class="container">
        <!-- Login -->
        <div class="page active" id="login-page">
            <h1 class="logo">The Portal of the Coders of New Generation!</h1>
            <div class="auth-form">
                <h2>Welcome back</h2>
                <p class="tip">Log in to save progress, open code files, and download language guides. New here? Sign up — it's free!</p>
                <div class="form-group"><label for="login-email">Email</label><input id="login-email" type="email" placeholder="you@domain.com"></div>
                <div class="form-group"><label for="login-password">Password</label><input id="login-password" type="password" placeholder="password"></div>
                <button class="btn" id="login-btn">Login</button>
                <div class="switch-form">Don't have an account? <a id="switch-to-signup">Sign up</a></div>
            </div>
        </div>
        <!-- Signup -->
        <div class="page" id="signup-page">
            <h1 class="logo">The Portal of the Coders of New Generation!</h1>
            <div class="auth-form">
                <h2>Create your free account</h2>
                <p class="tip">Join a growing community and unlock interactive language files, tutorials, and examples. We'll save your preferences locally on this device.</p>
                <div class="form-group"><label for="signup-name">Full name</label><input id="signup-name" type="text" placeholder="Your name"></div>
                <div class="form-group"><label for="signup-email">Email</label><input id="signup-email" type="email" placeholder="you@domain.com"></div>
                <div class="form-group"><label for="signup-password">Password</label><input id="signup-password" type="password" placeholder="create a password"></div>
                <button class="btn" id="signup-btn">Sign up</button>
                <div class="switch-form">Already have an account? <a id="switch-to-login">Login</a></div>
            </div>
        </div>
        <!-- Dashboard -->
        <div class="page" id="dashboard-page">
            <button class="logout-btn" id="logout-btn">Logout</button>
            <div class="dashboard">
                <div class="welcome-message"><h2>Welcome, <span id="user-name"></span>!</h2><p>Select a language file to open — each language is stored as a file you can edit, save locally, or download.</p></div>
                <div class="language-grid" id="language-grid">
                    <!-- Cards will be injected -->
                </div>
            </div>
        </div>
    </div>

    <!-- File viewer (overlay) -->
    <div class="file-viewer" id="file-viewer" aria-hidden="true">
        <div class="file-content">
            <div class="file-header">
                <h3 id="file-title">File</h3>
                <div class="file-actions">
                    <button class="btn" id="save-file-btn">Save</button>
                    <button class="btn" id="download-file-btn">Download</button>
                    <button class="btn" id="close-file-btn">Close</button>
                </div>
            </div>
            <textarea class="file-text" id="file-text"></textarea>
        </div>
    </div>

    <script>
        // --- KEEP BINARY BACKGROUND: unchanged behavior ---
        const canvas = document.getElementById('binary-canvas');
        const ctx = canvas.getContext('2d');
        function resizeCanvas(){ canvas.width = window.innerWidth; canvas.height = window.innerHeight; }
        window.addEventListener('resize', resizeCanvas); resizeCanvas();
        const binaryChars = '01010101';
        const columns = Math.floor(canvas.width / 20);
        const drops = [];
        for (let i=0;i<columns;i++){ drops[i] = Math.floor(Math.random()*canvas.height); }
        function drawBinaryRain(){ ctx.fillStyle='rgba(10,14,20,0.05)'; ctx.fillRect(0,0,canvas.width,canvas.height); ctx.fillStyle='#0afb45'; ctx.font='16px monospace'; for (let i=0;i<drops.length;i++){ const text=binaryChars.charAt(Math.floor(Math.random()*binaryChars.length)); ctx.fillText(text, i*20, drops[i]*1); if (drops[i]*1>canvas.height && Math.random()>0.975) drops[i]=0; drops[i]++; } }
        setInterval(drawBinaryRain,33);
        // ------------------------------------------------

        // Built-in "files" (language guides). These will be stored in localStorage as files so user can open/edit/save/download them.
        const defaultFiles = {
            "Java": `// Java - quick guide\n\npublic class HelloWorld {\n    public static void main(String[] args) {\n        System.out.println("Hello, World!");\n    }\n}\n\n// Tip: Use classes and methods to structure your code. Explore JVM and build tools (Maven/Gradle).`,
            "JavaScript": `// JavaScript - quick guide\n\n// Variables\nlet message = "Hello, World!";\nconst greet = name => ` + "`Hello, ${name}!`" + `;\n\n// DOM example\ndocument.body.innerHTML = '<h1>JS is running</h1>';\n\n// Tip: Use the console and browser devtools to experiment.`,
            "C++": `// C++ - quick guide\n\n#include <iostream>\n\nint main() {\n    std::cout << "Hello, World!" << std::endl;\n    return 0;\n}\n\n// Tip: Understand memory, pointers, and RAII patterns.`,
            "Python": `# Python - quick guide\n\nprint("Hello, World!")\n\n# Tip: Use virtual environments and pip. Python is great for scripting, data and web.`,
            "PHP": `<?php\n// PHP - quick guide\n\necho "Hello, World!";\n\n// Tip: PHP powers many web sites; learn about Composer and frameworks like Laravel.\n?>`,
            "C": `// C - quick guide\n\n#include <stdio.h>\n\nint main() {\n    printf("Hello, World!\n");\n    return 0;\n}\n\n// Tip: Learn about pointers, arrays, and manual memory management.`,
            "C#": `// C# - quick guide\n\nusing System;\n\nclass Program {\n    static void Main() {\n        Console.WriteLine("Hello, World!");\n    }\n}\n\n// Tip: C# is great for desktop, web (ASP.NET) and game development (Unity).`
        };

        // Persist default files to localStorage only if not present
        function initFiles(){ const stored = localStorage.getItem('cong_files'); if (!stored){ localStorage.setItem('cong_files', JSON.stringify(defaultFiles)); } }
        initFiles();

        // UI setup
        const languages = Object.keys(defaultFiles);
        const grid = document.getElementById('language-grid');
        languages.forEach(lang => {
            const card = document.createElement('div');
            card.className = 'language-card';
            card.setAttribute('data-lang', lang);
            card.innerHTML = `<h3>${lang}</h3><p>Open the ${lang} guide</p>`;
            card.addEventListener('click', () => openFileWithTransition(lang));
            grid.appendChild(card);
        });

        // Pages
        const pages = document.querySelectorAll('.page');
        const loginPage = document.getElementById('login-page');
        const signupPage = document.getElementById('signup-page');
        const dashboardPage = document.getElementById('dashboard-page');
        document.getElementById('switch-to-signup').addEventListener('click', ()=> switchPage(loginPage, signupPage));
        document.getElementById('switch-to-login').addEventListener('click', ()=> switchPage(signupPage, loginPage));
        function switchPage(from,to){ from.classList.remove('active'); setTimeout(()=>{ to.classList.add('active'); }, 250); }

        // Simple user system (localStorage) - improved messages
        const users = JSON.parse(localStorage.getItem('cong_users') || '[]');
        let currentUser = null;
        document.getElementById('login-btn').addEventListener('click', login);
        document.getElementById('signup-btn').addEventListener('click', signup);
        document.getElementById('logout-btn').addEventListener('click', logout);

        function login(){ const email = document.getElementById('login-email').value.trim(); const password = document.getElementById('login-password').value; if(!email||!password){ alert('Please enter email and password'); return; } const user = users.find(u=>u.email===email && u.password===password); if(user){ currentUser = user; document.getElementById('user-name').textContent = user.name; localStorage.setItem('cong_current_user', JSON.stringify(currentUser)); switchPage(loginPage, dashboardPage); } else { alert('Invalid email or password. Try signing up if you don\'t have an account.'); } }

        function signup(){ const name = document.getElementById('signup-name').value.trim(); const email = document.getElementById('signup-email').value.trim(); const password = document.getElementById('signup-password').value; if(!name||!email||!password){ alert('Please fill all fields'); return; } if(users.some(u=>u.email===email)){ alert('This email is already registered'); return; } const newUser = { name, email, password }; users.push(newUser); localStorage.setItem('cong_users', JSON.stringify(users)); currentUser = newUser; document.getElementById('user-name').textContent = newUser.name; localStorage.setItem('cong_current_user', JSON.stringify(currentUser)); switchPage(signupPage, dashboardPage); }

        function logout(){ currentUser = null; localStorage.removeItem('cong_current_user'); switchPage(dashboardPage, loginPage); document.getElementById('login-email').value=''; document.getElementById('login-password').value=''; }
        // auto-login if user saved
        window.addEventListener('load', ()=>{ const saved = localStorage.getItem('cong_current_user'); if(saved){ const u = JSON.parse(saved); if (Array.isArray(users) && users.some(x=>x.email===u.email && x.password===u.password)){ currentUser = u; document.getElementById('user-name').textContent = u.name; switchPage(loginPage, dashboardPage); } } });

        // File viewer logic + transition
        const fileViewer = document.getElementById('file-viewer');
        const fileTitle = document.getElementById('file-title');
        const fileText = document.getElementById('file-text');
        const saveBtn = document.getElementById('save-file-btn');
        const downloadBtn = document.getElementById('download-file-btn');
        const closeBtn = document.getElementById('close-file-btn');

        function openFileWithTransition(lang){ // small scale transition before opening viewer
            // quick visual pulse on the card
            const card = document.querySelector(`.language-card[data-lang="${lang}"]`);
            if(card){ card.style.transform = 'scale(0.98)'; setTimeout(()=> card.style.transform = '', 150); }

            // Load file content
            const files = JSON.parse(localStorage.getItem('cong_files') || '{}');
            const content = files[lang] || `// New file for ${lang}`;
            fileTitle.textContent = `${lang}.txt`;
            fileText.value = content;
            fileViewer.classList.add('active');
            fileViewer.setAttribute('aria-hidden','false');
        }

        closeBtn.addEventListener('click', closeFile);
        function closeFile(){ fileViewer.classList.remove('active'); fileViewer.setAttribute('aria-hidden','true'); }

        saveBtn.addEventListener('click', ()=>{
            const lang = fileTitle.textContent.replace('.txt','');
            const files = JSON.parse(localStorage.getItem('cong_files') || '{}');
            files[lang] = fileText.value;
            localStorage.setItem('cong_files', JSON.stringify(files));
            alert('File saved locally in your browser');
        });

        downloadBtn.addEventListener('click', ()=>{
            const filename = fileTitle.textContent;
            const blob = new Blob([fileText.value], { type: 'text/plain' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url; a.download = filename; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
        });

        // Small keyboard shortcut: Ctrl+S to save when viewer is open
        window.addEventListener('keydown', (e)=>{ if((e.ctrlKey||e.metaKey) && e.key.toLowerCase()==='s' && fileViewer.classList.contains('active')){ e.preventDefault(); saveBtn.click(); } });

        // Accessibility: close on ESC
        window.addEventListener('keydown', (e)=>{ if(e.key==='Escape' && fileViewer.classList.contains('active')) closeFile(); });

        // Provide a way to export all files as a ZIP-like JSON (simple export)
        function exportAllFiles(){ const files = JSON.parse(localStorage.getItem('cong_files') || '{}'); const blob = new Blob([JSON.stringify(files, null, 2)], { type:'application/json' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href=url; a.download='cong_language_files.json'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url); }
        // Expose to window for manual use
        window.congExportFiles = exportAllFiles;

        // End of script
    </script>
</body>
</html>

