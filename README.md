# pp0656036
news
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>THE DISASTER | DA NETWORK</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore-compat.js"></script>
    <style>
        body { background: #050505; color: #fff; font-family: sans-serif; }
        .glass { background: rgba(255, 255, 255, 0.05); backdrop-filter: blur(10px); border-radius: 20px; border: 1px solid rgba(255,255,255,0.1); }
        .admin-only { display: none; }
    </style>
</head>
<body class="max-w-md mx-auto min-h-screen pb-20">

    <header class="p-6 flex justify-between items-center bg-black/80 sticky top-0 z-50 border-b border-white/10">
        <div>
            <h1 class="font-black text-xl tracking-tighter text-blue-500">THE DISASTER</h1>
            <p class="text-[8px] uppercase tracking-widest text-zinc-500">DA Network Admin Panel</p>
        </div>
        <div id="userArea">
            <button onclick="login()" id="loginBtn" class="bg-blue-600 px-5 py-2 rounded-full text-xs font-bold">SIGN IN</button>
            <img id="userImg" class="hidden w-10 h-10 rounded-full border-2 border-blue-600">
        </div>
    </header>

    <main class="p-4 space-y-6">
        <div class="glass p-5 space-y-4">
            <h2 class="text-xs font-bold text-zinc-400 uppercase">New Broadcast</h2>
            <input type="text" id="loc" placeholder="Location..." class="w-full bg-zinc-900 p-4 rounded-xl outline-none border border-white/5">
            <textarea id="msg" placeholder="What is the situation?" class="w-full bg-zinc-900 p-4 rounded-xl outline-none border border-white/5" rows="3"></textarea>
            <button onclick="broadcast()" id="sendBtn" class="w-full bg-blue-600 py-4 rounded-xl font-bold uppercase">Send Update</button>
        </div>

        <div id="adminPanel" class="admin-only glass p-5 border-t-2 border-blue-600">
            <h2 class="text-blue-500 font-bold mb-3 text-sm">ADMIN CONTROL (Santram Patel)</h2>
            <div id="pendingPosts"></div>
        </div>

        <div id="feed" class="space-y-4">
            <p class="text-center text-zinc-600 text-xs">Loading updates...</p>
        </div>
    </main>

    <script>
        // --- यहाँ अपना Firebase Config पेस्ट करें ---
        const firebaseConfig = {
            apiKey: "यूँ ही रखें या अपनी डालें", 
            authDomain: "danetwork-xxxxx.firebaseapp.com",
            projectId: "danetwork-xxxxx",
            storageBucket: "danetwork-xxxxx.appspot.com",
            messagingSenderId: "00000000",
            appId: "1:000:web:000"
        };
        // ---------------------------------------

        firebase.initializeApp(firebaseConfig);
        const auth = firebase.auth();
        const db = firebase.firestore();
        const MY_EMAIL = "pp0656036@gmail.com";
        const ADMIN_PIN = "0000";

        function login() {
            const provider = new firebase.auth.GoogleAuthProvider();
            auth.signInWithRedirect(provider);
        }

        auth.getRedirectResult().then(() => {
            auth.onAuthStateChanged(user => {
                if(user) {
                    document.getElementById('loginBtn').classList.add('hidden');
                    document.getElementById('userImg').classList.remove('hidden');
                    document.getElementById('userImg').src = user.photoURL;
                    
                    if(user.email === MY_EMAIL) {
                        document.getElementById('adminPanel').style.display = 'block';
                    }
                    loadFeed();
                }
            });
        });

        async function broadcast() {
            const user = auth.currentUser;
            if(!user) return alert("Please Login!");
            const loc = document.getElementById('loc').value;
            const msg = document.getElementById('msg').value;

            if(!loc || !msg) return alert("Fill all fields!");

            await db.collection("reports").add({
                location: loc, text: msg, user: user.displayName,
                email: user.email, time: Date.now(), 
                status: (user.email === MY_EMAIL) ? "approved" : "pending"
            });
            alert("Sent! Waiting for verification.");
            location.reload();
        }

        function loadFeed() {
            db.collection("reports").where("status", "==", "approved").orderBy("time", "desc").onSnapshot(snap => {
                let html = '';
                snap.forEach(doc => {
                    const d = doc.data();
                    html += `<div class="glass p-4 border-l-2 border-blue-500">
                                <p class="text-blue-500 text-[10px] font-bold uppercase">📍 ${d.location}</p>
                                <p class="text-sm my-2 text-zinc-200">${d.text}</p>
                                <p class="text-[8px] text-zinc-600">BY: ${d.user}</p>
                             </div>`;
                });
                document.getElementById('feed').innerHTML = html || '<p class="text-xs text-center">No news yet.</p>';
            });
        }
    </script>
</body>
</html>
