📱 WhatsApp Message Sender (PWA)
A modern WhatsApp Click-to-Chat Progressive Web App (PWA) that allows users to send messages to any WhatsApp number without saving the contact.
The app is fast, mobile-friendly, installable, and works offline for UI.
🚀 Live Demo
👉 (Add your deployed link here)
Example: https://your-app-name.netlify.app
✨ Features
📞 Send WhatsApp messages without saving contacts
⚡ One-click redirect to WhatsApp
⌨️ Enter key support for fast messaging
⏳ Smooth loading animation before redirect
📲 Progressive Web App (PWA) – install like a mobile app
🌐 Works on mobile, desktop, and tablets
📴 Offline support for UI using Service Worker
🎨 Modern, clean, responsive UI
🔒 Privacy-friendly (no data stored)
🛠️ Tech Stack
HTML5
CSS3 (Modern UI & Animations)
Vanilla JavaScript
Progressive Web App (PWA)
Service Workers
WhatsApp Click-to-Chat API
📂 Project Structure
.
├── index.html        # Main HTML file
├── style.css         # Modern UI styles
├── manifest.json     # PWA configuration
├── sw.js             # Service Worker (offline support)
├── icon-192.png      # App icon (192x192)
├── icon-512.png      # App icon (512x512)
└── README.md         # Project documentation

⚙️ How It Works
User enters a phone number (with country code)
Optionally enters a message
Clicks Open WhatsApp or presses Enter
App redirects to:
https://wa.me/<number>?text=<message>
WhatsApp opens without saving the contact
📲 How to Install as an App (PWA)
Deploy the app on HTTPS (Netlify / GitHub Pages)
Open the site in Chrome (Mobile/Desktop)

Click “Add to Home Screen”
Use it like a native app 🚀
🧪 Local Setup
git clone https://github.com/your-username/whatsapp-message-sender.git
cd whatsapp-message-sender
Open index.html in a browser
(For full PWA support, use a local server or deploy online)

🔒 Privacy & Security
❌ No phone numbers are stored
❌ No backend server required
✅ Uses official WhatsApp Click-to-Chat feature
🧠 Future Enhancements
🌍 Country code dropdown
🌙 Dark / Light mode toggle
📝 Message templates
📊 Basic usage analytics
📱 QR code generator
🌐 Multi-language support

👨‍💻 Author
Ritik Kumar
🌐 Portfolio: https://ritikkumar-seven.vercel.app
💼 GitHub: https://github.com/Ritikk2110
⭐ Show Your Support
If you like this project:
⭐ Star the repository
🍴 Fork it
📢 Share it

📄 License
This project is licensed under the MIT License – feel free to use and modify it.
