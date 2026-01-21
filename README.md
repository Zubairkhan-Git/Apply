# Apply
STAFF application 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Staff Recruitment | Verified via Discord</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --discord-blurple: #5865F2;
            --discord-dark: #313338;
            --discord-very-dark: #2b2d31;
            --discord-input: #1e1f22;
            --discord-text: #dbdee1;
            --discord-header: #f2f3f5;
            --success-green: #23a559;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--discord-very-dark);
            color: var(--discord-text);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 40px 20px;
        }

        .app-card {
            background-color: var(--discord-dark);
            width: 100%;
            max-width: 600px;
            padding: 35px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .login-container {
            text-align: center;
            background: var(--discord-input);
            padding: 25px;
            border-radius: 8px;
            margin-bottom: 30px;
            border: 1px dashed #4f545c;
        }

        .discord-btn {
            background-color: var(--discord-blurple);
            color: white;
            padding: 14px 28px;
            border: none;
            border-radius: 5px;
            font-weight: 700;
            cursor: pointer;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: 0.3s;
        }

        .discord-btn:hover { background-color: #4752c4; transform: translateY(-2px); }

        .profile-card {
            display: none;
            align-items: center;
            gap: 15px;
            justify-content: center;
        }

        .profile-card img {
            width: 60px;
            border-radius: 50%;
            border: 3px solid var(--discord-blurple);
        }

        .profile-info h3 { margin: 0; color: white; font-size: 18px; }
        .profile-info span { color: var(--success-green); font-size: 12px; font-weight: bold; }

        .form-group { margin-bottom: 25px; }
        label {
            display: block;
            color: #b5bac1;
            text-transform: uppercase;
            font-size: 11px;
            font-weight: 800;
            margin-bottom: 10px;
            letter-spacing: 0.5px;
        }

        input, select, textarea {
            width: 100%;
            background-color: var(--discord-input);
            border: 1px solid transparent;
            padding: 14px;
            color: white;
            border-radius: 5px;
            font-size: 15px;
            box-sizing: border-box;
            outline: none;
        }

        input:focus, textarea:focus { border-color: var(--discord-blurple); }
        textarea { height: 100px; resize: none; }

        .submit-btn {
            width: 100%;
            background-color: var(--success-green);
            color: white;
            padding: 16px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            text-transform: uppercase;
        }

        .submit-btn:disabled { background-color: #4f545c; cursor: not-allowed; opacity: 0.6; }
    </style>
</head>
<body>

<div class="app-card">
    <div class="login-container">
        <div id="authContent">
            <h2 style="color:white; margin-top:0;">Identity Verification</h2>
            <p style="font-size: 14px; margin-bottom: 20px;">You must verify your Discord account before applying.</p>
            <a id="loginButton" href="#" class="discord-btn">Verify with Discord</a>
        </div>

        <div id="userProfile" class="profile-card">
            <img id="userAvatar" src="" alt="Avatar">
            <div class="profile-info">
                <h3 id="userFullTag">Username#0000</h3>
                <span>VERIFIED APPLICANT</span>
            </div>
        </div>
    </div>

    <form id="recruitmentForm">
        <input type="hidden" id="hiddenID">
        
        <div class="form-group">
            <label>Position Desired</label>
            <select id="role" required>
                <option value="" disabled selected>Select a role...</option>
                <option value="Moderator">Moderator</option>
                <option value="Admin">Administrator</option>
                <option value="Support Agent">Support Agent</option>
            </select>
        </div>

        <div class="form-group">
            <label>Why are you applying for this position?</label>
            <textarea id="motivation" placeholder="Describe your interest and goals..." required></textarea>
        </div>

        <div class="form-group">
            <label>How many hours can you dedicate weekly?</label>
            <input type="number" id="hours" placeholder="e.g. 20" required>
        </div>

        <div class="form-group">
            <label>Scenario: A user is spamming. What is your process?</label>
            <textarea id="scenario" placeholder="Step by step actions..." required></textarea>
        </div>

        <button type="submit" id="submitBtn" class="submit-btn" disabled>Verify Discord First</button>
    </form>
</div>

<script>
    // --- BOT CONFIG ---
    const CLIENT_ID = '1338786126286159985'; 
    const REDIRECT_URI = window.location.href.split('#')[0];
    const WEBHOOK_URL = "https://discord.com/api/webhooks/1463438208556863559/zDpn7VJhiyxjVA8q8R4Ifb4RiSewgH3rm93jZp4ZksiayHFBBQ0IJj3Qihf8OtqvDAiu";

    // Setup Auth Link
    document.getElementById('loginButton').href = `https://discord.com/api/oauth2/authorize?client_id=${CLIENT_ID}&redirect_uri=${encodeURIComponent(REDIRECT_URI)}&response_type=token&scope=identify`;

    // Handle OAuth Callback
    window.addEventListener('load', () => {
        const params = new URLSearchParams(window.location.hash.slice(1));
        const token = params.get('access_token');

        if (token) {
            fetch('https://discord.com/api/users/@me', {
                headers: { Authorization: `Bearer ${token}` }
            })
            .then(res => res.json())
            .then(user => {
                document.getElementById('authContent').style.display = 'none';
                document.getElementById('userProfile').style.display = 'flex';
                
                document.getElementById('userAvatar').src = `https://cdn.discordapp.com/avatars/${user.id}/${user.avatar}.png`;
                document.getElementById('userFullTag').innerText = `${user.username}`;
                
                document.getElementById('hiddenID').value = user.id;
                document.getElementById('submitBtn').disabled = false;
                document.getElementById('submitBtn').innerText = "Submit Application";
            });
        }
    });

    // Webhook Submission
    document.getElementById('recruitmentForm').onsubmit = (e) => {
        e.preventDefault();
        const btn = document.getElementById('submitBtn');
        btn.innerText = "Processing...";
        btn.disabled = true;

        const payload = {
            embeds: [{
                title: "✅ Verified Recruitment Submission",
                color: 2335833,
                fields: [
                    { name: "👤 Applicant", value: `<@${document.getElementById('hiddenID').value}>`, inline: true },
                    { name: "🛡️ Role", value: document.getElementById('role').value, inline: true },
                    { name: "⏰ Weekly Hours", value: document.getElementById('hours').value, inline: true },
                    { name: "📝 Motivation", value: document.getElementById('motivation').value },
                    { name: "⚡ Spam Scenario", value: document.getElementById('scenario').value }
                ],
                footer: { text: "ID: " + document.getElementById('hiddenID').value },
                timestamp: new Date()
            }]
        };

        fetch(WEBHOOK_URL, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
        }).then(() => {
            alert('Application sent successfully!');
            window.location.hash = "";
            location.reload();
        });
    };
</script>

</body>
</html>
