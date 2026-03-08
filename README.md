# nexus-ai<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus OS v3.1 - Terminal AI</title>
    <style>
        :root {
            --bg: #05070a;
            --panel: #0d1117;
            --accent: #00ff9d; /* Neon Green */
            --text: #e6edf3;
            --user-msg: #21262d;
            --border: #30363d;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            font-family: 'Fira Code', 'Courier New', monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        #terminal {
            width: 95%;
            max-width: 650px;
            height: 85vh;
            background: var(--panel);
            border: 1px solid var(--border);
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            box-shadow: 0 20px 50px rgba(0,0,0,0.6);
        }

        /* Top Status Bar */
        .status-bar {
            padding: 10px 15px;
            background: #161b22;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            font-size: 12px;
            color: var(--accent);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        #chat-flow {
            flex-grow: 1;
            padding: 20px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 12px;
            scrollbar-width: thin;
            scrollbar-color: var(--accent) transparent;
        }

        /* Custom Scrollbar */
        #chat-flow::-webkit-scrollbar { width: 4px; }
        #chat-flow::-webkit-scrollbar-thumb { background: var(--accent); }

        .msg {
            max-width: 85%;
            padding: 12px;
            border-radius: 4px;
            font-size: 14px;
            line-height: 1.5;
            animation: fadeIn 0.3s ease-out;
        }

        @keyframes fadeIn { 
            from { opacity: 0; transform: translateY(8px); } 
            to { opacity: 1; transform: translateY(0); } 
        }

        .ai { background: rgba(0, 255, 157, 0.05); border-left: 3px solid var(--accent); align-self: flex-start; }
        .user { background: var(--user-msg); align-self: flex-end; color: var(--accent); border-right: 3px solid var(--accent); }

        .input-wrapper {
            padding: 20px;
            background: #161b22;
            display: flex;
            align-items: center;
            gap: 10px;
            border-top: 1px solid var(--border);
        }

        input {
            flex-grow: 1;
            background: transparent;
            border: none;
            color: white;
            font-family: inherit;
            font-size: 14px;
            outline: none;
        }

        .prompt-symbol { color: var(--accent); font-weight: bold; }
    </style>
</head>
<body>

<div id="terminal">
    <div class="status-bar">
        <span>Nexus_Core_v3.1 // Status: Online</span>
        <span id="clock">00:00:00</span>
    </div>
    
    <div id="chat-flow"></div>

    <div class="input-wrapper">
        <span class="prompt-symbol">user@nexus:~$</span>
        <input type="text" id="main-input" placeholder="Type a command or message..." autofocus>
    </div>
</div>

<script>
    const chatFlow = document.getElementById('chat-flow');
    const userInput = document.getElementById('main-input');
    
    // AI State (Memory)
    const state = {
        userName: localStorage.getItem('nexus_user_name') || null,
        isAwaitingName: false
    };

    // Knowledge Base
    const brain = {
        "help": "Available commands: /clear, /time, /name, /about, 'joke', 'who are you'.",
        "about": "Nexus OS is a lightweight AI simulation built with vanilla JavaScript and CSS.",
        "time": () => `Current System Time: ${new Date().toLocaleTimeString()}`,
        "joke": [
            "Why do programmers prefer dark mode? Because light attracts bugs!",
            "Real programmers count from 0.",
            "An SQL query walks into a bar, walks up to two tables, and asks: 'Can I join you?'"
        ]
    };

    // Update Clock
    function updateClock() {
        document.getElementById('clock').innerText = new Date().toLocaleTimeString();
    }
    setInterval(updateClock, 1000);
    updateClock();

    // Core Printing Function
    async function print(text, type = 'ai') {
        const messageDiv = document.createElement('div');
        messageDiv.className = `msg ${type}`;
        chatFlow.appendChild(messageDiv);
        
        if (type === 'ai') {
            for (let char of text) {
                messageDiv.textContent += char;
                await new Promise(resolve => setTimeout(resolve, 25)); // Typing speed
                chatFlow.scrollTop = chatFlow.scrollHeight;
            }
        } else {
            messageDiv.textContent = text;
        }
        chatFlow.scrollTop = chatFlow.scrollHeight;
    }

    // Logic Handler
    async function handleInput() {
        const query = userInput.value.trim();
        if (!query) return;

        await print(query, 'user');
        userInput.value = "";

        // Memory Logic (Capturing Name)
        if (state.isAwaitingName) {
            state.userName = query;
            localStorage.setItem('nexus_user_name', query);
            state.isAwaitingName = false;
            return setTimeout(() => print(`Identity confirmed. Welcome, ${query}. How can I assist you today?`), 500);
        }

        // System Commands
        if (query.startsWith('/')) {
            const command = query.toLowerCase();
            if (command === '/clear') {
                chatFlow.innerHTML = "";
                return;
            }
            if (command === '/time') return print(brain.time());
            if (command === '/name') {
                state.isAwaitingName = true;
                return print("Initiating identity protocol. What should I call you?");
            }
            if (command === '/about') return print(brain.about);
        }

        // Natural Language Processing (Basic)
        const lowQuery = query.toLowerCase();
        let response = "Command not recognized. Type /help for options.";

        // Greeting Logic
        if (lowQuery.includes("hello") || lowQuery.includes("hi")) {
            response = state.userName ? `Hello again, ${state.userName}. System is at your disposal.` : "Hello. I haven't identified you yet. What is your name? (or type /name)";
            if (!state.userName) state.isAwaitingName = true;
        } 
        // Knowledge Base Search
        else if (lowQuery.includes("joke")) {
            const jokes = brain.joke;
            response = jokes[Math.floor(Math.random() * jokes.length)];
        } 
        else if (lowQuery.includes("who are you") || lowQuery.includes("identity")) {
            response = brain.about;
        }
        else if (lowQuery.includes("help")) {
            response = brain.help;
        }

        setTimeout(() => print(response), 600);
    }

    // Event Listeners
    userInput.addEventListener('keypress', (e) => { 
        if (e.key === 'Enter') handleInput(); 
    });

    // Boot Up Sequence
    window.onload = () => {
        const welcomeMessage = state.userName 
            ? `Nexus OS v3.1 loaded. Welcome back, ${state.userName}.` 
            : "Nexus OS v3.1 online. Identify yourself to proceed.";
        
        if (!state.userName) state.isAwaitingName = true;
        print(welcomeMessage);
    };
</script>

</body>
</html>

