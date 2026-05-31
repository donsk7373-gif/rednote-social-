<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RedNote — Социальная сеть</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');

        :root {
            --red-primary: #FF2442;
            --red-dark: #D91A37;
            --red-light: #FFF0F0;
            --bg: #F5F5F5;
            --card-bg: #FFFFFF;
            --text-primary: #333333;
            --text-secondary: #666666;
            --text-muted: #999999;
            --border: #EEEEEE;
            --shadow: 0 2px 12px rgba(0,0,0,0.08);
            --shadow-hover: 0 8px 25px rgba(0,0,0,0.12);
            --radius: 16px;
            --radius-sm: 10px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bg);
            color: var(--text-primary);
            overflow-x: hidden;
            padding-bottom: 80px;
        }

        /* ===== HEADER ===== */
        .header {
            position: sticky;
            top: 0;
            z-index: 100;
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border);
            padding: 0 20px;
        }

        .header-inner {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 60px;
            gap: 20px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 22px;
            font-weight: 700;
            color: var(--red-primary);
            cursor: pointer;
            flex-shrink: 0;
        }

        .logo-icon {
            width: 32px;
            height: 32px;
            background: var(--red-primary);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 18px;
        }

        .search-bar {
            flex: 1;
            max-width: 500px;
            position: relative;
        }

        .search-bar input {
            width: 100%;
            padding: 10px 40px 10px 40px;
            border: 2px solid var(--border);
            border-radius: 20px;
            font-size: 14px;
            font-family: inherit;
            background: var(--bg);
            transition: all 0.3s;
            outline: none;
        }

        .search-bar input:focus {
            border-color: var(--red-primary);
            background: white;
            box-shadow: 0 0 0 4px rgba(255,36,66,0.1);
        }

        .search-bar .search-icon {
            position: absolute;
            left: 14px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
            font-size: 16px;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-shrink: 0;
        }

        .btn {
            padding: 8px 20px;
            border: none;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 600;
            font-family: inherit;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .btn-primary {
            background: var(--red-primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--red-dark);
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(255,36,66,0.3);
        }

        .btn-outline {
            background: transparent;
            color: var(--text-primary);
            border: 2px solid var(--border);
        }

        .btn-outline:hover {
            border-color: var(--red-primary);
            color: var(--red-primary);
        }

        .btn-ghost {
            background: transparent;
            color: var(--text-secondary);
            padding: 8px 12px;
        }

        .btn-ghost:hover {
            background: var(--red-light);
            color: var(--red-primary);
        }

        .avatar-btn {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border: none;
            cursor: pointer;
            overflow: hidden;
            background: linear-gradient(135deg, #FF6B6B, #FF2442);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: 600;
            font-size: 14px;
        }

        .notification-badge {
            position: relative;
        }

        .notification-badge::after {
            content: '';
            position: absolute;
            top: -2px;
            right: -2px;
            width: 10px;
            height: 10px;
            background: var(--red-primary);
            border-radius: 50%;
            border: 2px solid white;
        }

        /* ===== TABS ===== */
        .tabs-container {
            background: white;
            border-bottom: 1px solid var(--border);
            overflow-x: auto;
            scrollbar-width: none;
        }

        .tabs-container::-webkit-scrollbar { display: none; }

        .tabs {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            gap: 0;
            padding: 0 20px;
        }

        .tab {
            padding: 14px 20px;
            font-size: 15px;
            font-weight: 500;
            color: var(--text-secondary);
            cursor: pointer;
            border-bottom: 3px solid transparent;
            transition: all 0.2s;
            white-space: nowrap;
            position: relative;
        }

        .tab:hover {
            color: var(--text-primary);
        }

        .tab.active {
            color: var(--red-primary);
            border-bottom-color: var(--red-primary);
            font-weight: 600;
        }

        /* ===== STORIES ===== */
        .stories-section {
            max-width: 1200px;
            margin: 16px auto;
            padding: 0 20px;
        }

        .stories {
            display: flex;
            gap: 16px;
            overflow-x: auto;
            padding: 10px 0;
            scrollbar-width: none;
        }

        .stories::-webkit-scrollbar { display: none; }

        .story {
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
            cursor: pointer;
        }

        .story-ring {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            padding: 3px;
            background: linear-gradient(135deg, var(--red-primary), #FF6B6B, #FFB347);
        }

        .story-ring.seen {
            background: #DDD;
        }

        .story-avatar {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 3px solid white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            background: var(--bg);
        }

        .story-name {
            font-size: 11px;
            color: var(--text-secondary);
            max-width: 64px;
            text-align: center;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        /* ===== MASONRY GRID ===== */
        .feed-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 10px 12px;
        }

        .masonry {
            columns: 2;
            column-gap: 12px;
        }

        @media (min-width: 768px) {
            .masonry { columns: 3; }
        }

        @media (min-width: 1024px) {
            .masonry { columns: 4; }
        }

        @media (min-width: 1280px) {
            .masonry { columns: 5; }
        }

        /* ===== CARD ===== */
        .card {
            break-inside: avoid;
            margin-bottom: 12px;
            background: var(--card-bg);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.3s ease;
            cursor: pointer;
            animation: fadeInUp 0.5s ease both;
        }

        .card:hover {
            box-shadow: var(--shadow-hover);
            transform: translateY(-3px);
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .card-image {
            width: 100%;
            display: block;
            position: relative;
            overflow: hidden;
        }

        .card-image-placeholder {
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            position: relative;
        }

        .card-image-placeholder::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 60px;
            background: linear-gradient(transparent, rgba(0,0,0,0.03));
        }

        .card-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: rgba(0,0,0,0.6);
            color: white;
            padding: 3px 10px;
            border-radius: 12px;
            font-size: 11px;
            font-weight: 500;
            backdrop-filter: blur(4px);
        }

        .card-badge.video {
            background: rgba(255,36,66,0.9);
        }

        .card-body {
            padding: 12px;
        }

        .card-title {
            font-size: 14px;
            font-weight: 600;
            line-height: 1.4;
            color: var(--text-primary);
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            margin-bottom: 8px;
        }

        .card-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 4px;
            margin-bottom: 8px;
        }

        .tag {
            font-size: 11px;
            color: var(--red-primary);
            background: var(--red-light);
            padding: 2px 8px;
            border-radius: 10px;
            font-weight: 500;
        }

        .card-footer {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .card-author {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .card-author-avatar {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 12px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .card-author-name {
            font-size: 12px;
            color: var(--text-muted);
            font-weight: 500;
        }

        .card-actions {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .like-btn {
            display: flex;
            align-items: center;
            gap: 3px;
            padding: 4px 8px;
            border: none;
            background: transparent;
            cursor: pointer;
            font-size: 12px;
            color: var(--text-muted);
            border-radius: 12px;
            transition: all 0.2s;
            font-family: inherit;
        }

        .like-btn:hover, .like-btn.liked {
            color: var(--red-primary);
            background: var(--red-light);
        }

        .like-btn.liked .heart {
            animation: heartBeat 0.4s ease;
        }

        @keyframes heartBeat {
            0% { transform: scale(1); }
            25% { transform: scale(1.3); }
            50% { transform: scale(0.95); }
            100% { transform: scale(1); }
        }

        /* ===== MODAL ===== */
        .modal-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.6);
            z-index: 200;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(4px);
            animation: fadeIn 0.2s ease;
        }

        .modal-overlay.active {
            display: flex;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal {
            background: white;
            border-radius: var(--radius);
            width: 90%;
            max-width: 800px;
            max-height: 90vh;
            overflow: hidden;
            display: flex;
            animation: slideUp 0.3s ease;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }

        @keyframes slideUp {
            from { transform: translateY(30px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-image {
            width: 50%;
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 80px;
            flex-shrink: 0;
        }

        .modal-content {
            width: 50%;
            display: flex;
            flex-direction: column;
        }

        .modal-header {
            padding: 16px 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .modal-author {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .modal-author-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .modal-author-info h4 {
            font-size: 14px;
            font-weight: 600;
        }

        .modal-author-info span {
            font-size: 12px;
            color: var(--text-muted);
        }

        .follow-btn {
            padding: 6px 18px;
            background: var(--red-primary);
            color: white;
            border: none;
            border-radius: 16px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            font-family: inherit;
            transition: all 0.2s;
        }

        .follow-btn:hover {
            background: var(--red-dark);
        }

        .follow-btn.following {
            background: var(--bg);
            color: var(--text-muted);
        }

        .modal-body {
            flex: 1;
            overflow-y: auto;
            padding: 16px 20px;
        }

        .modal-body h3 {
            font-size: 16px;
            font-weight: 700;
            margin-bottom: 10px;
            line-height: 1.4;
        }

        .modal-body p {
            font-size: 14px;
            line-height: 1.7;
            color: var(--text-secondary);
            margin-bottom: 12px;
        }

        .modal-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            margin-bottom: 16px;
        }

        .modal-tags .tag {
            font-size: 12px;
            padding: 4px 12px;
        }

        .comments-section {
            border-top: 1px solid var(--border);
            padding-top: 16px;
        }

        .comments-section h4 {
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 12px;
        }

        .comment {
            display: flex;
            gap: 10px;
            margin-bottom: 14px;
        }

        .comment-avatar {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 13px;
            color: white;
            flex-shrink: 0;
        }

        .comment-body {
            flex: 1;
        }

        .comment-body .name {
            font-size: 12px;
            font-weight: 600;
            margin-bottom: 2px;
        }

        .comment-body .text {
            font-size: 13px;
            color: var(--text-secondary);
            line-height: 1.5;
        }

        .comment-body .meta {
            font-size: 11px;
            color: var(--text-muted);
            margin-top: 4px;
            display: flex;
            gap: 12px;
        }

        .comment-body .meta span {
            cursor: pointer;
        }

        .comment-body .meta span:hover {
            color: var(--text-primary);
        }

        .modal-footer {
            padding: 12px 20px;
            border-top: 1px solid var(--border);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .modal-actions {
            display: flex;
            gap: 4px;
        }

        .action-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            border: none;
            background: transparent;
            cursor: pointer;
            font-size: 20px;
            border-radius: 50%;
            transition: all 0.2s;
        }

        .action-btn:hover {
            background: var(--bg);
        }

        .action-btn.liked {
            color: var(--red-primary);
        }

        .comment-input {
            flex: 1;
            padding: 10px 16px;
            border: 2px solid var(--border);
            border-radius: 20px;
            font-size: 13px;
            font-family: inherit;
            outline: none;
            transition: all 0.2s;
        }

        .comment-input:focus {
            border-color: var(--red-primary);
        }

        .send-btn {
            padding: 10px 16px;
            background: var(--red-primary);
            color: white;
            border: none;
            border-radius: 16px;
            font-size: 13px;
            font-weight: 600;
            cursor: pointer;
            font-family: inherit;
            transition: all 0.2s;
        }

        .send-btn:hover {
            background: var(--red-dark);
        }

        .close-modal {
            position: absolute;
            top: 16px;
            right: 16px;
            width: 36px;
            height: 36px;
            border: none;
            background: rgba(0,0,0,0.5);
            color: white;
            border-radius: 50%;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
            z-index: 10;
        }

        .close-modal:hover {
            background: rgba(0,0,0,0.7);
            transform: scale(1.1);
        }

        /* ===== CREATE POST MODAL ===== */
        .create-modal {
            max-width: 500px;
            flex-direction: column;
        }

        .create-modal .modal-content {
            width: 100%;
        }

        .create-header {
            padding: 16px 20px;
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .create-header h3 {
            font-size: 18px;
            font-weight: 700;
        }

        .create-body {
            padding: 20px;
        }

        .upload-area {
            border: 2px dashed var(--border);
            border-radius: var(--radius-sm);
            padding: 40px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            margin-bottom: 16px;
        }

        .upload-area:hover {
            border-color: var(--red-primary);
            background: var(--red-light);
        }

        .upload-area .icon {
            font-size: 48px;
            margin-bottom: 10px;
        }

        .upload-area p {
            color: var(--text-muted);
            font-size: 14px;
        }

        .form-group {
            margin-bottom: 16px;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 6px;
            color: var(--text-primary);
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 10px 14px;
            border: 2px solid var(--border);
            border-radius: var(--radius-sm);
            font-size: 14px;
            font-family: inherit;
            outline: none;
            transition: all 0.2s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            border-color: var(--red-primary);
            box-shadow: 0 0 0 4px rgba(255,36,66,0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 100px;
        }

        .create-footer {
            padding: 16px 20px;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }

        /* ===== BOTTOM NAV (MOBILE) ===== */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(255,255,255,0.95);
            backdrop-filter: blur(20px);
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-around;
            align-items: center;
            height: 60px;
            z-index: 100;
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 2px;
            cursor: pointer;
            padding: 6px 16px;
            border: none;
            background: transparent;
            font-family: inherit;
            transition: all 0.2s;
        }

        .nav-item .icon {
            font-size: 22px;
            color: var(--text-muted);
            transition: all 0.2s;
        }

        .nav-item .label {
            font-size: 10px;
            color: var(--text-muted);
            font-weight: 500;
            transition: all 0.2s;
        }

        .nav-item.active .icon,
        .nav-item.active .label {
            color: var(--red-primary);
        }

        .nav-item.create .icon {
            width: 40px;
            height: 30px;
            background: var(--red-primary);
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 768px) {
            .header-inner { gap: 10px; }
            .logo span { display: none; }
            .search-bar { max-width: none; }
            .btn span { display: none; }
            .modal {
                flex-direction: column;
                max-height: 95vh;
            }
            .modal-image {
                width: 100%;
                min-height: 250px;
            }
            .modal-content {
                width: 100%;
            }
        }

        @media (min-width: 769px) {
            .bottom-nav { display: none; }
        }

        @media (max-width: 768px) {
            body { padding-bottom: 70px; }
        }

        /* ===== SCROLLBAR ===== */
        ::-webkit-scrollbar {
            width: 6px;
        }

        ::-webkit-scrollbar-track {
            background: transparent;
        }

        ::-webkit-scrollbar-thumb {
            background: #CCC;
            border-radius: 3px;
        }

        ::-webkit-scrollbar-thumb:hover {
            background: #AAA;
        }

        /* ===== LOADING ===== */
        .loading {
            text-align: center;
            padding: 40px;
            color: var(--text-muted);
        }

        .loading .spinner {
            width: 36px;
            height: 36px;
            border: 3px solid var(--border);
            border-top-color: var(--red-primary);
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
            margin: 0 auto 12px;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* ===== TOAST ===== */
        .toast {
            position: fixed;
            bottom: 90px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            background: rgba(0,0,0,0.85);
            color: white;
            padding: 12px 24px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 500;
            z-index: 300;
            opacity: 0;
            transition: all 0.3s;
            pointer-events: none;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
    </style>
</head>
<body>

    <!-- HEADER -->
    <header class="header">
        <div class="header-inner">
            <div class="logo" onclick="scrollToTop()">
                <div class="logo-icon">📕</div>
                <span>RedNote</span>
            </div>
            <div class="search-bar">
                <span class="search-icon">🔍</span>
                <input type="text" placeholder="Поиск идей, вдохновения..." id="searchInput" oninput="filterPosts()">
            </div>
            <div class="header-actions">
                <button class="btn btn-ghost notification-badge" title="Уведомления">🔔</button>
                <button class="btn btn-primary" onclick="openCreateModal()">
                    <span>＋</span> <span>Создать</span>
                </button>
                <button class="avatar-btn" onclick="toggleProfile()">А</button>
            </div>
        </div>
    </header>

    <!-- TABS -->
    <div class="tabs-container">
        <div class="tabs" id="tabs">
            <div class="tab active" data-category="all" onclick="switchTab(this)">Рекомендации</div>
            <div class="tab" data-category="food" onclick="switchTab(this)">Еда</div>
            <div class="tab" data-category="travel" onclick="switchTab(this)">Путешествия</div>
            <div class="tab" data-category="fashion" onclick="switchTab(this)">Мода</div>
            <div class="tab" data-category="beauty" onclick="switchTab(this)">Красота</div>
            <div class="tab" data-category="fitness" onclick="switchTab(this)">Фитнес</div>
            <div class="tab" data-category="tech" onclick="switchTab(this)">Технологии</div>
            <div class="tab" data-category="art" onclick="switchTab(this)">Искусство</div>
            <div class="tab" data-category="home" onclick="switchTab(this)">Дом</div>
        </div>
    </div>

    <!-- STORIES -->
    <div class="stories-section">
        <div class="stories" id="stories"></div>
    </div>

    <!-- FEED -->
    <div class="feed-container">
        <div class="masonry" id="feed"></div>
    </div>

    <!-- POST DETAIL MODAL -->
    <div class="modal-overlay" id="postModal">
        <div class="modal" onclick="event.stopPropagation()">
            <button class="close-modal" onclick="closePostModal()">✕</button>
            <div class="modal-image" id="modalImage"></div>
            <div class="modal-content">
                <div class="modal-header">
                    <div class="modal-author">
                        <div class="modal-author-avatar" id="modalAvatar"></div>
                        <div class="modal-author-info">
                            <h4 id="modalAuthorName"></h4>
                            <span id="modalTime"></span>
                        </div>
                    </div>
                    <button class="follow-btn" id="followBtn" onclick="toggleFollow()">Подписаться</button>
                </div>
                <div class="modal-body">
                    <h3 id="modalTitle"></h3>
                    <p id="modalDescription"></p>
                    <div class="modal-tags" id="modalTags"></div>
                    <div class="comments-section">
                        <h4 id="commentsCount">Комментарии</h4>
                        <div id="commentsList"></div>
                    </div>
                </div>
                <div class="modal-footer">
                    <div class="modal-actions">
                        <button class="action-btn" id="modalLikeBtn" onclick="toggleModalLike()">🤍</button>
                        <button class="action-btn" onclick="showToast('Сохранено!')">🔖</button>
                        <button class="action-btn" onclick="showToast('Ссылка скопирована!')">🔗</button>
                    </div>
                    <input class="comment-input" placeholder="Написать комментарий..." id="commentInput" onkeypress="handleCommentKey(event)">
                    <button class="send-btn" onclick="addComment()">→</button>
                </div>
            </div>
        </div>
    </div>

    <!-- CREATE POST MODAL -->
    <div class="modal-overlay" id="createModal">
        <div class="modal create-modal" onclick="event.stopPropagation()">
            <div class="create-header">
                <h3>Создать публикацию</h3>
                <button class="close-modal" onclick="closeCreateModal()" style="position:static;background:transparent;color:var(--text-muted);font-size:24px;">✕</button>
            </div>
            <div class="create-body">
                <div class="upload-area" onclick="document.getElementById('fileInput').click()">
                    <div class="icon">📷</div>
                    <p>Нажмите для загрузки фото или видео</p>
                    <input type="file" id="fileInput" accept="image/*" hidden>
                </div>
                <div class="form-group">
                    <label>Заголовок</label>
                    <input type="text" placeholder="Дайте название вашей публикации..." id="newTitle">
                </div>
                <div class="form-group">
                    <label>Описание</label>
                    <textarea placeholder="Поделитесь своей историей..." id="newDescription"></textarea>
                </div>
                <div class="form-group">
                    <label>Теги (через запятую)</label>
                    <input type="text" placeholder="#мода, #стиль, #вдохновение" id="newTags">
                </div>
                <div class="form-group">
                    <label>Категория</label>
                    <input type="text" placeholder="Выберите категорию..." id="newCategory">
                </div>
            </div>
            <div class="create-footer">
                <button class="btn btn-outline" onclick="closeCreateModal()">Отмена</button>
                <button class="btn btn-primary" onclick="createPost()">Опубликовать</button>
            </div>
        </div>
    </div>

    <!-- BOTTOM NAV (MOBILE) -->
    <nav class="bottom-nav">
        <button class="nav-item active" onclick="setNavActive(this)">
            <span class="icon">🏠</span>
            <span class="label">Главная</span>
        </button>
        <button class="nav-item" onclick="setNavActive(this)">
            <span class="icon">🛍️</span>
            <span class="label">Магазин</span>
        </button>
        <button class="nav-item create" onclick="openCreateModal()">
            <span class="icon">＋</span>
            <span class="label"></span>
        </button>
        <button class="nav-item" onclick="setNavActive(this)">
            <span class="icon">💬</span>
            <span class="label">Чаты</span>
        </button>
        <button class="nav-item" onclick="setNavActive(this)">
            <span class="icon">👤</span>
            <span class="label">Профиль</span>
        </button>
    </nav>

    <!-- TOAST -->
    <div class="toast" id="toast"></div>

    <script>
        // ===== DATA =====
        const storyUsers = [
            { name: 'Ваша история', emoji: '➕', seen: false, isUser: true },
            { name: 'Мария', emoji: '👩', seen: false },
            { name: 'Алексей', emoji: '👨', seen: false },
            { name: 'Анна', emoji: '👩‍🦰', seen: false },
            { name: 'Дмитрий', emoji: '🧔', seen: true },
            { name: 'Елена', emoji: '👱‍♀️', seen: false },
            { name: 'Кирилл', emoji: '🧑', seen: true },
            { name: 'Ольга', emoji: '👩‍🦱', seen: false },
            { name: 'Иван', emoji: '👨‍🦲', seen: false },
            { name: 'София', emoji: '👧', seen: true },
        ];

        const posts = [
            {
                id: 1, category: 'food',
                title: 'Идеальный рецепт пасты карбонара 🍝',
                description: 'Сегодня делюсь своим секретным рецептом пасты карбонара! Ключ к успеху — использовать только желтки яиц и пекорино романо. Никаких сливок! Готовится всего за 20 минут.\n\nИнгредиенты:\n• 400г спагетти\n• 200г гуанчиале\n• 6 желтков\n• 100г пекорино\n• Свежемолотый перец',
                emoji: '🍝', bg: 'linear-gradient(135deg, #FFB347, #FF6B6B)',
                author: 'Мария К.', authorEmoji: '👩', authorBg: 'linear-gradient(135deg, #667eea, #764ba2)',
                tags: ['#паста', '#рецепт', '#итальянскаякухня', '#готовка'],
                likes: 2847, comments: [
                    { name: 'Алексей', emoji: '👨', bg: '#4ECDC4', text: 'Попробовал — получилось идеально! 🔥', time: '2ч' },
                    { name: 'Елена', emoji: '👱‍♀️', bg: '#F7DC6F', text: 'А можно заменить гуанчиале на бекон?', time: '1ч' },
                ],
                badge: null, time: '3 часа назад'
            },
            {
                id: 2, category: 'travel',
                title: 'Закат на Бали — это что-то невероятное 🌅',
                description: 'Танжунг-Беноа — лучшее место для встречи заката на Бали. Приходите за час до заката, берите кокос и наслаждайтесь моментом. Вход бесплатный!',
                emoji: '🌅', bg: 'linear-gradient(135deg, #a18cd1, #fbc2eb)',
                author: 'Дмитрий В.', authorEmoji: '🧔', authorBg: 'linear-gradient(135deg, #f093fb, #f5576c)',
                tags: ['#Бали', '#закат', '#путешествие', '#Индонезия'],
                likes: 5621, comments: [
                    { name: 'София', emoji: '👧', bg: '#BB8FCE', text: 'Мечтаю туда попасть! 😍', time: '5ч' },
                ],
                badge: null, time: '5 часов назад'
            },
            {
                id: 3, category: 'fashion',
                title: '10 базовых вещей для капсульного гардероба',
                description: 'Минимализм в одежде — это не скучно! Вот 10 вещей, которые создадут 30+ образов. Белая рубашка, чёрные брюки, бежевый тренч...',
                emoji: '👗', bg: 'linear-gradient(135deg, #a1c4fd, #c2e9fb)',
                author: 'Анна С.', authorEmoji: '👩‍🦰', authorBg: 'linear-gradient(135deg, #43e97b, #38f9d7)',
                tags: ['#мода', '#стиль', '#капсульныйгардероб', '#минимализм'],
                likes: 8934, comments: [
                    { name: 'Ольга', emoji: '👩‍🦱', bg: '#5DADE2', text: 'Спасибо! Очень полезно 💕', time: '30м' },
                    { name: 'Мария', emoji: '👩', bg: '#667eea', text: 'Где покупаешь базовые вещи?', time: '15м' },
                    { name: 'Кирилл', emoji: '🧑', bg: '#4ECDC4', text: 'Тренч — это база!', time: '10м' },
                ],
                badge: null, time: '1 час назад'
            },
            {
                id: 4, category: 'beauty',
                title: 'Моя утренняя skincare-рутина ✨',
                description: 'Уже год придерживаюсь этой рутины и кожа стала значительно лучше. Главное — регулярность и правильный подбор средств под свой тип кожи.',
                emoji: '✨', bg: 'linear-gradient(135deg, #FFECD2, #FCB69F)',
                author: 'Елена М.', authorEmoji: '👱‍♀️', authorBg: 'linear-gradient(135deg, #fa709a, #fee140)',
                tags: ['#уходзакожей', '#skincare', '#красота', '#рутина'],
                likes: 4230, comments: [
                    { name: 'Анна', emoji: '👩‍🦰', bg: '#43e97b', text: 'Какой тоник используешь?', time: '45м' },
                ],
                badge: 'Статья', time: '2 часа назад'
            },
            {
                id: 5, category: 'fitness',
                title: '30-дневный челлендж для пресса 💪',
                description: 'Каждый день — новое упражнение. Начни с 20 скручиваний и дойди до 100! Результат будет виден уже через 2 недели.',
                emoji: '💪', bg: 'linear-gradient(135deg, #43e97b, #38f9d7)',
                author: 'Кирилл Н.', authorEmoji: '🧑', authorBg: 'linear-gradient(135deg, #4facfe, #00f2fe)',
                tags: ['#фитнес', '#пресс', '#челлендж', '#тренировка'],
                likes: 12450, comments: [
                    { name: 'Иван', emoji: '👨‍🦲', bg: '#f093fb', text: 'Начинаю сегодня! 💪', time: '1ч' },
                    { name: 'Дмитрий', emoji: '🧔', bg: '#f5576c', text: 'Делал в прошлом месяце — результат огонь!', time: '3ч' },
                ],
                badge: 'Видео', time: '4 часа назад'
            },
            {
                id: 6, category: 'tech',
                title: 'Обзор нового MacBook Pro M3 💻',
                description: 'После месяца использования могу сказать — это лучший ноутбук для креативных профессионалов. Батарея держит 18 часов!',
                emoji: '💻', bg: 'linear-gradient(135deg, #667eea, #764ba2)',
                author: 'Иван П.', authorEmoji: '👨‍🦲', authorBg: 'linear-gradient(135deg, #a18cd1, #fbc2eb)',
                tags: ['#Apple', '#MacBook', '#обзор', '#технологии'],
                likes: 6789, comments: [
                    { name: 'Кирилл', emoji: '🧑', bg: '#43e97b', text: 'Стоит ли обновляться с M1?', time: '2ч' },
                ],
                badge: 'Видео', time: '6 часов назад'
            },
            {
                id: 7, category: 'art',
                title: 'Рисую акварелью каждый день — вот что получилось 🎨',
                description: '365 дней акварельных скетчей. Каждый день — один маленький рисунок. Это научило меня не бояться ошибок и получать удовольствие от процесса.',
                emoji: '🎨', bg: 'linear-gradient(135deg, #f093fb, #f5576c)',
                author: 'София Л.', authorEmoji: '👧', authorBg: 'linear-gradient(135deg, #FFB347, #FF6B6B)',
                tags: ['#акварель', '#скетч', '#арт', '#рисование'],
                likes: 15230, comments: [
                    { name: 'Елена', emoji: '👱‍♀️', bg: '#5DADE2', text: 'Невероятно красиво! 🥰', time: '40м' },
                    { name: 'Мария', emoji: '👩', bg: '#667eea', text: 'Вдохновила меня начать рисовать!', time: '20м' },
                    { name: 'Алексей', emoji: '👨', bg: '#4ECDC4', text: 'Какие краски используешь?', time: '10м' },
                ],
                badge: 'Статья', time: '8 часов назад'
            },
            {
                id: 8, category: 'home',
                title: 'Как я обустроила рабочий уголок в маленькой квартире 🏡',
                description: 'Квартира 35 кв.м, но это не повод отказываться от комфортного рабочего места. Делюсь лайфхаками по организации пространства.',
                emoji: '🏡', bg: 'linear-gradient(135deg, #ffecd2, #fcb69f)',
                author: 'Ольга Р.', authorEmoji: '👩‍🦱', authorBg: 'linear-gradient(135deg, #fa709a, #fee140)',
                tags: ['#интерьер', '#рабочееместо', '#маленькаяквартира', '#дизайн'],
                likes: 7890, comments: [
                    { name: 'Анна', emoji: '👩‍🦰', bg: '#43e97b', text: 'Где покупала стол?', time: '1ч' },
                ],
                badge: null, time: '12 часов назад'
            },
            {
                id: 9, category: 'food',
                title: 'Матча латте как в кофейне — рецепт дома 🍵',
                description: 'Всего 3 ингредиента: матча-порошок, овсяное молоко и немного мёда. Взбиваю венчиком — получается нежная пенка!',
                emoji: '🍵', bg: 'linear-gradient(135deg, #96e6a1, #d4fc79)',
                author: 'Мария К.', authorEmoji: '👩', authorBg: 'linear-gradient(135deg, #667eea, #764ba2)',
                tags: ['#матча', '#латте', '#рецепт', '#кофе'],
                likes: 3456, comments: [
                    { name: 'София', emoji: '👧', bg: '#BB8FCE', text: 'Обожаю матча! 💚', time: '3ч' },
                ],
                badge: null, time: '1 день назад'
            },
            {
                id: 10, category: 'travel',
                title: '10 мест в Грузии, которые нужно посетить 🇬🇪',
                description: 'Грузия — страна невероятной красоты и гостеприимства. Тбилиси, Казбеги, Сигнахи — каждый город уникален.',
                emoji: '🇬🇪', bg: 'linear-gradient(135deg, #ff9a9e, #fad0c4)',
                author: 'Алексей Т.', authorEmoji: '👨', authorBg: 'linear-gradient(135deg, #4facfe, #00f2fe)',
                tags: ['#Грузия', '#путешествие', '#Кавказ', '#Тбилиси'],
                likes: 9876, comments: [
                    { name: 'Дмитрий', emoji: '🧔', bg: '#f093fb', text: 'Был в прошлом году — хинкали лучшие!', time: '6ч' },
                    { name: 'Ольга', emoji: '👩‍🦱', bg: '#5DADE2', text: 'Сохранила себе! 📌', time: '4ч' },
                ],
                badge: 'Статья', time: '2 дня назад'
            },
            {
                id: 11, category: 'beauty',
                title: 'Тренды макияжа осень 2025 💄',
                description: 'Главные тренды сезона: «голые» губы, графичные стрелки и сияющая кожа. Минимум тонального крема, максимум ухода!',
                emoji: '💄', bg: 'linear-gradient(135deg, #fbc2eb, #a6c1ee)',
                author: 'Елена М.', authorEmoji: '👱‍♀️', authorBg: 'linear-gradient(135deg, #fa709a, #fee140)',
                tags: ['#макияж', '#тренды', '#осень2025', '#бьюти'],
                likes: 5678, comments: [],
                badge: null, time: '1 день назад'
            },
            {
                id: 12, category: 'fitness',
                title: 'Йога для начинающих: 5 простых поз 🧘',
                description: 'Начните утро с этих 5 поз — всего 15 минут, и вы почувствуете прилив энергии. Подходит абсолютно всем!',
                emoji: '🧘', bg: 'linear-gradient(135deg, #c2e9fb, #a1c4fd)',
                author: 'Анна С.', authorEmoji: '👩‍🦰', authorBg: 'linear-gradient(135deg, #43e97b, #38f9d7)',
                tags: ['#йога', '#начинающие', '#утро', '#здоровье'],
                likes: 11234, comments: [
                    { name: 'Иван', emoji: '👨‍🦲', bg: '#f093fb', text: 'Делаю каждое утро! Спасибо 🙏', time: '1д' },
                ],
                badge: 'Видео', time: '3 дня назад'
            },
            {
                id: 13, category: 'tech',
                title: 'Лучшие приложения для продуктивности в 2025 📱',
                description: 'Собрала топ-10 приложений, которые реально помогают успевать больше. Notion, Things 3, Forest — мои фавориты!',
                emoji: '📱', bg: 'linear-gradient(135deg, #4facfe, #00f2fe)',
                author: 'Кирилл Н.', authorEmoji: '🧑', authorBg: 'linear-gradient(135deg, #4facfe, #00f2fe)',
                tags: ['#приложения', '#продуктивность', '#топ', '#гаджеты'],
                likes: 4567, comments: [
                    { name: 'Елена', emoji: '👱‍♀️', bg: '#5DADE2', text: 'Notion — мой must have!', time: '8ч' },
                ],
                badge: 'Статья', time: '2 дня назад'
            },
            {
                id: 14, category: 'home',
                title: 'Домашние растения, которые невозможно убить 🌿',
                description: 'Сансевиерия, потос, замиокулькас — эти растения переживут всё! Идеальны для тех, кто забывает поливать.',
                emoji: '🌿', bg: 'linear-gradient(135deg, #56ab2f, #a8e6cf)',
                author: 'София Л.', authorEmoji: '👧', authorBg: 'linear-gradient(135deg, #FFB347, #FF6B6B)',
                tags: ['#растения', '#дом', '#зелень', '#интерьер'],
                likes: 6543, comments: [
                    { name: 'Ольга', emoji: '👩‍🦱', bg: '#5DADE2', text: 'У меня 15 сансевиерий 😅', time: '1д' },
                    { name: 'Алексей', emoji: '👨', bg: '#4ECDC4', text: 'Замокулькас — железное растение!', time: '20ч' },
                ],
                badge: null, time: '4 дня назад'
            },
            {
                id: 15, category: 'fashion',
                title: 'Как носить оверсайз и выглядеть стильно',
                description: 'Оверсайз — не значит бесформенный! Главный секрет — баланс: объёмный верх + узкий низ или наоборот.',
                emoji: '🧥', bg: 'linear-gradient(135deg, #e0c3fc, #8ec5fc)',
                author: 'Анна С.', authorEmoji: '👩‍🦰', authorBg: 'linear-gradient(135deg, #43e97b, #38f9d7)',
                tags: ['#оверсайз', '#стиль', '#мода', '#советы'],
                likes: 7654, comments: [],
                badge: null, time: '5 дней назад'
            },
            {
                id: 16, category: 'art',
                title: 'Цифровой арт на iPad — с чего начать? 🖌️',
                description: 'Procreate — лучший выбор для начинающих. Делюсь базовыми кистями и техникой рисования портретов.',
                emoji: '🖌️', bg: 'linear-gradient(135deg, #fa709a, #fee140)',
                author: 'Иван П.', authorEmoji: '👨‍🦲', authorBg: 'linear-gradient(135deg, #a18cd1, #fbc2eb)',
                tags: ['#digitalart', '#iPad', '#Procreate', '#арт'],
                likes: 3210, comments: [
                    { name: 'София', emoji: '👧', bg: '#BB8FCE', text: 'Какой Apple Pencil лучше?', time: '3д' },
                ],
                badge: 'Видео', time: '1 неделю назад'
            },
        ];

        // ===== STATE =====
        let currentCategory = 'all';
        let likedPosts = new Set();
        let currentPostId = null;
        let isFollowing = false;

        // ===== RENDER FUNCTIONS =====
        function renderStories() {
            const container = document.getElementById('stories');
            container.innerHTML = storyUsers.map(s => `
                <div class="story" onclick="${s.isUser ? 'openCreateModal()' : 'showToast(\'Истории ' + s.name + '\')'}">
                    <div class="story-ring ${s.seen ? 'seen' : ''}">
                        <div class="story-avatar">${s.emoji}</div>
                    </div>
                    <span class="story-name">${s.name}</span>
                </div>
            `).join('');
        }

        function renderPosts(filteredPosts) {
            const container = document.getElementById('feed');
            if (!filteredPosts) filteredPosts = getFilteredPosts();

            if (filteredPosts.length === 0) {
                container.innerHTML = '<div class="loading"><p>Ничего не найдено 😔</p></div>';
                return;
            }

            container.innerHTML = filteredPosts.map((post, i) => `
                <div class="card" onclick="openPostModal(${post.id})" style="animation-delay: ${i * 0.05}s">
                    <div class="card-image">
                        <div class="card-image-placeholder" style="background: ${post.bg}; height: ${180 + Math.random() * 80}px">
                            ${post.badge ? `<span class="card-badge ${post.badge === 'Видео' ? 'video' : ''}">${post.badge}</span>` : ''}
                            <span>${post.emoji}</span>
                        </div>
                    </div>
                    <div class="card-body">
                        <div class="card-title">${post.title}</div>
                        <div class="card-tags">
                            ${post.tags.slice(0, 2).map(t => `<span class="tag">${t}</span>`).join('')}
                        </div>
                        <div class="card-footer">
                            <div class="card-author">
                                <div class="card-author-avatar" style="background: ${post.authorBg}">${post.authorEmoji}</div>
                                <span class="card-author-name">${post.author}</span>
                            </div>
                            <button class="like-btn ${likedPosts.has(post.id) ? 'liked' : ''}" onclick="event.stopPropagation(); toggleLike(${post.id}, this)">
                                <span class="heart">${likedPosts.has(post.id) ? '❤️' : '🤍'}</span>
                                <span>${formatNumber(post.likes + (likedPosts.has(post.id) ? 1 : 0))}</span>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function getFilteredPosts() {
            let filtered = posts;
            if (currentCategory !== 'all') {
                filtered = posts.filter(p => p.category === currentCategory);
            }
            const search = document.getElementById('searchInput').value.toLowerCase().trim();
            if (search) {
                filtered = filtered.filter(p =>
                    p.title.toLowerCase().includes(search) ||
                    p.description.toLowerCase().includes(search) ||
                    p.tags.some(t => t.toLowerCase().includes(search)) ||
                    p.author.toLowerCase().includes(search)
                );
            }
            return filtered;
        }

        function formatNumber(num) {
            if (num >= 10000) return (num / 1000).toFixed(1) + 'K';
            if (num >= 1000) return (num / 1000).toFixed(1) + 'K';
            return num.toString();
        }

        // ===== EVENT HANDLERS =====
        function switchTab(el) {
            document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
            el.classList.add('active');
            currentCategory = el.dataset.category;
            renderPosts();
        }

        function filterPosts() {
            renderPosts();
        }

        function toggleLike(postId, btn) {
            if (likedPosts.has(postId)) {
                likedPosts.delete(postId);
            } else {
                likedPosts.add(postId);
            }
            renderPosts();
        }

        function openPostModal(postId) {
            const post = posts.find(p => p.id === postId);
            if (!post) return;
            currentPostId = postId;
            isFollowing = false;

            document.getElementById('modalImage').style.background = post.bg;
            document.getElementById('modalImage').innerHTML = `<span style="font-size:80px">${post.emoji}</span>`;
            document.getElementById('modalAvatar').style.background = post.authorBg;
            document.getElementById('modalAvatar').textContent = post.authorEmoji;
            document.getElementById('modalAuthorName').textContent = post.author;
            document.getElementById('modalTime').textContent = post.time;
            document.getElementById('modalTitle').textContent = post.title;
            document.getElementById('modalDescription').textContent = post.description;
            document.getElementById('modalTags').innerHTML = post.tags.map(t => `<span class="tag">${t}</span>`).join('');
            document.getElementById('commentsCount').textContent = `Комментарии (${post.comments.length})`;
            document.getElementById('modalLikeBtn').innerHTML = likedPosts.has(postId) ? '❤️' : '🤍';
            document.getElementById('modalLikeBtn').className = `action-btn ${likedPosts.has(postId) ? 'liked' : ''}`;
            document.getElementById('followBtn').textContent = 'Подписаться';
            document.getElementById('followBtn').className = 'follow-btn';

            renderComments(post);

            document.getElementById('postModal').classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function renderComments(post) {
            const list = document.getElementById('commentsList');
            if (post.comments.length === 0) {
                list.innerHTML = '<p style="font-size:13px;color:var(--text-muted);text-align:center;padding:20px;">Пока нет комментариев. Будьте первым! 💬</p>';
                return;
            }
            list.innerHTML = post.comments.map(c => `
                <div class="comment">
                    <div class="comment-avatar" style="background:${c.bg}">${c.emoji}</div>
                    <div class="comment-body">
                        <div class="name">${c.name}</div>
                        <div class="text">${c.text}</div>
                        <div class="meta">
                            <span>${c.time}</span>
                            <span>❤️ Нравится</span>
                            <span>Ответить</span>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function closePostModal() {
            document.getElementById('postModal').classList.remove('active');
            document.body.style.overflow = '';
            renderPosts();
        }

        function toggleModalLike() {
            if (currentPostId === null) return;
            const btn = document.getElementById('modalLikeBtn');
            if (likedPosts.has(currentPostId)) {
                likedPosts.delete(currentPostId);
                btn.innerHTML = '🤍';
                btn.className = 'action-btn';
            } else {
                likedPosts.add(currentPostId);
                btn.innerHTML = '❤️';
                btn.className = 'action-btn liked';
            }
        }

        function toggleFollow() {
            const btn = document.getElementById('followBtn');
            isFollowing = !isFollowing;
            if (isFollowing) {
                btn.textContent = 'Подписка ✓';
                btn.className = 'follow-btn following';
                showToast('Вы подписались! 🎉');
            } else {
                btn.textContent = 'Подписаться';
                btn.className = 'follow-btn';
                showToast('Подписка отменена');
            }
        }

        function handleCommentKey(e) {
            if (e.key === 'Enter') addComment();
        }

        function addComment() {
            const input = document.getElementById('commentInput');
            const text = input.value.trim();
            if (!text || currentPostId === null) return;

            const post = posts.find(p => p.id === currentPostId);
            post.comments.push({
                name: 'Вы',
                emoji: '🧑',
                bg: 'linear-gradient(135deg, #667eea, #764ba2)',
                text: text,
                time: 'сейчас'
            });

            input.value = '';
            document.getElementById('commentsCount').textContent = `Комментарии (${post.comments.length})`;
            renderComments(post);
            showToast('Комментарий добавлен! 💬');
        }

        // ===== CREATE POST =====
        function openCreateModal() {
            document.getElementById('createModal').classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeCreateModal() {
            document.getElementById('createModal').classList.remove('active');
            document.body.style.overflow = '';
        }

        function createPost() {
            const title = document.getElementById('newTitle').value.trim();
            const desc = document.getElementById('newDescription').value.trim();
            const tagsStr = document.getElementById('newTags').value.trim();
            const category = document.getElementById('newCategory').value.trim();

            if (!title) {
                showToast('Добавьте заголовок! ✏️');
                return;
            }

            const emojis = ['🌟', '💫', '🌸', '🍀', '🦋', '🌈', '🎯', '💎', '🔮', '🌺'];
            const bgs = [
                'linear-gradient(135deg, #FFB347, #FF6B6B)',
                'linear-gradient(135deg, #a18cd1, #fbc2eb)',
                'linear-gradient(135deg, #a1c4fd, #c2e9fb)',
                'linear-gradient(135deg, #FFECD2, #FCB69F)',
                'linear-gradient(135deg, #43e97b, #38f9d7)',
                'linear-gradient(135deg, #667eea, #764ba2)',
            ];

            const tags = tagsStr ? tagsStr.split(',').map(t => t.trim()).filter(t => t) : ['#новое'];

            const newPost = {
                id: Date.now(),
                category: category || 'all',
                title: title,
                description: desc || 'Моя новая публикация ✨',
                emoji: emojis[Math.floor(Math.random() * emojis.length)],
                bg: bgs[Math.floor(Math.random() * bgs.length)],
                author: 'Вы',
                authorEmoji: '🧑',
                authorBg: 'linear-gradient(135deg, #667eea, #764ba2)',
                tags: tags,
                likes: 0,
                comments: [],
                badge: null,
                time: 'только что'
            };

            posts.unshift(newPost);
            renderPosts();
            closeCreateModal();

            // Reset form
            document.getElementById('newTitle').value = '';
            document.getElementById('newDescription').value = '';
            document.getElementById('newTags').value = '';
            document.getElementById('newCategory').value = '';

            showToast('Публикация создана! 🎉');
            scrollToTop();
        }

        // ===== UTILS =====
        function setNavActive(el) {
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            el.classList.add('active');
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.textContent = message;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2500);
        }

        function scrollToTop() {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleProfile() {
            showToast('Профиль пользователя 👤');
        }

        // Close modals on overlay click
        document.getElementById('postModal').addEventListener('click', function(e) {
            if (e.target === this) closePostModal();
        });

        document.getElementById('createModal').addEventListener('click', function(e) {
            if (e.target === this) closeCreateModal();
        });

        // ESC key
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                closePostModal();
                closeCreateModal();
            }
        });

        // ===== INIT =====
        renderStories();
        renderPosts();
    </script>
</body>
</html>
