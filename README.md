[index.html.html](https://github.com/user-attachments/files/26348144/index.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>THE LAWYER'S SITE</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&family=Playfair+Display:ital,wght@0,700;1,500&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #0a0a0b;
    --bg2: #111113;
    --bg3: #161618;
    --card: #1a1a1d;
    --border: #2a2a2e;
    --gold: #c9a84c;
    --gold2: #e8c97a;
    --text: #e8e6e1;
    --muted: #888;
    --accent: #c9a84c;
    --red: #e05a4e;
    --radius: 10px;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 4px; }

  /* ── NAVBAR ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 5%;
    background: rgba(10,10,11,0.85);
    backdrop-filter: blur(18px);
    border-bottom: 1px solid var(--border);
  }

  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 600;
    letter-spacing: 2px;
    color: var(--gold);
    text-decoration: none;
  }

  .logo span { color: var(--text); }

  nav ul {
    list-style: none;
    display: flex;
    gap: 32px;
  }

  nav ul a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.82rem;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    transition: color 0.2s;
  }

  nav ul a:hover { color: var(--gold); }

  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    background: none;
    border: none;
    padding: 4px;
  }

  .hamburger span {
    display: block;
    width: 24px;
    height: 2px;
    background: var(--gold);
    transition: all 0.3s;
  }

  .mobile-menu {
    display: none;
    position: fixed;
    top: 62px; left: 0; right: 0;
    background: var(--bg2);
    border-bottom: 1px solid var(--border);
    padding: 24px 5%;
    z-index: 99;
    flex-direction: column;
    gap: 20px;
  }

  .mobile-menu.open { display: flex; }

  .mobile-menu a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.9rem;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    transition: color 0.2s;
  }

  .mobile-menu a:hover { color: var(--gold); }

  /* ── HERO ── */
  #hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    padding: 130px 5% 80px;
    position: relative;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 60% 40%, rgba(201,168,76,0.07) 0%, transparent 70%),
      radial-gradient(ellipse 40% 40% at 80% 80%, rgba(201,168,76,0.04) 0%, transparent 60%);
    pointer-events: none;
  }

  .hero-line {
    position: absolute;
    top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(to bottom, transparent, var(--border), transparent);
  }

  .hero-line:nth-child(1) { left: 20%; }
  .hero-line:nth-child(2) { right: 20%; }

  .hero-tag {
    font-size: 0.72rem;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
    border: 1px solid var(--border);
    padding: 6px 14px;
    border-radius: 2px;
    margin-bottom: 40px;
    position: relative;
    z-index: 1;
  }

  .hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(3.2rem, 9vw, 8rem);
    font-weight: 300;
    line-height: 1.02;
    letter-spacing: -1px;
    max-width: 780px;
    position: relative;
    z-index: 1;
  }

  .hero h1 em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-tagline {
    font-size: clamp(0.92rem, 2vw, 1.1rem);
    color: var(--muted);
    margin-top: 28px;
    max-width: 460px;
    position: relative;
    z-index: 1;
    font-weight: 300;
    line-height: 1.8;
  }

  .hero-cta {
    display: flex;
    gap: 16px;
    margin-top: 48px;
    position: relative;
    z-index: 1;
    flex-wrap: wrap;
  }

  .btn-gold {
    background: var(--gold);
    color: #0a0a0b;
    padding: 13px 32px;
    border: none;
    border-radius: var(--radius);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.84rem;
    font-weight: 500;
    letter-spacing: 1px;
    cursor: pointer;
    text-decoration: none;
    transition: background 0.2s, transform 0.15s;
    display: inline-block;
  }

  .btn-gold:hover { background: var(--gold2); transform: translateY(-2px); }

  .btn-outline {
    background: transparent;
    color: var(--text);
    padding: 13px 32px;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.84rem;
    letter-spacing: 1px;
    cursor: pointer;
    text-decoration: none;
    transition: border-color 0.2s, color 0.2s, transform 0.15s;
    display: inline-block;
  }

  .btn-outline:hover { border-color: var(--gold); color: var(--gold); transform: translateY(-2px); }

  .hero-stats {
    display: flex;
    gap: 48px;
    margin-top: 72px;
    position: relative;
    z-index: 1;
    flex-wrap: wrap;
  }

  .stat-num {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.4rem;
    font-weight: 600;
    color: var(--gold);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.72rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--muted);
    margin-top: 4px;
  }

  .hero-scroll {
    position: absolute;
    bottom: 32px; right: 5%;
    display: flex;
    align-items: center;
    gap: 10px;
    color: var(--muted);
    font-size: 0.72rem;
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  .scroll-line {
    width: 40px;
    height: 1px;
    background: var(--muted);
  }

  /* ── SECTION COMMON ── */
  section { padding: 100px 5%; }

  .section-label {
    font-size: 0.7rem;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 12px;
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2rem, 5vw, 3.4rem);
    font-weight: 300;
    line-height: 1.15;
    margin-bottom: 60px;
  }

  .section-title em { font-style: italic; color: var(--gold); }

  /* ── ABOUT ── */
  #about { background: var(--bg2); }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1.4fr;
    gap: 80px;
    align-items: center;
  }

  .about-img-wrap {
    position: relative;
  }

  .about-img {
    width: 100%;
    aspect-ratio: 4/5;
    background: var(--bg3);
    border-radius: var(--radius);
    overflow: hidden;
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  .about-img svg { opacity: 0.18; }

  .about-img-badge {
    position: absolute;
    bottom: -20px; right: -20px;
    background: var(--gold);
    color: #0a0a0b;
    padding: 18px 22px;
    border-radius: var(--radius);
    font-family: 'Cormorant Garamond', serif;
    font-size: 0.82rem;
    font-weight: 600;
    text-align: center;
    letter-spacing: 1px;
    line-height: 1.4;
  }

  .about-text p {
    color: var(--muted);
    margin-bottom: 20px;
    font-weight: 300;
    line-height: 1.85;
  }

  .about-pills {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 28px;
  }

  .pill {
    border: 1px solid var(--border);
    padding: 6px 16px;
    border-radius: 40px;
    font-size: 0.78rem;
    color: var(--muted);
    letter-spacing: 0.5px;
    transition: border-color 0.2s, color 0.2s;
  }

  .pill:hover { border-color: var(--gold); color: var(--gold); }

  /* ── ARTICLES ── */
  #articles { background: var(--bg); }

  .article-upload {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 32px;
    margin-bottom: 48px;
  }

  .upload-top {
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 20px;
  }

  .avatar {
    width: 44px; height: 44px;
    border-radius: 50%;
    background: var(--bg3);
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    color: var(--gold);
    flex-shrink: 0;
  }

  .upload-top input {
    flex: 1;
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px 18px;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.88rem;
    outline: none;
    transition: border-color 0.2s;
  }

  .upload-top input:focus { border-color: var(--gold); }
  .upload-top input::placeholder { color: var(--muted); }

  .upload-actions {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
  }

  .upload-icons { display: flex; gap: 14px; }

  .icon-btn {
    background: none;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 8px 14px;
    color: var(--muted);
    font-size: 0.78rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: border-color 0.2s, color 0.2s;
  }

  .icon-btn:hover { border-color: var(--gold); color: var(--gold); }

  .articles-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 28px;
  }

  .article-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    transition: border-color 0.25s, transform 0.25s;
  }

  .article-card:hover { border-color: var(--gold); transform: translateY(-4px); }

  .article-card-img {
    width: 100%;
    aspect-ratio: 16/9;
    background: var(--bg3);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }

  .article-card-img-label {
    position: absolute;
    top: 12px; left: 12px;
    background: var(--gold);
    color: #0a0a0b;
    font-size: 0.66rem;
    font-weight: 500;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 4px;
  }

  .article-body { padding: 24px; }

  .article-meta {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 14px;
  }

  .article-meta .av-sm {
    width: 30px; height: 30px;
    border-radius: 50%;
    background: var(--bg2);
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.7rem;
    color: var(--gold);
    font-family: 'Cormorant Garamond', serif;
  }

  .article-author { font-size: 0.78rem; color: var(--muted); }
  .article-author strong { color: var(--text); font-weight: 400; display: block; }

  .article-card h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-weight: 400;
    line-height: 1.35;
    margin-bottom: 10px;
    color: var(--text);
  }

  .article-card p { color: var(--muted); font-size: 0.84rem; line-height: 1.7; margin-bottom: 20px; }

  .article-actions {
    display: flex;
    gap: 6px;
    padding: 16px 24px;
    border-top: 1px solid var(--border);
    background: var(--bg2);
  }

  .action-btn {
    display: flex;
    align-items: center;
    gap: 6px;
    background: none;
    border: none;
    color: var(--muted);
    font-size: 0.78rem;
    cursor: pointer;
    padding: 6px 12px;
    border-radius: 6px;
    transition: background 0.2s, color 0.2s;
    font-family: 'DM Sans', sans-serif;
  }

  .action-btn:hover { background: var(--border); color: var(--gold); }
  .action-btn.liked { color: var(--red); }

  .comments-section {
    padding: 0 24px 20px;
    background: var(--bg2);
  }

  .comment {
    border-top: 1px solid var(--border);
    padding: 14px 0;
  }

  .comment-head { display: flex; justify-content: space-between; margin-bottom: 6px; }
  .comment-author { font-size: 0.78rem; color: var(--gold); }
  .comment-date { font-size: 0.7rem; color: var(--muted); }
  .comment-text { font-size: 0.82rem; color: var(--muted); line-height: 1.6; margin-bottom: 8px; }

  .reply-btn {
    background: none;
    border: none;
    color: var(--muted);
    font-size: 0.72rem;
    cursor: pointer;
    padding: 0;
    letter-spacing: 0.5px;
    transition: color 0.2s;
    font-family: 'DM Sans', sans-serif;
  }

  .reply-btn:hover { color: var(--gold); }

  .replies { padding-left: 20px; border-left: 1px solid var(--border); margin-top: 8px; }

  .reply {
    padding: 8px 0;
    border-top: 1px solid rgba(255,255,255,0.04);
  }

  .reply .comment-author { color: var(--muted); }

  .comment-form {
    display: flex;
    gap: 8px;
    padding: 12px 0 0;
  }

  .comment-form input {
    flex: 1;
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 8px 14px;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.82rem;
    outline: none;
    transition: border-color 0.2s;
  }

  .comment-form input:focus { border-color: var(--gold); }
  .comment-form input::placeholder { color: var(--muted); }

  .send-btn {
    background: var(--gold);
    border: none;
    border-radius: 6px;
    width: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    color: #0a0a0b;
    transition: background 0.2s;
    flex-shrink: 0;
  }

  .send-btn:hover { background: var(--gold2); }

  /* ── CONNECTIONS ── */
  #connections { background: var(--bg2); }

  .connections-layout {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 40px;
  }

  .lawyers-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
  }

  .lawyer-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 24px 20px;
    text-align: center;
    transition: border-color 0.25s, transform 0.25s;
    position: relative;
    overflow: hidden;
  }

  .lawyer-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .lawyer-card:hover { border-color: var(--gold); transform: translateY(-4px); }
  .lawyer-card:hover::before { opacity: 1; }

  .lawyer-avatar {
    width: 64px; height: 64px;
    border-radius: 50%;
    background: var(--bg3);
    border: 2px solid var(--border);
    margin: 0 auto 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    color: var(--gold);
    position: relative;
  }

  .online-dot {
    position: absolute;
    bottom: 2px; right: 2px;
    width: 12px; height: 12px;
    border-radius: 50%;
    background: #4caf50;
    border: 2px solid var(--card);
  }

  .lawyer-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 4px;
  }

  .lawyer-spec {
    font-size: 0.72rem;
    color: var(--muted);
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .connect-btn {
    background: none;
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 7px 18px;
    color: var(--text);
    font-size: 0.76rem;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    transition: all 0.2s;
    letter-spacing: 0.5px;
  }

  .connect-btn:hover { border-color: var(--gold); color: var(--gold); background: rgba(201,168,76,0.06); }

  .connect-btn.connected {
    border-color: var(--gold);
    color: var(--gold);
    background: rgba(201,168,76,0.08);
  }

  /* Chat panel */
  .chat-panel {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    display: flex;
    flex-direction: column;
    height: 520px;
  }

  .chat-head {
    padding: 18px 20px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .chat-head-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1rem;
    color: var(--text);
  }

  .chat-head-status { font-size: 0.72rem; color: #4caf50; }

  .chat-messages {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .chat-messages::-webkit-scrollbar { width: 3px; }
  .chat-messages::-webkit-scrollbar-thumb { background: var(--border); }

  .msg {
    max-width: 80%;
    padding: 10px 14px;
    border-radius: 12px;
    font-size: 0.82rem;
    line-height: 1.5;
  }

  .msg.them {
    background: var(--bg3);
    border: 1px solid var(--border);
    color: var(--muted);
    align-self: flex-start;
    border-radius: 4px 12px 12px 12px;
  }

  .msg.me {
    background: var(--gold);
    color: #0a0a0b;
    align-self: flex-end;
    border-radius: 12px 12px 4px 12px;
  }

  .msg-time { font-size: 0.65rem; opacity: 0.6; margin-top: 4px; }
  .me .msg-time { text-align: right; }

  .chat-input {
    padding: 14px 16px;
    border-top: 1px solid var(--border);
    display: flex;
    gap: 10px;
  }

  .chat-input input {
    flex: 1;
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 9px 14px;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.82rem;
    outline: none;
    transition: border-color 0.2s;
  }

  .chat-input input:focus { border-color: var(--gold); }
  .chat-input input::placeholder { color: var(--muted); }

  /* ── GALLERY / MEMORIES ── */
  #memories { background: var(--bg); }

  .gallery-upload-bar {
    display: flex;
    gap: 14px;
    align-items: center;
    margin-bottom: 36px;
    flex-wrap: wrap;
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
  }

  .gallery-item {
    aspect-ratio: 1;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    position: relative;
    cursor: pointer;
    transition: border-color 0.25s, transform 0.25s;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .gallery-item:hover { border-color: var(--gold); transform: scale(1.02); }

  .gallery-item svg { opacity: 0.1; }

  .gallery-overlay {
    position: absolute;
    inset: 0;
    background: rgba(10,10,11,0.75);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.25s;
  }

  .gallery-item:hover .gallery-overlay { opacity: 1; }

  .gallery-overlay-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 0.9rem;
    color: var(--text);
    text-align: center;
    padding: 0 16px;
    margin-bottom: 8px;
  }

  .gallery-overlay-date { font-size: 0.7rem; color: var(--muted); }

  .gallery-plus {
    width: 100%;
    aspect-ratio: 1;
    border: 2px dashed var(--border);
    border-radius: var(--radius);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 8px;
    cursor: pointer;
    color: var(--muted);
    font-size: 0.78rem;
    transition: border-color 0.2s, color 0.2s;
    letter-spacing: 1px;
    text-transform: uppercase;
    background: none;
    font-family: 'DM Sans', sans-serif;
  }

  .gallery-plus:hover { border-color: var(--gold); color: var(--gold); }

  /* ── CONTACT ── */
  #contact { background: var(--bg2); }

  .contact-layout {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 80px;
    align-items: start;
  }

  .contact-info h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.6rem;
    font-weight: 300;
    margin-bottom: 16px;
    line-height: 1.3;
  }

  .contact-info p { color: var(--muted); line-height: 1.8; margin-bottom: 32px; font-weight: 300; }

  .contact-links { display: flex; flex-direction: column; gap: 14px; }

  .contact-link {
    display: flex;
    align-items: center;
    gap: 14px;
    color: var(--muted);
    font-size: 0.84rem;
    text-decoration: none;
    transition: color 0.2s;
  }

  .contact-link:hover { color: var(--gold); }

  .cl-icon {
    width: 38px; height: 38px;
    border: 1px solid var(--border);
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--gold);
    flex-shrink: 0;
    transition: border-color 0.2s, background 0.2s;
  }

  .contact-link:hover .cl-icon { border-color: var(--gold); background: rgba(201,168,76,0.08); }

  .contact-form {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 40px;
  }

  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }

  .form-group { display: flex; flex-direction: column; gap: 8px; margin-bottom: 18px; }

  .form-group label {
    font-size: 0.76rem;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--muted);
  }

  .form-group input,
  .form-group select,
  .form-group textarea {
    background: var(--bg3);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 12px 16px;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 0.88rem;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
  }

  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus { border-color: var(--gold); }

  .form-group input::placeholder,
  .form-group textarea::placeholder { color: var(--muted); }

  .form-group select { appearance: none; cursor: pointer; color: var(--muted); }
  .form-group select option { background: var(--bg3); }

  .form-group textarea { resize: vertical; min-height: 120px; }

  /* ── FOOTER ── */
  footer {
    background: var(--bg);
    border-top: 1px solid var(--border);
    padding: 48px 5%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: gap;
    gap: 20px;
  }

  .footer-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem;
    color: var(--gold);
    letter-spacing: 2px;
  }

  .footer-links {
    display: flex;
    gap: 28px;
    flex-wrap: wrap;
  }

  .footer-links a {
    color: var(--muted);
    font-size: 0.78rem;
    text-decoration: none;
    letter-spacing: 1px;
    transition: color 0.2s;
  }

  .footer-links a:hover { color: var(--gold); }

  .footer-copy {
    font-size: 0.76rem;
    color: var(--muted);
  }

  /* ── DIVIDER ── */
  .gold-divider {
    width: 48px;
    height: 2px;
    background: var(--gold);
    margin-bottom: 32px;
  }

  /* ── TOAST ── */
  .toast {
    position: fixed;
    bottom: 30px; right: 30px;
    background: var(--card);
    border: 1px solid var(--gold);
    border-radius: 10px;
    padding: 14px 22px;
    font-size: 0.84rem;
    color: var(--text);
    z-index: 9999;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.3s, transform 0.3s;
    pointer-events: none;
  }

  .toast.show { opacity: 1; transform: translateY(0); }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .fade-up { animation: fadeUp 0.7s ease both; }
  .delay-1 { animation-delay: 0.1s; }
  .delay-2 { animation-delay: 0.25s; }
  .delay-3 { animation-delay: 0.4s; }
  .delay-4 { animation-delay: 0.55s; }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    nav ul { display: none; }
    .hamburger { display: flex; }
    .about-grid { grid-template-columns: 1fr; gap: 48px; }
    .about-img-badge { right: 0; bottom: -12px; }
    .connections-layout { grid-template-columns: 1fr; }
    .contact-layout { grid-template-columns: 1fr; gap: 48px; }
    .form-row { grid-template-columns: 1fr; }
    footer { flex-direction: column; align-items: flex-start; }
  }

  @media (max-width: 600px) {
    section { padding: 72px 5%; }
    .hero-stats { gap: 28px; }
    .contact-form { padding: 24px 20px; }
    .chat-panel { height: 420px; }
  }
</style>
</head>
<body>

<!-- NAVBAR -->
<nav>
  <a href="#hero" class="logo">THE <span>LAWYER'S</span> SITE</a>
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#articles">Articles</a></li>
    <li><a href="#connections">Connections</a></li>
    <li><a href="#memories">Memories</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <button class="hamburger" onclick="toggleMenu()" aria-label="Menu">
    <span></span><span></span><span></span>
  </button>
</nav>

<div class="mobile-menu" id="mobileMenu">
  <a href="#about" onclick="toggleMenu()">About</a>
  <a href="#articles" onclick="toggleMenu()">Articles</a>
  <a href="#connections" onclick="toggleMenu()">Connections</a>
  <a href="#memories" onclick="toggleMenu()">Memories</a>
  <a href="#contact" onclick="toggleMenu()">Contact</a>
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-line"></div>
  <div class="hero-line"></div>

  <div class="hero-tag fade-up">⚖ Legal Intelligence Platform</div>

  <h1 class="hero fade-up delay-1">
    Where <em>Law</em><br/>Meets <em>Community</em>
  </h1>

  <p class="hero-tagline fade-up delay-2">
    A curated space for legal professionals to publish insights, connect with peers, and engage the public on matters of law and justice.
  </p>

  <div class="hero-cta fade-up delay-3">
    <a href="#articles" class="btn-gold">Read Articles</a>
    <a href="#connections" class="btn-outline">Connect with Lawyers</a>
  </div>

  <div class="hero-stats fade-up delay-4">
    <div>
      <div class="stat-num">1,200+</div>
      <div class="stat-label">Legal Professionals</div>
    </div>
    <div>
      <div class="stat-num">3,800+</div>
      <div class="stat-label">Articles Published</div>
    </div>
    <div>
      <div class="stat-num">45K+</div>
      <div class="stat-label">Community Members</div>
    </div>
  </div>

  <div class="hero-scroll">
    <div class="scroll-line"></div>
    Scroll
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-label">About the Platform</div>
  <h2 class="section-title">Built for the <em>legal mind</em></h2>

  <div class="about-grid">
    <div class="about-img-wrap">
      <div class="about-img">
        <svg width="120" height="120" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="0.5">
          <path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/>
        </svg>
        <div class="about-img-badge">
          ⚖ Est. 2024<br/>Legal Hub
        </div>
      </div>
    </div>

    <div class="about-text">
      <div class="gold-divider"></div>
      <p>
        The Lawyer's Site is more than a legal blog — it's a living community where attorneys, advocates, judges, and law students come together to share knowledge and shape discourse.
      </p>
      <p>
        Whether you're publishing a landmark analysis, commenting on recent legislation, connecting with a colleague across the country, or simply sharing a courtroom memory — this is your professional home.
      </p>
      <p>
        We believe in the power of open legal dialogue. Every article published here sparks conversation. Every comment matters. Every connection forged here could change a case, a career, or a life.
      </p>
      <div class="about-pills">
        <span class="pill">Criminal Law</span>
        <span class="pill">Human Rights</span>
        <span class="pill">Corporate Law</span>
        <span class="pill">Family Law</span>
        <span class="pill">Constitutional</span>
        <span class="pill">International Law</span>
        <span class="pill">Arbitration</span>
        <span class="pill">IP & Tech Law</span>
      </div>
    </div>
  </div>
</section>

<!-- ARTICLES -->
<section id="articles">
  <div class="section-label">Legal Discourse</div>
  <h2 class="section-title">Featured <em>Articles</em></h2>

  <!-- Upload Box -->
  <div class="article-upload">
    <div class="upload-top">
      <div class="avatar">JK</div>
      <input type="text" placeholder="Share a legal insight, article or case analysis..." id="articleInput"/>
    </div>
    <div class="upload-actions">
      <div class="upload-icons">
        <button class="icon-btn" onclick="showToast('📎 Attach files to your article')">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"/></svg>
          Attach
        </button>
        <button class="icon-btn" onclick="showToast('🖼 Add an image to your post')">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
          Photo
        </button>
        <button class="icon-btn" onclick="showToast('🏷 Add tags for your article')">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/><line x1="7" y1="7" x2="7.01" y2="7"/></svg>
          Tag
        </button>
      </div>
      <button class="btn-gold" onclick="publishArticle()">Publish Article</button>
    </div>
  </div>

  <!-- Articles Grid -->
  <div class="articles-grid" id="articlesGrid">

    <!-- Article 1 -->
    <div class="article-card">
      <div class="article-card-img">
        <svg width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5" opacity="0.25">
          <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/>
        </svg>
        <span class="article-card-img-label">Criminal Law</span>
      </div>
      <div class="article-body">
        <div class="article-meta">
          <div class="av-sm">AM</div>
          <div class="article-author">
            <strong>Adv. Amara Mensah</strong>
            Senior Counsel · 2 hrs ago
          </div>
        </div>
        <h3>Digital Evidence in East African Courts: A Critical Review</h3>
        <p>An examination of how courts across Uganda, Kenya, and Tanzania are adapting evidentiary standards to accommodate digital forensics.</p>
      </div>
      <div class="article-actions">
        <button class="action-btn" onclick="toggleLike(this, 'art1')" data-liked="false" data-count="47">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
          <span>47</span>
        </button>
        <button class="action-btn" onclick="toggleComments('c1')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
          3 Comments
        </button>
        <button class="action-btn" onclick="showToast('🔗 Link copied!')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
          Share
        </button>
      </div>
      <div class="comments-section" id="c1" style="display:none;">
        <div class="comment">
          <div class="comment-head">
            <span class="comment-author">Barrister K. Osei</span>
            <span class="comment-date">1 hr ago</span>
          </div>
          <p class="comment-text">Excellent analysis. The authentication challenge for digital evidence is one the region needs to address urgently.</p>
          <button class="reply-btn" onclick="toggleReplies('r1')">↩ Reply</button>
          <div class="replies" id="r1" style="display:none;">
            <div class="reply">
              <div class="comment-head">
                <span class="comment-author">Adv. Amara Mensah</span>
                <span class="comment-date">45 min ago</span>
              </div>
              <p class="comment-text">Exactly, Barrister Osei. I cover proposed frameworks in section 3 of the full paper.</p>
            </div>
          </div>
        </div>
        <div class="comment-form">
          <input type="text" placeholder="Write a comment..." id="cf1"/>
          <button class="send-btn" onclick="postComment('cf1','c1')">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Article 2 -->
    <div class="article-card">
      <div class="article-card-img">
        <svg width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5" opacity="0.25">
          <circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
        </svg>
        <span class="article-card-img-label">International</span>
      </div>
      <div class="article-body">
        <div class="article-meta">
          <div class="av-sm">FN</div>
          <div class="article-author">
            <strong>Dr. Fatima Nkosi</strong>
            Human Rights Lawyer · 5 hrs ago
          </div>
        </div>
        <h3>ICC Jurisdiction and the Question of African State Sovereignty</h3>
        <p>Revisiting the tensions between international criminal accountability and the principle of non-intervention in African Union member states.</p>
      </div>
      <div class="article-actions">
        <button class="action-btn" onclick="toggleLike(this,'art2')" data-liked="false" data-count="112">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
          <span>112</span>
        </button>
        <button class="action-btn" onclick="toggleComments('c2')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
          7 Comments
        </button>
        <button class="action-btn" onclick="showToast('🔗 Link copied!')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
          Share
        </button>
      </div>
      <div class="comments-section" id="c2" style="display:none;">
        <div class="comment">
          <div class="comment-head">
            <span class="comment-author">Prof. Yaw Darko</span>
            <span class="comment-date">3 hrs ago</span>
          </div>
          <p class="comment-text">A timely piece. The complementarity principle is often misunderstood in public discourse.</p>
          <button class="reply-btn" onclick="toggleReplies('r2')">↩ Reply</button>
          <div class="replies" id="r2" style="display:none;">
            <div class="reply">
              <div class="comment-head">
                <span class="comment-author">Dr. Fatima Nkosi</span>
                <span class="comment-date">2 hrs ago</span>
              </div>
              <p class="comment-text">Agreed, Professor. Domestic capacity building is the real long-term answer.</p>
            </div>
          </div>
        </div>
        <div class="comment-form">
          <input type="text" placeholder="Write a comment..." id="cf2"/>
          <button class="send-btn" onclick="postComment('cf2','c2')">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Article 3 -->
    <div class="article-card">
      <div class="article-card-img">
        <svg width="80" height="80" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5" opacity="0.25">
          <rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/>
        </svg>
        <span class="article-card-img-label">Tech Law</span>
      </div>
      <div class="article-body">
        <div class="article-meta">
          <div class="av-sm">TO</div>
          <div class="article-author">
            <strong>Atty. Tunde Ojo</strong>
            IP & Tech Lawyer · Yesterday
          </div>
        </div>
        <h3>AI-Generated Works and Copyright Ownership in Nigeria's Legal Framework</h3>
        <p>Who owns a poem written by an AI? Nigeria's copyright law was drafted before such questions were conceivable — it's time for reform.</p>
      </div>
      <div class="article-actions">
        <button class="action-btn" onclick="toggleLike(this,'art3')" data-liked="false" data-count="89">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
          <span>89</span>
        </button>
        <button class="action-btn" onclick="toggleComments('c3')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
          5 Comments
        </button>
        <button class="action-btn" onclick="showToast('🔗 Link copied!')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
          Share
        </button>
      </div>
      <div class="comments-section" id="c3" style="display:none;">
        <div class="comment">
          <div class="comment-head">
            <span class="comment-author">Scholastica Mwamba</span>
            <span class="comment-date">18 hrs ago</span>
          </div>
          <p class="comment-text">This is exactly the kind of forward-thinking analysis we need. Zambia faces the same gap.</p>
          <button class="reply-btn" onclick="toggleReplies('r3')">↩ Reply</button>
          <div class="replies" id="r3" style="display:none;"></div>
        </div>
        <div class="comment-form">
          <input type="text" placeholder="Write a comment..." id="cf3"/>
          <button class="send-btn" onclick="postComment('cf3','c3')">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
          </button>
        </div>
      </div>
    </div>

  </div><!-- /articles-grid -->
</section>

<!-- CONNECTIONS -->
<section id="connections">
  <div class="section-label">Network</div>
  <h2 class="section-title">Connect with <em>Lawyers</em></h2>

  <div class="connections-layout">
    <div>
      <div class="lawyers-grid" id="lawyersGrid">

        <div class="lawyer-card">
          <div class="lawyer-avatar">
            AM
            <div class="online-dot"></div>
          </div>
          <div class="lawyer-name">Adv. Amara Mensah</div>
          <div class="lawyer-spec">Criminal Law</div>
          <button class="connect-btn" onclick="toggleConnect(this)">+ Connect</button>
        </div>

        <div class="lawyer-card">
          <div class="lawyer-avatar">FN</div>
          <div class="lawyer-name">Dr. Fatima Nkosi</div>
          <div class="lawyer-spec">Human Rights</div>
          <button class="connect-btn connected" onclick="toggleConnect(this)">✓ Connected</button>
        </div>

        <div class="lawyer-card">
          <div class="lawyer-avatar">
            TO
            <div class="online-dot"></div>
          </div>
          <div class="lawyer-name">Atty. Tunde Ojo</div>
          <div class="lawyer-spec">IP & Tech Law</div>
          <button class="connect-btn" onclick="toggleConnect(this)">+ Connect</button>
        </div>

        <div class="lawyer-card">
          <div class="lawyer-avatar">KO</div>
          <div class="lawyer-name">Barrister K. Osei</div>
          <div class="lawyer-spec">Corporate Law</div>
          <button class="connect-btn" onclick="toggleConnect(this)">+ Connect</button>
        </div>

        <div class="lawyer-card">
          <div class="lawyer-avatar">
            SM
            <div class="online-dot"></div>
          </div>
          <div class="lawyer-name">Scholastica Mwamba</div>
          <div class="lawyer-spec">Family Law</div>
          <button class="connect-btn" onclick="toggleConnect(this)">+ Connect</button>
        </div>

        <div class="lawyer-card">
          <div class="lawyer-avatar">YD</div>
          <div class="lawyer-name">Prof. Yaw Darko</div>
          <div class="lawyer-spec">Constitutional</div>
          <button class="connect-btn" onclick="toggleConnect(this)">+ Connect</button>
        </div>

      </div>
    </div>

    <!-- Chat Panel -->
    <div class="chat-panel">
      <div class="chat-head">
        <div>
          <div class="chat-head-name">Dr. Fatima Nkosi</div>
          <div class="chat-head-status">● Online</div>
        </div>
        <button class="icon-btn" onclick="showToast('📞 Voice call feature coming soon')">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.44 2 2 0 0 1 3.6 1h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.59a16 16 0 0 0 6 6l.91-.91a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          Call
        </button>
      </div>
      <div class="chat-messages" id="chatMessages">
        <div class="msg them">
          Good morning! Did you read the ICC article I shared earlier?
          <div class="msg-time">9:14 AM</div>
        </div>
        <div class="msg me">
          Yes! Brilliant analysis. The complementarity argument is especially sharp.
          <div class="msg-time">9:16 AM</div>
        </div>
        <div class="msg them">
          Thank you. I'm thinking of submitting it to the African Law Review. Any thoughts?
          <div class="msg-time">9:18 AM</div>
        </div>
        <div class="msg me">
          Absolutely do it. Maybe add a comparative section with the European model?
          <div class="msg-time">9:20 AM</div>
        </div>
      </div>
      <div class="chat-input">
        <input type="text" placeholder="Type a message..." id="chatInput" onkeydown="chatEnter(event)"/>
        <button class="send-btn" onclick="sendChat()">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
        </button>
      </div>
    </div>
  </div>
</section>

<!-- MEMORIES / GALLERY -->
<section id="memories">
  <div class="section-label">Community Life</div>
  <h2 class="section-title">Photos & <em>Memories</em></h2>

  <div class="gallery-upload-bar">
    <button class="btn-gold" onclick="showToast('📸 Photo upload feature active')">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="margin-right:6px;vertical-align:middle"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      Upload Photo
    </button>
    <button class="btn-outline" onclick="showToast('🎬 Video feature coming soon')">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" style="margin-right:6px;vertical-align:middle"><polygon points="23 7 16 12 23 17 23 7"/><rect x="1" y="5" width="15" height="14" rx="2"/></svg>
      Add Video
    </button>
    <span style="color:var(--muted);font-size:0.8rem;margin-left:auto;">47 photos · 3 albums</span>
  </div>

  <div class="gallery-grid">

    <div class="gallery-item">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      <div class="gallery-overlay">
        <div class="gallery-overlay-title">Annual Bar Association Gala 2024</div>
        <div class="gallery-overlay-date">December 14, 2024 · Lagos</div>
      </div>
    </div>

    <div class="gallery-item">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      <div class="gallery-overlay">
        <div class="gallery-overlay-title">Moot Court Championship Finals</div>
        <div class="gallery-overlay-date">November 3, 2024 · Accra</div>
      </div>
    </div>

    <div class="gallery-item">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      <div class="gallery-overlay">
        <div class="gallery-overlay-title">Human Rights Law Symposium</div>
        <div class="gallery-overlay-date">October 20, 2024 · Nairobi</div>
      </div>
    </div>

    <div class="gallery-item">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      <div class="gallery-overlay">
        <div class="gallery-overlay-title">Pro Bono Week — Kampala</div>
        <div class="gallery-overlay-date">September 8, 2024 · Kampala</div>
      </div>
    </div>

    <div class="gallery-item">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#c9a84c" stroke-width="0.5"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
      <div class="gallery-overlay">
        <div class="gallery-overlay-title">Swearing-In Ceremony — Class of 2024</div>
        <div class="gallery-overlay-date">August 22, 2024 · Abuja</div>
      </div>
    </div>

    <button class="gallery-plus" onclick="showToast('📸 Click Upload Photo to add your memories')">
      <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
      Add Memory
    </button>

  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Get In Touch</div>
  <h2 class="section-title">Start a <em>Conversation</em></h2>

  <div class="contact-layout">
    <div class="contact-info">
      <div class="gold-divider"></div>
      <h3>Reach out to us or join our growing legal community today.</h3>
      <p>Whether you're a seasoned barrister, a fresh law graduate, or simply passionate about justice — your voice belongs here. Write to us, submit an inquiry, or request a membership.</p>

      <div class="contact-links">
        <a href="mailto:hello@thelawyerssite.com" class="contact-link">
          <div class="cl-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
          </div>
          hello@thelawyerssite.com
        </a>
        <a href="tel:+256700000000" class="contact-link">
          <div class="cl-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.61 3.44 2 2 0 0 1 3.6 1h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.59a16 16 0 0 0 6 6l.91-.91a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
          </div>
          +256 700 000 000
        </a>
        <a href="#" class="contact-link">
          <div class="cl-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
          </div>
          Kampala, Uganda · Pan-African
        </a>
      </div>
    </div>

    <div class="contact-form">
      <div class="form-row">
        <div class="form-group">
          <label>First Name</label>
          <input type="text" placeholder="John"/>
        </div>
        <div class="form-group">
          <label>Last Name</label>
          <input type="text" placeholder="Doe"/>
        </div>
      </div>
      <div class="form-group">
        <label>Email</label>
        <input type="email" placeholder="john@lawfirm.com"/>
      </div>
      <div class="form-group">
        <label>I Am A</label>
        <select>
          <option value="">Select your role</option>
          <option>Lawyer / Advocate</option>
          <option>Law Student</option>
          <option>Judge / Magistrate</option>
          <option>Legal Researcher</option>
          <option>General Public</option>
        </select>
      </div>
      <div class="form-group">
        <label>Specialization</label>
        <input type="text" placeholder="e.g. Criminal Law, IP Law..."/>
      </div>
      <div class="form-group">
        <label>Message</label>
        <textarea placeholder="Tell us why you'd like to join or collaborate..."></textarea>
      </div>
      <button class="btn-gold" style="width:100%;font-size:0.9rem;padding:15px;" onclick="submitForm()">Send Message →</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">THE LAWYER'S SITE</div>
  <div class="footer-links">
    <a href="#hero">Home</a>
    <a href="#about">About</a>
    <a href="#articles">Articles</a>
    <a href="#connections">Network</a>
    <a href="#memories">Memories</a>
    <a href="#contact">Contact</a>
  </div>
  <div class="footer-copy">© 2025 The Lawyer's Site. All rights reserved.</div>
</footer>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<script>
  // Mobile menu
  function toggleMenu() {
    document.getElementById('mobileMenu').classList.toggle('open');
  }

  // Toast
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2800);
  }

  // Like toggle
  function toggleLike(btn, id) {
    const liked = btn.dataset.liked === 'true';
    const span = btn.querySelector('span');
    let count = parseInt(btn.dataset.count);
    if (!liked) {
      count++;
      btn.classList.add('liked');
      btn.dataset.liked = 'true';
      btn.querySelector('svg path').setAttribute('fill', '#e05a4e');
      showToast('❤ You liked this article');
    } else {
      count--;
      btn.classList.remove('liked');
      btn.dataset.liked = 'false';
      btn.querySelector('svg path').setAttribute('fill', 'none');
    }
    btn.dataset.count = count;
    span.textContent = count;
  }

  // Toggle comments
  function toggleComments(id) {
    const el = document.getElementById(id);
    el.style.display = el.style.display === 'none' ? 'block' : 'none';
  }

  // Toggle replies
  function toggleReplies(id) {
    const el = document.getElementById(id);
    el.style.display = el.style.display === 'none' ? 'block' : 'none';
  }

  // Post comment
  function postComment(inputId, sectionId) {
    const inp = document.getElementById(inputId);
    const val = inp.value.trim();
    if (!val) return;
    const section = document.getElementById(sectionId);
    const form = section.querySelector('.comment-form');
    const div = document.createElement('div');
    div.className = 'comment';
    div.innerHTML = `
      <div class="comment-head">
        <span class="comment-author">You</span>
        <span class="comment-date">Just now</span>
      </div>
      <p class="comment-text">${val}</p>
      <button class="reply-btn">↩ Reply</button>
    `;
    section.insertBefore(div, form);
    inp.value = '';
    showToast('💬 Comment posted!');
  }

  // Connect toggle
  function toggleConnect(btn) {
    if (btn.classList.contains('connected')) {
      btn.classList.remove('connected');
      btn.textContent = '+ Connect';
      showToast('👋 Connection removed');
    } else {
      btn.classList.add('connected');
      btn.textContent = '✓ Connected';
      showToast('🤝 Connection request sent!');
    }
  }

  // Chat
  function sendChat() {
    const inp = document.getElementById('chatInput');
    const val = inp.value.trim();
    if (!val) return;
    const msgs = document.getElementById('chatMessages');
    const now = new Date();
    const time = now.getHours() + ':' + String(now.getMinutes()).padStart(2,'0');
    const div = document.createElement('div');
    div.className = 'msg me';
    div.innerHTML = `${val}<div class="msg-time">${time}</div>`;
    msgs.appendChild(div);
    inp.value = '';
    msgs.scrollTop = msgs.scrollHeight;

    // Simulated reply
    setTimeout(() => {
      const reply = document.createElement('div');
      reply.className = 'msg them';
      const replies = [
        "That's a great point. Let me look into that.",
        "Interesting perspective! I'll consider it for my next article.",
        "Absolutely agree. The legal landscape is shifting fast.",
        "Thanks for sharing! This gives me a lot to think about."
      ];
      reply.innerHTML = `${replies[Math.floor(Math.random()*replies.length)]}<div class="msg-time">${time}</div>`;
      msgs.appendChild(reply);
      msgs.scrollTop = msgs.scrollHeight;
    }, 1200);
  }

  function chatEnter(e) {
    if (e.key === 'Enter') sendChat();
  }

  // Publish article
  function publishArticle() {
    const inp = document.getElementById('articleInput');
    const val = inp.value.trim();
    if (!val) { showToast('✍ Please enter your article title or content'); return; }
    showToast('📰 Article published successfully!');
    inp.value = '';
  }

  // Contact form
  function submitForm() {
    showToast('✉ Message sent! We\'ll respond within 24 hours.');
  }
</script>
</body>
</html>
