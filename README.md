<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>FamilyTask: Button Fixed</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root { --primary: #f97316; --success: #22c55e; --danger: #ef4444; --bg: #fff7ed; --card: #ffffff; --text: #1e293b; }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; margin: 0; padding: 0; }
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); padding-bottom: 100px; }
        header { background: white; padding: 15px; position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 5px rgba(0,0,0,0.05); display: flex; justify-content: space-between; align-items: center; }
        #name-overlay { position: fixed; inset: 0; background: linear-gradient(135deg, #f97316, #fb923c); z-index: 9999; display: none; flex-direction: column; align-items: center; justify-content: center; color: white; padding: 20px; }
        .container { padding: 15px; max-width: 600px; margin: 0 auto; }
        .page-section { display: none; }
        .page-section.active { display: block; }
        .task-card { background: var(--card); border-radius: 20px; padding: 18px; margin-bottom: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); position: relative; border-left: 5px solid var(--primary); }
        .type-tag { font-size: 0.65rem; font-weight: 800; padding: 3px 8px; border-radius: 10px; margin-bottom: 8px; display: inline-block; text-transform: uppercase; background:#f1f5f9; color: #475569; }
        input, select, button { padding: 14px; border-radius: 14px; border: 1px solid #ddd; width: 100%; margin-bottom: 12px; font-size: 1rem; outline: none; }
        button { background: var(--primary); color: white; border: none; font-weight: bold; cursor: pointer; }
        .btn-outline { background: white; color: var(--primary); border: 2px solid var(--primary); }
        .delete-btn { position: absolute; top: 15px; right: 15px; color: #cbd5e1; cursor: pointer; padding: 5px; font-size: 1.2rem; }
        .habit-grid { display: flex; gap: 8px; margin: 12px 0; overflow-x: auto; padding-bottom: 5px; }
        .day-box { min-width: 48px; height: 55px; border: 1px solid #eee; border-radius: 12px; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 0.65rem; background: #f8fafc; transition: 0.3s; }
        .day-box.done { background: var(--success); color: white; border-color: var(--success); box-shadow: 0 2px 8px rgba(34,197,94,0.3); }
        .day-box.today { border: 2px solid var(--primary); font-weight: 900; }
        .streak-badge { background: #fee2e2; color: #ef4444; padding: 4px 10px; border-radius: 20px; font-size: 0.8rem; font-weight: bold; display: inline-block; margin-left: 10px; }
        .photo-preview { width: 100%; height: 180px; object-fit: cover; border-radius: 12px; margin-top: 10px; border: 1px solid #eee; cursor: zoom-in; }
        #full-photo-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.9); z-index: 3000; display: none; flex-direction: column; align-items: center; justify-content: center; padding: 10px; }
        #full-photo-overlay img { max-width: 100%; max-height: 80vh; border-radius: 10px; }
        .dl-btn { position: absolute; top: 20px; right: 20px; background: white; color: black; padding: 10px 15px; border-radius: 50px; text-decoration: none; font-weight: bold; font-size: 0.9rem; display: flex; align-items: center; gap: 8px; }
        nav { position: fixed; bottom: 0; left: 0; right: 0; background: white; display: flex; justify-content: space-around; padding: 12px 0; border-top: 1px solid #eee; z-index: 900; }
        .nav-item { font-size: 0.75rem; color: #64748b; text-align: center; cursor: pointer; flex: 1; }
        .nav-item.active { color: var(--primary); font-weight: bold; }
        .modal { position: fixed; inset: 0; background: rgba(0,0,0,0.8); display: none; align-items: center; justify-content: center; padding: 20px; z-index: 2000; }
        .modal-content { background: white; padding: 25px; border-radius: 25px; width: 100%; max-width: 420px; }
        .fab { position: fixed; bottom: 85px; right: 20px; background: var(--primary); width: 55px; height: 55px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white; font-size: 1.5rem; z-index: 800; box-shadow: 0 4px 12px rgba(249,115,22,0.4); }
    </style>
</head>
<body>

    <div id="name-overlay">
        <h1>Family Task</h1>
        <p style="margin-bottom:20px;">Enter your name to start.</p>
        <input type="text" id="user-input" placeholder="Your Name">
        <button onclick="loginUser()">Join Dashboard</button>
    </div>

    <div id="full-photo-overlay">
        <a id="dl-link" class="dl-btn" download="evidence.jpg"><i class="fas fa-download"></i> Save</a>
        <img id="full-photo-img" src="" onclick="document.getElementById('full-photo-overlay').style.display='none'">
        <p style="color:white; margin-top:15px; font-size:0.8rem;" onclick="document.getElementById('full-photo-overlay').style.display='none'">Tap image to close</p>
    </div>

    <header>
        <div style="font-weight:900; color:var(--primary);">FAMILY TASK</div>
        <div id="user-display" style="font-size:0.75rem; background:#ffedd5; padding:5px 12px; border-radius:15px; color:var(--primary);"></div>
    </header>

    <div class="container">
        <section id="sec-tasks" class="page-section active">
            <h3 style="margin-bottom:15px;">Global Board</h3>
            <div id="list-tasks"></div>
        </section>
        <section id="sec-mine" class="page-section">
            <h3 style="margin-bottom:15px;">Your Daily To-Do</h3>
            <div id="list-mine"></div>
        </section>
        <section id="sec-feed" class="page-section">
            <h3 style="margin-bottom:15px;">Activity Feed</h3>
            <div id="list-feed"></div>
        </section>
        <section id="sec-settings" class="page-section">
            <h3 style="margin-bottom:15px;">Settings</h3>
            <div style="background:white; padding:15px; border-radius:15px; margin-bottom:15px;">
                <p style="font-size:0.8rem; font-weight:bold; margin-bottom:10px;">Family Members Syncing:</p>
                <div id="family-list" style="font-size:0.85rem; color:var(--primary);"></div>
            </div>
            <button onclick="copyShareLink()">Copy Family Link</button>
            <button class="btn-outline" onclick="logout()" style="margin-top:10px;">Logout / Change User</button>
        </section>
    </div>

    <div class="modal" id="modal-add">
        <div class="modal-content">
            <h3>Assign New Item</h3>
            <select id="new-type" onchange="toggleAssignField()">
                <option value="habit">Daily Habit (Assigned)</option>
                <option value="first">One-Time (First Come)</option>
                <option value="group">Group Task (Everyone)</option>
            </select>
            <input type="text" id="new-desc" placeholder="Describe the task">
            <div id="assign-wrapper">
                <input type="text" id="new-assign" placeholder="Assign to (Name)">
            </div>
            <label style="font-size:0.7rem; color:#666;">Due Date:</label>
            <input type="date" id="new-date">
            <button type="button" onclick="handleCreateTask()">Set Task</button>
            <button class="btn-outline" onclick="closeModals()">Cancel</button>
        </div>
    </div>

    <div class="modal" id="modal-complete">
        <div class="modal-content">
            <h3>Verify Completion</h3>
            <p id="complete-task-name" style="margin-bottom:15px; font-weight:bold;"></p>
            <input type="file" id="photo-input" accept="image/*" capture="environment">
            <button id="confirm-finish-btn">Verify Now</button>
            <button class="btn-outline" onclick="closeModals()">Cancel</button>
        </div>
    </div>

    <div class="fab" onclick="document.getElementById('modal-add').style.display='flex'">
        <i class="fas fa-plus"></i>
    </div>

    <nav>
        <div class="nav-item active" onclick="showSec('tasks', this)"><i class="fas fa-layer-group"></i><br>Board</div>
        <div class="nav-item" onclick="showSec('mine', this)"><i class="fas fa-check-circle"></i><br>You</div>
        <div class="nav-item" onclick="showSec('feed', this)"><i class="fas fa-stream"></i><br>Feed</div>
        <div class="nav-item" onclick="showSec('settings', this)"><i class="fas fa-cog"></i><br>Settings</div>
    </nav>

    <script>
        let myName = localStorage.getItem('familyUserName'); 
        let appData = { items: [], feed: [], members: [] };

        function openPhoto(src) {
            document.getElementById('full-photo-img').src = src;
            document.getElementById('dl-link').href = src;
            document.getElementById('full-photo-overlay').style.display = 'flex';
        }

        function toggleAssignField() {
            const type = document.getElementById('new-type').value;
            document.getElementById('assign-wrapper').style.display = (type === 'habit') ? 'block' : 'none';
        }

        function showSec(id, el) {
            document.querySelectorAll('.page-section').forEach(s => s.classList.remove('active'));
            document.getElementById('sec-' + id).classList.add('active');
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            el.classList.add('active');
        }

        function closeModals() { document.querySelectorAll('.modal').forEach(m => m.style.display='none'); }

        function saveData() {
            localStorage.setItem('familyData', JSON.stringify(appData));
            render();
        }

        function loginUser() {
            const val = document.getElementById('user-input').value.trim();
            if (val) { 
                localStorage.setItem('familyUserName', val);
                if(!appData.members.includes(val)) appData.members.push(val);
                saveData();
                location.reload(); 
            }
        }

        function logout() { localStorage.removeItem('familyUserName'); location.reload(); }

        function handleCreateTask() {
            const desc = document.getElementById('new-desc').value;
            const type = document.getElementById('new-type').value;
            const assigned = document.getElementById('new-assign').value.trim();
            if (!desc) return;
            appData.items.push({
                id: Date.now(),
                desc: desc,
                type: type,
                assignedTo: (type === 'habit') ? assigned : null,
                claimedBy: null,
                dueDate: document.getElementById('new-date').value || "",
                history: {}
            });
            saveData();
            closeModals();
            document.getElementById('new-desc').value = "";
            document.getElementById('new-assign').value = "";
        }

        function claimTask(id) {
            const item = appData.items.find(i => i.id === id);
            item.claimedBy = myName;
            saveData();
        }

        function deleteTask(id) {
            if(confirm("Delete this entirely?")) {
                appData.items = appData.items.filter(i => i.id !== id);
                saveData();
            }
        }

        let pendingTaskId = null;
        function openComplete(id, name) {
            pendingTaskId = id;
            document.getElementById('complete-task-name').innerText = name;
            document.getElementById('modal-complete').style.display = 'flex';
        }

        document.getElementById('confirm-finish-btn').onclick = async function() {
            const file = document.getElementById('photo-input').files[0];
            let photoData = file ? await resizeImage(file) : "";
            const item = appData.items.find(i => i.id === pendingTaskId);
            const todayKey = new Date().toLocaleDateString();

            if (item.type === 'habit') {
                item.history[todayKey] = true;
            } else {
                appData.items = appData.items.filter(i => i.id !== pendingTaskId);
            }

            appData.feed.unshift({
                user: myName,
                action: `completed: ${item.desc}`,
                photo: photoData,
                time: new Date().toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'})
            });

            saveData();
            closeModals();
        };

        function resizeImage(file) {
            return new Promise((resolve) => {
                const reader = new FileReader();
                reader.readAsDataURL(file);
                reader.onload = (e) => {
                    const img = new Image(); img.src = e.target.result;
                    img.onload = () => {
                        const canvas = document.createElement('canvas');
                        const MAX = 400; let w = img.width, h = img.height;
                        if (w > h) { if(w > MAX){ h *= MAX/w; w = MAX; } }
                        else { if(h > MAX){ w *= MAX/h; h = MAX; } }
                        canvas.width = w; canvas.height = h;
                        canvas.getContext('2d').drawImage(img, 0, 0, w, h);
                        resolve(canvas.toDataURL('image/jpeg', 0.6));
                    };
                };
            });
        }

        function calculateStreak(history) {
            let streak = 0; let d = new Date();
            while (true) {
                let key = d.toLocaleDateString();
                if (history[key]) { streak++; d.setDate(d.getDate() - 1); } 
                else { if (key === new Date().toLocaleDateString()) { d.setDate(d.getDate() - 1); continue; } break; }
            }
            return streak;
        }

        function render() {
            const boardDiv = document.getElementById('list-tasks');
            const mineDiv = document.getElementById('list-mine');
            const feedDiv = document.getElementById('list-feed');
            const famDiv = document.getElementById('family-list');
            boardDiv.innerHTML = ''; mineDiv.innerHTML = ''; feedDiv.innerHTML = '';
            famDiv.innerHTML = appData.members.length ? appData.members.join(' • ') : "Me";
            const todayKey = new Date().toLocaleDateString();
            const daysArr = [];
            for(let i=4; i>=0; i--) {
                let d = new Date(); d.setDate(d.getDate() - i);
                daysArr.push(d.toLocaleDateString());
            }
            appData.items.forEach(item => {
                const isHabitAssignee = item.type === 'habit' && item.assignedTo === myName;
                const isTaskClaimer = item.type !== 'habit' && item.claimedBy === myName;
                const isUnclaimedTask = item.type !== 'habit' && !item.claimedBy;
                const doneToday = item.history && item.history[todayKey];
                const streak = calculateStreak(item.history || {});
                let cardHtml = `<div class="task-card">
                    <i class="fas fa-trash-alt delete-btn" onclick="deleteTask(${item.id})"></i>
                    <span class="type-tag">${item.type}</span>
                    ${streak > 0 ? `<span class="streak-badge">${streak} day streak 🔥</span>` : ''}
                    <div style="font-weight:bold; font-size:1.1rem; margin-top:5px;">${item.desc}</div>
                    <div style="font-size:0.75rem; color:#666; margin-top:4px;">
                        <i class="fas fa-user"></i> ${item.assignedTo || item.claimedBy || 'Open'} | 
                        <i class="fas fa-calendar-alt"></i> Due: ${item.dueDate || 'Ongoing'}
                    </div>`;
                if (item.type === 'habit') {
                    cardHtml += `<div class="habit-grid">`;
                    daysArr.forEach(dStr => {
                        const isDone = item.history && item.history[dStr];
                        const dateObj = new Date(dStr);
                        const label = (dStr === todayKey) ? 'Today' : dateObj.getDate() + '/' + (dateObj.getMonth()+1);
                        cardHtml += `<div class="day-box ${isDone ? 'done' : ''} ${(dStr === todayKey) ? 'today' : ''}">
                            ${isDone ? '<i class="fas fa-check"></i>' : label}
                        </div>`;
                    });
                    cardHtml += `</div>`;
                }
                if (isUnclaimedTask || item.type === 'habit') {
                    let claimBtn = isUnclaimedTask ? `<button style="margin-top:5px; width:100%;" onclick="claimTask(${item.id})">Claim This Task</button>` : '';
                    boardDiv.innerHTML += cardHtml + claimBtn + `</div>`;
                }
                if (isHabitAssignee || isTaskClaimer) {
                    if (!doneToday || item.type !== 'habit') {
                        mineDiv.innerHTML += cardHtml + `<button style="margin-top:5px; background:var(--success); width:100%;" onclick="openComplete(${item.id}, '${item.desc}')">${item.type==='habit' ? 'Tick Off Today' : 'Finish Task'}</button></div>`;
                    } else {
                        mineDiv.innerHTML += cardHtml + `<div style="text-align:center; color:var(--success); font-weight:bold; padding:10px; border:2px dashed var(--success); border-radius:15px; margin-top:10px;">Goal Complete!</div></div>`;
                    }
                }
            });
            appData.feed.forEach(f => {
                feedDiv.innerHTML += `<div style="background:white; border-radius:15px; padding:12px; margin-bottom:10px; border:1px solid #eee;">
                    <div style="font-size:0.85rem;"><b>${f.user}</b> ${f.action}</div>
                    ${f.photo ? `<img src="${f.photo}" class="photo-preview" onclick="openPhoto('${f.photo}')">` : ''}
                    <div style="font-size:0.6rem; color:#aaa; margin-top:5px;">${f.time}</div>
                </div>`;
            });
        }

        function copyShareLink() {
            const dataStr = btoa(encodeURIComponent(JSON.stringify(appData)));
            const url = window.location.origin + window.location.pathname + "?data=" + dataStr;
            navigator.clipboard.writeText(url).then(() => alert("Family Link Copied! Send it now."));
        }

        window.onload = function() {
            const saved = localStorage.getItem('familyData');
            if (saved) appData = JSON.parse(saved);
            const params = new URLSearchParams(window.location.search);
            const raw = params.get('data');
            if (raw) {
                try {
                    appData = JSON.parse(decodeURIComponent(atob(raw)));
                    localStorage.setItem('familyData', JSON.stringify(appData));
                    window.history.replaceState({}, document.title, window.location.pathname);
                } catch(e) {}
            }
            if (!myName) { 
                document.getElementById('name-overlay').style.display = 'flex'; 
            } else { 
                document.getElementById('user-display').innerText = myName; 
                if(!appData.members.includes(myName)) {
                    appData.members.push(myName);
                    localStorage.setItem('familyData', JSON.stringify(appData));
                }
            }
            render();
        };
    </script>
</body>
</html>
