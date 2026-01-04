<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Assistant</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #6366f1;
            --primary-hover: #4f46e5;
            --bg-primary: #0f0f0f;
            --bg-secondary: #1a1a1a;
            --bg-tertiary: #262626;
            --text-primary: #ffffff;
            --text-secondary: #a3a3a3;
            --border-color: #333333;
            --user-bubble: #6366f1;
            --ai-bubble: #262626;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.3);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-primary);
            color: var(--text-primary);
            height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Header */
        .header {
            background-color: var(--bg-secondary);
            border-bottom: 1px solid var(--border-color);
            padding: 16px 24px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary-color), #8b5cf6);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 18px;
        }

        .header-title h1 {
            font-size: 18px;
            font-weight: 600;
        }

        .header-title p {
            font-size: 12px;
            color: var(--text-secondary);
        }

        .header-right {
            display: flex;
            gap: 12px;
        }

        .header-btn {
            background-color: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            color: var(--text-primary);
            padding: 8px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.2s;
        }

        .header-btn:hover {
            background-color: var(--border-color);
        }

        /* Sidebar */
        .container {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        .sidebar {
            width: 280px;
            background-color: var(--bg-secondary);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease;
        }

        .sidebar-header {
            padding: 16px;
            border-bottom: 1px solid var(--border-color);
        }

        .new-chat-btn {
            width: 100%;
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 12px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: background-color 0.2s;
        }

        .new-chat-btn:hover {
            background-color: var(--primary-hover);
        }

        .chat-history {
            flex: 1;
            overflow-y: auto;
            padding: 12px;
        }

        .chat-history-item {
            padding: 12px;
            border-radius: 8px;
            cursor: pointer;
            margin-bottom: 4px;
            transition: background-color 0.2s;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .chat-history-item:hover {
            background-color: var(--bg-tertiary);
        }

        .chat-history-item.active {
            background-color: var(--bg-tertiary);
        }

        .chat-history-item svg {
            flex-shrink: 0;
            opacity: 0.7;
        }

        .chat-history-item span {
            font-size: 14px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        /* Main Chat Area */
        .main {
            flex: 1;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .chat-container {
            flex: 1;
            overflow-y: auto;
            padding: 24px;
            scroll-behavior: smooth;
        }

        .welcome-screen {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100%;
            text-align: center;
            padding: 24px;
        }

        .welcome-logo {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary-color), #8b5cf6);
            border-radius: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 36px;
            font-weight: bold;
            margin-bottom: 24px;
        }

        .welcome-screen h2 {
            font-size: 28px;
            margin-bottom: 12px;
        }

        .welcome-screen p {
            color: var(--text-secondary);
            font-size: 16px;
            max-width: 500px;
            line-height: 1.6;
        }

        .suggestions {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            margin-top: 32px;
            max-width: 600px;
        }

        .suggestion-card {
            background-color: var(--bg-secondary);
            border: 1px solid var(--border-color);
            padding: 16px;
            border-radius: 12px;
            cursor: pointer;
            text-align: left;
            transition: all 0.2s;
        }

        .suggestion-card:hover {
            background-color: var(--bg-tertiary);
            border-color: var(--primary-color);
        }

        .suggestion-card h4 {
            font-size: 14px;
            margin-bottom: 4px;
        }

        .suggestion-card p {
            font-size: 12px;
            color: var(--text-secondary);
        }

        /* Messages */
        .message {
            display: flex;
            gap: 16px;
            margin-bottom: 24px;
            max-width: 900px;
            margin-left: auto;
            margin-right: auto;
        }

        .message.user {
            flex-direction: row-reverse;
        }

        .avatar {
            width: 36px;
            height: 36px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            font-size: 14px;
            font-weight: 600;
        }

        .message.user .avatar {
            background-color: var(--user-bubble);
        }

        .message.ai .avatar {
            background: linear-gradient(135deg, var(--primary-color), #8b5cf6);
        }

        .message-content {
            flex: 1;
            max-width: 80%;
        }

        .message.user .message-content {
            display: flex;
            justify-content: flex-end;
        }

        .message-bubble {
            padding: 14px 18px;
            border-radius: 16px;
            line-height: 1.6;
            font-size: 15px;
        }

        .message.user .message-bubble {
            background-color: var(--user-bubble);
            border-bottom-right-radius: 4px;
        }

        .message.ai .message-bubble {
            background-color: var(--ai-bubble);
            border: 1px solid var(--border-color);
            border-bottom-left-radius: 4px;
        }

        .message-bubble p {
            margin-bottom: 12px;
        }

        .message-bubble p:last-child {
            margin-bottom: 0;
        }

        .message-bubble code {
            background-color: rgba(0,0,0,0.3);
            padding: 2px 6px;
            border-radius: 4px;
            font-family: 'Courier New', monospace;
            font-size: 13px;
        }

        .message-bubble pre {
            background-color: #0d0d0d;
            padding: 16px;
            border-radius: 8px;
            overflow-x: auto;
            margin: 12px 0;
        }

        .message-bubble pre code {
            background: none;
            padding: 0;
        }

        /* Typing Indicator */
        .typing-indicator {
            display: flex;
            gap: 6px;
            padding: 14px 18px;
        }

        .typing-indicator span {
            width: 8px;
            height: 8px;
            background-color: var(--text-secondary);
            border-radius: 50%;
            animation: typing 1.4s infinite;
        }

        .typing-indicator span:nth-child(2) {
            animation-delay: 0.2s;
        }

        .typing-indicator span:nth-child(3) {
            animation-delay: 0.4s;
        }

        @keyframes typing {
            0%, 60%, 100% {
                transform: translateY(0);
                opacity: 0.4;
            }
            30% {
                transform: translateY(-8px);
                opacity: 1;
            }
        }

        /* Input Area */
        .input-area {
            padding: 16px 24px 24px;
            background-color: var(--bg-primary);
        }

        .input-container {
            max-width: 900px;
            margin: 0 auto;
        }

        .input-wrapper {
            display: flex;
            align-items: flex-end;
            gap: 12px;
            background-color: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 12px 16px;
            transition: border-color 0.2s;
        }

        .input-wrapper:focus-within {
            border-color: var(--primary-color);
        }

        .input-wrapper textarea {
            flex: 1;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 15px;
            font-family: inherit;
            resize: none;
            max-height: 200px;
            line-height: 1.5;
        }

        .input-wrapper textarea:focus {
            outline: none;
        }

        .input-wrapper textarea::placeholder {
            color: var(--text-secondary);
        }

        .input-actions {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .action-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            padding: 8px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
        }

        .action-btn:hover {
            background-color: var(--bg-tertiary);
            color: var(--text-primary);
        }

        .send-btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 10px;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
        }

        .send-btn:hover {
            background-color: var(--primary-hover);
        }

        .send-btn:disabled {
            background-color: var(--bg-tertiary);
            cursor: not-allowed;
        }

        .input-footer {
            text-align: center;
            margin-top: 12px;
            font-size: 12px;
            color: var(--text-secondary);
        }

        /* Settings Modal */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0,0,0,0.7);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal {
            background-color: var(--bg-secondary);
            border-radius: 16px;
            width: 90%;
            max-width: 500px;
            max-height: 90vh;
            overflow: hidden;
            border: 1px solid var(--border-color);
        }

        .modal-header {
            padding: 20px 24px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .modal-header h3 {
            font-size: 18px;
        }

        .modal-close {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            padding: 4px;
        }

        .modal-body {
            padding: 24px;
            overflow-y: auto;
        }

        .setting-group {
            margin-bottom: 24px;
        }

        .setting-group:last-child {
            margin-bottom: 0;
        }

        .setting-group label {
            display: block;
            font-size: 14px;
            font-weight: 500;
            margin-bottom: 8px;
        }

        .setting-group input,
        .setting-group select {
            width: 100%;
            background-color: var(--bg-tertiary);
            border: 1px solid var(--border-color);
            color: var(--text-primary);
            padding: 12px;
            border-radius: 8px;
            font-size: 14px;
        }

        .setting-group input:focus,
        .setting-group select:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .setting-group small {
            display: block;
            color: var(--text-secondary);
            font-size: 12px;
            margin-top: 6px;
        }

        .save-btn {
            width: 100%;
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 500;
            cursor: pointer;
            margin-top: 16px;
            transition: background-color 0.2s;
        }

        .save-btn:hover {
            background-color: var(--primary-hover);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .sidebar {
                position: fixed;
                left: 0;
                top: 0;
                bottom: 0;
                z-index: 100;
                transform: translateX(-100%);
            }

            .sidebar.open {
                transform: translateX(0);
            }

            .suggestions {
                grid-template-columns: 1fr;
            }

            .message-content {
                max-width: 90%;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="header-left">
            <button class="header-btn mobile-menu" onclick="toggleSidebar()">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <line x1="3" y1="12" x2="21" y2="12"></line>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <line x1="3" y1="18" x2="21" y2="18"></line>
                </svg>
            </button>
            <div class="logo">AI</div>
            <div class="header-title">
                <h1>AI Assistant</h1>
                <p>Your intelligent companion</p>
            </div>
        </div>
        <div class="header-right">
            <button class="header-btn" onclick="openSettings()">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <circle cx="12" cy="12" r="3"></circle>
                    <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
                </svg>
            </button>
        </div>
    </header>

    <div class="container">
        <!-- Sidebar -->
        <aside class="sidebar" id="sidebar">
            <div class="sidebar-header">
                <button class="new-chat-btn" onclick="newChat()">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <line x1="12" y1="5" x2="12" y2="19"></line>
                        <line x1="5" y1="12" x2="19" y2="12"></line>
                    </svg>
                    New Chat
                </button>
            </div>
            <div class="chat-history" id="chatHistory">
                <!-- Chat history items will be populated here -->
            </div>
        </aside>

        <!-- Main Content -->
        <main class="main">
            <div class="chat-container" id="chatContainer">
                <!-- Welcome Screen -->
                <div class="welcome-screen" id="welcomeScreen">
                    <div class="welcome-logo">AI</div>
                    <h2>How can I help you today?</h2>
                    <p>I'm your AI assistant, ready to help with questions, creative tasks, analysis, coding, and much more.</p>
                    <div class="suggestions">
                        <div class="suggestion-card" onclick="useSuggestion('Explain quantum computing in simple terms')">
                            <h4>Explain a concept</h4>
                            <p>Quantum computing in simple terms</p>
                        </div>
                        <div class="suggestion-card" onclick="useSuggestion('Write a professional email declining a meeting')">
                            <h4>Help me write</h4>
                            <p>A professional email</p>
                        </div>
                        <div class="suggestion-card" onclick="useSuggestion('Create a Python function to sort a list of dictionaries by a specific key')">
                            <h4>Code assistance</h4>
                            <p>Python sorting function</p>
                        </div>
                        <div class="suggestion-card" onclick="useSuggestion('Give me 5 creative business ideas for a sustainable startup')">
                            <h4>Brainstorm ideas</h4>
                            <p>Sustainable business concepts</p>
                        </div>
                    </div>
                </div>

                <!-- Messages will be appended here -->
                <div id="messagesContainer"></div>
            </div>

            <!-- Input Area -->
            <div class="input-area">
                <div class="input-container">
                    <div class="input-wrapper">
                        <textarea 
                            id="messageInput" 
                            placeholder="Type your message..." 
                            rows="1"
                            onkeydown="handleKeyDown(event)"
                            oninput="autoResize(this)"
                        ></textarea>
                        <div class="input-actions">
                            <button class="action-btn" title="Attach file">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"></path>
                                </svg>
                            </button>
                            <button class="send-btn" id="sendBtn" onclick="sendMessage()">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <line x1="22" y1="2" x2="11" y2="13"></line>
                                    <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
                                </svg>
                            </button>
                        </div>
                    </div>
                    <p class="input-footer">AI Assistant may produce inaccurate information. Consider verifying important facts.</p>
                </div>
            </div>
        </main>
    </div>

    <!-- Settings Modal -->
    <div class="modal-overlay" id="settingsModal">
        <div class="modal">
            <div class="modal-header">
                <h3>Settings</h3>
                <button class="modal-close" onclick="closeSettings()">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <line x1="18" y1="6" x2="6" y2="18"></line>
                        <line x1="6" y1="6" x2="18" y2="18"></line>
                    </svg>
                </button>
            </div>
            <div class="modal-body">
                <div class="setting-group">
                    <label for="apiEndpoint">API Endpoint</label>
                    <input type="text" id="apiEndpoint" placeholder="https://your-api.com/v1/chat">
                    <small>Enter your backend API URL</small>
                </div>
                <div class="setting-group">
                    <label for="apiKey">API Key</label>
                    <input type="password" id="apiKey" placeholder="sk-...">
                    <small>Your API key (stored locally)</small>
                </div>
                <div class="setting-group">
                    <label for="modelSelect">Model</label>
                    <select id="modelSelect">
                        <option value="default">Default</option>
                        <option value="gpt-4">GPT-4</option>
                        <option value="gpt-3.5-turbo">GPT-3.5 Turbo</option>
                        <option value="claude-3-opus">Claude 3 Opus</option>
                        <option value="claude-3-sonnet">Claude 3 Sonnet</option>
                        <option value="custom">Custom</option>
                    </select>
                    <small>Select AI model (depends on your API)</small>
                </div>
                <div class="setting-group">
                    <label for="systemPrompt">System Prompt</label>
                    <textarea id="systemPrompt" rows="3" style="width:100%;background-color:var(--bg-tertiary);border:1px solid var(--border-color);color:var(--text-primary);padding:12px;border-radius:8px;font-size:14px;resize:vertical;" placeholder="You are a helpful AI assistant..."></textarea>
                    <small>Customize assistant behavior</small>
                </div>
                <button class="save-btn" onclick="saveSettings()">Save Settings</button>
            </div>
        </div>
    </div>

    <script>
        // State Management
        let conversations = JSON.parse(localStorage.getItem('conversations')) || [];
        let currentConversationId = null;
        let isGenerating = false;

        // Settings
        let settings = JSON.parse(localStorage.getItem('chatSettings')) || {
            apiEndpoint: '',
            apiKey: '',
            model: 'default',
            systemPrompt: 'You are a helpful, harmless, and honest AI assistant.'
        };

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            loadSettings();
            renderChatHistory();
            
            // Load last conversation or show welcome
            if (conversations.length > 0) {
                // loadConversation(conversations[0].id);
            }
        });

        // Auto-resize textarea
        function autoResize(textarea) {
            textarea.style.height = 'auto';
            textarea.style.height = Math.min(textarea.scrollHeight, 200) + 'px';
        }

        // Handle Enter key
        function handleKeyDown(event) {
            if (event.key === 'Enter' && !event.shiftKey) {
                event.preventDefault();
                sendMessage();
            }
        }

        // Toggle Sidebar
        function toggleSidebar() {
            document.getElementById('sidebar').classList.toggle('open');
        }

        // New Chat
        function newChat() {
            currentConversationId = null;
            document.getElementById('messagesContainer').innerHTML = '';
            document.getElementById('welcomeScreen').style.display = 'flex';
            document.getElementById('messageInput').value = '';
            
            // Remove active state from history
            document.querySelectorAll('.chat-history-item').forEach(item => {
                item.classList.remove('active');
            });

            // Close sidebar on mobile
            document.getElementById('sidebar').classList.remove('open');
        }

        // Use Suggestion
        function useSuggestion(text) {
            document.getElementById('messageInput').value = text;
            document.getElementById('messageInput').focus();
            autoResize(document.getElementById('messageInput'));
        }

        // Send Message
        async function sendMessage() {
            const input = document.getElementById('messageInput');
            const message = input.value.trim();
            
            if (!message || isGenerating) return;

            // Hide welcome screen
            document.getElementById('welcomeScreen').style.display = 'none';

            // Create conversation if new
            if (!currentConversationId) {
                currentConversationId = Date.now().toString();
                conversations.unshift({
                    id: currentConversationId,
                    title: message.substring(0, 30) + (message.length > 30 ? '...' : ''),
                    messages: [],
                    createdAt: new Date().toISOString()
                });
            }

            // Add user message
            const userMessage = { role: 'user', content: message };
            getCurrentConversation().messages.push(userMessage);
            appendMessage('user', message);

            // Clear input
            input.value = '';
            input.style.height = 'auto';

            // Save and update UI
            saveConversations();
            renderChatHistory();

            // Generate response
            await generateResponse(message);
        }

        // Append Message to UI
        function appendMessage(role, content) {
            const container = document.getElementById('messagesContainer');
            const messageDiv = document.createElement('div');
            messageDiv.className = `message ${role}`;
            
            const avatar = role === 'user' ? 'U' : 'AI';
            
            messageDiv.innerHTML = `
                <div class="avatar">${avatar}</div>
                <div class="message-content">
                    <div class="message-bubble">${formatMessage(content)}</div>
                </div>
            `;
            
            container.appendChild(messageDiv);
            scrollToBottom();
        }

        // Format message with basic markdown
        function formatMessage(content) {
            // Convert code blocks
            content = content.replace(/```(\w+)?\n([\s\S]*?)```/g, '<pre><code>$2</code></pre>');
            // Convert inline code
            content = content.replace(/`([^`]+)`/g, '<code>$1</code>');
            // Convert line breaks
            content = content.replace(/\n/g, '<br>');
            return content;
        }

        // Show typing indicator
        function showTypingIndicator() {
            const container = document.getElementById('messagesContainer');
            const typingDiv = document.createElement('div');
            typingDiv.className = 'message ai';
            typingDiv.id = 'typingIndicator';
            
            typingDiv.innerHTML = `
                <div class="avatar">AI</div>
                <div class="message-content">
                    <div class="message-bubble">
                        <div class="typing-indicator">
                            <span></span>
                            <span></span>
                            <span></span>
                        </div>
                    </div>
                </div>
            `;
            
            container.appendChild(typingDiv);
            scrollToBottom();
        }

        // Remove typing indicator
        function removeTypingIndicator() {
            const indicator = document.getElementById('typingIndicator');
            if (indicator) indicator.remove();
        }

        // Generate AI Response
        async function generateResponse(userMessage) {
            isGenerating = true;
            showTypingIndicator();

            try {
                // Check if API is configured
                if (!settings.apiEndpoint || !settings.apiKey) {
                    // Demo mode - simulate response
                    await simulateResponse(userMessage);
                    return;
                }

                // Make API call
                const response = await fetch(settings.apiEndpoint, {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json',
                        'Authorization': `Bearer ${settings.apiKey}`
                    },
                    body: JSON.stringify({
                        model: settings.model,
                        messages: [
                            { role: 'system', content: settings.systemPrompt },
                            ...getCurrentConversation().messages
                        ],
                        stream: false
                    })
                });

                if (!response.ok) {
                    throw new Error(`API Error: ${response.status}`);
                }

                const data = await response.json();
                const aiMessage = data.choices?.[0]?.message?.content || data.content || 'No response received.';

                removeTypingIndicator();
                appendMessage('ai', aiMessage);

                // Save AI message
                getCurrentConversation().messages.push({ role: 'assistant', content: aiMessage });
                saveConversations();

            } catch (error) {
                console.error('Error:', error);
                removeTypingIndicator();
                appendMessage('ai', `Error: ${error.message}. Please check your API settings.`);
            } finally {
                isGenerating = false;
            }
        }

        // Simulate response for demo mode
        async function simulateResponse(userMessage) {
            await new Promise(resolve => setTimeout(resolve, 1500));
            
            removeTypingIndicator();
            
            const demoResponses = [
                "I'm running in demo mode since no API is configured. To connect me to a real AI backend:\n\n1. Click the settings icon (gear) in the header\n2. Enter your API endpoint URL\n3. Add your API key\n4. Select your preferred model\n\nOnce configured, I'll send your messages to your AI provider and display real responses!",
                "This is a demo response. The interface is fully functional - you just need to configure your API settings to connect to a real AI service like OpenAI, Anthropic, or your own backend.\n\nGo to Settings to get started!",
                "Hello! I'm currently in demo mode. This beautiful chat interface is ready to connect to any AI API you have access to.\n\nFeatures available:\n- Chat history (saved locally)\n- Multiple conversations\n- Markdown formatting\n- Code block support\n- Responsive design\n\nConfigure your API in Settings to begin!"
            ];
            
            const response = demoResponses[Math.floor(Math.random() * demoResponses.length)];
            appendMessage('ai', response);
            
            getCurrentConversation().messages.push({ role: 'assistant', content: response });
            saveConversations();
            isGenerating = false;
        }

        // Get current conversation
        function getCurrentConversation() {
            return conversations.find(c => c.id === currentConversationId);
        }

        // Save conversations to localStorage
        function saveConversations() {
            localStorage.setItem('conversations', JSON.stringify(conversations));
        }

        // Load conversation
        function loadConversation(id) {
            currentConversationId = id;
            const conversation = getCurrentConversation();
            
            if (!conversation) return;

            // Hide welcome screen
            document.getElementById('welcomeScreen').style.display = 'none';
            
            // Clear and render messages
            const container = document.getElementById('messagesContainer');
            container.innerHTML = '';
            
            conversation.messages.forEach(msg => {
                appendMessage(msg.role === 'assistant' ? 'ai' : msg.role, msg.content);
            });

            // Update active state
            document.querySelectorAll('.chat-history-item').forEach(item => {
                item.classList.toggle('active', item.dataset.id === id);
            });

            // Close sidebar on mobile
            document.getElementById('sidebar').classList.remove('open');
        }

        // Render chat history
        function renderChatHistory() {
            const historyContainer = document.getElementById('chatHistory');
            historyContainer.innerHTML = '';
            
            conversations.forEach(conv => {
                const item = document.createElement('div');
                item.className = `chat-history-item ${conv.id === currentConversationId ? 'active' : ''}`;
                item.dataset.id = conv.id;
                item.onclick = () => loadConversation(conv.id);
                
                item.innerHTML = `
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path>
                    </svg>
                    <span>${conv.title}</span>
                `;
                
                historyContainer.appendChild(item);
            });
        }

        // Scroll to bottom
        function scrollToBottom() {
            const container = document.getElementById('chatContainer');
            container.scrollTop = container.scrollHeight;
        }

        // Settings Functions
        function openSettings() {
            document.getElementById('settingsModal').classList.add('active');
            document.getElementById('apiEndpoint').value = settings.apiEndpoint;
            document.getElementById('apiKey').value = settings.apiKey;
            document.getElementById('modelSelect').value = settings.model;
            document.getElementById('systemPrompt').value = settings.systemPrompt;
        }

        function closeSettings() {
            document.getElementById('settingsModal').classList.remove('active');
        }

        function saveSettings() {
            settings.apiEndpoint = document.getElementById('apiEndpoint').value.trim();
            settings.apiKey = document.getElementById('apiKey').value.trim();
            settings.model = document.getElementById('modelSelect').value;
            settings.systemPrompt = document.getElementById('systemPrompt').value.trim();
            
            localStorage.setItem('chatSettings', JSON.stringify(settings));
            closeSettings();
            
            // Show confirmation
            alert('Settings saved successfully!');
        }

        function loadSettings() {
            const saved = localStorage.getItem('chatSettings');
            if (saved) {
                settings = JSON.parse(saved);
            }
        }

        // Close modal on outside click
        document.getElementById('settingsModal').addEventListener('click', (e) => {
            if (e.target.id === 'settingsModal') {
                closeSettings();
            }
        });
    </script>
</body>
</html>
