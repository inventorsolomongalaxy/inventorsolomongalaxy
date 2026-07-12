<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAM - Solomon's Automated Monitor</title>
    <style>
        :root {
            --primary: #00ffaa;
            --secondary: #0088ff;
            --bg: #0b0b20;
            --card-bg: #121235;
            --text: #ffffff;
            --alert: #ff5555;
        }
        
        body {
            font-family: 'Courier New', monospace;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 0;
            overflow: hidden;
        }
        
        .dashboard {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-gap: 20px;
            padding: 20px;
            height: 100vh;
        }
        
        .card {
            background-color: var(--card-bg);
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 0 15px rgba(0, 255, 170, 0.3);
            border: 1px solid var(--primary);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
            overflow: hidden;
            transition: all 0.3s;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 0 25px rgba(0, 255, 170, 0.5);
        }
        
        .card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(
                transparent,
                rgba(0, 255, 170, 0.1),
                transparent
            );
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }
        
        @keyframes shine {
            0% {
                left: -50%;
            }
            100% {
                left: 150%;
            }
        }
        
        .main-card {
            grid-column: span 3;
            text-align: center;
        }
        
        .time {
            font-size: 5rem;
            font-weight: bold;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin: 10px 0;
            text-shadow: 0 0 10px rgba(0, 255, 170, 0.5);
        }
        
        .time-period {
            font-size: 1.5rem;
            margin-left: 10px;
            color: var(--primary);
            vertical-align: middle;
        }
        
        .date {
            font-size: 1.8rem;
            margin: 10px 0;
            color: var(--primary);
        }
        
        .weather {
            font-size: 2rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .weather-emoji {
            font-size: 3rem;
            animation: float 3s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-10px);
            }
        }
        
        .marquee {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: rgba(0, 136, 255, 0.2);
            padding: 10px 0;
            overflow: hidden;
            border-top: 1px solid var(--secondary);
        }
        
        .marquee-content {
            display: inline-block;
            white-space: nowrap;
            animation: marquee 20s linear infinite;
            font-size: 1.2rem;
            color: var(--primary);
        }
        
        @keyframes marquee {
            0% {
                transform: translateX(100%);
            }
            100% {
                transform: translateX(-100%);
            }
        }
        
        .status-bar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 5px 20px;
            background-color: rgba(0, 0, 0, 0.3);
            border-bottom: 1px solid var(--primary);
            font-size: 0.9rem;
            z-index: 10;
        }
        
        .voice-btn {
            background-color: var(--primary);
            color: var(--bg);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.3s;
        }
        
        .voice-btn:hover {
            background-color: var(--secondary);
            transform: scale(1.05);
            box-shadow: 0 0 15px var(--primary);
        }
        
        .scanlines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background: repeating-linear-gradient(
                to bottom,
                transparent,
                transparent 1px,
                rgba(0, 255, 170, 0.05) 1px,
                rgba(0, 255, 170, 0.05) 2px
            );
            z-index: 100;
        }
        
        .glow {
            position: absolute;
            width: 100%;
            height: 100%;
            background: radial-gradient(
                circle at center,
                rgba(0, 255, 170, 0.1) 0%,
                transparent 70%
            );
            pointer-events: none;
        }
        
        .alert {
            color: var(--alert);
            animation: pulse 1.5s infinite;
        }
        
        @keyframes pulse {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.5;
            }
        }
        
        .command-input {
            position: fixed;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            width: 300px;
            padding: 10px;
            background: rgba(0, 0, 0, 0.7);
            border: 1px solid var(--primary);
            color: var(--text);
            border-radius: 5px;
            z-index: 10;
        }
        
        .command-input:focus {
            outline: none;
            box-shadow: 0 0 10px var(--primary);
        }
        
        .notification {
            position: fixed;
            top: 30px;
            right: 20px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--primary);
            padding: 10px 20px;
            border-radius: 5px;
            transform: translateX(200%);
            transition: transform 0.3s;
            z-index: 1000;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .volume-control {
            position: fixed;
            top: 60px;
            right: 20px;
            background: rgba(0, 0, 0, 0.7);
            padding: 10px;
            border-radius: 5px;
            border: 1px solid var(--primary);
            z-index: 10;
        }
        
        .volume-control label {
            display: block;
            margin-bottom: 5px;
            color: var(--primary);
        }
        
        .volume-control input {
            width: 100%;
        }
    </style>
</head>
<body>
    <div class="glow"></div>
    <div class="scanlines"></div>
    
    <div class="status-bar">
        <div>SAM v2.1 - JARVIS PROTOCOLS ACTIVE</div>
        <div>USER: <span class="alert">SOLOMON</span></div>
        <div>12-HOUR SYSTEM | AUTO-ANNOUNCE</div>
    </div>
    
    <div class="volume-control">
        <label for="volume-slider">Voice Volume</label>
        <input type="range" id="volume-slider" min="0" max="1" step="0.1" value="0.7">
    </div>
    
    <div class="dashboard">
        <div class="card main-card">
            <h1>SOLOMON'S AUTOMATED MONITOR</h1>
            <div>
                <span class="time" id="time">00:00:00</span>
                <span class="time-period" id="time-period">AM</span>
            </div>
            <div class="date" id="date">Monday, January 1, 2023</div>
            <div class="weather">
                <span class="weather-emoji" id="weather-emoji">🌡️</span>
                <span id="temperature">Loading...</span>
            </div>
            <button class="voice-btn" id="voice-btn">ACTIVATE VOICE PROTOCOL</button>
        </div>
        
        <div class="card">
            <h2>SYSTEM STATUS</h2>
            <p>CPU: <span id="cpu">--%</span></p>
            <p>Memory: <span id="memory">--%</span></p>
            <p>Uptime: <span id="uptime">00:00:00</span></p>
            <p>User: <span class="alert">Solomon</span></p>
        </div>
        
        <div class="card">
            <h2>MORNING BRIEFING</h2>
            <p id="briefing-time">Good morning, Solomon</p>
            <p id="briefing-weather">Weather: Loading...</p>
            <p id="briefing-tasks">Tasks: None scheduled</p>
            <p id="briefing-reminders">Reminders: None</p>
        </div>
        
        <div class="card">
            <h2>VOICE SETTINGS</h2>
            <p>Announce Time: <span class="alert">ON</span></p>
            <p>Hourly Chime: <span class="alert">ACTIVE</span></p>
            <p>Volume: <span id="volume-display">70%</span></p>
            <p>Voice: JARVIS-like</p>
        </div>
    </div>
    
    <div class="marquee">
        <div class="marquee-content">
            ⚡ SAM SYSTEM ACTIVE • 12-HOUR TIME FORMAT • HOURLY TIME ANNOUNCEMENTS • AUTO-VOLUME ADJUSTMENT • 
            SERVING SOLOMON • VOICE INTERFACE ACTIVE • MORNING BRIEFING SYSTEM ONLINE • CREATED BY SOLOMON •
            NO INTERNET CONNECTION REQUIRED • AUTO-STARTUP CAPABLE • CUSTOMIZABLE INTERFACE • ⚡
        </div>
    </div>
    
    <input type="text" class="command-input" id="command-input" placeholder="Voice command (say 'SAM' first)" autocomplete="off">
    
    <div class="notification" id="notification">
        <div id="notification-text">Notification</div>
    </div>
    
    <audio id="activation-sound" src="https://assets.mixkit.co/sfx/preview/mixkit-software-interface-start-2574.mp3" preload="auto"></audio>
    <audio id="notification-sound" src="https://assets.mixkit.co/sfx/preview/mixkit-positive-interface-beep-221.mp3" preload="auto"></audio>
    <audio id="chime-sound" src="https://assets.mixkit.co/sfx/preview/mixkit-melodic-bonus-collect-1938.mp3" preload="auto"></audio>
    
    <script>
        // Global variables
        let currentVolume = 0.7;
        let isSpeaking = false;
        
        // Update time and date (12-hour format)
        function updateTime() {
            const now = new Date();
            
            // Time in 12-hour format
            let hours = now.getHours();
            const ampm = hours >= 12 ? 'PM' : 'AM';
            hours = hours % 12;
            hours = hours ? hours : 12; // Convert 0 to 12
            
            const minutes = now.getMinutes().toString().padStart(2, '0');
            const seconds = now.getSeconds().toString().padStart(2, '0');
            
            document.getElementById('time').textContent = `${hours}:${minutes}:${seconds}`;
            document.getElementById('time-period').textContent = ampm;
            
            // Date
            const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
            const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
            const dayName = days[now.getDay()];
            const monthName = months[now.getMonth()];
            const date = now.getDate();
            const year = now.getFullYear();
            document.getElementById('date').textContent = `${dayName}, ${monthName} ${date}, ${year}`;
            
            // Update greeting based on time
            let greeting;
            if (hours < 12 && ampm === 'AM') greeting = "Good morning";
            else if ((hours >= 12 && hours < 5) || (hours === 12 && ampm === 'PM')) greeting = "Good afternoon";
            else greeting = "Good evening";
            
            document.getElementById('briefing-time').textContent = `${greeting}, Solomon`;
            
            // Update every second
            setTimeout(updateTime, 1000);
        }
        
        // Announce time (spoken)
        function announceTime() {
            const now = new Date();
            let hours = now.getHours();
            const ampm = hours >= 12 ? 'PM' : 'AM';
            hours = hours % 12;
            hours = hours ? hours : 12; // Convert 0 to 12
            const minutes = now.getMinutes();
            
            let timeString;
            if (minutes === 0) {
                timeString = `It's ${hours} o'clock ${ampm}, Solomon.`;
            } else {
                timeString = `The time is ${hours} ${minutes} ${ampm}, Solomon.`;
            }
            
            speakMessage(timeString, true);
        }
        
        // Hourly chime
        function checkHourlyChime() {
            const now = new Date();
            const minutes = now.getMinutes();
            const seconds = now.getSeconds();
            
            // Announce at the top of every hour (when minutes and seconds are 0)
            if (minutes === 0 && seconds === 0) {
                // Play chime sound
                const chime = document.getElementById('chime-sound');
                if (chime) {
                    chime.currentTime = 0;
                    chime.volume = currentVolume;
                    chime.play().catch(e => console.log("Chime play failed:", e));
                }
                
                // Announce time after short delay
                setTimeout(() => {
                    announceTime();
                }, 1000);
            }
            
            // Check every second
            setTimeout(checkHourlyChime, 1000);
        }
        
        // Simulate temperature and weather emoji
        function updateWeather() {
            const now = new Date();
            const hour = now.getHours();
            
            // Simulate temperature based on time of day
            let temp;
            let emoji;
            let weatherText;
            
            if (hour >= 5 && hour < 12) {
                // Morning
                temp = 18 + Math.floor(Math.random() * 5); // 18-22°C
                emoji = '🌅';
                weatherText = "Clear morning skies";
            } else if (hour >= 12 && hour < 17) {
                // Afternoon
                temp = 25 + Math.floor(Math.random() * 7); // 25-31°C
                emoji = '☀️';
                weatherText = "Sunny afternoon";
            } else if (hour >= 17 && hour < 20) {
                // Evening
                temp = 20 + Math.floor(Math.random() * 5); // 20-24°C
                emoji = '🌇';
                weatherText = "Pleasant evening";
            } else {
                // Night
                temp = 15 + Math.floor(Math.random() * 5); // 15-19°C
                emoji = '🌙';
                weatherText = "Clear night";
            }
            
            // Random weather variations
            const weatherType = Math.floor(Math.random() * 5);
            switch(weatherType) {
                case 0:
                    emoji = '🌧️';
                    temp -= 3;
                    weatherText = "Light rain showers";
                    break;
                case 1:
                    emoji = '⛅';
                    weatherText = "Partly cloudy";
                    break;
                case 2:
                    emoji = '🌤️';
                    weatherText = "Mostly sunny";
                    break;
                case 3:
                    emoji = '🌪️';
                    temp += 2;
                    weatherText = "Windy conditions";
                    break;
            }
            
            document.getElementById('temperature').textContent = `${temp}°C`;
            document.getElementById('weather-emoji').textContent = emoji;
            document.getElementById('briefing-weather').textContent = `Weather: ${weatherText}, ${temp}°C`;
            
            // Update every 30 minutes
            setTimeout(updateWeather, 1800000);
        }
        
        // Simulate system stats
        function updateSystemStats() {
            // Simulate CPU usage (20-70%)
            const cpu = 20 + Math.floor(Math.random() * 50);
            document.getElementById('cpu').textContent = `${cpu}%`;
            
            // Simulate memory usage (30-80%)
            const memory = 30 + Math.floor(Math.random() * 50);
            document.getElementById('memory').textContent = `${memory}%`;
            
            // Calculate uptime (simulated)
            const now = new Date();
            const startTime = new Date(now);
            startTime.setHours(now.getHours() - Math.floor(Math.random() * 8));
            startTime.setMinutes(now.getMinutes() - Math.floor(Math.random() * 60));
            
            const diff = now - startTime;
            const hours = Math.floor(diff / (1000 * 60 * 60)).toString().padStart(2, '0');
            const mins = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60)).toString().padStart(2, '0');
            const secs = Math.floor((diff % (1000 * 60)) / 1000).toString().padStart(2, '0');
            
            document.getElementById('uptime').textContent = `${hours}:${mins}:${secs}`;
            
            // Update every 5 seconds
            setTimeout(updateSystemStats, 5000);
        }
        
        // Morning briefing content
        function updateBriefing() {
            const now = new Date();
            const tasks = [
                "Complete science project",
                "Basketball practice at 4PM",
                "Math homework due tomorrow",
                "Call grandmother",
                "Read chapter 5 of textbook"
            ];
            
            const reminders = [
                "Dad's birthday next week",
                "School field trip on Friday",
                "Dentist appointment",
                "Return library books",
                "Buy supplies for project"
            ];
            
            // Randomly select tasks and reminders
            const randomTasks = [];
            const randomReminders = [];
            
            if (Math.random() > 0.3) {
                randomTasks.push(tasks[Math.floor(Math.random() * tasks.length)]);
            }
            
            if (Math.random() > 0.5) {
                randomReminders.push(reminders[Math.floor(Math.random() * reminders.length)]);
            }
            
            // Update briefing
            document.getElementById('briefing-tasks').textContent = 
                randomTasks.length > 0 ? `Tasks: ${randomTasks.join(', ')}` : "Tasks: None scheduled";
                
            document.getElementById('briefing-reminders').textContent = 
                randomReminders.length > 0 ? `Reminders: ${randomReminders.join(', ')}` : "Reminders: None";
            
            // Update every hour
            setTimeout(updateBriefing, 3600000);
        }
        
        // Show notification
        function showNotification(message, duration = 3000) {
            const notification = document.getElementById('notification');
            const notificationText = document.getElementById('notification-text');
            
            notificationText.textContent = message;
            notification.classList.add('show');
            
            // Play notification sound if available
            const sound = document.getElementById('notification-sound');
            if (sound) {
                sound.currentTime = 0;
                sound.volume = currentVolume;
                sound.play().catch(e => console.log("Audio play failed:", e));
            }
            
            setTimeout(() => {
                notification.classList.remove('show');
            }, duration);
        }
        
        // JARVIS-like voice messages
        const messages = [
            "Good morning Solomon. I trust you slept well? The time is currently {time}. Today's weather is {weather} with a temperature of {temp} degrees. Shall we begin our morning routine?",
            "Rise and shine, Solomon. It's {time} on this {day}. The system indicates {weather} outside at {temp} degrees. Your first task today is {task}.",
            "Hello Solomon. All systems operational. The time is {time}. Today is {date}. Weather report: {weather}, {temp} degrees. You have {reminderCount} reminder{reminderPlural} today.",
            "Greetings Solomon. I've been monitoring your systems through the night. It's now {time}. Today's forecast: {weather}, {temp} degrees. {taskCount} task{taskPlural} await your attention.",
            "Solomon, good morning. The time is {time}. Today is {day}, {date}. External conditions: {weather}, {temp} degrees. Would you like me to review your schedule?",
            "Alert: Solomon is now awake. Current time: {time}. Date: {date}. Environmental status: {weather}, {temp} degrees. All personal protocols engaged.",
            "Welcome to a new day Solomon. It's {time}. The weather outside is {weather} at {temp} degrees. Your most important task today is {task}.",
            "System online. User Solomon detected. Time check: {time}. Date check: {date}. Weather check: {weather}, {temp} degrees. Ready to assist.",
            "Solomon, I've prepared your morning briefing. The time is {time}. Today's weather: {weather}, {temp} degrees. You have {taskCount} scheduled item{taskPlural}.",
            "Good morning young Solomon. It's {time} on this beautiful {day}. The temperature outside is {temp} degrees with {weather}. Let's make today extraordinary."
        ];
        
        // Speak a message with volume adjustment
        function speakMessage(message, isImportant = false) {
            if (isSpeaking) return;
            
            // Check if speech synthesis is supported
            if ('speechSynthesis' in window) {
                const speech = new SpeechSynthesisUtterance();
                speech.text = message;
                speech.volume = isImportant ? Math.min(currentVolume + 0.2, 1) : currentVolume;
                speech.rate = 0.9;
                speech.pitch = 0.8;
                
                isSpeaking = true;
                
                // Try to find a male voice (for JARVIS-like effect)
                const voices = window.speechSynthesis.getVoices();
                const maleVoice = voices.find(voice => 
                    voice.name.includes('Male') || 
                    voice.name.includes('UK English Male') || 
                    voice.name.includes('Microsoft David')
                );
                
                if (maleVoice) {
                    speech.voice = maleVoice;
                }
                
                speech.onend = function() {
                    isSpeaking = false;
                };
                
                window.speechSynthesis.speak(speech);
                showNotification(message);
            } else {
                alert(message);
                isSpeaking = false;
            }
        }
        
        function playMotivationalMessage() {
            const now = new Date();
            const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
            const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
            
            // Get current weather info
            const temp = document.getElementById('temperature').textContent;
            const weather = document.getElementById('briefing-weather').textContent.replace('Weather: ', '');
            const tasks = document.getElementById('briefing-tasks').textContent.replace('Tasks: ', '');
            const reminders = document.getElementById('briefing-reminders').textContent.replace('Reminders: ', '');
            
            // Prepare message data
            const taskCount = tasks === "None scheduled" ? 0 : tasks.split(',').length;
            const reminderCount = reminders === "None" ? 0 : reminders.split(',').length;
            
            const messageData = {
                time: `${now.getHours() % 12 || 12} ${now.getMinutes()} ${now.getHours() >= 12 ? 'PM' : 'AM'}`,
                day: days[now.getDay()],
                date: `${months[now.getMonth()]} ${now.getDate()}, ${now.getFullYear()}`,
                weather: weather,
                temp: temp.replace('°C', ''),
                task: tasks === "None scheduled" ? "nothing scheduled" : tasks.split(',')[0],
                taskCount: taskCount,
                taskPlural: taskCount !== 1 ? 's' : '',
                reminderCount: reminderCount,
                reminderPlural: reminderCount !== 1 ? 's' : ''
            };
            
            // Select random message and fill in data
            let message = messages[Math.floor(Math.random() * messages.length)];
            for (const [key, value] of Object.entries(messageData)) {
                message = message.replace(new RegExp(`{${key}}`, 'g'), value);
            }
            
            speakMessage(message, true);
        }
        
        // Check for morning wakeup (between 6-9 AM)
        function checkWakeup() {
            const now = new Date();
            const hour = now.getHours();
            
            if (hour >= 6 && hour < 9) {
                // 60% chance to play message in the morning window
                if (Math.random() > 0.4) {
                    setTimeout(() => {
                        playMotivationalMessage();
                    }, 30000); // Wait 30 seconds after page load for morning message
                }
            }
            
            // Check every hour
            setTimeout(checkWakeup, 3600000);
        }
        
        // Command interface
        function setupCommandInterface() {
            const commandInput = document.getElementById('command-input');
            
            commandInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    const command = commandInput.value.trim().toLowerCase();
                    commandInput.value = '';
                    
                    if (command.startsWith('sam ')) {
                        const actualCommand = command.substring(4);
                        
                        if (actualCommand.includes('time') || actualCommand.includes('what time')) {
                            const now = new Date();
                            let hours = now.getHours();
                            const ampm = hours >= 12 ? 'PM' : 'AM';
                            hours = hours % 12;
                            hours = hours ? hours : 12;
                            const time = `${hours} ${now.getMinutes()} ${ampm}`;
                            speakResponse(`The time is currently ${time}, Solomon.`);
                        } 
                        else if (actualCommand.includes('date') || actualCommand.includes('what day')) {
                            const now = new Date();
                            const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
                            const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
                            const dateStr = `${days[now.getDay()]}, ${months[now.getMonth()]} ${now.getDate()}, ${now.getFullYear()}`;
                            speakResponse(`Today is ${dateStr}, Solomon.`);
                        }
                        else if (actualCommand.includes('weather') || actualCommand.includes('temperature')) {
                            const weather = document.getElementById('briefing-weather').textContent.replace('Weather: ', '');
                            speakResponse(`Current weather status: ${weather}, Solomon.`);
                        }
                        else if (actualCommand.includes('tasks') || actualCommand.includes('schedule')) {
                            const tasks = document.getElementById('briefing-tasks').textContent.replace('Tasks: ', '');
                            speakResponse(`Your tasks for today: ${tasks === 'None scheduled' ? 'no tasks scheduled' : tasks}. Shall I add anything, Solomon?`);
                        }
                        else if (actualCommand.includes('reminders')) {
                            const reminders = document.getElementById('briefing-reminders').textContent.replace('Reminders: ', '');
                            speakResponse(`Your reminders: ${reminders === 'None' ? 'no reminders' : reminders}. Should I set any new reminders for you, Solomon?`);
                        }
                        else if (actualCommand.includes('thank')) {
                            speakResponse("You're most welcome, Solomon. It's my pleasure to assist you.");
                        }
                        else if (actualCommand.includes('hello') || actualCommand.includes('hi')) {
                            speakResponse("Hello Solomon. How may I assist you today?");
                        }
                        else if (actualCommand.includes('volume')) {
                            if (actualCommand.includes('up') || actualCommand.includes('increase')) {
                                currentVolume = Math.min(currentVolume + 0.1, 1);
                                updateVolumeDisplay();
                                speakResponse(`Volume increased to ${Math.round(currentVolume * 100)} percent, Solomon.`);
                            } else if (actualCommand.includes('down') || actualCommand.includes('decrease')) {
                                currentVolume = Math.max(currentVolume - 0.1, 0);
                                updateVolumeDisplay();
                                speakResponse(`Volume decreased to ${Math.round(currentVolume * 100)} percent, Solomon.`);
                            } else {
                                speakResponse(`Current volume is set to ${Math.round(currentVolume * 100)} percent, Solomon.`);
                            }
                        }
                        else {
                            speakResponse("I'm sorry Solomon, I didn't understand that command. Could you please rephrase?");
                        }
                    }
                }
            });
        }
        
        // Speak response function
        function speakResponse(text) {
            speakMessage(text, true);
        }
        
        // Update volume display
        function updateVolumeDisplay() {
            document.getElementById('volume-display').textContent = `${Math.round(currentVolume * 100)}%`;
            document.getElementById('volume-slider').value = currentVolume;
        }
        
        // Initialize activation date
        function setActivationDate() {
            const now = new Date();
            const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
            const activationStr = `${months[now.getMonth()]} ${now.getFullYear()}`;
            document.getElementById('activation-date').textContent = activationStr;
        }
        
        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            // Set initial volume
            currentVolume = parseFloat(document.getElementById('volume-slider').value);
            updateVolumeDisplay();
            
            // Volume control event
            document.getElementById('volume-slider').addEventListener('input', (e) => {
                currentVolume = parseFloat(e.target.value);
                updateVolumeDisplay();
            });
            
            // Play activation sound if available
            const sound = document.getElementById('activation-sound');
            if (sound) {
                sound.volume = currentVolume;
                sound.play().catch(e => console.log("Audio play failed:", e));
            }
            
            updateTime();
            updateWeather();
            updateSystemStats();
            updateBriefing();
            checkWakeup();
            setupCommandInterface();
            setActivationDate();
            checkHourlyChime();
            
            // Announce time on startup after 3 seconds
            setTimeout(() => {
                announceTime();
            }, 3000);
            
            // Set up voice button
            document.getElementById('voice-btn').addEventListener('click', playMotivationalMessage);
            
            // Load voices for speech synthesis
            if ('speechSynthesis' in window) {
                window.speechSynthesis.onvoiceschanged = function() {
                    // Voices are loaded
                };
            }
            
            // Initial greeting (after 5 seconds)
            setTimeout(() => {
                const now = new Date();
                const hour = now.getHours();
                
                if (hour < 12) {
                    speakResponse("Good morning Solomon. All systems are operational and ready to serve you.");
                } else if (hour < 18) {
                    speakResponse("Good afternoon Solomon. How may I assist you today?");
                } else {
                    speakResponse("Good evening Solomon. I'm here to help with anything you need.");
                }
            }, 5000);
        });
    </script>
</body>
</html>
