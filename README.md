# Read-me-
Profiled
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    overflow-x: hidden;
}

/* Screen Management */
.screen {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100vh;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 20px;
    transition: all 0.3s ease;
}

.screen.active {
    display: flex;
}

.container {
    max-width: 400px;
    width: 100%;
    text-align: center;
}

/* Auth Screen */
.logo-section {
    margin-bottom: 40px;
}

.logo {
    font-size: 3rem;
    font-weight: 700;
    color: white;
    margin-bottom: 8px;
    text-shadow: 0 4px 20px rgba(0,0,0,0.3);
}

.logo-subtitle {
    color: rgba(255,255,255,0.8);
    font-size: 1.1rem;
    font-weight: 300;
}

.auth-content {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
}

.auth-tabs {
    display: flex;
    margin-bottom: 30px;
    background: #f7fafc;
    border-radius: 12px;
    padding: 4px;
}

.auth-tab {
    flex: 1;
    padding: 12px;
    border: none;
    background: transparent;
    border-radius: 8px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.3s ease;
    color: #4a5568;
}

.auth-tab.active {
    background: white;
    color: #667eea;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.auth-form {
    display: none;
}

.auth-form.active {
    display: block;
}

.auth-form h2 {
    font-size: 1.8rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 8px;
}

.auth-form p {
    color: #667eea;
    margin-bottom: 30px;
}

.input-group {
    margin-bottom: 20px;
}

.input-group input {
    width: 100%;
    padding: 16px 20px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 1rem;
    background: white;
    transition: all 0.3s ease;
    outline: none;
}

.input-group input:focus {
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.auth-button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 16px 32px;
    border-radius: 50px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    width: 100%;
    transition: all 0.3s ease;
    box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
}

.auth-button:hover {
    transform: translateY(-1px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

/* Welcome Screen */
.hero-content {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: 40px 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
}

.hero-title {
    font-size: 1.8rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 12px;
    line-height: 1.3;
}

.hero-subtitle {
    font-size: 1.1rem;
    color: #667eea;
    margin-bottom: 40px;
    font-weight: 500;
}

.features {
    margin-bottom: 40px;
}

.feature {
    display: flex;
    align-items: center;
    justify-content: flex-start;
    margin-bottom: 16px;
    padding: 12px 0;
    text-align: left;
}

.feature i {
    color: #667eea;
    font-size: 1.2rem;
    margin-right: 16px;
    width: 24px;
}

.feature span {
    color: #4a5568;
    font-weight: 400;
}

.cta-button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 18px 32px;
    border-radius: 50px;
    font-size: 1.1rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    width: 100%;
    transition: all 0.3s ease;
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

.cta-button:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 35px rgba(102, 126, 234, 0.5);
}

/* Questionnaire Screen */
.progress-bar {
    width: 100%;
    height: 4px;
    background: rgba(255,255,255,0.3);
    border-radius: 2px;
    margin-bottom: 40px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    background: white;
    border-radius: 2px;
    transition: width 0.3s ease;
    width: 16.67%;
}

.question-container {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: 40px 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
}

.question-number {
    color: #667eea;
    font-size: 0.9rem;
    font-weight: 500;
    margin-bottom: 16px;
}

.question-title {
    font-size: 1.6rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 32px;
    line-height: 1.3;
}

.input-container {
    margin-bottom: 32px;
}

.question-input {
    width: 100%;
    padding: 16px 20px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 1.1rem;
    background: white;
    transition: all 0.3s ease;
    outline: none;
}

.question-input:focus {
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.next-button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 16px 32px;
    border-radius: 50px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    width: 100%;
    transition: all 0.3s ease;
    box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
}

.next-button:hover {
    transform: translateY(-1px);
    box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

/* Processing Screen */
.processing-content {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: 50px 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    text-align: center;
}

.brain-icon {
    position: relative;
    margin-bottom: 30px;
}

.brain-icon i {
    font-size: 4rem;
    color: #667eea;
    animation: pulse 2s infinite;
}

.thinking-dots {
    position: absolute;
    top: -10px;
    right: -20px;
    display: flex;
    gap: 4px;
}

.thinking-dots span {
    width: 8px;
    height: 8px;
    background: #667eea;
    border-radius: 50%;
    animation: bounce 1.4s infinite ease-in-out;
}

.thinking-dots span:nth-child(1) { animation-delay: -0.32s; }
.thinking-dots span:nth-child(2) { animation-delay: -0.16s; }

.processing-title {
    font-size: 1.8rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 8px;
}

.processing-subtitle {
    color: #667eea;
    font-style: italic;
    margin-bottom: 40px;
}

.processing-steps {
    text-align: left;
}

.step {
    display: flex;
    align-items: center;
    margin-bottom: 20px;
    opacity: 0.4;
    transition: opacity 0.3s ease;
}

.step.active {
    opacity: 1;
}

.step i {
    color: #667eea;
    margin-right: 16px;
    width: 20px;
}

.step span {
    color: #4a5568;
    font-weight: 500;
}

/* Results Screen */
.results-content {
    background: rgba(255,255,255,0.95);
    backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: 40px 30px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
}

.results-title {
    font-size: 1.8rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 8px;
}

.results-subtitle {
    color: #667eea;
    margin-bottom: 30px;
    font-style: italic;
}

.bio-container {
    background: #f7fafc;
    border-radius: 16px;
    padding: 24px;
    margin-bottom: 30px;
    border-left: 4px solid #667eea;
}

.bio-text {
    color: #2d3748;
    line-height: 1.6;
    text-align: left;
    white-space: pre-line;
}

.action-buttons {
    display: flex;
    gap: 12px;
    flex-direction: column;
}

.primary-button, .secondary-button {
    padding: 16px 24px;
    border-radius: 50px;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    transition: all 0.3s ease;
    border: none;
}

.primary-button {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
}

.secondary-button {
    background: white;
    color: #667eea;
    border: 2px solid #667eea;
}

.primary-button:hover, .secondary-button:hover {
    transform: translateY(-1px);
}

/* Main App Screen */
#app-screen {
    background: #f8fafc;
    padding: 0;
    align-items: stretch;
    justify-content: stretch;
}

.app-tab {
    display: none;
    flex-direction: column;
    height: 100vh;
    padding-bottom: 80px;
}

.app-tab.active {
    display: flex;
}

.app-header {
    background: white;
    padding: 20px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.app-header h2 {
    font-size: 1.5rem;
    font-weight: 600;
    color: #2d3748;
}

.logout-btn, .edit-btn, .back-btn {
    background: none;
    border: none;
    color: #667eea;
    font-size: 1.2rem;
    cursor: pointer;
    padding: 8px;
    border-radius: 8px;
    transition: background 0.3s ease;
}

.logout-btn:hover, .edit-btn:hover, .back-btn:hover {
    background: rgba(102, 126, 234, 0.1);
}

/* Bottom Navigation */
.bottom-nav {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: white;
    display: flex;
    padding: 10px 0;
    box-shadow: 0 -2px 10px rgba(0,0,0,0.1);
    z-index: 1000;
}

.nav-item {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 8px;
    border: none;
    background: none;
    cursor: pointer;
    transition: color 0.3s ease;
    color: #a0aec0;
}

.nav-item.active {
    color: #667eea;
}

.nav-item i {
    font-size: 1.2rem;
    margin-bottom: 4px;
}

.nav-item span {
    font-size: 0.8rem;
    font-weight: 500;
}

/* Discover Tab */
.discover-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.profile-stack {
    position: relative;
    width: 100%;
    max-width: 350px;
    height: 500px;
    margin-bottom: 30px;
}

.profile-card {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    overflow: hidden;
    cursor: grab;
    transition: transform 0.3s ease;
}

.profile-card:active {
    cursor: grabbing;
}

.profile-card.swiping-left {
    transform: translateX(-100%) rotate(-30deg);
    opacity: 0;
}

.profile-card.swiping-right {
    transform: translateX(100%) rotate(30deg);
    opacity: 0;
}

.profile-photo {
    width: 100%;
    height: 60%;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    background-size: cover;
    background-position: center;
    position: relative;
}

.profile-info {
    padding: 20px;
    height: 40%;
    overflow-y: auto;
}

.profile-name-age {
    font-size: 1.3rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 10px;
}

.profile-bio {
    color: #4a5568;
    line-height: 1.4;
    font-size: 0.9rem;
}

.swipe-buttons {
    display: flex;
    justify-content: center;
    gap: 30px;
}

.pass-button, .like-button {
    width: 60px;
    height: 60px;
    border-radius: 50%;
    border: none;
    font-size: 1.5rem;
    cursor: pointer;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.pass-button {
    background: #fed7d7;
    color: #e53e3e;
}

.like-button {
    background: #c6f6d5;
    color: #38a169;
}

.pass-button:hover, .like-button:hover {
    transform: scale(1.1);
}

/* Matches Tab */
.matches-container {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
}

.match-item {
    display: flex;
    align-items: center;
    background: white;
    border-radius: 16px;
    padding: 16px;
    margin-bottom: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    cursor: pointer;
    transition: transform 0.3s ease;
}

.match-item:hover {
    transform: translateY(-2px);
}

.match-photo {
    width: 60px;
    height: 60px;
    border-radius: 50%;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    background-size: cover;
    background-position: center;
    margin-right: 16px;
}

.match-info {
    flex: 1;
}

.match-name {
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 4px;
}

.match-preview {
    color: #718096;
    font-size: 0.9rem;
}

.match-time {
    color: #a0aec0;
    font-size: 0.8rem;
}

/* Messages Tab */
.messages-list {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
}

.chat-container {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.chat-messages {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.message {
    max-width: 70%;
    padding: 12px 16px;
    border-radius: 18px;
    word-wrap: break-word;
}

.message.sent {
    align-self: flex-end;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
}

.message.received {
    align-self: flex-start;
    background: #e2e8f0;
    color: #2d3748;
}

.message-time {
    font-size: 0.7rem;
    opacity: 0.7;
    margin-top: 4px;
}

.chat-input-container {
    display: flex;
    padding: 20px;
    background: white;
    border-top: 1px solid #e2e8f0;
    gap: 12px;
}

.chat-input-container input {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 25px;
    outline: none;
    font-size: 1rem;
}

.chat-input-container input:focus {
    border-color: #667eea;
}

.chat-input-container button {
    width: 45px;
    height: 45px;
    border-radius: 50%;
    border: none;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.3s ease;
}

.chat-input-container button:hover {
    transform: scale(1.05);
}

/* Profile Tab */
.profile-container {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
}

.profile-header {
    background: white;
    border-radius: 20px;
    padding: 30px;
    text-align: center;
    margin-bottom: 20px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.profile-photo-large {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    background-size: cover;
    background-position: center;
    margin: 0 auto 20px;
}

.profile-name-large {
    font-size: 1.8rem;
    font-weight: 600;
    color: #2d3748;
    margin-bottom: 8px;
}

.profile-age-large {
    color: #718096;
    font-size: 1.1rem;
}

.profile-bio-section {
    background: white;
    border-radius: 20px;
    padding: 25px;
    margin-bottom: 20px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.profile-bio-section h3 {
    color: #2d3748;
    font-weight: 600;
    margin-bottom: 15px;
}

.profile-bio-text {
    color: #4a5568;
    line-height: 1.6;
    white-space: pre-line;
}

/* Match Modal */
.modal {
    display: none;
    position: fixed;
    z-index: 2000;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0,0,0,0.8);
    animation: fadeIn 0.3s ease;
}

.modal.active {
    display: flex;
    align-items: center;
    justify-content: center;
}

.modal-content {
    background: white;
    border-radius: 24px;
    padding: 40px;
    max-width: 350px;
    width: 90%;
    text-align: center;
    animation: slideUp 0.3s ease;
}

.match-celebration h2 {
    color: #2d3748;
    font-size: 2rem;
    font-weight: 700;
    margin-bottom: 30px;
}

.match-photos {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-bottom: 20px;
}

.match-photo {
    width: 80px;
    height: 80px;
    border-radius: 50%;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    background-size: cover;
    background-position: center;
    border: 4px solid white;
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.match-celebration p {
    color: #4a5568;
    font-size: 1.1rem;
    margin-bottom: 30px;
}

.match-actions {
    display: flex;
    gap: 12px;
    flex-direction: column;
}

/* Loading Overlay */
.loading-overlay {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(255,255,255,0.9);
    z-index: 3000;
    align-items: center;
    justify-content: center;
}

.loading-overlay.active {
    display: flex;
}

.loading-spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #e2e8f0;
    border-top: 4px solid #667eea;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

/* Animations */
@keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

@keyframes bounce {
    0%, 80%, 100% { transform: scale(0); }
    40% { transform: scale(1); }
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes slideUp {
    from { transform: translateY(50px); opacity: 0; }
    to { transform: translateY(0); opacity: 1; }
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}

/* Mobile Responsiveness */
@media (max-width: 480px) {
    .container {
        padding: 0 15px;
    }
    
    .logo {
        font-size: 2.5rem;
    }
    
    .auth-content, .hero-content, .question-container, .processing-content, .results-content {
        padding: 25px 20px;
    }
    
    .profile-stack {
        height: 450px;
    }
    
    .action-buttons {
        flex-direction: column;
    }
    
    .match-actions {
        flex-direction: column;
    }
}

/* Empty States */
.empty-state {
    text-align: center;
    padding: 60px 20px;
    color: #718096;
}

.empty-state i {
    font-size: 3rem;
    margin-bottom: 20px;
    color: #cbd5e0;
}

.empty-state h3 {
    font-size: 1.3rem;
    font-weight: 600;
    margin-bottom: 10px;
    color: #4a5568;
}

.empty-state p {
    font-size: 1rem;
    line-height: 1.5;
}

