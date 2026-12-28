<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة ياسين للألعاب - Yassin Gaming Platform</title>
    <style>
        :root {
            --bg-color: #161625;
            --card-bg: #232338;
            --input-bg: #1a1a2e;
            --text-color: #ffffff;
            --muted-text: #a0a0b8;
            --accent-color: #00d2ff;
            --danger-color: #ff4b5c;
            --success-color: #4cd137;
            --gold-color: #ffd700;
            --border-color: rgba(255, 255, 255, 0.14);
            --btn-sec-bg: #363652;
            --cell-hover: #2f2f4a;
            --bg-photo: none;
            --bg-overlay: rgba(22, 22, 37, 0.88);
            --panel-opacity: 0.55;
            --rank-passed-line: #2563eb;
            --rank-pending-line: #64748b;
            --rank-current-glow: rgba(37, 99, 235, 0.16);
        }

        body.light-theme {
            --bg-color: #f0f2f8;
            --card-bg: #ffffff;
            --input-bg: #f8f9fc;
            --text-color: #161625;
            --muted-text: #5a5d72;
            --accent-color: #0088cc;
            --danger-color: #e63946;
            --success-color: #2b9348;
            --gold-color: #d97706;
            --border-color: rgba(0, 0, 0, 0.14);
            --btn-sec-bg: #e2e6f0;
            --cell-hover: #e6ecf5;
            --bg-overlay: rgba(240, 242, 248, 0.86);
            --rank-pending-line: #cbd5e1;
        }

        * {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin-top: 0;
            margin-right: 0;
            margin-bottom: 0;
            margin-left: 0;
            background-color: var(--bg-color);
            background-image: linear-gradient(var(--bg-overlay), var(--bg-overlay)), var(--bg-photo);
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: var(--text-color);
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            transition-property: background-color, color;
            transition-duration: 0.25s;
        }

        .global-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            padding-top: 12px;
            padding-right: 20px;
            padding-bottom: 0;
            padding-left: 20px;
            max-width: 1180px;
            width: 100%;
            margin-top: 0;
            margin-right: auto;
            margin-bottom: 0;
            margin-left: auto;
            flex-wrap: wrap;
            position: relative;
        }

        .top-right-group,
        .top-left-group {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
            position: relative;
        }

        .ctrl-pill-btn {
            background-color: rgba(35, 35, 56, var(--panel-opacity));
            color: var(--text-color);
            border-top: 1px solid var(--border-color);
            border-right: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
            border-left: 1px solid var(--border-color);
            border-radius: 999px;
            padding-top: 7px;
            padding-right: 14px;
            padding-bottom: 7px;
            padding-left: 14px;
            font-size: 0.85rem;
            font-weight: bold;
            cursor: pointer;
            transition-duration: 0.2s;
            backdrop-filter: blur(8px);
        }

        body.light-theme .ctrl-pill-btn {
            background-color: rgba(255, 255, 255, var(--panel-opacity));
        }

        .ctrl-pill-btn:hover {
            border-color: var(--accent-color);
            color: var(--accent-color);
        }

        .profile-top-wrapper {
            position: relative;
            display: none;
        }

        .profile-top-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background-color: var(--accent-color);
            color: #090910;
            border: none;
            border-radius: 999px;
            padding-top: 8px;
            padding-right: 16px;
            padding-bottom: 8px;
            padding-left: 16px;
            font-size: 0.9rem;
            font-weight: 800;
            cursor: pointer;
            box-shadow: 0 4px 14px rgba(0, 210, 255, 0.25);
        }

        body.light-theme .profile-top-btn {
            color: #ffffff;
        }

        .profile-popover,
        .leaderboard-popover {
            display: none;
            position: absolute;
            top: calc(100% + 8px);
            inset-inline-start: 0;
            width: 340px;
            max-width: calc(100vw - 32px);
            background-color: var(--card-bg);
            border-top: 1px solid var(--border-color);
            border-right: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
            border-left: 1px solid var(--border-color);
            border-radius: 14px;
            padding-top: 16px;
            padding-right: 16px;
            padding-bottom: 16px;
            padding-left: 16px;
            z-index: 90;
            box-shadow: 0 14px 32px rgba(0, 0, 0, 0.38);
        }

        .profile-popover.open,
        .leaderboard-popover.open {
            display: block;
        }

        .popover-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            margin-bottom: 10px;
            font-size: 0.86rem;
        }

        .popover-row input[type="range"] {
            width: 115px;
            accent-color: var(--accent-color);
            cursor: pointer;
        }

        .page-wrapper {
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            padding-top: 12px;
            padding-right: 16px;
            padding-bottom: 16px;
            padding-left: 16px;
        }

        .container {
            width: 100%;
            max-width: 1140px;
            background-color: transparent;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.25);
            border-top: 1px solid var(--border-color);
            border-right: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
            border-left: 1px solid var(--border-color);
            min-height: 680px;
            display: flex;
        }

        #auth-screen {
            width: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding-top: 32px;
            padding-right: 16px;
            padding-bottom: 32px;
            padding-left: 16px;
            background-color: rgba(35, 35, 56, var(--panel-opacity));
        }

        body.light-theme #auth-screen {
            background-color: rgba(255, 255, 255, var(--panel-opacity));
        }

        .brand-header {
            text-align: center;
            margin-bottom: 24px;
        }

        .brand-title {
            margin: 0;
            font-size: 2.1rem;
            letter-spacing: 1px;
            color: var(--accent-color);
        }

        .brand-subtitle {
            margin: 6px 0 0;
            color: var(--muted-text);
            font-size: 0.95rem;
        }

        .auth-box {
            background-color: var(--card-bg);
            padding: 28px;
            border-radius: 14px;
            width: 100%;
            max-width: 420px;
            border: 1px solid var(--border-color);
        }

        .auth-tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 20px;
        }

        .tab-btn {
            flex: 1;
            padding: 10px;
            border: 1px solid var(--border-color);
            background-color: transparent;
            color: var(--muted-text);
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.95rem;
        }

        .tab-btn.active {
            background-color: var(--accent-color);
            color: #ffffff;
            border-color: var(--accent-color);
        }

        body:not(.light-theme) .tab-btn.active {
            color: #0b0b14;
        }

        .form-group {
            margin-bottom: 14px;
            text-align: start;
        }

        input[type="text"],
        input[type="email"],
        input[type="password"] {
            width: 100%;
            padding: 12px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            background-color: var(--input-bg);
            color: var(--text-color);
            font-size: 0.95rem;
        }

        .password-wrapper {
            position: relative;
            display: flex;
            align-items: center;
        }

        html[dir="rtl"] .password-wrapper input { padding-left: 56px; }
        html[dir="ltr"] .password-wrapper input { padding-right: 56px; }

        .toggle-pass-btn {
            position: absolute;
            background: none;
            border: none;
            color: var(--muted-text);
            cursor: pointer;
            font-size: 0.85rem;
            padding: 4px 6px;
        }

        html[dir="rtl"] .toggle-pass-btn { left: 10px; }
        html[dir="ltr"] .toggle-pass-btn { right: 10px; }

        .pass-rules {
            font-size: 0.82rem;
            color: var(--muted-text);
            margin: 8px 0 0;
            padding: 0;
            list-style: none;
            line-height: 1.65;
        }

        .pass-rules li {
            display: flex;
            align-items: center;
            gap: 6px;
            margin-bottom: 4px;
        }

        .pass-rule-icon {
            font-weight: bold;
            font-size: 0.9rem;
            min-width: 16px;
            text-align: center;
        }

        .pass-rules li.rule-ok { color: var(--success-color); font-weight: 600; }
        .pass-rules li.rule-bad { color: var(--muted-text); }
        .pass-rules li.rule-bad .pass-rule-icon { color: var(--danger-color); }

        .checkbox-group {
            display: flex;
            align-items: flex-start;
            gap: 8px;
            margin-bottom: 14px;
            font-size: 0.86rem;
            color: var(--muted-text);
            line-height: 1.5;
        }

        .checkbox-group input[type="checkbox"] {
            width: 18px;
            height: 18px;
            margin-top: 2px;
            accent-color: var(--accent-color);
            cursor: pointer;
            flex-shrink: 0;
        }

        .inline-link-btn {
            background: none;
            border: none;
            color: var(--accent-color);
            padding: 0;
            font-size: inherit;
            cursor: pointer;
            text-decoration: underline;
        }

        .forgot-row { display: flex; justify-content: flex-start; margin-bottom: 12px; }
        .guest-box { margin-top: 14px; padding-top: 14px; border-top: 1px solid var(--border-color); }

        .error-msg { color: var(--danger-color); font-size: 0.85rem; margin-bottom: 10px; min-height: 18px; font-weight: 600; }
        .info-msg { color: var(--success-color); font-size: 0.85rem; margin-bottom: 10px; min-height: 18px; font-weight: 600; }

        .btn {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.98rem;
            font-weight: bold;
            transition-duration: 0.2s;
            width: 100%;
            margin-bottom: 10px;
        }

        .btn-sm { padding: 8px 12px; font-size: 0.85rem; margin-bottom: 6px; }
        .btn-primary { background-color: var(--accent-color); color: #ffffff; }
        body:not(.light-theme) .btn-primary { color: #090910; }
        .btn-secondary { background-color: var(--btn-sec-bg); color: var(--text-color); }
        .btn-danger { background-color: var(--danger-color); color: #ffffff; }
        .btn:hover { opacity: 0.9; transform: translateY(-1px); }
        .btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

        #app-screen { display: none; flex-direction: row; width: 100%; }

        .sidebar {
            width: 28%;
            background-color: rgba(26, 26, 46, var(--panel-opacity));
            backdrop-filter: blur(8px);
            padding: 20px;
            border-inline-end: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            overflow-y: auto;
        }

        body.light-theme .sidebar { background-color: rgba(255, 255, 255, var(--panel-opacity)); }

        .center-panel {
            width: 72%;
            background-color: rgba(22, 22, 37, var(--panel-opacity));
            backdrop-filter: blur(6px);
            display: flex;
            flex-direction: column;
            min-width: 0;
        }

        body.light-theme .center-panel { background-color: rgba(240, 242, 248, var(--panel-opacity)); }

        #profile-section { display: flex; flex-direction: column; align-items: center; text-align: center; width: 100%; }
        #profile-section.hidden { display: none !important; }

        .profile-pic {
            width: 64px;
            height: 64px;
            border-radius: 50%;
            background-color: var(--accent-color);
            color: #090910;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            font-weight: bold;
            margin-bottom: 10px;
        }

        body.light-theme .profile-pic { color: #ffffff; }
        .profile-name-row { display: inline-flex; align-items: center; justify-content: center; gap: 6px; margin: 0 0 4px; cursor: pointer; padding: 2px 8px; border-radius: 8px; }
        .profile-name { margin: 0; font-size: 1.08rem; }

        .vip-inline-badge {
            display: none;
            background: linear-gradient(135deg, #ffd700, #ff9f1c);
            color: #14141f;
            font-size: 0.72rem;
            font-weight: 800;
            padding: 2px 7px;
            border-radius: 999px;
        }

        .vip-inline-badge.active { display: inline-flex; align-items: center; gap: 3px; }
        .pencil-edit-btn { background: none; border: none; color: var(--accent-color); cursor: pointer; font-size: 1rem; padding: 2px 4px; }
        .profile-sub { margin: 0 0 10px; font-size: 0.85rem; color: var(--muted-text); direction: ltr; }

        .coins-badge,
        .points-badge,
        .rank-badge {
            padding: 7px 12px;
            border-radius: 20px;
            font-size: 0.88rem;
            font-weight: bold;
            margin-bottom: 8px;
            text-align: center;
            width: 100%;
        }

        .coins-badge { background-color: rgba(255, 215, 0, 0.14); border: 1px solid rgba(255, 215, 0, 0.45); color: var(--gold-color); }
        .points-badge { background-color: rgba(0, 210, 255, 0.14); border: 1px solid rgba(0, 210, 255, 0.45); color: var(--accent-color); }
        .rank-badge { background-color: rgba(76, 209, 55, 0.14); border: 1px solid rgba(76, 209, 55, 0.45); color: var(--success-color); cursor: pointer; }

        .promo-banner {
            background-color: rgba(255, 215, 0, 0.12);
            border: 1px solid rgba(255, 215, 0, 0.45);
            color: var(--gold-color);
            padding: 8px 12px;
            border-radius: 10px;
            font-size: 0.82rem;
            font-weight: bold;
            text-align: center;
            margin-bottom: 10px;
            display: none;
        }

        .edit-name-box { width: 100%; margin-top: 4px; margin-bottom: 10px; text-align: start; }
        .edit-name-actions { display: flex; gap: 6px; margin-top: 6px; }
        .divider { width: 100%; border: none; border-top: 1px solid var(--border-color); margin: 12px 0; }
        label { display: block; margin-bottom: 6px; font-size: 0.86rem; color: var(--muted-text); }

        select {
            width: 100%;
            padding: 9px;
            margin-bottom: 12px;
            border-radius: 8px;
            background-color: var(--input-bg);
            color: var(--text-color);
            border: 1px solid var(--border-color);
            font-size: 0.9rem;
        }

        .win-rule-badge { font-size: 0.84rem; color: var(--accent-color); margin-bottom: 12px; text-align: center; font-weight: bold; line-height: 1.5; }

        .hub-panel { padding: 24px; overflow-y: auto; display: flex; flex-direction: column; gap: 22px; }
        .hub-header h2 { margin: 0 0 6px; font-size: 1.45rem; color: var(--accent-color); }
        .hub-header p { margin: 0; color: var(--muted-text); font-size: 0.9rem; }

        .hub-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(215px, 1fr)); gap: 14px; }

        .game-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 14px;
            padding: 18px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 12px;
            transition-duration: 0.2s;
        }

        .game-card.playable:hover { transform: translateY(-3px); border-color: var(--accent-color); }
        .game-card.coming-soon { opacity: 0.95; border-style: dashed; min-height: 175px; }
        .game-card-top { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
        .game-icon { font-size: 1.5rem; font-weight: bold; color: var(--accent-color); }

        .heart-btn {
            background: transparent;
            border: 1px solid var(--border-color);
            border-radius: 999px;
            width: 34px;
            height: 34px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 1.05rem;
            color: var(--muted-text);
            transition-duration: 0.15s;
        }

        .heart-btn:hover { transform: scale(1.08); border-color: var(--danger-color); }
        .heart-btn.active { color: #ff2e4c; border-color: rgba(255, 46, 76, 0.55); background-color: rgba(255, 46, 76, 0.14); }

        .tag-live { background-color: rgba(76, 209, 55, 0.16); color: var(--success-color); border: 1px solid rgba(76, 209, 55, 0.45); padding: 3px 10px; border-radius: 999px; font-size: 0.75rem; font-weight: bold; }
        .tag-soon { background-color: rgba(255, 215, 0, 0.14); color: var(--gold-color); border: 1px solid rgba(255, 215, 0, 0.45); padding: 6px 14px; border-radius: 999px; font-size: 0.85rem; font-weight: bold; }

        .soon-body { display: flex; flex-direction: column; align-items: center; text-align: center; }
        .soon-title { margin: 10px 0 4px; font-size: 1rem; font-weight: bold; color: var(--text-color); }
        .game-card h3 { margin: 8px 0 6px; font-size: 1.1rem; }
        .game-card p { margin: 0; font-size: 0.84rem; color: var(--muted-text); line-height: 1.5; }

        .missions-box { background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 14px; padding: 18px; }
        .missions-header { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 12px; flex-wrap: wrap; }
        .missions-header h3 { margin: 0; font-size: 1.1rem; color: var(--accent-color); }
        .missions-list { display: flex; flex-direction: column; gap: 10px; }
        .mission-card { background-color: var(--input-bg); border: 1px solid var(--border-color); border-radius: 10px; padding: 12px 14px; display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
        .mission-title { font-weight: bold; font-size: 0.92rem; margin-bottom: 4px; }
        .mission-reward { color: var(--gold-color); font-weight: bold; font-size: 0.84rem; }

        .leaderboard-header { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
        .leaderboard-header h3 { margin: 0; font-size: 1.05rem; color: var(--gold-color); }
        .leaderboard-table { width: 100%; border-collapse: collapse; font-size: 0.84rem; }
        .leaderboard-table th, .leaderboard-table td { padding: 8px 6px; text-align: start; border-bottom: 1px solid var(--border-color); }
        .leaderboard-table th { color: var(--muted-text); font-size: 0.78rem; }
        .leaderboard-table tr.current-user-row { background-color: rgba(0, 210, 255, 0.12); font-weight: bold; }
        .rank-pos-badge { display: inline-flex; align-items: center; justify-content: center; min-width: 24px; height: 24px; border-radius: 50%; font-weight: bold; font-size: 0.78rem; background-color: var(--btn-sec-bg); }
        .rank-pos-1 { background-color: rgba(255, 215, 0, 0.25); color: var(--gold-color); border: 1px solid var(--gold-color); }
        .rank-pos-2 { background-color: rgba(192, 192, 192, 0.22); color: #d1d5db; border: 1px solid #9ca3af; }
        .rank-pos-3 { background-color: rgba(205, 127, 50, 0.22); color: #f59e0b; border: 1px solid #d97706; }

        .scoreboard { display: flex; justify-content: space-between; gap: 10px; width: 100%; max-width: 420px; margin-bottom: 14px; background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 10px; padding: 10px 14px; font-size: 0.88rem; font-weight: bold; }
        .score-item { flex: 1; text-align: center; }
        .main-content { padding: 24px; display: none; flex-direction: column; align-items: center; justify-content: center; overflow-y: auto; }
        #status { margin: 0 0 14px; font-size: 1.3rem; text-align: center; }
        .board { display: grid; gap: 8px; width: 100%; max-width: 400px; aspect-ratio: 1 / 1; padding: 8px; border-radius: 14px; background-color: var(--card-bg); background-image: linear-gradient(rgba(22, 22, 37, 0.72), rgba(22, 22, 37, 0.72)), var(--xoro-board-bg, none); background-size: cover; background-position: center; }
        .cell { background-color: rgba(26, 26, 46, 0.86); border: 1px solid var(--border-color); border-radius: 10px; display: flex; align-items: center; justify-content: center; font-weight: bold; cursor: pointer; user-select: none; }
        body.light-theme .cell { background-color: rgba(248, 249, 252, 0.88); }
        .cell:hover { background-color: var(--cell-hover); }
        .cell.x { color: var(--danger-color); }
        .cell.o { color: var(--accent-color); }
        .game-actions { display: flex; gap: 12px; margin-top: 20px; width: 100%; max-width: 400px; justify-content: center; }
        .game-actions .btn { margin-bottom: 0; flex: 1; }

        #chess-section { padding: 24px; display: none; flex-direction: column; align-items: center; gap: 14px; overflow-y: auto; }
        .chess-board-frame { width: 100%; max-width: 460px; padding: 10px; border-radius: 12px; background-color: var(--card-bg); background-image: linear-gradient(rgba(22, 22, 37, 0.65), rgba(22, 22, 37, 0.65)), var(--chess-board-bg, none); background-size: cover; background-position: center; border: 1px solid var(--border-color); }
        .chess-board { display: grid; grid-template-columns: repeat(8, 1fr); grid-template-rows: repeat(8, 1fr); width: 100%; aspect-ratio: 1 / 1; border: 2px solid var(--border-color); border-radius: 8px; overflow: hidden; }
        .chess-sq { display: flex; align-items: center; justify-content: center; font-size: clamp(1.4rem, 4vw, 2.3rem); cursor: pointer; user-select: none; position: relative; }
        .chess-sq.light { background-color: rgba(232, 222, 200, 0.92); color: #1f2430; }
        .chess-sq.dark { background-color: rgba(107, 142, 110, 0.92); color: #11161f; }
        .chess-sq.selected { outline: 3px solid var(--accent-color); outline-offset: -3px; }
        .chess-sq.legal::after { content: ""; width: 28%; height: 28%; border-radius: 50%; background-color: rgba(0, 210, 255, 0.6); }
        .chess-sq.last-move { box-shadow: inset 0 0 0 3px rgba(255, 215, 0, 0.75); }
        .chess-sq.in-check { background-color: #ef4444 !important; color: #ffffff !important; box-shadow: inset 0 0 0 3px #991b1b; }

        #coming-soon-section { padding: 24px; display: none; flex-direction: column; flex: 1; }
        .empty-game-stage { flex: 1; min-height: 440px; border: 2px dashed var(--border-color); border-radius: 16px; background-color: var(--card-bg); display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; gap: 12px; padding: 24px; }
        .empty-game-title { margin: 0; font-size: 1.6rem; color: var(--gold-color); }

        .store-panel { padding: 24px; overflow-y: auto; display: none; }
        .store-header { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 16px; flex-wrap: wrap; }
        .store-feedback { min-height: 22px; margin-bottom: 14px; font-size: 0.92rem; font-weight: bold; }
        .store-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(205px, 1fr)); gap: 14px; }
        .product-card { background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 12px; padding: 14px; display: flex; flex-direction: column; justify-content: space-between; gap: 10px; }
        .product-thumb { width: 100%; height: 92px; object-fit: cover; border-radius: 8px; border: 1px solid var(--border-color); }
        .product-badge { font-size: 1.4rem; font-weight: bold; color: var(--accent-color); }
        .product-price { color: var(--gold-color); font-weight: bold; font-size: 0.92rem; }
        .store-actions { display: flex; flex-direction: column; gap: 6px; }

        footer { background-color: rgba(26, 26, 46, var(--panel-opacity)); border-top: 1px solid var(--border-color); padding: 14px 20px; text-align: center; font-size: 0.88rem; color: var(--muted-text); backdrop-filter: blur(8px); }
        body.light-theme footer { background-color: rgba(255, 255, 255, var(--panel-opacity)); }
        .footer-links { margin-top: 6px; }
        .footer-links button { background: none; border: none; color: var(--accent-color); cursor: pointer; font-size: 0.88rem; text-decoration: underline; }

        .modal-backdrop { display: none; position: fixed; inset: 0; background: rgba(0, 0, 0, 0.7); justify-content: center; align-items: center; padding: 16px; z-index: 100; }
        .modal-backdrop.open { display: flex; }
        .modal-card { background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 14px; max-width: 520px; width: 100%; padding: 24px; line-height: 1.7; max-height: 86vh; overflow-y: auto; }
        .modal-card h2 { margin-top: 0; color: var(--accent-color); }
        .rank-modal-header { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 12px; }
        .rank-ladder { display: flex; flex-direction: column; }
        .rank-ladder-row { display: flex; align-items: stretch; gap: 14px; padding: 10px 14px; border-radius: 12px; }
        .rank-ladder-row.current { background: var(--rank-current-glow); box-shadow: inset 0 0 0 1px rgba(37, 99, 235, 0.35); }
        .rank-node-col { display: flex; flex-direction: column; align-items: center; width: 24px; flex-shrink: 0; }
        .rank-dot { width: 14px; height: 14px; border-radius: 50%; background: var(--rank-pending-line); margin-top: 4px; z-index: 2; }
        .rank-ladder-row.passed .rank-dot { background: var(--rank-passed-line); }
        .rank-ladder-row.current .rank-dot { width: 18px; height: 18px; background: #ffffff; border: 4px solid var(--rank-passed-line); box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.25); }
        .rank-connector { width: 4px; flex: 1; min-height: 28px; background: var(--rank-pending-line); margin-top: 4px; border-radius: 999px; }
        .rank-connector.passed { background: var(--rank-passed-line); }
        .rank-row-info { flex: 1; display: flex; justify-content: space-between; align-items: center; gap: 10px; }
        .rank-row-title { font-weight: 700; font-size: 0.96rem; }
        .rank-row-range { font-size: 0.82rem; color: var(--muted-text); direction: ltr; }
        .confirm-actions { display: flex; gap: 10px; margin-top: 16px; }
        .confirm-actions .btn { margin-bottom: 0; flex: 1; }

        @media (max-width: 992px) {
            #app-screen { flex-direction: column; }
            .sidebar, .center-panel { width: 100%; border: none; border-bottom: 1px solid var(--border-color); }
        }
    </style>
</head>
<body>

<div class="global-controls">
    <div class="top-right-group">
        <div class="profile-top-wrapper" id="profile-top-wrapper">
            <button type="button" class="profile-top-btn" id="top-profile-btn">
                <span>👤</span>
                <span id="top-profile-name">اللاعب</span>
                <span>▾</span>
            </button>
            <div class="profile-popover" id="profile-popover">
                <div class="popover-row">
                    <strong id="popover-name">اللاعب</strong>
                    <span class="vip-inline-badge" id="vip-badge-el">★ VIP</span>
                </div>
                <div class="popover-row" style="color: var(--muted-text); direction: ltr;">
                    <span id="popover-email"></span>
                </div>
                <hr class="divider">
                <div class="popover-row">
                    <span data-i18n="opacityLabel">الشفافية</span>
                    <input type="range" id="panel-opacity-slider" min="0.25" max="1" step="0.05" value="0.55">
                </div>
                <button type="button" class="btn btn-secondary btn-sm" id="theme-toggle-btn">☀️ الوضع الفاتح</button>
                <button type="button" class="btn btn-secondary btn-sm" id="lang-toggle-btn">🌐 English</button>
                <button type="button" class="btn btn-danger btn-sm" id="logout-btn" style="margin-bottom:0;" data-i18n="logoutBtn">تسجيل الخروج</button>
            </div>
        </div>

        <button type="button" class="ctrl-pill-btn" id="rank-ladder-open-btn">🏅 تصنيف اللعبة</button>

        <button type="button" class="ctrl-pill-btn" id="leaderboard-toggle-btn">🏆 لوحة الصدارة</button>
        <div class="leaderboard-popover" id="leaderboard-popover">
            <div class="leaderboard-header">
                <h3>🏆 <span data-i18n="globalLeaderboardTitle">لوحة الصدارة</span></h3>
                <button type="button" class="btn btn-secondary btn-sm" id="refresh-leaderboard-btn" style="width: auto; margin: 0;" data-i18n="refreshLeaderboard">تحديث</button>
            </div>
            <table class="leaderboard-table" style="margin-top: 8px;">
                <thead>
                    <tr>
                        <th data-i18n="lbColRank">#</th>
                        <th data-i18n="lbColPlayer">اللاعب</th>
                        <th data-i18n="lbColTier">التصنيف</th>
                        <th data-i18n="lbColPoints">النقاط</th>
                    </tr>
                </thead>
                <tbody id="global-leaderboard-body">
                    <tr><td colspan="4" style="text-align: center; color: var(--muted-text);" data-i18n="lbLoading">جاري التحميل...</td></tr>
                </tbody>
            </table>
        </div>
    </div>

    <div class="top-left-group" id="auth-quick-controls">
        <button type="button" class="ctrl-pill-btn" id="auth-theme-toggle-btn">☀️ الوضع الفاتح</button>
        <button type="button" class="ctrl-pill-btn" id="auth-lang-toggle-btn">🌐 English</button>
    </div>
</div>

<div class="page-wrapper">
    <div class="container">
        <datalist id="gmail-suggestions"></datalist>

        <div id="auth-screen">
            <div class="brand-header">
                <h1 class="brand-title" data-i18n="brandTitle">منصة ياسين للألعاب - Yassin Gaming Platform</h1>
                <p class="brand-subtitle" data-i18n="brandSubtitle">سجّل دخولك للوصول إلى مكتبة الألعاب وبدء التحدي</p>
            </div>

            <div class="auth-box">
                <div class="auth-tabs">
                    <button type="button" class="tab-btn active" id="tab-signup" data-i18n="tabSignup">إنشاء حساب</button>
                    <button type="button" class="tab-btn" id="tab-login" data-i18n="tabLogin">دخول</button>
                </div>

                <div id="auth-error" class="error-msg"></div>
                <div id="auth-info" class="info-msg"></div>

                <form id="signup-form" novalidate autocomplete="on">
                    <div class="form-group">
                        <input type="text" id="signup-name" name="name" autocomplete="name" data-i18n-placeholder="placeholderName" placeholder="الاسم">
                    </div>
                    <div class="form-group">
                        <input type="email" id="signup-email" name="email" list="gmail-suggestions" autocomplete="email username" data-i18n-placeholder="placeholderEmail" placeholder="البريد الإلكتروني (مثال: name@gmail.com)">
                    </div>
                    <div class="form-group">
                        <div class="password-wrapper">
                            <input type="password" id="signup-password" name="new-password" autocomplete="new-password" data-i18n-placeholder="placeholderPassword" placeholder="كلمة المرور">
                            <button type="button" class="toggle-pass-btn" data-target="signup-password">إظهار</button>
                        </div>
                        <ul class="pass-rules" id="signup-pass-rules">
                            <li data-rule="eng" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleEngOnly">حروف إنجليزية فقط (بدون حروف عربية).</span></li>
                            <li data-rule="upper" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleUpper">تحتوي على حرف كبير واحد على الأقل (A–Z).</span></li>
                            <li data-rule="lowernum" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleLowerNum">تحتوي على حرف صغير واحد على الأقل (a–z) ورقم واحد على الأقل (0–9).</span></li>
                            <li data-rule="len8" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleLen8">8 أحرف على الأقل.</span></li>
                        </ul>
                    </div>
                    <div class="form-group">
                        <div class="password-wrapper">
                            <input type="password" id="signup-confirm" name="confirm-password" autocomplete="new-password" data-i18n-placeholder="placeholderConfirm" placeholder="تأكيد كلمة المرور">
                            <button type="button" class="toggle-pass-btn" data-target="signup-confirm">إظهار</button>
                        </div>
                    </div>

                    <div class="checkbox-group">
                        <input type="checkbox" id="signup-agree">
                        <label for="signup-agree" style="margin: 0; cursor: pointer;">
                            <span data-i18n="agreePrefix">أوافق على</span> <button type="button" class="inline-link-btn open-privacy-btn" data-i18n="termsLink">الشروط والسياسات</button> <span data-i18n="agreeSuffix">الخاصة بالمنصة.</span>
                        </label>
                    </div>

                    <button type="submit" class="btn btn-primary" id="signup-submit-btn" data-i18n="tabSignup">إنشاء حساب</button>

                    <div class="guest-box">
                        <div class="form-group">
                            <input type="text" id="guest-name" name="guest-name" autocomplete="off" data-i18n-placeholder="placeholderGuest" placeholder="اسم الضيف (حروف إنجليزية وأرقام فقط، بدون علامات)">
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="guest-agree">
                            <label for="guest-agree" style="margin: 0; cursor: pointer;">
                                <span data-i18n="agreePrefix">أوافق على</span> <button type="button" class="inline-link-btn open-privacy-btn" data-i18n="termsLink">الشروط والسياسات</button> <span data-i18n="agreeSuffix">الخاصة بالمنصة.</span>
                            </label>
                        </div>
                        <button type="button" class="btn btn-secondary" id="anon-btn" data-i18n="guestBtn">دخول كضيف</button>
                    </div>
                </form>

                <form id="login-form" novalidate autocomplete="on" style="display: none;">
                    <div class="form-group">
                        <input type="email" id="login-email" name="email" list="gmail-suggestions" autocomplete="email username" data-i18n-placeholder="placeholderEmail" placeholder="البريد الإلكتروني (مثال: name@gmail.com)">
                    </div>
                    <div class="form-group">
                        <div class="password-wrapper">
                            <input type="password" id="login-password" name="password" autocomplete="current-password" data-i18n-placeholder="placeholderPassword" placeholder="كلمة المرور">
                            <button type="button" class="toggle-pass-btn" data-target="login-password">إظهار</button>
                        </div>
                        <ul class="pass-rules" id="login-pass-rules">
                            <li data-rule="eng" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleEngOnly">حروف إنجليزية فقط (بدون حروف عربية).</span></li>
                            <li data-rule="upper" class="rule-bad"><span class="pass-rule-icon">✗</span><span data-i18n="ruleUpper">تحتوي على حرف كبير واحد على الأقل (A–Z).</span></li>
                        </ul>
                    </div>

                    <div class="forgot-row">
                        <button type="button" class="inline-link-btn" id="forgot-pass-btn" data-i18n="forgotPass">نسيت كلمة المرور؟ استرجاع عبر البريد</button>
                    </div>

                    <div class="checkbox-group">
                        <input type="checkbox" id="login-agree">
                        <label for="login-agree" style="margin: 0; cursor: pointer;">
                            <span data-i18n="agreePrefix">أوافق على</span> <button type="button" class="inline-link-btn open-privacy-btn" data-i18n="termsLink">الشروط والسياسات</button> <span data-i18n="agreeSuffix">الخاصة بالمنصة.</span>
                        </label>
                    </div>

                    <button type="submit" class="btn btn-primary" id="login-submit-btn" data-i18n="tabLogin">دخول</button>
                </form>
            </div>
        </div>

        <div id="app-screen">
            <aside class="sidebar">
                <div id="profile-section">
                    <div class="profile-pic" id="initials">X</div>
                    <div class="profile-name-row" id="edit-name-trigger" title="تعديل الاسم">
                        <h3 class="profile-name" id="username">اللاعب</h3>
                        <button type="button" class="pencil-edit-btn" id="edit-name-pencil-btn" aria-label="تعديل الاسم">✏️</button>
                    </div>
                    <p class="profile-sub" id="user-email"></p>

                    <div class="edit-name-box" id="edit-name-box" style="display: none;">
                        <input type="text" id="new-name-input" data-i18n-placeholder="placeholderNewName" placeholder="اكتب الاسم الجديد">
                        <div id="profile-msg" class="error-msg" style="min-height: 16px; margin-top: 6px;"></div>
                        <div class="edit-name-actions">
                            <button type="button" class="btn btn-primary btn-sm" id="save-name-btn" style="margin: 0;" data-i18n="save">حفظ</button>
                            <button type="button" class="btn btn-secondary btn-sm" id="cancel-name-btn" style="margin: 0;" data-i18n="cancel">إلغاء</button>
                        </div>
                    </div>
                </div>

                <div class="coins-badge">💵 <span data-i18n="balanceLabel">الرصيد:</span> <span class="coins-count">0</span> <span data-i18n="currencyUnit">جنيه</span></div>

                <div id="game-specific-stats" style="display: none;">
                    <div class="points-badge">⭐ <span data-i18n="gamePointsLabel">نقاط اللعبة:</span> <span class="player-points-count">0</span> <span data-i18n="pointUnit">نقطة</span></div>
                    <div class="rank-badge" id="sidebar-rank-badge" title="اضغط لعرض سلم التصنيف">🏆 <span data-i18n="gameRankLabel">تصنيف اللعبة:</span> <span class="player-rank-label">جديد</span></div>
                    <div class="promo-banner" id="rank-promo-banner"></div>
                </div>

                <hr class="divider">

                <div>
                    <button type="button" class="btn btn-secondary btn-sm" id="open-hub-btn" style="display: none;" data-i18n="gamesPageBtn">صفحة الألعاب</button>
                    <button type="button" class="btn btn-primary btn-sm" id="open-store-btn" data-i18n="platformStoreBtn">المتجر والخلفيات</button>

                    <div id="shared-match-controls" style="display: none;">
                        <label for="opponent-select" data-i18n="opponentLabel">المنافس:</label>
                        <select id="opponent-select">
                            <option value="bot" data-i18n="oppBot">ضد الكمبيوتر</option>
                            <option value="human" data-i18n="oppHuman">لاعبان على نفس الجهاز</option>
                        </select>

                        <div id="player2-group" style="display: none; margin-bottom: 12px;">
                            <label for="player2-name-input" data-i18n="player2Label">اسم اللاعب الثاني:</label>
                            <input type="text" id="player2-name-input" data-i18n-placeholder="placeholderPlayer2" placeholder="اكتب اسم اللاعب الثاني">
                        </div>

                        <div id="difficulty-group">
                            <label for="difficulty-select" data-i18n="difficultyLabel">صعوبة الكمبيوتر:</label>
                            <select id="difficulty-select">
                                <option value="easy" data-i18n="diffEasy">سهل</option>
                                <option value="medium" selected data-i18n="diffMedium">متوسط</option>
                                <option value="hard" data-i18n="diffHard">صعب</option>
                                <option value="very_hard" data-i18n="diffVeryHard">صعب جداً</option>
                            </select>
                        </div>
                    </div>

                    <div id="xoro-controls" style="display: none;">
                        <label for="mode-select" data-i18n="modeLabel">اختر مود اللعبة:</label>
                        <select id="mode-select">
                            <option value="3">3 × 3</option>
                            <option value="4">4 × 4</option>
                            <option value="5">5 × 5</option>
                            <option value="6">6 × 6</option>
                        </select>
                        <div class="win-rule-badge" id="win-rule-badge">المطلوب للفوز: 3 متتالية</div>
                    </div>

                    <div id="chess-controls" style="display: none;">
                        <div class="win-rule-badge" data-i18n="chessRulesBadge">فوز: +10 نقط، +100 جنيه | تعادل: +5 نقط، +50 جنيه | خسارة: -2 نقط</div>
                        <button type="button" class="btn btn-secondary btn-sm" id="chess-claim-draw-btn" data-i18n="chessDrawBtn">إنهاء بتعادل</button>
                        <button type="button" class="btn btn-danger btn-sm" id="chess-resign-btn" data-i18n="chessResignBtn">استسلام (خسارة)</button>
                    </div>
                </div>
            </aside>

            <div class="center-panel">
                <section id="games-hub-section" class="hub-panel">
                    <div class="hub-header">
                        <h2 data-i18n="hubTitle">اختر اللعبة التي تريد لعبها</h2>
                        <p data-i18n="hubSubtitle">العب X OR O أو الشطرنج الآن، وأنجز المهام واكسب النقاط والعملات المشتركة.</p>
                    </div>

                    <div class="hub-grid" id="games-hub-grid"></div>

                    <div class="missions-box">
                        <div class="missions-header">
                            <h3>🎯 <span data-i18n="missionsTitle">مهام الألعاب</span></h3>
                        </div>
                        <div class="missions-list" id="missions-list"></div>
                    </div>
                </section>

                <main class="main-content" id="game-main-content">
                    <div class="scoreboard" id="scoreboard">
                        <div class="score-item" style="color: var(--danger-color);">
                            <span id="score-x-label">اللاعب</span> (X): <span id="score-x-val">0</span>
                        </div>
                        <div class="score-item" style="color: var(--muted-text);">
                            <span data-i18n="drawLabel">تعادل:</span> <span id="score-draw-val">0</span>
                        </div>
                        <div class="score-item" style="color: var(--accent-color);">
                            <span id="score-o-label">الكمبيوتر</span> (O): <span id="score-o-val">0</span>
                        </div>
                    </div>

                    <h2 id="status">دور اللاعب: </h2>
                    <div class="board" id="board"></div>
                    <div class="game-actions">
                        <button type="button" class="btn btn-primary" id="reset-game-btn" data-i18n="restartBtn">إعادة اللعب</button>
                        <button type="button" class="btn btn-secondary" id="undo-move-btn"><span data-i18n="undoBtn">تراجع</span> (<span id="undo-count-display">0</span>)</button>
                    </div>
                </main>

                <section id="chess-section">
                    <h2 id="chess-status" style="margin: 0; text-align: center;">دور الأبيض</h2>
                    <div class="chess-board-frame">
                        <div class="chess-board" id="chess-board"></div>
                    </div>
                    <div class="game-actions" style="max-width: 440px;">
                        <button type="button" class="btn btn-primary" id="chess-reset-btn" data-i18n="restartBtn">إعادة اللعب</button>
                        <button type="button" class="btn btn-secondary" id="chess-undo-btn" data-i18n="undoBtn">تراجع</button>
                    </div>
                </section>

                <section id="coming-soon-section">
                    <div class="empty-game-stage">
                        <div id="coming-soon-icon" style="font-size: 3rem;">🎲</div>
                        <h2 class="empty-game-title" id="coming-soon-game-name"></h2>
                        <p style="margin: 0; font-size: 1.25rem; font-weight: bold;" data-i18n="willBeAddedSoon">سيتم إضافتها قريباً</p>
                    </div>
                </section>

                <section id="store-section" class="store-panel">
                    <div class="store-header">
                        <div>
                            <h2 style="margin: 0; color: var(--accent-color);" data-i18n="platformStoreTitle">المتجر والخلفيات</h2>
                            <p style="margin: 4px 0 0; color: var(--muted-text); font-size: 0.88rem;">
                                <span data-i18n="balanceLabel">الرصيد:</span> <strong style="color: var(--gold-color);"><span class="coins-count">0</span> <span data-i18n="currencyUnit">جنيه</span></strong> |
                                <span data-i18n="gamePointsLabel">نقاط اللعبة:</span> <strong style="color: var(--accent-color);"><span class="player-points-count">0</span> <span data-i18n="pointUnit">نقطة</span></strong> |
                                <span data-i18n="undoBtn">تراجع</span>: <strong style="color: var(--success-color);"><span id="store-undo-count">0</span></strong>
                            </p>
                        </div>
                        <button type="button" class="btn btn-secondary" id="back-from-store-btn" style="width: auto; margin: 0;" data-i18n="backBtn">رجوع</button>
                    </div>

                    <div id="store-msg" class="store-feedback"></div>
                    <div class="store-grid" id="store-products"></div>
                </section>
            </div>
        </div>
    </div>
</div>

<div class="modal-backdrop" id="rank-ladder-modal">
    <div class="modal-card">
        <div class="rank-modal-header">
            <h2 style="margin: 0;" data-i18n="rankLadderTitle">سلم تصنيف اللعبة</h2>
            <button type="button" class="btn btn-secondary btn-sm" id="close-rank-ladder-btn" style="width: auto; margin: 0;" data-i18n="closeBtn">إغلاق</button>
        </div>
        <div id="rank-ladder-list" class="rank-ladder"></div>
    </div>
</div>

<div class="modal-backdrop" id="logout-confirm-modal">
    <div class="modal-card" style="max-width: 400px; text-align: center;">
        <h2 data-i18n="logoutConfirmTitle">تأكيد تسجيل الخروج</h2>
        <p id="logout-confirm-desc" data-i18n="logoutConfirmMsg">هل أنت متأكد من تسجيل الخروج؟</p>
        <div class="confirm-actions">
            <button type="button" class="btn btn-danger" id="confirm-logout-yes" data-i18n="confirmYes">نعم، تسجيل الخروج</button>
            <button type="button" class="btn btn-secondary" id="confirm-logout-no" data-i18n="cancel">إلغاء</button>
        </div>
    </div>
</div>

<div class="modal-backdrop" id="privacy-modal">
    <div class="modal-card">
        <h2 data-i18n="privacyTitle">سياسة الخصوصية والشروط</h2>
        <p data-i18n="privacyBody">
            نحترم خصوصيتك في المنصة. تُستخدم بيانات الحساب (الاسم والبريد الإلكتروني أو جلسة الضيف) لإدارة تسجيل الدخول واسترجاع كلمة المرور وعرض ملفك الشخصي، ولا يتم بيع بياناتك أو مشاركتها لأغراض إعلانية خارجية.
        </p>
        <button type="button" class="btn btn-primary" id="close-privacy-btn" data-i18n="closeBtn">إغلاق</button>
    </div>
</div>

<footer>
    <div data-i18n="footerCopy">جميع الحقوق محفوظة 2026 — تطوير المهندس علي النجار</div>
    <div class="footer-links">
        <button type="button" class="open-privacy-btn" data-i18n="privacyLink">سياسات الخصوصية</button>
    </div>
</footer>

<script>
    var TRANSLATIONS = {
        ar: {
            pageTitle: "منصة ياسين للألعاب - Yassin Gaming Platform",
            brandTitle: "منصة ياسين للألعاب - Yassin Gaming Platform",
            brandSubtitle: "سجّل دخولك للوصول إلى مكتبة الألعاب وبدء التحدي",
            tabSignup: "إنشاء حساب",
            tabLogin: "دخول",
            placeholderName: "الاسم",
            placeholderEmail: "البريد الإلكتروني (مثال: name@gmail.com)",
            placeholderPassword: "كلمة المرور",
            placeholderConfirm: "تأكيد كلمة المرور",
            placeholderGuest: "اسم الضيف (حروف إنجليزية وأرقام فقط، بدون علامات)",
            placeholderNewName: "اكتب الاسم الجديد",
            placeholderPlayer2: "اكتب اسم اللاعب الثاني",
            ruleEngOnly: "حروف إنجليزية فقط (بدون حروف عربية).",
            ruleUpper: "تحتوي على حرف كبير واحد على الأقل (A–Z).",
            ruleLowerNum: "تحتوي على حرف صغير واحد على الأقل (a–z) ورقم واحد على الأقل (0–9).",
            ruleLen8: "8 أحرف على الأقل.",
            agreePrefix: "أوافق على",
            termsLink: "الشروط والسياسات",
            agreeSuffix: "الخاصة بالمنصة.",
            guestBtn: "دخول كضيف",
            forgotPass: "نسيت كلمة المرور؟ استرجاع عبر البريد",
            showPass: "إظهار",
            hidePass: "إخفاء",
            save: "حفظ",
            cancel: "إلغاء",
            balanceLabel: "الرصيد:",
            currencyUnit: "جنيه",
            gamePointsLabel: "نقاط اللعبة:",
            pointUnit: "نقطة",
            gameRankLabel: "تصنيف اللعبة:",
            gamesPageBtn: "صفحة الألعاب",
            backBtn: "رجوع",
            platformStoreBtn: "المتجر والخلفيات",
            opponentLabel: "المنافس:",
            oppBot: "ضد الكمبيوتر",
            oppHuman: "لاعبان على نفس الجهاز",
            player2Label: "اسم اللاعب الثاني:",
            difficultyLabel: "صعوبة الكمبيوتر:",
            diffEasy: "سهل",
            diffMedium: "متوسط",
            diffHard: "صعب",
            diffVeryHard: "صعب جداً",
            modeLabel: "اختر مود اللعبة:",
            logoutBtn: "تسجيل الخروج",
            logoutConfirmTitle: "تأكيد تسجيل الخروج",
            logoutConfirmMsg: "هل أنت متأكد من تسجيل الخروج؟",
            logoutGuestConfirmMsg: "هل أنت متأكد من تسجيل الخروج؟ سيتم حذف حساب الضيف وبياناته نهائياً.",
            confirmYes: "نعم، تسجيل الخروج",
            hubTitle: "اختر اللعبة التي تريد لعبها",
            hubSubtitle: "العب X OR O أو الشطرنج الآن، وأنجز المهام واكسب النقاط والعملات المشتركة.",
            availableNow: "متاحة الآن",
            xoroDesc: "تحدّى الكمبيوتر أو صديقك على شبكات من 3×3 حتى 6×6.",
            chessTitle: "الشطرنج",
            chessDesc: "فوز: +10 نقط و+100 جنيه • تعادل: +5 نقط و+50 جنيه • خسارة: -2 نقط.",
            chessRulesBadge: "فوز: +10 نقط، +100 جنيه | تعادل: +5 نقط، +50 جنيه | خسارة: -2 نقط",
            chessDrawBtn: "إنهاء بتعادل",
            chessResignBtn: "استسلام (خسارة)",
            enterGame: "دخول اللعبة",
            comingSoon: "قريباً",
            willBeAddedSoon: "سيتم إضافتها قريباً",
            snakesName: "السلم والثعبان",
            cardsName: "الكوتشينة",
            missionsTitle: "مهام الألعاب",
            claimRewardBtn: "استلام المكافأة",
            claimedBtn: "تم الاستلام ✓",
            globalLeaderboardTitle: "لوحة الصدارة",
            refreshLeaderboard: "تحديث",
            lbColRank: "#",
            lbColPlayer: "اللاعب",
            lbColTier: "التصنيف",
            lbColPoints: "النقاط",
            lbLoading: "جاري التحميل...",
            lbEmpty: "لا يوجد لاعبون بعد.",
            youTag: "أنت",
            drawLabel: "تعادل:",
            restartBtn: "إعادة اللعب",
            undoBtn: "تراجع",
            platformStoreTitle: "المتجر والخلفيات",
            rankLadderTitle: "سلم تصنيف اللعبة",
            opacityLabel: "الشفافية",
            currentRankTag: "• رتبتك الحالية",
            privacyTitle: "سياسة الخصوصية والشروط",
            privacyBody: "نحترم خصوصيتك في المنصة. تُستخدم بيانات الحساب (الاسم والبريد الإلكتروني أو جلسة الضيف) لإدارة تسجيل الدخول واسترجاع كلمة المرور وعرض ملفك الشخصي، ولا يتم بيع بياناتك أو مشاركتها لأغراض إعلانية خارجية.",
            closeBtn: "إغلاق",
            footerCopy: "جميع الحقوق محفوظة 2026 — تطوير المهندس علي النجار",
            privacyLink: "سياسات الخصوصية",
            defaultPlayer: "اللاعب",
            defaultPlayer2: "اللاعب 2",
            computerLabel: "الكمبيوتر",
            guestTag: "ضيف",
            turnStatus: "دور اللاعب:",
            winRuleText: function (k) { return "المطلوب للفوز: " + k + " متتالية"; },
            winBotStatus: function (name, earned) { return "🎉 الفائز هو: " + name + " (+3 نقاط، +" + earned + " جنيه)"; },
            loseBotStatus: function (name) { return "🎉 الفائز هو: " + name + " (-1 نقطة)"; },
            winHumanStatus: function (name) { return "🎉 الفائز هو: " + name; },
            drawBotStatus: function (earned) { return "🤝 تعادل! (+1 نقطة، +" + earned + " جنيه)"; },
            drawHumanStatus: "🤝 تعادل!",
            chessWhiteTurn: function (name) { return "دور الأبيض (" + name + ")"; },
            chessBlackTurn: function (name) { return "دور الأسود (" + name + ")"; },
            chessCheckSuffix: " — ⚠️ كش ملك!",
            chessWinMsg: "🎉 فزت في الشطرنج! (+10 نقاط، +100 جنيه)",
            chessDrawMsg: "🤝 تعادل في الشطرنج! (+5 نقاط، +50 جنيه)",
            chessLossMsg: "❌ خسرت في الشطرنج! (-2 نقطة، 0 جنيه)",
            rankPromoMsg: function (rankName, reward) { return "🏅 ترقيت في اللعبة إلى \"" + rankName + "\"! مكافأة: +" + reward + " جنيه"; },
            buyCoinsBtn: function (price) { return "شراء بـ " + price + " جنيه"; },
            buyPointsBtn: function (pts) { return "شراء بـ " + pts + " نقطة"; },
            activateBtn: "تفعيل",
            deactivateBtn: "إلغاء التفعيل",
            equippedTag: "مُفعّل ✓",
            ownedTag: "مملوك ✓",
            storeNotEnoughCoins: function (diff, name) { return "رصيدك غير كافٍ! تحتاج إلى " + diff + " جنيه إضافية لشراء \"" + name + "\"."; },
            storeNotEnoughPts: function (diff, name) { return "نقاطك غير كافية! تحتاج إلى " + diff + " نقطة إضافية لشراء \"" + name + "\"."; },
            storeUndoSuccess: function (count) { return "تم شراء تراجع واحد بنجاح! رصيد التراجع الحالي: " + count; },
            storeBuySuccess: function (name) { return "تم شراء وتفعيل \"" + name + "\" بنجاح!"; },
            storeEquipped: function (name) { return "تم تفعيل: " + name; },
            storeDeactivated: function (name) { return "تم إلغاء تفعيل: " + name; },
            themeToLight: "☀️ الوضع الفاتح",
            themeToDark: "🌙 الوضع الداكن",
            langToggleLabel: "🌐 English",
            errPasswordError: "هناك خطأ في كلمة المرور! تأكد من مطابقتها للشروط المطلوبة.",
            errAgreeTerms: "يرجى الموافقة على الشروط والسياسات أولاً.",
            errLoginFailed: "هناك خطأ في البريد الإلكتروني أو كلمة المرور.",
            errEnterEmail: "يرجى إدخال بريد إلكتروني صحيح.",
            errForgotEmpty: "اكتب بريدك الإلكتروني في خانة البريد أولاً ثم اضغط على استرجاع كلمة المرور.",
            infoForgotSent: "تم إرسال رابط استرجاع كلمة المرور إلى بريدك الإلكتروني.",
            errEnterName: "يرجى إدخال الاسم.",
            errPassMismatch: "هناك خطأ في كلمة المرور: كلمة المرور وتأكيد كلمة المرور غير متطابقين.",
            errNameTaken: "خطأ في الاسم: الاسم موجود بالفعل، اختر اسمًا آخر أو اضغط على دخول.",
            errEmailInUse: "البريد الإلكتروني موجود بالفعل، استخدم بريدًا آخر أو انتقل إلى تبويب دخول.",
            errGuestEmpty: "يرجى إدخال اسم الضيف أولاً.",
            errGuestInvalid: "اسم الضيف يجب أن يحتوي على حروف إنجليزية وأرقام فقط، بدون أي علامات أو مسافات أو حروف عربية.",
            errValidName: "يرجى إدخال اسم صالح.",
            errNameUsed: "هذا الاسم مستخدم بالفعل، اختر اسمًا آخر.",
            infoNameUpdated: "تم تحديث الاسم بنجاح.",
            ranks: { champion: "بطل اللعبة", legend: "أسطوري", global: "عالمي", pro: "محترف", semipro: "شبه محترف", amateur: "هاوي", beginner: "مبتدئ", newbie: "جديد" },
            products: {
                "neon-x": "ثيم X النيون",
                "royal-o": "ثيم O الملكي",
                "undo-single": "تراجع مرة واحدة",
                "vip-badge": "شارة اللاعب المميز",
                "bg-cyber": "خلفية نيون فضائية",
                "bg-galaxy": "خلفية مجرة داكنة",
                "bg-xoro-neon": "خلفية لوحة X OR O نيون",
                "bg-chess-wood": "خلفية شطرنج خشبية كلاسيكية",
                "bg-chess-marble": "خلفية شطرنج رخامية"
            },
            missions: {
                win_any_1: { title: "فوز واحد في أي لعبة", reward: "مكافأة: +40 جنيه" },
                play_chess_1: { title: "العب مباراة شطرنج واحدة", reward: "مكافأة: +30 جنيه" },
                win_xoro_2: { title: "فوز بمباراتين في X OR O", reward: "مكافأة: +75 جنيه" }
            }
        },
        en: {
            pageTitle: "Yassin Gaming Platform",
            brandTitle: "Yassin Gaming Platform - منصة ياسين للألعاب",
            brandSubtitle: "Sign in to access the games library and start playing",
            tabSignup: "Sign Up",
            tabLogin: "Login",
            placeholderName: "Name",
            placeholderEmail: "Email (e.g., name@gmail.com)",
            placeholderPassword: "Password",
            placeholderConfirm: "Confirm Password",
            placeholderGuest: "Guest name (English letters and numbers only)",
            placeholderNewName: "Enter new name",
            placeholderPlayer2: "Enter Player 2 name",
            ruleEngOnly: "English characters only (no Arabic letters).",
            ruleUpper: "Contains at least one uppercase letter (A–Z).",
            ruleLowerNum: "Contains at least one lowercase letter (a–z) and one number (0–9).",
            ruleLen8: "At least 8 characters long.",
            agreePrefix: "I agree to the",
            termsLink: "Terms & Policies",
            agreeSuffix: "of the platform.",
            guestBtn: "Continue as Guest",
            forgotPass: "Forgot password? Reset via Email",
            showPass: "Show",
            hidePass: "Hide",
            save: "Save",
            cancel: "Cancel",
            balanceLabel: "Balance:",
            currencyUnit: "EGP",
            gamePointsLabel: "Game Points:",
            pointUnit: "pts",
            gameRankLabel: "Game Rank:",
            gamesPageBtn: "Games Hub",
            backBtn: "Back",
            platformStoreBtn: "Store & Wallpapers",
            opponentLabel: "Opponent:",
            oppBot: "Vs Computer",
            oppHuman: "2 Players (Local)",
            player2Label: "Player 2 Name:",
            difficultyLabel: "Bot Difficulty:",
            diffEasy: "Easy",
            diffMedium: "Medium",
            diffHard: "Hard",
            diffVeryHard: "Very Hard",
            modeLabel: "Select Board Mode:",
            logoutBtn: "Logout",
            logoutConfirmTitle: "Confirm Logout",
            logoutConfirmMsg: "Are you sure you want to log out?",
            logoutGuestConfirmMsg: "Are you sure you want to log out? Your guest account and progress will be permanently deleted.",
            confirmYes: "Yes, Logout",
            hubTitle: "Choose a Game to Play",
            hubSubtitle: "Play X OR O or Chess now, complete missions, and earn shared points & coins.",
            availableNow: "Available Now",
            xoroDesc: "Challenge the computer or a friend on 3×3 up to 6×6 boards.",
            chessTitle: "Chess",
            chessDesc: "Win: +10 pts & +100 EGP • Draw: +5 pts & +50 EGP • Loss: -2 pts.",
            chessRulesBadge: "Win: +10 pts, +100 EGP | Draw: +5 pts, +50 EGP | Loss: -2 pts",
            chessDrawBtn: "End as Draw",
            chessResignBtn: "Resign (Loss)",
            enterGame: "Play Now",
            comingSoon: "Coming Soon",
            willBeAddedSoon: "Will be added soon",
            snakesName: "Snakes & Ladders",
            cardsName: "Card Game",
            missionsTitle: "Game Missions",
            claimRewardBtn: "Claim Reward",
            claimedBtn: "Claimed ✓",
            globalLeaderboardTitle: "Leaderboard",
            refreshLeaderboard: "Refresh",
            lbColRank: "#",
            lbColPlayer: "Player",
            lbColTier: "Rank",
            lbColPoints: "Points",
            lbLoading: "Loading...",
            lbEmpty: "No players yet.",
            youTag: "You",
            drawLabel: "Draws:",
            restartBtn: "Restart",
            undoBtn: "Undo",
            platformStoreTitle: "Store & Wallpapers",
            rankLadderTitle: "Game Rank Ladder",
            opacityLabel: "Opacity",
            currentRankTag: "• Current Rank",
            privacyTitle: "Privacy Policy & Terms",
            privacyBody: "We respect your privacy. Account details (name, email, or guest session) are used solely for login, password recovery, and profile display, and are never sold or shared for external ads.",
            closeBtn: "Close",
            footerCopy: "All Rights Reserved 2026 — Developed by Eng. Ali Elnaggar",
            privacyLink: "Privacy Policy",
            defaultPlayer: "Player",
            defaultPlayer2: "Player 2",
            computerLabel: "Computer",
            guestTag: "Guest",
            turnStatus: "Turn:",
            winRuleText: function (k) { return "Required to win: " + k + " in a row"; },
            winBotStatus: function (name, earned) { return "🎉 Winner: " + name + " (+3 pts, +" + earned + " EGP)"; },
            loseBotStatus: function (name) { return "🎉 Winner: " + name + " (-1 pt)"; },
            winHumanStatus: function (name) { return "🎉 Winner: " + name; },
            drawBotStatus: function (earned) { return "🤝 Draw! (+1 pt, +" + earned + " EGP)"; },
            drawHumanStatus: "🤝 Draw!",
            chessWhiteTurn: function (name) { return "White's Turn (" + name + ")"; },
            chessBlackTurn: function (name) { return "Black's Turn (" + name + ")"; },
            chessCheckSuffix: " — ⚠️ Check!",
            chessWinMsg: "🎉 You won Chess! (+10 pts, +100 EGP)",
            chessDrawMsg: "🤝 Chess Draw! (+5 pts, +50 EGP)",
            chessLossMsg: "❌ You lost Chess! (-2 pts, 0 EGP)",
            rankPromoMsg: function (rankName, reward) { return "🏅 Ranked up to \"" + rankName + "\"! Bonus: +" + reward + " EGP"; },
            buyCoinsBtn: function (price) { return "Buy (" + price + " EGP)"; },
            buyPointsBtn: function (pts) { return "Buy (" + pts + " pts)"; },
            activateBtn: "Equip",
            deactivateBtn: "Unequip",
            equippedTag: "Equipped ✓",
            ownedTag: "Owned ✓",
            storeNotEnoughCoins: function (diff, name) { return "Insufficient balance! You need " + diff + " more EGP to buy \"" + name + "\"."; },
            storeNotEnoughPts: function (diff, name) { return "Not enough points! You need " + diff + " more pts to buy \"" + name + "\"."; },
            storeUndoSuccess: function (count) { return "Purchased 1 Undo charge! Current Undo charges: " + count; },
            storeBuySuccess: function (name) { return "Purchased and equipped \"" + name + "\"!"; },
            storeEquipped: function (name) { return "Equipped: " + name; },
            storeDeactivated: function (name) { return "Unequipped: " + name; },
            themeToLight: "☀️ Light Mode",
            themeToDark: "🌙 Dark Mode",
            langToggleLabel: "🌐 العربية",
            errPasswordError: "There is an error in the password! Make sure it meets all required rules.",
            errAgreeTerms: "Please agree to the Terms & Policies first.",
            errLoginFailed: "Incorrect email or password.",
            errEnterEmail: "Please enter a valid email address.",
            errForgotEmpty: "Enter your email in the email field first, then click Reset Password.",
            infoForgotSent: "Password reset link has been sent to your email.",
            errEnterName: "Please enter your name.",
            errPassMismatch: "There is an error in the password: password and confirmation do not match.",
            errNameTaken: "Name error: this name is already taken, choose another or click Login.",
            errEmailInUse: "Email is already registered. Use another email or switch to Login.",
            errGuestEmpty: "Please enter a guest name first.",
            errGuestInvalid: "Guest name must contain English letters and numbers only, with no spaces or symbols.",
            errValidName: "Please enter a valid name.",
            errNameUsed: "This name is already in use, please pick another.",
            infoNameUpdated: "Name updated successfully.",
            ranks: { champion: "Game Champion", legend: "Legendary", global: "Global", pro: "Pro", semipro: "Semi-Pro", amateur: "Amateur", beginner: "Beginner", newbie: "Newbie" },
            products: {
                "neon-x": "Neon X Theme",
                "royal-o": "Royal O Theme",
                "undo-single": "Single Undo Move",
                "vip-badge": "VIP Player Badge",
                "bg-cyber": "Cyber Neon Wallpaper",
                "bg-galaxy": "Dark Galaxy Wallpaper",
                "bg-xoro-neon": "X OR O Neon Board Wallpaper",
                "bg-chess-wood": "Classic Wood Chess Board",
                "bg-chess-marble": "Marble Chess Board"
            },
            missions: {
                win_any_1: { title: "Win 1 match in any game", reward: "Reward: +40 EGP" },
                play_chess_1: { title: "Play 1 Chess match", reward: "Reward: +30 EGP" },
                win_xoro_2: { title: "Win 2 X OR O matches", reward: "Reward: +75 EGP" }
            }
        }
    };

    var LANG_STORAGE_KEY = "platform_lang_v1";
    var THEME_STORAGE_KEY = "platform_theme_v1";
    var OPACITY_STORAGE_KEY = "platform_panel_opacity_v1";

    var currentLang = localStorage.getItem(LANG_STORAGE_KEY) || "ar";
    var currentTheme = localStorage.getItem(THEME_STORAGE_KEY) || "dark";
    var panelOpacity = parseFloat(localStorage.getItem(OPACITY_STORAGE_KEY) || "0.55") || 0.55;

    function getTranslation(key) {
        var dictionary = TRANSLATIONS[currentLang] || TRANSLATIONS.ar;
        if (Object.prototype.hasOwnProperty.call(dictionary, key)) {
            return dictionary[key];
        }
        return key;
    }
    window.getTranslation = getTranslation;

    function applyPanelOpacity(opacityValue) {
        var numericValue = Number(opacityValue);
        if (isNaN(numericValue)) {
            numericValue = 0.55;
        }
        if (numericValue < 0.25) {
            numericValue = 0.25;
        }
        if (numericValue > 1) {
            numericValue = 1;
        }
        panelOpacity = numericValue;
        localStorage.setItem(OPACITY_STORAGE_KEY, String(panelOpacity));
        document.documentElement.style.setProperty("--panel-opacity", String(panelOpacity));
        var slider = document.getElementById("panel-opacity-slider");
        if (slider) {
            slider.value = String(panelOpacity);
        }
    }

    function applyTheme(themeName) {
        currentTheme = (themeName === "light") ? "light" : "dark";
        localStorage.setItem(THEME_STORAGE_KEY, currentTheme);
        var isLightTheme = (currentTheme === "light");
        document.body.classList.toggle("light-theme", isLightTheme);
        var labelText = isLightTheme ? getTranslation("themeToDark") : getTranslation("themeToLight");
        var themeToggleBtn = document.getElementById("theme-toggle-btn");
        var authThemeToggleBtn = document.getElementById("auth-theme-toggle-btn");
        if (themeToggleBtn) {
            themeToggleBtn.textContent = labelText;
        }
        if (authThemeToggleBtn) {
            authThemeToggleBtn.textContent = labelText;
        }
    }

    function applyLanguage(languageCode) {
        currentLang = (languageCode === "en") ? "en" : "ar";
        localStorage.setItem(LANG_STORAGE_KEY, currentLang);
        document.documentElement.lang = currentLang;
        document.documentElement.dir = (currentLang === "ar") ? "rtl" : "ltr";
        document.title = getTranslation("pageTitle");

        var i18nElements = document.querySelectorAll("[data-i18n]");
        for (var i = 0; i < i18nElements.length; i++) {
            var element = i18nElements[i];
            var translated = getTranslation(element.getAttribute("data-i18n"));
            if (typeof translated === "string") {
                element.textContent = translated;
            }
        }

        var placeholderElements = document.querySelectorAll("[data-i18n-placeholder]");
        for (var j = 0; j < placeholderElements.length; j++) {
            var inputElement = placeholderElements[j];
            var placeholderText = getTranslation(inputElement.getAttribute("data-i18n-placeholder"));
            if (typeof placeholderText === "string") {
                inputElement.placeholder = placeholderText;
            }
        }

        var passwordButtons = document.querySelectorAll(".toggle-pass-btn");
        for (var k = 0; k < passwordButtons.length; k++) {
            var buttonElement = passwordButtons[k];
            var targetInput = document.getElementById(buttonElement.dataset.target);
            if (targetInput && targetInput.type === "text") {
                buttonElement.textContent = getTranslation("hidePass");
            } else {
                buttonElement.textContent = getTranslation("showPass");
            }
        }

        var langLabel = getTranslation("langToggleLabel");
        var langToggleBtn = document.getElementById("lang-toggle-btn");
        var authLangToggleBtn = document.getElementById("auth-lang-toggle-btn");
        if (langToggleBtn) {
            langToggleBtn.textContent = langLabel;
        }
        if (authLangToggleBtn) {
            authLangToggleBtn.textContent = langLabel;
        }

        applyTheme(currentTheme);

        if (typeof window.refreshAllPasswordRulesUI === "function") {
            window.refreshAllPasswordRulesUI();
        }
        if (typeof renderGamesHubGrid === "function") {
            renderGamesHubGrid();
        }
        if (typeof renderScoreboard === "function") {
            renderScoreboard();
        }
        if (typeof renderPlayerPointsAndRank === "function") {
            renderPlayerPointsAndRank();
        }
        if (typeof renderRankLadderModal === "function") {
            renderRankLadderModal();
        }
        if (typeof renderMissions === "function") {
            renderMissions();
        }
        if (typeof renderStore === "function") {
            renderStore();
        }
        if (typeof window.fetchGlobalLeaderboard === "function") {
            window.fetchGlobalLeaderboard();
        }
        if (typeof winRuleBadge !== "undefined" && winRuleBadge) {
            winRuleBadge.textContent = getTranslation("winRuleText")(winLength);
        }
    }

    function handleThemeToggle() {
        applyTheme(currentTheme === "dark" ? "light" : "dark");
    }

    function handleLanguageToggle() {
        applyLanguage(currentLang === "ar" ? "en" : "ar");
    }

    document.getElementById("theme-toggle-btn").addEventListener("click", handleThemeToggle);
    document.getElementById("auth-theme-toggle-btn").addEventListener("click", handleThemeToggle);
    document.getElementById("lang-toggle-btn").addEventListener("click", handleLanguageToggle);
    document.getElementById("auth-lang-toggle-btn").addEventListener("click", handleLanguageToggle);
    document.getElementById("panel-opacity-slider").addEventListener("input", function (event) {
        applyPanelOpacity(event.target.value);
    });

    var topProfileBtn = document.getElementById("top-profile-btn");
    var profilePopover = document.getElementById("profile-popover");
    var leaderboardToggleBtn = document.getElementById("leaderboard-toggle-btn");
    var leaderboardPopover = document.getElementById("leaderboard-popover");

    topProfileBtn.addEventListener("click", function (event) {
        event.stopPropagation();
        leaderboardPopover.classList.remove("open");
        profilePopover.classList.toggle("open");
    });

    leaderboardToggleBtn.addEventListener("click", function (event) {
        event.stopPropagation();
        profilePopover.classList.remove("open");
        leaderboardPopover.classList.toggle("open");
        if (leaderboardPopover.classList.contains("open") && typeof window.fetchGlobalLeaderboard === "function") {
            window.fetchGlobalLeaderboard();
        }
    });

    document.addEventListener("click", function (event) {
        if (profilePopover && !profilePopover.contains(event.target) && event.target !== topProfileBtn) {
            profilePopover.classList.remove("open");
        }
        if (leaderboardPopover && !leaderboardPopover.contains(event.target) && event.target !== leaderboardToggleBtn) {
            leaderboardPopover.classList.remove("open");
        }
    });

    var activeProgressOwnerId = "default";
    function getProgressStorageKey(baseKey) {
        return baseKey + "__" + activeProgressOwnerId;
    }

    var DEFAULT_MISSIONS = {
        win_any_1: { target: 1, progress: 0, rewardCoins: 40, claimed: false },
        play_chess_1: { target: 1, progress: 0, rewardCoins: 30, claimed: false },
        win_xoro_2: { target: 2, progress: 0, rewardCoins: 75, claimed: false }
    };

    var coins = 0;
    var undoCharges = 0;
    var ownedItems = [];
    var equippedItems = {};
    var playerPoints = 0;
    var claimedRanks = [];
    var favoriteGames = [];
    var missionsState = JSON.parse(JSON.stringify(DEFAULT_MISSIONS));

    var GAMES_CATALOG = [
        { id: "xoro", icon: "X / O", titleKey: null, titleText: "X OR O", descKey: "xoroDesc", playable: true },
        { id: "chess", icon: "♟️", titleKey: "chessTitle", titleText: null, descKey: "chessDesc", playable: true },
        { id: "snakes", icon: "🎲", titleKey: "snakesName", titleText: null, descKey: null, playable: false },
        { id: "cards", icon: "🃏", titleKey: "cardsName", titleText: null, descKey: null, playable: false }
    ];

    function toggleFavoriteGame(gameId) {
        var existingIndex = favoriteGames.indexOf(gameId);
        if (existingIndex !== -1) {
            favoriteGames.splice(existingIndex, 1);
        } else {
            favoriteGames.push(gameId);
        }
        localStorage.setItem(getProgressStorageKey("platform_fav_games_v1"), JSON.stringify(favoriteGames));
        renderGamesHubGrid();
    }
    window.toggleFavoriteGame = toggleFavoriteGame;

    function openCatalogGame(gameId) {
        var selectedGame = null;
        for (var i = 0; i < GAMES_CATALOG.length; i++) {
            if (GAMES_CATALOG[i].id === gameId) {
                selectedGame = GAMES_CATALOG[i];
                break;
            }
        }
        if (!selectedGame) {
            return;
        }
        if (selectedGame.playable) {
            if (selectedGame.id === "xoro") {
                launchXoroGame();
            } else if (selectedGame.id === "chess") {
                launchChessGame();
            }
        } else {
            launchComingSoonGame(selectedGame);
        }
    }
    window.openCatalogGame = openCatalogGame;

    function renderGamesHubGrid() {
        var gridElement = document.getElementById("games-hub-grid");
        if (!gridElement) {
            return;
        }
        var sortedGames = GAMES_CATALOG.slice();
        sortedGames.sort(function (gameA, gameB) {
            var aIsFavorite = favoriteGames.indexOf(gameA.id) !== -1 ? 1 : 0;
            var bIsFavorite = favoriteGames.indexOf(gameB.id) !== -1 ? 1 : 0;
            return bIsFavorite - aIsFavorite;
        });

        var htmlChunks = [];
        for (var i = 0; i < sortedGames.length; i++) {
            var gameItem = sortedGames[i];
            var isFavorite = favoriteGames.indexOf(gameItem.id) !== -1;
            var heartClass = isFavorite ? "heart-btn active" : "heart-btn";
            var heartButtonHtml = '<button type="button" class="' + heartClass + '" onclick="toggleFavoriteGame(\'' + gameItem.id + '\')" aria-label="favorite">♥</button>';
            var gameTitle = gameItem.titleText ? gameItem.titleText : getTranslation(gameItem.titleKey);

            if (!gameItem.playable) {
                htmlChunks.push(
                    '<article class="game-card coming-soon">' +
                        '<div class="game-card-top" style="width:100%;">' +
                            '<span class="tag-soon">' + getTranslation("comingSoon") + '</span>' +
                            heartButtonHtml +
                        '</div>' +
                        '<div class="soon-body">' +
                            '<div style="font-size:1.5rem;">' + gameItem.icon + '</div>' +
                            '<div class="soon-title">' + gameTitle + '</div>' +
                            '<button type="button" class="btn btn-secondary btn-sm" onclick="openCatalogGame(\'' + gameItem.id + '\')" style="margin: 6px 0 0; max-width: 180px;">' + getTranslation("enterGame") + '</button>' +
                        '</div>' +
                    '</article>'
                );
            } else {
                htmlChunks.push(
                    '<article class="game-card playable">' +
                        '<div>' +
                            '<div class="game-card-top">' +
                                '<span class="game-icon">' + gameItem.icon + '</span>' +
                                '<div style="display:flex;align-items:center;gap:6px;">' +
                                    '<span class="tag-live">' + getTranslation("availableNow") + '</span>' +
                                    heartButtonHtml +
                                '</div>' +
                            '</div>' +
                            '<h3>' + gameTitle + '</h3>' +
                            '<p>' + getTranslation(gameItem.descKey) + '</p>' +
                        '</div>' +
                        '<button type="button" class="btn btn-primary" onclick="openCatalogGame(\'' + gameItem.id + '\')" style="margin:0;">' + getTranslation("enterGame") + '</button>' +
                    '</article>'
                );
            }
        }
        gridElement.innerHTML = htmlChunks.join("");
    }

    function loadMissionsForOwner() {
        var savedMissions = null;
        try {
            savedMissions = JSON.parse(localStorage.getItem(getProgressStorageKey("platform_missions_v1")) || "null");
        } catch (error) {
            savedMissions = null;
        }
        var result = JSON.parse(JSON.stringify(DEFAULT_MISSIONS));
        if (savedMissions) {
            var missionKeys = Object.keys(result);
            for (var i = 0; i < missionKeys.length; i++) {
                var key = missionKeys[i];
                if (savedMissions[key]) {
                    result[key].progress = savedMissions[key].progress || 0;
                    result[key].claimed = Boolean(savedMissions[key].claimed);
                }
            }
        }
        return result;
    }

    function loadUserProgress(ownerId) {
        activeProgressOwnerId = ownerId || "default";
        coins = parseInt(localStorage.getItem(getProgressStorageKey("platform_shared_coins_v1")) || "0", 10) || 0;
        undoCharges = parseInt(localStorage.getItem(getProgressStorageKey("xoro_undo_charges_v1")) || "0", 10) || 0;
        playerPoints = parseInt(localStorage.getItem(getProgressStorageKey("xoro_game_points_v1")) || "0", 10) || 0;
        try { ownedItems = JSON.parse(localStorage.getItem(getProgressStorageKey("xoro_owned_items_v1")) || "[]") || []; } catch (e) { ownedItems = []; }
        try { equippedItems = JSON.parse(localStorage.getItem(getProgressStorageKey("xoro_equipped_items_v1")) || "{}") || {}; } catch (e) { equippedItems = {}; }
        try { claimedRanks = JSON.parse(localStorage.getItem(getProgressStorageKey("xoro_game_claimed_ranks_v1")) || "[]") || []; } catch (e) { claimedRanks = []; }
        try { favoriteGames = JSON.parse(localStorage.getItem(getProgressStorageKey("platform_fav_games_v1")) || "[]") || []; } catch (e) { favoriteGames = []; }
        missionsState = loadMissionsForOwner();

        renderCoins();
        renderPlayerPointsAndRank();
        renderMissions();
        renderGamesHubGrid();
        updateUndoUI();
        applyEquippedCosmetics();
        if (currentActiveView === "store") {
            renderStore();
        }
    }
    window.loadUserProgress = loadUserProgress;

    function saveMissions() {
        localStorage.setItem(getProgressStorageKey("platform_missions_v1"), JSON.stringify(missionsState));
    }

    function incrementMission(missionId, amountToAdd) {
        var amount = amountToAdd || 1;
        if (!missionsState[missionId]) {
            return;
        }
        var nextValue = missionsState[missionId].progress + amount;
        if (nextValue > missionsState[missionId].target) {
            nextValue = missionsState[missionId].target;
        }
        missionsState[missionId].progress = nextValue;
        saveMissions();
        renderMissions();
    }

    function claimMission(missionId) {
        var mission = missionsState[missionId];
        if (!mission || mission.claimed || mission.progress < mission.target) {
            return;
        }
        mission.claimed = true;
        addCoins(mission.rewardCoins);
        saveMissions();
        renderMissions();
    }
    window.claimMission = claimMission;

    function renderMissions() {
        var listElement = document.getElementById("missions-list");
        if (!listElement) {
            return;
        }
        var dictionary = TRANSLATIONS[currentLang] || TRANSLATIONS.ar;
        var keys = Object.keys(missionsState);
        var chunks = [];
        for (var i = 0; i < keys.length; i++) {
            var id = keys[i];
            var mission = missionsState[id];
            var info = (dictionary.missions && dictionary.missions[id]) ? dictionary.missions[id] : { title: id, reward: "" };
            var isDone = mission.progress >= mission.target;
            var buttonHtml = "";
            if (mission.claimed) {
                buttonHtml = '<button type="button" class="btn btn-secondary btn-sm" style="width:auto;margin:0;" disabled>' + getTranslation("claimedBtn") + '</button>';
            } else if (isDone) {
                buttonHtml = '<button type="button" class="btn btn-primary btn-sm" style="width:auto;margin:0;" onclick="claimMission(\'' + id + '\')">' + getTranslation("claimRewardBtn") + '</button>';
            } else {
                buttonHtml = '<button type="button" class="btn btn-secondary btn-sm" style="width:auto;margin:0;" disabled>' + mission.progress + '/' + mission.target + '</button>';
            }
            chunks.push(
                '<div class="mission-card">' +
                    '<div>' +
                        '<div class="mission-title">' + info.title + ' (' + mission.progress + '/' + mission.target + ')</div>' +
                        '<div class="mission-reward">' + info.reward + '</div>' +
                    '</div>' +
                    buttonHtml +
                '</div>'
            );
        }
        listElement.innerHTML = chunks.join("");
    }

    var RANK_TIERS = [
        { id: "champion", minExclusive: 2500, labelRange: "2501+", reward: 250 },
        { id: "legend", minPoints: 1500, labelRange: "1500 - 2500", reward: 150 },
        { id: "global", minPoints: 1000, labelRange: "1000 - 1499", reward: 100 },
        { id: "pro", minPoints: 500, labelRange: "500 - 999", reward: 60 },
        { id: "semipro", minPoints: 200, labelRange: "200 - 499", reward: 35 },
        { id: "amateur", minPoints: 50, labelRange: "50 - 199", reward: 20 },
        { id: "beginner", minPoints: 10, labelRange: "10 - 49", reward: 10 },
        { id: "newbie", minPoints: -999999, labelRange: "0 - 9", reward: 0 }
    ];

    function getRankTierByPoints(pointsValue) {
        for (var i = 0; i < RANK_TIERS.length; i++) {
            var tier = RANK_TIERS[i];
            if (typeof tier.minExclusive === "number") {
                if (pointsValue > tier.minExclusive) {
                    return tier;
                }
            } else if (pointsValue >= tier.minPoints) {
                return tier;
            }
        }
        return RANK_TIERS[RANK_TIERS.length - 1];
    }

    function getLocalizedRankName(tierId) {
        if (TRANSLATIONS[currentLang] && TRANSLATIONS[currentLang].ranks && TRANSLATIONS[currentLang].ranks[tierId]) {
            return TRANSLATIONS[currentLang].ranks[tierId];
        }
        return tierId;
    }

    window.getRankNameForPoints = function (pointsValue) {
        return getLocalizedRankName(getRankTierByPoints(pointsValue).id);
    };
    window.getCurrentPlayerPoints = function () {
        return playerPoints;
    };

    var rankLadderModal = document.getElementById("rank-ladder-modal");
    var rankLadderList = document.getElementById("rank-ladder-list");

    function renderRankLadderModal() {
        if (!rankLadderList) {
            return;
        }
        var ordered = RANK_TIERS.slice().reverse();
        var currentTier = getRankTierByPoints(playerPoints);
        var currentIndex = -1;
        for (var i = 0; i < ordered.length; i++) {
            if (ordered[i].id === currentTier.id) {
                currentIndex = i;
                break;
            }
        }
        var chunks = [];
        for (var j = 0; j < ordered.length; j++) {
            var tier = ordered[j];
            var isCurrent = (j === currentIndex);
            var isPassed = (j < currentIndex);
            var rowClass = "rank-ladder-row" + (isPassed ? " passed" : "") + (isCurrent ? " current" : "");
            var connectorHtml = (j < ordered.length - 1) ? '<span class="rank-connector' + (isPassed ? " passed" : "") + '"></span>' : "";
            var currentTag = isCurrent ? getTranslation("currentRankTag") : "";
            chunks.push(
                '<div class="' + rowClass + '">' +
                    '<div class="rank-node-col"><span class="rank-dot"></span>' + connectorHtml + '</div>' +
                    '<div class="rank-row-info"><span class="rank-row-title">' + getLocalizedRankName(tier.id) + ' ' + currentTag + '</span><span class="rank-row-range">' + tier.labelRange + '</span></div>' +
                '</div>'
            );
        }
        rankLadderList.innerHTML = chunks.join("");
    }

    function openRankLadderModal() {
        renderRankLadderModal();
        rankLadderModal.classList.add("open");
    }

    document.getElementById("rank-ladder-open-btn").addEventListener("click", openRankLadderModal);
    document.getElementById("sidebar-rank-badge").addEventListener("click", openRankLadderModal);
    document.getElementById("close-rank-ladder-btn").addEventListener("click", function () {
        rankLadderModal.classList.remove("open");
    });
    rankLadderModal.addEventListener("click", function (event) {
        if (event.target === rankLadderModal) {
            rankLadderModal.classList.remove("open");
        }
    });

    var promoBannerEl = document.getElementById("rank-promo-banner");
    var promoBannerTimer = null;
    function showRankPromoBanner(messageText) {
        if (!promoBannerEl) {
            return;
        }
        promoBannerEl.textContent = messageText;
        promoBannerEl.style.display = "block";
        if (promoBannerTimer) {
            clearTimeout(promoBannerTimer);
        }
        promoBannerTimer = setTimeout(function () {
            promoBannerEl.style.display = "none";
        }, 4500);
    }

    function renderPlayerPointsAndRank() {
        var pointElements = document.querySelectorAll(".player-points-count");
        for (var i = 0; i < pointElements.length; i++) {
            pointElements[i].textContent = playerPoints;
        }
        var rankLabel = getLocalizedRankName(getRankTierByPoints(playerPoints).id);
        var rankElements = document.querySelectorAll(".player-rank-label");
        for (var j = 0; j < rankElements.length; j++) {
            rankElements[j].textContent = rankLabel;
        }
        renderRankLadderModal();
    }

    function evaluateRankUpRewards() {
        var tier = getRankTierByPoints(playerPoints);
        if (tier.reward > 0 && claimedRanks.indexOf(tier.id) === -1) {
            claimedRanks.push(tier.id);
            localStorage.setItem(getProgressStorageKey("xoro_game_claimed_ranks_v1"), JSON.stringify(claimedRanks));
            addCoins(tier.reward);
            showRankPromoBanner(getTranslation("rankPromoMsg")(getLocalizedRankName(tier.id), tier.reward));
            return tier.reward;
        }
        return 0;
    }

    function applyPlayerPointsDelta(delta) {
        playerPoints = playerPoints + delta;
        localStorage.setItem(getProgressStorageKey("xoro_game_points_v1"), String(playerPoints));
        renderPlayerPointsAndRank();
        if (typeof window.syncPlayerToGlobalLeaderboard === "function") {
            window.syncPlayerToGlobalLeaderboard(playerPoints);
        }
        return evaluateRankUpRewards();
    }

    function renderCoins() {
        var coinElements = document.querySelectorAll(".coins-count");
        for (var i = 0; i < coinElements.length; i++) {
            coinElements[i].textContent = coins;
        }
    }

    function addCoins(amount) {
        if (amount > 0) {
            coins = coins + amount;
            localStorage.setItem(getProgressStorageKey("platform_shared_coins_v1"), String(coins));
            renderCoins();
        }
    }

    function spendCoins(amount) {
        if (amount <= 0) {
            return true;
        }
        if (coins < amount) {
            return false;
        }
        coins = coins - amount;
        localStorage.setItem(getProgressStorageKey("platform_shared_coins_v1"), String(coins));
        renderCoins();
        return true;
    }

    function spendPoints(amount) {
        if (amount <= 0) {
            return true;
        }
        if (playerPoints < amount) {
            return false;
        }
        playerPoints = playerPoints - amount;
        localStorage.setItem(getProgressStorageKey("xoro_game_points_v1"), String(playerPoints));
        renderPlayerPointsAndRank();
        if (typeof window.syncPlayerToGlobalLeaderboard === "function") {
            window.syncPlayerToGlobalLeaderboard(playerPoints);
        }
        return true;
    }

    function addUndoCharges(amount) {
        if (amount > 0) {
            undoCharges = undoCharges + amount;
            localStorage.setItem(getProgressStorageKey("xoro_undo_charges_v1"), String(undoCharges));
            updateUndoUI();
        }
    }

    var WALLPAPER_URLS = {
        "bg-cyber": "https://images.unsplash.com/photo-1534796636912-3b95b3ab5986?auto=format&fit=crop&w=1600&q=80",
        "bg-galaxy": "https://images.unsplash.com/photo-1462331940025-496dfbfc7564?auto=format&fit=crop&w=1600&q=80",
        "bg-xoro-neon": "https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=1200&q=80",
        "bg-chess-wood": "https://images.unsplash.com/photo-1529699211952-734e80c4d42b?auto=format&fit=crop&w=1200&q=80",
        "bg-chess-marble": "https://images.unsplash.com/photo-1586165368502-1bad197a6461?auto=format&fit=crop&w=1200&q=80"
    };

    function applyEquippedCosmetics() {
        var styleTag = document.getElementById("dynamic-store-cosmetics");
        if (!styleTag) {
            styleTag = document.createElement("style");
            styleTag.id = "dynamic-store-cosmetics";
            document.head.appendChild(styleTag);
        }
        var cssText = "";
        if (equippedItems.xStyle === "neon-x") {
            cssText += ".cell.x { color: #ff007f !important; text-shadow: 0 0 12px #ff007f; }\n";
        }
        if (equippedItems.oStyle === "royal-o") {
            cssText += ".cell.o { color: #ffd700 !important; text-shadow: 0 0 12px #ffd700; }\n";
        }
        styleTag.textContent = cssText;

        var vipElement = document.getElementById("vip-badge-el");
        if (vipElement) {
            vipElement.classList.toggle("active", equippedItems.badge === "vip-badge");
        }
        var pageBgUrl = equippedItems.wallpaper && WALLPAPER_URLS[equippedItems.wallpaper];
        document.body.style.setProperty("--bg-photo", pageBgUrl ? 'url("' + pageBgUrl + '")' : "none");
        var xoroBgUrl = equippedItems.xoroBoardBg && WALLPAPER_URLS[equippedItems.xoroBoardBg];
        document.documentElement.style.setProperty("--xoro-board-bg", xoroBgUrl ? 'url("' + xoroBgUrl + '")' : "none");
        var chessBgUrl = equippedItems.chessBoardBg && WALLPAPER_URLS[equippedItems.chessBoardBg];
        document.documentElement.style.setProperty("--chess-board-bg", chessBgUrl ? 'url("' + chessBgUrl + '")' : "none");
    }

    function wipeUserProgress(ownerId) {
        var targetId = ownerId || activeProgressOwnerId;
        var keysToRemove = [
            "platform_shared_coins_v1",
            "xoro_game_points_v1",
            "xoro_game_claimed_ranks_v1",
            "xoro_undo_charges_v1",
            "xoro_owned_items_v1",
            "xoro_equipped_items_v1",
            "platform_missions_v1",
            "platform_fav_games_v1"
        ];
        for (var i = 0; i < keysToRemove.length; i++) {
            localStorage.removeItem(keysToRemove[i] + "__" + targetId);
        }
        if (targetId === activeProgressOwnerId) {
            loadUserProgress(targetId);
        }
    }
    window.wipeUserProgress = wipeUserProgress;

    var gamesHubSection = document.getElementById("games-hub-section");
    var gameMainContent = document.getElementById("game-main-content");
    var chessSection = document.getElementById("chess-section");
    var comingSoonSection = document.getElementById("coming-soon-section");
    var storeSection = document.getElementById("store-section");
    var openHubBtn = document.getElementById("open-hub-btn");
    var sharedMatchControlsEl = document.getElementById("shared-match-controls");
    var xoroControlsEl = document.getElementById("xoro-controls");
    var chessControlsEl = document.getElementById("chess-controls");
    var chessDrawBtnEl = document.getElementById("chess-claim-draw-btn");
    var gameSpecificStatsEl = document.getElementById("game-specific-stats");
    var profileSectionEl = document.getElementById("profile-section");

    var currentActiveView = "hub";
    var previousViewBeforeStore = "hub";
    var lastComingSoonGame = null;
    var botTimer = null;
    var autoResetTimer = null;

    function clearPendingGameTimers() {
        if (botTimer) {
            clearTimeout(botTimer);
            botTimer = null;
        }
        if (autoResetTimer) {
            clearTimeout(autoResetTimer);
            autoResetTimer = null;
        }
    }

    function openGamesHub() {
        clearPendingGameTimers();
        currentActiveView = "hub";
        gamesHubSection.style.display = "flex";
        gameMainContent.style.display = "none";
        chessSection.style.display = "none";
        comingSoonSection.style.display = "none";
        storeSection.style.display = "none";
        openHubBtn.style.display = "none";
        sharedMatchControlsEl.style.display = "none";
        xoroControlsEl.style.display = "none";
        chessControlsEl.style.display = "none";
        gameSpecificStatsEl.style.display = "none";
        profileSectionEl.classList.remove("hidden");
        renderCoins();
        renderMissions();
        renderGamesHubGrid();
        if (typeof window.fetchGlobalLeaderboard === "function") {
            window.fetchGlobalLeaderboard();
        }
    }
    window.openGamesHub = openGamesHub;

    function launchXoroGame() {
        currentActiveView = "xoro";
        gamesHubSection.style.display = "none";
        chessSection.style.display = "none";
        comingSoonSection.style.display = "none";
        storeSection.style.display = "none";
        gameMainContent.style.display = "flex";
        openHubBtn.style.display = "block";
        sharedMatchControlsEl.style.display = "block";
        xoroControlsEl.style.display = "block";
        chessControlsEl.style.display = "none";
        gameSpecificStatsEl.style.display = "block";
        profileSectionEl.classList.add("hidden");
        resetGame();
    }

    function launchChessGame() {
        clearPendingGameTimers();
        currentActiveView = "chess";
        gamesHubSection.style.display = "none";
        gameMainContent.style.display = "none";
        comingSoonSection.style.display = "none";
        storeSection.style.display = "none";
        chessSection.style.display = "flex";
        openHubBtn.style.display = "block";
        sharedMatchControlsEl.style.display = "block";
        xoroControlsEl.style.display = "none";
        chessControlsEl.style.display = "block";
        gameSpecificStatsEl.style.display = "block";
        profileSectionEl.classList.add("hidden");
        syncMatchControlsUI();
        renderPlayerPointsAndRank();
        initChessGame();
    }

    function launchComingSoonGame(gameItem) {
        clearPendingGameTimers();
        lastComingSoonGame = gameItem;
        currentActiveView = "coming_soon";
        gamesHubSection.style.display = "none";
        gameMainContent.style.display = "none";
        chessSection.style.display = "none";
        storeSection.style.display = "none";
        comingSoonSection.style.display = "flex";
        openHubBtn.style.display = "block";
        sharedMatchControlsEl.style.display = "none";
        xoroControlsEl.style.display = "none";
        chessControlsEl.style.display = "none";
        gameSpecificStatsEl.style.display = "none";
        profileSectionEl.classList.add("hidden");
        document.getElementById("coming-soon-icon").textContent = gameItem.icon;
        document.getElementById("coming-soon-game-name").textContent = gameItem.titleText ? gameItem.titleText : getTranslation(gameItem.titleKey);
    }

    function openStoreView() {
        clearPendingGameTimers();
        if (currentActiveView !== "store") {
            previousViewBeforeStore = currentActiveView;
        }
        currentActiveView = "store";
        gamesHubSection.style.display = "none";
        gameMainContent.style.display = "none";
        chessSection.style.display = "none";
        comingSoonSection.style.display = "none";
        openHubBtn.style.display = "none";
        sharedMatchControlsEl.style.display = "none";
        xoroControlsEl.style.display = "none";
        chessControlsEl.style.display = "none";
        gameSpecificStatsEl.style.display = "none";
        profileSectionEl.classList.remove("hidden");
        storeSection.style.display = "block";
        setStoreMessage("");
        renderCoins();
        renderPlayerPointsAndRank();
        updateUndoUI();
        renderStore();
    }

    function returnFromStore() {
        if (previousViewBeforeStore === "xoro") {
            launchXoroGame();
        } else if (previousViewBeforeStore === "chess") {
            launchChessGame();
        } else if (previousViewBeforeStore === "coming_soon" && lastComingSoonGame) {
            launchComingSoonGame(lastComingSoonGame);
        } else {
            openGamesHub();
        }
    }

    openHubBtn.addEventListener("click", openGamesHub);
    document.getElementById("open-store-btn").addEventListener("click", openStoreView);
    document.getElementById("back-from-store-btn").addEventListener("click", returnFromStore);

    var WIN_LENGTH_BY_SIZE = { 3: 3, 4: 3, 5: 4, 6: 5 };
    var humanPlayerName = getTranslation("defaultPlayer");
    var opponentType = "bot";
    var botDifficulty = "medium";
    var currentPlayer = "X";
    var boardState = [];
    var moveHistory = [];
    var gameActive = true;
    var boardSize = 3;
    var winLength = 3;
    var matchWinsX = 0;
    var matchWinsO = 0;
    var matchDraws = 0;

    var undoMoveBtn = document.getElementById("undo-move-btn");
    var undoCountDisplay = document.getElementById("undo-count-display");
    var storeUndoCountEl = document.getElementById("store-undo-count");
    var opponentSelect = document.getElementById("opponent-select");
    var player2Group = document.getElementById("player2-group");
    var player2NameInput = document.getElementById("player2-name-input");
    var difficultyGroup = document.getElementById("difficulty-group");
    var difficultySelect = document.getElementById("difficulty-select");
    var modeSelect = document.getElementById("mode-select");
    var winRuleBadge = document.getElementById("win-rule-badge");
    var scoreXLabel = document.getElementById("score-x-label");
    var scoreOLabel = document.getElementById("score-o-label");
    var scoreXVal = document.getElementById("score-x-val");
    var scoreOVal = document.getElementById("score-o-val");
    var scoreDrawVal = document.getElementById("score-draw-val");

    function syncMatchControlsUI() {
        opponentType = opponentSelect.value;
        botDifficulty = difficultySelect.value;
        difficultyGroup.style.display = (opponentType === "bot") ? "block" : "none";
        player2Group.style.display = (opponentType === "human") ? "block" : "none";
        if (chessDrawBtnEl) {
            chessDrawBtnEl.style.display = (opponentType === "human") ? "block" : "none";
        }
    }

    function updateUndoUI() {
        if (undoCountDisplay) {
            undoCountDisplay.textContent = undoCharges;
        }
        if (storeUndoCountEl) {
            storeUndoCountEl.textContent = undoCharges;
        }
        if (undoMoveBtn) {
            var canUndo = (undoCharges > 0 && moveHistory.length > 0 && gameActive && !botTimer);
            undoMoveBtn.disabled = !canUndo;
        }
    }

    function getPlayer2Label() {
        var rawValue = (player2NameInput && player2NameInput.value) ? player2NameInput.value.trim() : "";
        return rawValue ? rawValue : getTranslation("defaultPlayer2");
    }

    function getPlayerLabel(symbol) {
        if (symbol === "X") {
            return humanPlayerName || getTranslation("defaultPlayer");
        }
        return (opponentType === "bot") ? getTranslation("computerLabel") : getPlayer2Label();
    }

    function renderScoreboard() {
        if (scoreXLabel) {
            scoreXLabel.textContent = humanPlayerName || getTranslation("defaultPlayer");
        }
        if (scoreOLabel) {
            scoreOLabel.textContent = (opponentType === "bot") ? getTranslation("computerLabel") : getPlayer2Label();
        }
        if (scoreXVal) {
            scoreXVal.textContent = matchWinsX;
        }
        if (scoreOVal) {
            scoreOVal.textContent = matchWinsO;
        }
        if (scoreDrawVal) {
            scoreDrawVal.textContent = matchDraws;
        }
    }

    function setHumanPlayerName(nameValue) {
        var trimmed = (nameValue && nameValue.trim()) ? nameValue.trim() : getTranslation("defaultPlayer");
        humanPlayerName = trimmed;
        renderScoreboard();
        if (gameActive && currentActiveView === "xoro") {
            document.getElementById("status").textContent = getTranslation("turnStatus") + " " + getPlayerLabel(currentPlayer);
        }
        if (currentActiveView === "chess" && !chessGameOver && typeof updateChessStatusLabel === "function") {
            updateChessStatusLabel();
        }
    }
    window.setHumanPlayerName = setHumanPlayerName;

    function getWinningLines(size, lengthToWin) {
        var lines = [];
        var directions = [[0, 1], [1, 0], [1, 1], [1, -1]];
        for (var row = 0; row < size; row++) {
            for (var col = 0; col < size; col++) {
                for (var d = 0; d < directions.length; d++) {
                    var dr = directions[d][0];
                    var dc = directions[d][1];
                    var endRow = row + dr * (lengthToWin - 1);
                    var endCol = col + dc * (lengthToWin - 1);
                    if (endRow >= 0 && endRow < size && endCol >= 0 && endCol < size) {
                        var line = [];
                        for (var step = 0; step < lengthToWin; step++) {
                            line.push((row + dr * step) * size + (col + dc * step));
                        }
                        lines.push(line);
                    }
                }
            }
        }
        return lines;
    }

    function checkWinnerOnBoard(state, size, lengthToWin) {
        var lines = getWinningLines(size, lengthToWin);
        for (var i = 0; i < lines.length; i++) {
            var line = lines[i];
            var firstSymbol = state[line[0]];
            if (!firstSymbol) {
                continue;
            }
            var allMatch = true;
            for (var j = 1; j < line.length; j++) {
                if (state[line[j]] !== firstSymbol) {
                    allMatch = false;
                    break;
                }
            }
            if (allMatch) {
                return firstSymbol;
            }
        }
        return null;
    }

    function scoreXoroBoard(state, symbol) {
        var opponentSymbol = (symbol === "O") ? "X" : "O";
        var totalScore = 0;
        var lines = getWinningLines(boardSize, winLength);
        for (var i = 0; i < lines.length; i++) {
            var line = lines[i];
            var myCount = 0;
            var oppCount = 0;
            for (var j = 0; j < line.length; j++) {
                var cellValue = state[line[j]];
                if (cellValue === symbol) {
                    myCount++;
                } else if (cellValue === opponentSymbol) {
                    oppCount++;
                }
            }
            if (myCount > 0 && oppCount > 0) {
                continue;
            }
            if (myCount > 0) {
                totalScore += Math.pow(10, myCount);
            }
            if (oppCount > 0) {
                totalScore -= Math.pow(10, oppCount) * 1.2;
            }
        }
        return totalScore;
    }

    function minimaxXoro(state, depth, maxDepth, isMaximizing, alpha, beta) {
        var winner = checkWinnerOnBoard(state, boardSize, winLength);
        if (winner === "O") {
            return 100000 - depth;
        }
        if (winner === "X") {
            return -100000 + depth;
        }
        var availableIndices = [];
        for (var i = 0; i < state.length; i++) {
            if (state[i] === "") {
                availableIndices.push(i);
            }
        }
        if (availableIndices.length === 0 || depth >= maxDepth) {
            return scoreXoroBoard(state, "O");
        }
        if (isMaximizing) {
            var bestMax = -9999999;
            for (var m = 0; m < availableIndices.length; m++) {
                var idxMax = availableIndices[m];
                state[idxMax] = "O";
                var scoreMax = minimaxXoro(state, depth + 1, maxDepth, false, alpha, beta);
                state[idxMax] = "";
                if (scoreMax > bestMax) {
                    bestMax = scoreMax;
                }
                if (bestMax > alpha) {
                    alpha = bestMax;
                }
                if (beta <= alpha) {
                    break;
                }
            }
            return bestMax;
        } else {
            var bestMin = 9999999;
            for (var n = 0; n < availableIndices.length; n++) {
                var idxMin = availableIndices[n];
                state[idxMin] = "X";
                var scoreMin = minimaxXoro(state, depth + 1, maxDepth, true, alpha, beta);
                state[idxMin] = "";
                if (scoreMin < bestMin) {
                    bestMin = scoreMin;
                }
                if (bestMin < beta) {
                    beta = bestMin;
                }
                if (beta <= alpha) {
                    break;
                }
            }
            return bestMin;
        }
    }

    function chooseBotMove() {
        var available = [];
        for (var i = 0; i < boardState.length; i++) {
            if (boardState[i] === "") {
                available.push(i);
            }
        }
        if (available.length === 0) {
            return -1;
        }
        if (botDifficulty === "easy") {
            return available[Math.floor(Math.random() * available.length)];
        }
        if (botDifficulty === "medium" && Math.random() < 0.5) {
            return available[Math.floor(Math.random() * available.length)];
        }
        var symbols = ["O", "X"];
        for (var s = 0; s < symbols.length; s++) {
            var sym = symbols[s];
            for (var k = 0; k < available.length; k++) {
                var candidateIdx = available[k];
                var copyBoard = boardState.slice();
                copyBoard[candidateIdx] = sym;
                if (checkWinnerOnBoard(copyBoard, boardSize, winLength) === sym) {
                    return candidateIdx;
                }
            }
        }
        var bestIndex = available[0];
        var bestValue = -9999999;
        var maxDepth = (boardSize === 3) ? 9 : ((boardSize === 4) ? 4 : 3);
        for (var t = 0; t < available.length; t++) {
            var index = available[t];
            boardState[index] = "O";
            var value = minimaxXoro(boardState, 0, maxDepth, false, -9999999, 9999999);
            boardState[index] = "";
            if (value > bestValue) {
                bestValue = value;
                bestIndex = index;
            }
        }
        return bestIndex;
    }

    function triggerBotMoveIfNeeded() {
        if (currentActiveView === "xoro" && opponentType === "bot" && currentPlayer === "O" && gameActive) {
            updateUndoUI();
            botTimer = setTimeout(function () {
                botTimer = null;
                if (currentActiveView !== "xoro") {
                    return;
                }
                var chosenIndex = chooseBotMove();
                if (chosenIndex !== -1 && gameActive) {
                    makeMove(chosenIndex, "O");
                }
                updateUndoUI();
            }, 300);
        }
    }

    function checkResult(lastSymbol) {
        var winner = checkWinnerOnBoard(boardState, boardSize, winLength);
        if (winner) {
            gameActive = false;
            if (winner === "X") {
                matchWinsX = matchWinsX + 1;
            } else {
                matchWinsO = matchWinsO + 1;
            }
            renderScoreboard();
            if (opponentType === "bot") {
                if (winner === "X") {
                    var rankBonus = applyPlayerPointsDelta(3);
                    addCoins(10);
                    incrementMission("win_any_1", 1);
                    incrementMission("win_xoro_2", 1);
                    document.getElementById("status").textContent = getTranslation("winBotStatus")(getPlayerLabel(winner), 10 + rankBonus);
                } else {
                    applyPlayerPointsDelta(-1);
                    document.getElementById("status").textContent = getTranslation("loseBotStatus")(getPlayerLabel(winner));
                }
            } else {
                document.getElementById("status").textContent = getTranslation("winHumanStatus")(getPlayerLabel(winner));
            }
            autoResetTimer = setTimeout(function () {
                if (currentActiveView === "xoro") {
                    resetGame();
                }
            }, 2000);
            return true;
        }
        if (boardState.indexOf("") === -1) {
            gameActive = false;
            matchDraws = matchDraws + 1;
            renderScoreboard();
            if (opponentType === "bot") {
                var drawBonus = applyPlayerPointsDelta(1);
                addCoins(5);
                document.getElementById("status").textContent = getTranslation("drawBotStatus")(5 + drawBonus);
            } else {
                document.getElementById("status").textContent = getTranslation("drawHumanStatus");
            }
            autoResetTimer = setTimeout(function () {
                if (currentActiveView === "xoro") {
                    resetGame();
                }
            }, 2000);
            return true;
        }
        currentPlayer = (lastSymbol === "X") ? "O" : "X";
        document.getElementById("status").textContent = getTranslation("turnStatus") + " " + getPlayerLabel(currentPlayer);
        return false;
    }

    function makeMove(index, symbol) {
        if (boardState[index] !== "" || !gameActive) {
            return;
        }
        boardState[index] = symbol;
        moveHistory.push({ index: index, symbol: symbol });
        renderBoard();
        if (checkResult(symbol)) {
            updateUndoUI();
            return;
        }
        triggerBotMoveIfNeeded();
        updateUndoUI();
    }

    function renderBoard() {
        var boardElement = document.getElementById("board");
        boardElement.innerHTML = "";
        boardElement.style.gridTemplateColumns = "repeat(" + boardSize + ", 1fr)";
        boardElement.style.gridTemplateRows = "repeat(" + boardSize + ", 1fr)";
        var fontSizeMap = { 3: "2.4rem", 4: "1.9rem", 5: "1.5rem", 6: "1.25rem" };
        var cellFontSize = fontSizeMap[boardSize] || "1.6rem";

        for (var i = 0; i < boardState.length; i++) {
            (function (cellIndex) {
                var cellValue = boardState[cellIndex];
                var cellElement = document.createElement("div");
                cellElement.className = "cell" + (cellValue ? " " + cellValue.toLowerCase() : "");
                cellElement.style.fontSize = cellFontSize;
                cellElement.textContent = cellValue;
                cellElement.addEventListener("click", function () {
                    if (boardState[cellIndex] !== "" || !gameActive || (opponentType === "bot" && currentPlayer === "O")) {
                        return;
                    }
                    makeMove(cellIndex, currentPlayer);
                });
                boardElement.appendChild(cellElement);
            })(i);
        }
    }

    function resetGame() {
        clearPendingGameTimers();
        boardSize = parseInt(modeSelect.value, 10) || 3;
        winLength = WIN_LENGTH_BY_SIZE[boardSize] || 3;
        syncMatchControlsUI();
        winRuleBadge.textContent = getTranslation("winRuleText")(winLength);
        renderScoreboard();
        renderPlayerPointsAndRank();
        currentPlayer = (Math.random() < 0.5) ? "X" : "O";
        gameActive = true;
        boardState = [];
        for (var i = 0; i < boardSize * boardSize; i++) {
            boardState.push("");
        }
        moveHistory = [];
        document.getElementById("status").textContent = getTranslation("turnStatus") + " " + getPlayerLabel(currentPlayer);
        renderBoard();
        updateUndoUI();
        triggerBotMoveIfNeeded();
    }

    undoMoveBtn.addEventListener("click", function () {
        if (undoCharges <= 0 || moveHistory.length === 0 || !gameActive || botTimer) {
            return;
        }
        if (opponentType === "bot") {
            var lastMove = moveHistory.pop();
            if (lastMove) {
                boardState[lastMove.index] = "";
                if (lastMove.symbol === "O" && moveHistory.length > 0) {
                    var previousMove = moveHistory.pop();
                    if (previousMove) {
                        boardState[previousMove.index] = "";
                    }
                }
            }
            currentPlayer = "X";
        } else {
            var lastHumanMove = moveHistory.pop();
            if (lastHumanMove) {
                boardState[lastHumanMove.index] = "";
                currentPlayer = lastHumanMove.symbol;
            }
        }
        undoCharges = undoCharges - 1;
        localStorage.setItem(getProgressStorageKey("xoro_undo_charges_v1"), String(undoCharges));
        document.getElementById("status").textContent = getTranslation("turnStatus") + " " + getPlayerLabel(currentPlayer);
        renderBoard();
        updateUndoUI();
    });

    opponentSelect.addEventListener("change", function () {
        syncMatchControlsUI();
        matchWinsX = 0;
        matchWinsO = 0;
        matchDraws = 0;
        if (currentActiveView === "xoro") {
            resetGame();
        } else if (currentActiveView === "chess") {
            initChessGame();
        }
    });

    player2NameInput.addEventListener("input", function () {
        renderScoreboard();
        if (currentActiveView === "chess" && !chessGameOver) {
            updateChessStatusLabel();
        }
    });

    difficultySelect.addEventListener("change", function () {
        syncMatchControlsUI();
        if (currentActiveView === "xoro") {
            resetGame();
        } else if (currentActiveView === "chess") {
            initChessGame();
        }
    });

    modeSelect.addEventListener("change", resetGame);
    document.getElementById("reset-game-btn").addEventListener("click", resetGame);

    var PIECE_GLYPHS = { wK: "♔", wQ: "♕", wR: "♖", wB: "♗", wN: "♘", wP: "♙", bK: "♚", bQ: "♛", bR: "♜", bB: "♝", bN: "♞", bP: "♟" };
    var PIECE_VALUES = { P: 1, N: 3, B: 3, R: 5, Q: 9, K: 100 };
    var chessBoard = [];
    var chessTurn = "w";
    var chessSelected = null;
    var chessHistory = [];
    var chessGameOver = false;
    var chessLastMove = null;
    var chessMatchRecorded = false;

    function getChessWhiteLabel() {
        return humanPlayerName || getTranslation("defaultPlayer");
    }

    function getChessBlackLabel() {
        return (opponentType === "bot") ? getTranslation("computerLabel") : getPlayer2Label();
    }

    function isInsideChessBoard(row, col) {
        return row >= 0 && row < 8 && col >= 0 && col < 8;
    }

    function findKingPosition(board, color) {
        for (var r = 0; r < 8; r++) {
            for (var c = 0; c < 8; c++) {
                if (board[r][c] === color + "K") {
                    return { row: r, col: c };
                }
            }
        }
        return null;
    }

    function isSquareAttacked(board, targetRow, targetCol, attackerColor) {
        for (var r = 0; r < 8; r++) {
            for (var c = 0; c < 8; c++) {
                var piece = board[r][c];
                if (piece && piece.charAt(0) === attackerColor) {
                    var moves = getPseudoMoves(board, r, c);
                    for (var i = 0; i < moves.length; i++) {
                        if (moves[i][0] === targetRow && moves[i][1] === targetCol) {
                            return true;
                        }
                    }
                }
            }
        }
        return false;
    }

    function isKingInCheck(board, color) {
        var kingPos = findKingPosition(board, color);
        if (!kingPos) {
            return false;
        }
        var opponentColor = (color === "w") ? "b" : "w";
        return isSquareAttacked(board, kingPos.row, kingPos.col, opponentColor);
    }

    function cloneChessBoard(board) {
        var copy = [];
        for (var r = 0; r < 8; r++) {
            copy.push(board[r].slice());
        }
        return copy;
    }

    function getPseudoMoves(board, row, col) {
        var piece = board[row][col];
        if (!piece) {
            return [];
        }
        var color = piece.charAt(0);
        var type = piece.charAt(1);
        var moves = [];

        if (type === "P") {
            var dir = (color === "w") ? -1 : 1;
            var startRow = (color === "w") ? 6 : 1;
            if (isInsideChessBoard(row + dir, col) && !board[row + dir][col]) {
                moves.push([row + dir, col]);
                if (row === startRow && !board[row + dir * 2][col]) {
                    moves.push([row + dir * 2, col]);
                }
            }
            var captures = [-1, 1];
            for (var i = 0; i < captures.length; i++) {
                var capCol = col + captures[i];
                if (isInsideChessBoard(row + dir, capCol)) {
                    var targetPiece = board[row + dir][capCol];
                    if (targetPiece && targetPiece.charAt(0) !== color) {
                        moves.push([row + dir, capCol]);
                    }
                }
            }
        } else if (type === "N") {
            var knightOffsets = [[-2, -1], [-2, 1], [-1, -2], [-1, 2], [1, -2], [1, 2], [2, -1], [2, 1]];
            for (var n = 0; n < knightOffsets.length; n++) {
                var nr = row + knightOffsets[n][0];
                var nc = col + knightOffsets[n][1];
                if (isInsideChessBoard(nr, nc) && (!board[nr][nc] || board[nr][nc].charAt(0) !== color)) {
                    moves.push([nr, nc]);
                }
            }
        } else if (type === "K") {
            var kingOffsets = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]];
            for (var k = 0; k < kingOffsets.length; k++) {
                var kr = row + kingOffsets[k][0];
                var kc = col + kingOffsets[k][1];
                if (isInsideChessBoard(kr, kc) && (!board[kr][kc] || board[kr][kc].charAt(0) !== color)) {
                    moves.push([kr, kc]);
                }
            }
        } else {
            var dirs = [];
            if (type === "R" || type === "Q") {
                dirs.push([-1, 0], [1, 0], [0, -1], [0, 1]);
            }
            if (type === "B" || type === "Q") {
                dirs.push([-1, -1], [-1, 1], [1, -1], [1, 1]);
            }
            for (var d = 0; d < dirs.length; d++) {
                var sr = row + dirs[d][0];
                var sc = col + dirs[d][1];
                while (isInsideChessBoard(sr, sc)) {
                    if (!board[sr][sc]) {
                        moves.push([sr, sc]);
                    } else {
                        if (board[sr][sc].charAt(0) !== color) {
                            moves.push([sr, sc]);
                        }
                        break;
                    }
                    sr += dirs[d][0];
                    sc += dirs[d][1];
                }
            }
        }
        return moves;
    }

    function getLegalMoves(board, row, col) {
        var piece = board[row][col];
        if (!piece) {
            return [];
        }
        var color = piece.charAt(0);
        var pseudo = getPseudoMoves(board, row, col);
        var legal = [];
        for (var i = 0; i < pseudo.length; i++) {
            var targetRow = pseudo[i][0];
            var targetCol = pseudo[i][1];
            var copyBoard = cloneChessBoard(board);
            copyBoard[targetRow][targetCol] = copyBoard[row][col];
            copyBoard[row][col] = null;
            if (copyBoard[targetRow][targetCol] === "wP" && targetRow === 0) {
                copyBoard[targetRow][targetCol] = "wQ";
            }
            if (copyBoard[targetRow][targetCol] === "bP" && targetRow === 7) {
                copyBoard[targetRow][targetCol] = "bQ";
            }
            if (!isKingInCheck(copyBoard, color)) {
                legal.push([targetRow, targetCol]);
            }
        }
        return legal;
    }

    function updateChessStatusLabel() {
        var statusElement = document.getElementById("chess-status");
        if (!statusElement || chessGameOver) {
            return;
        }
        var baseText = (chessTurn === "w")
            ? getTranslation("chessWhiteTurn")(getChessWhiteLabel())
            : getTranslation("chessBlackTurn")(getChessBlackLabel());
        statusElement.textContent = isKingInCheck(chessBoard, chessTurn) ? (baseText + getTranslation("chessCheckSuffix")) : baseText;
    }

    function createInitialChessBoard() {
        var backRank = ["R", "N", "B", "Q", "K", "B", "N", "R"];
        var board = [];
        for (var r = 0; r < 8; r++) {
            var rowArray = [];
            for (var c = 0; c < 8; c++) {
                if (r === 0) {
                    rowArray.push("b" + backRank[c]);
                } else if (r === 1) {
                    rowArray.push("bP");
                } else if (r === 6) {
                    rowArray.push("wP");
                } else if (r === 7) {
                    rowArray.push("w" + backRank[c]);
                } else {
                    rowArray.push(null);
                }
            }
            board.push(rowArray);
        }
        return board;
    }

    function initChessGame() {
        clearPendingGameTimers();
        chessBoard = createInitialChessBoard();
        chessTurn = "w";
        chessSelected = null;
        chessHistory = [];
        chessGameOver = false;
        chessLastMove = null;
        chessMatchRecorded = false;
        updateChessStatusLabel();
        renderChessBoard();
    }

    function finishChessMatch(outcome) {
        if (chessGameOver) {
            return;
        }
        chessGameOver = true;
        if (!chessMatchRecorded) {
            chessMatchRecorded = true;
            incrementMission("play_chess_1", 1);
        }
        if (opponentType === "bot") {
            if (outcome === "win") {
                applyPlayerPointsDelta(10);
                addCoins(100);
                incrementMission("win_any_1", 1);
                document.getElementById("chess-status").textContent = getTranslation("chessWinMsg");
            } else if (outcome === "draw") {
                applyPlayerPointsDelta(5);
                addCoins(50);
                document.getElementById("chess-status").textContent = getTranslation("chessDrawMsg");
            } else {
                applyPlayerPointsDelta(-2);
                document.getElementById("chess-status").textContent = getTranslation("chessLossMsg");
            }
        } else {
            if (outcome === "draw") {
                document.getElementById("chess-status").textContent = getTranslation("drawHumanStatus");
            } else {
                var winnerName = (outcome === "win") ? getChessWhiteLabel() : getChessBlackLabel();
                document.getElementById("chess-status").textContent = getTranslation("winHumanStatus")(winnerName);
            }
        }
    }

    function chooseChessBotMove() {
        var candidates = [];
        for (var r = 0; r < 8; r++) {
            for (var c = 0; c < 8; c++) {
                var piece = chessBoard[r][c];
                if (piece && piece.charAt(0) === "b") {
                    var moves = getLegalMoves(chessBoard, r, c);
                    for (var i = 0; i < moves.length; i++) {
                        var tr = moves[i][0];
                        var tc = moves[i][1];
                        var copyBoard = cloneChessBoard(chessBoard);
                        var captured = copyBoard[tr][tc];
                        copyBoard[tr][tc] = copyBoard[r][c];
                        copyBoard[r][c] = null;
                        if (copyBoard[tr][tc] === "bP" && tr === 7) {
                            copyBoard[tr][tc] = "bQ";
                        }
                        var score = (captured ? PIECE_VALUES[captured.charAt(1)] * 12 : 0);
                        if (isKingInCheck(copyBoard, "b")) {
                            score -= 500;
                        }
                        if (isKingInCheck(copyBoard, "w")) {
                            score += 45;
                        }
                        score += Math.random() * 5;
                        candidates.push({ fromRow: r, fromCol: c, toRow: tr, toCol: tc, score: score });
                    }
                }
            }
        }
        if (candidates.length === 0) {
            return null;
        }
        candidates.sort(function (a, b) {
            return b.score - a.score;
        });
        return candidates[0];
    }

    function hasAnyLegalMove(board, color) {
        for (var r = 0; r < 8; r++) {
            for (var c = 0; c < 8; c++) {
                var piece = board[r][c];
                if (piece && piece.charAt(0) === color) {
                    if (getLegalMoves(board, r, c).length > 0) {
                        return true;
                    }
                }
            }
        }
        return false;
    }

    function applyChessMove(fromRow, fromCol, toRow, toCol) {
        chessHistory.push({
            board: cloneChessBoard(chessBoard),
            turn: chessTurn,
            lastMove: chessLastMove ? { fromRow: chessLastMove.fromRow, fromCol: chessLastMove.fromCol, toRow: chessLastMove.toRow, toCol: chessLastMove.toCol } : null
        });
        var movingPiece = chessBoard[fromRow][fromCol];
        chessBoard[toRow][toCol] = movingPiece;
        chessBoard[fromRow][fromCol] = null;
        if (movingPiece === "wP" && toRow === 0) {
            chessBoard[toRow][toCol] = "wQ";
        }
        if (movingPiece === "bP" && toRow === 7) {
            chessBoard[toRow][toCol] = "bQ";
        }
        chessLastMove = { fromRow: fromRow, fromCol: fromCol, toRow: toRow, toCol: toCol };
        chessTurn = (chessTurn === "w") ? "b" : "w";
        renderChessBoard();

        if (!hasAnyLegalMove(chessBoard, chessTurn)) {
            var inCheck = isKingInCheck(chessBoard, chessTurn);
            var outcome = inCheck ? ((chessTurn === "b") ? "win" : "loss") : "draw";
            finishChessMatch(outcome);
            return;
        }
        updateChessStatusLabel();

        if (opponentType === "bot" && chessTurn === "b" && !chessGameOver) {
            botTimer = setTimeout(function () {
                botTimer = null;
                if (currentActiveView !== "chess" || chessGameOver) {
                    return;
                }
                var pick = chooseChessBotMove();
                if (!pick) {
                    finishChessMatch(isKingInCheck(chessBoard, "b") ? "win" : "draw");
                    return;
                }
                applyChessMove(pick.fromRow, pick.fromCol, pick.toRow, pick.toCol);
            }, 320);
        }
    }

    function renderChessBoard() {
        var boardElement = document.getElementById("chess-board");
        boardElement.innerHTML = "";
        var legalMap = {};
        if (chessSelected) {
            var legalMoves = getLegalMoves(chessBoard, chessSelected.row, chessSelected.col);
            for (var i = 0; i < legalMoves.length; i++) {
                legalMap[legalMoves[i][0] + "," + legalMoves[i][1]] = true;
            }
        }
        var checkedKingPos = (!chessGameOver && isKingInCheck(chessBoard, chessTurn)) ? findKingPosition(chessBoard, chessTurn) : null;

        for (var r = 0; r < 8; r++) {
            for (var c = 0; c < 8; c++) {
                (function (row, col) {
                    var squareEl = document.createElement("div");
                    var isLightSquare = ((row + col) % 2 === 0);
                    squareEl.className = "chess-sq " + (isLightSquare ? "light" : "dark");
                    if (checkedKingPos && checkedKingPos.row === row && checkedKingPos.col === col) {
                        squareEl.classList.add("in-check");
                    }
                    if (chessSelected && chessSelected.row === row && chessSelected.col === col) {
                        squareEl.classList.add("selected");
                    }
                    if (legalMap[row + "," + col]) {
                        squareEl.classList.add("legal");
                    }
                    if (chessLastMove && ((chessLastMove.fromRow === row && chessLastMove.fromCol === col) || (chessLastMove.toRow === row && chessLastMove.toCol === col))) {
                        squareEl.classList.add("last-move");
                    }
                    var piece = chessBoard[row][col];
                    if (piece) {
                        squareEl.textContent = PIECE_GLYPHS[piece] || "";
                    }
                    squareEl.addEventListener("click", function () {
                        if (chessGameOver || (opponentType === "bot" && chessTurn !== "w")) {
                            return;
                        }
                        if (chessSelected && legalMap[row + "," + col]) {
                            var prevSelected = chessSelected;
                            chessSelected = null;
                            applyChessMove(prevSelected.row, prevSelected.col, row, col);
                            return;
                        }
                        if (piece && piece.charAt(0) === chessTurn) {
                            chessSelected = { row: row, col: col };
                        } else {
                            chessSelected = null;
                        }
                        renderChessBoard();
                    });
                    boardElement.appendChild(squareEl);
                })(r, c);
            }
        }
    }

    document.getElementById("chess-reset-btn").addEventListener("click", initChessGame);
    document.getElementById("chess-undo-btn").addEventListener("click", function () {
        if (chessGameOver || chessHistory.length === 0) {
            return;
        }
        var steps = (opponentType === "bot") ? 2 : 1;
        if (chessHistory.length < steps) {
            return;
        }
        var previousSnapshot = null;
        for (var i = 0; i < steps; i++) {
            previousSnapshot = chessHistory.pop();
        }
        if (!previousSnapshot) {
            return;
        }
        chessBoard = cloneChessBoard(previousSnapshot.board);
        chessTurn = previousSnapshot.turn;
        chessLastMove = previousSnapshot.lastMove;
        chessSelected = null;
        updateChessStatusLabel();
        renderChessBoard();
    });
    document.getElementById("chess-claim-draw-btn").addEventListener("click", function () {
        if (opponentType !== "bot") {
            finishChessMatch("draw");
        }
    });
    document.getElementById("chess-resign-btn").addEventListener("click", function () {
        finishChessMatch("loss");
    });

    var STORE_PRODUCTS = [
        { id: "neon-x", price: 50, tag: "✦ X", slot: "xStyle" },
        { id: "royal-o", price: 50, tag: "◯ O", slot: "oStyle" },
        { id: "undo-single", price: 75, tag: "↩", slot: "consumable" },
        { id: "vip-badge", price: 1000, pointsPrice: 500, tag: "★ VIP", slot: "badge" },
        { id: "bg-cyber", price: 150, tag: "🌌", slot: "wallpaper", img: WALLPAPER_URLS["bg-cyber"] },
        { id: "bg-galaxy", price: 150, tag: "✨", slot: "wallpaper", img: WALLPAPER_URLS["bg-galaxy"] },
        { id: "bg-xoro-neon", price: 150, tag: "X/O", slot: "xoroBoardBg", img: WALLPAPER_URLS["bg-xoro-neon"] },
        { id: "bg-chess-wood", price: 150, tag: "♟️", slot: "chessBoardBg", img: WALLPAPER_URLS["bg-chess-wood"] },
        { id: "bg-chess-marble", price: 180, tag: "🏛️", slot: "chessBoardBg", img: WALLPAPER_URLS["bg-chess-marble"] }
    ];

    var storeProductsEl = document.getElementById("store-products");
    var storeMsgEl = document.getElementById("store-msg");

    function setStoreMessage(messageText, isSuccess) {
        var successFlag = (isSuccess === undefined) ? true : isSuccess;
        if (storeMsgEl) {
            storeMsgEl.style.color = successFlag ? "var(--success-color)" : "var(--danger-color)";
            storeMsgEl.textContent = messageText || "";
        }
    }

    function getProductName(productId) {
        if (TRANSLATIONS[currentLang] && TRANSLATIONS[currentLang].products && TRANSLATIONS[currentLang].products[productId]) {
            return TRANSLATIONS[currentLang].products[productId];
        }
        return productId;
    }

    function findStoreProduct(productId) {
        for (var i = 0; i < STORE_PRODUCTS.length; i++) {
            if (STORE_PRODUCTS[i].id === productId) {
                return STORE_PRODUCTS[i];
            }
        }
        return null;
    }

    function toggleEquipItem(productId) {
        var product = findStoreProduct(productId);
        if (!product || product.slot === "consumable") {
            return;
        }
        var productName = getProductName(productId);
        if (equippedItems[product.slot] === productId) {
            delete equippedItems[product.slot];
            setStoreMessage(getTranslation("storeDeactivated")(productName), true);
        } else {
            equippedItems[product.slot] = productId;
            setStoreMessage(getTranslation("storeEquipped")(productName), true);
        }
        localStorage.setItem(getProgressStorageKey("xoro_equipped_items_v1"), JSON.stringify(equippedItems));
        applyEquippedCosmetics();
        renderStore();
    }

    function buyProductWithCoins(productId) {
        var product = findStoreProduct(productId);
        if (!product) {
            return;
        }
        var productName = getProductName(productId);
        if (product.slot !== "consumable" && ownedItems.indexOf(productId) !== -1) {
            toggleEquipItem(productId);
            return;
        }
        if (!spendCoins(product.price)) {
            setStoreMessage(getTranslation("storeNotEnoughCoins")(product.price - coins, productName), false);
            return;
        }
        completePurchase(product, productName);
    }

    function buyProductWithPoints(productId) {
        var product = findStoreProduct(productId);
        if (!product || !product.pointsPrice) {
            return;
        }
        var productName = getProductName(productId);
        if (ownedItems.indexOf(productId) !== -1) {
            toggleEquipItem(productId);
            return;
        }
        if (!spendPoints(product.pointsPrice)) {
            setStoreMessage(getTranslation("storeNotEnoughPts")(product.pointsPrice - playerPoints, productName), false);
            return;
        }
        completePurchase(product, productName);
    }

    function completePurchase(product, productName) {
        if (product.id === "undo-single") {
            addUndoCharges(1);
            setStoreMessage(getTranslation("storeUndoSuccess")(undoCharges), true);
        } else {
            if (ownedItems.indexOf(product.id) === -1) {
                ownedItems.push(product.id);
            }
            equippedItems[product.slot] = product.id;
            localStorage.setItem(getProgressStorageKey("xoro_owned_items_v1"), JSON.stringify(ownedItems));
            localStorage.setItem(getProgressStorageKey("xoro_equipped_items_v1"), JSON.stringify(equippedItems));
            applyEquippedCosmetics();
            setStoreMessage(getTranslation("storeBuySuccess")(productName), true);
        }
        renderStore();
    }

    function renderStore() {
        var chunks = [];
        for (var i = 0; i < STORE_PRODUCTS.length; i++) {
            var p = STORE_PRODUCTS[i];
            var pName = getProductName(p.id);
            var isOwned = (p.slot !== "consumable" && ownedItems.indexOf(p.id) !== -1);
            var isEquipped = (p.slot !== "consumable" && equippedItems[p.slot] === p.id);
            var thumbHtml = p.img
                ? '<img class="product-thumb" src="' + p.img + '" alt="' + pName + '">'
                : '<div class="product-badge">' + p.tag + '</div>';
            var actionsHtml = "";
            if (isOwned) {
                var btnClass = isEquipped ? "btn-danger" : "btn-secondary";
                var btnLabel = isEquipped ? getTranslation("deactivateBtn") : getTranslation("activateBtn");
                actionsHtml = '<button type="button" class="btn ' + btnClass + ' btn-sm" style="margin:0;" onclick="toggleEquipItem(\'' + p.id + '\')">' + btnLabel + '</button>';
            } else {
                actionsHtml = '<button type="button" class="btn btn-primary btn-sm" style="margin:0;" onclick="buyProductWithCoins(\'' + p.id + '\')">' + getTranslation("buyCoinsBtn")(p.price) + '</button>';
                if (p.pointsPrice) {
                    actionsHtml += '<button type="button" class="btn btn-secondary btn-sm" style="margin:0;" onclick="buyProductWithPoints(\'' + p.id + '\')">' + getTranslation("buyPointsBtn")(p.pointsPrice) + '</button>';
                }
            }
            var priceLabel = "";
            if (isOwned) {
                priceLabel = isEquipped ? getTranslation("equippedTag") : getTranslation("ownedTag");
            } else if (p.pointsPrice) {
                priceLabel = p.price + " " + getTranslation("currencyUnit") + " / " + p.pointsPrice + " " + getTranslation("pointUnit");
            } else {
                priceLabel = p.price + " " + getTranslation("currencyUnit");
            }
            chunks.push(
                '<div class="product-card">' +
                    '<div>' + thumbHtml + '<h4 style="margin:8px 0 4px;">' + pName + '</h4><div class="product-price">' + priceLabel + '</div></div>' +
                    '<div class="store-actions">' + actionsHtml + '</div>' +
                '</div>'
            );
        }
        storeProductsEl.innerHTML = chunks.join("");
    }
    window.buyProductWithCoins = buyProductWithCoins;
    window.buyProductWithPoints = buyProductWithPoints;
    window.toggleEquipItem = toggleEquipItem;

    var privacyModal = document.getElementById("privacy-modal");
    var privacyButtons = document.querySelectorAll(".open-privacy-btn");
    for (var pIdx = 0; pIdx < privacyButtons.length; pIdx++) {
        privacyButtons[pIdx].addEventListener("click", function () {
            privacyModal.classList.add("open");
        });
    }
    document.getElementById("close-privacy-btn").addEventListener("click", function () {
        privacyModal.classList.remove("open");
    });
    privacyModal.addEventListener("click", function (event) {
        if (event.target === privacyModal) {
            privacyModal.classList.remove("open");
        }
    });

    applyPanelOpacity(panelOpacity);
    applyLanguage(currentLang);
    applyTheme(currentTheme);
    renderCoins();
    renderPlayerPointsAndRank();
    renderMissions();
    renderGamesHubGrid();
    updateUndoUI();
    applyEquippedCosmetics();
    openGamesHub();
</script>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
    var supabaseUrl = "https://qxqlhlwvgsewliraaibf.supabase.co";
    var supabaseKey = "sb_publishable_XslpKd9KR-_y0K7QnQddGw_-h7abgQQ";
    var supabaseClient = window.supabase.createClient(supabaseUrl, supabaseKey);
    window.supabaseClient = supabaseClient;
    console.log("Supabase connected!");
</script>

<script>
    (function () {
        var SESSION_KEY = "platform_local_session_v1";
        var SESSION_KEY = "platform_local_session_v1";
        var LB_KEY = "platform_local_leaderboard_v1";

        var authScreen = document.getElementById("auth-screen");
        var appScreen = document.getElementById("app-screen");
        var profileTopWrapper = document.getElementById("profile-top-wrapper");
        var authQuickControls = document.getElementById("auth-quick-controls");
        var topProfileName = document.getElementById("top-profile-name");
        var popoverName = document.getElementById("popover-name");
        var popoverEmail = document.getElementById("popover-email");
        var tabLogin = document.getElementById("tab-login");
        var tabSignup = document.getElementById("tab-signup");
        var loginForm = document.getElementById("login-form");
        var signupForm = document.getElementById("signup-form");
        var loginEmailInput = document.getElementById("login-email");
        var signupEmailInput = document.getElementById("signup-email");
        var signupPassInput = document.getElementById("signup-password");
        var loginPassInput = document.getElementById("login-password");
        var guestNameInput = document.getElementById("guest-name");
        var gmailDatalist = document.getElementById("gmail-suggestions");
        var forgotPassBtn = document.getElementById("forgot-pass-btn");
        var anonBtn = document.getElementById("anon-btn");
        var logoutBtn = document.getElementById("logout-btn");
        var logoutConfirmModal = document.getElementById("logout-confirm-modal");
        var logoutConfirmDesc = document.getElementById("logout-confirm-desc");
        var confirmLogoutYes = document.getElementById("confirm-logout-yes");
        var confirmLogoutNo = document.getElementById("confirm-logout-no");
        var authError = document.getElementById("auth-error");
        var authInfo = document.getElementById("auth-info");
        var usernameDisplay = document.getElementById("username");
        var userEmailDisplay = document.getElementById("user-email");
        var initialsDisplay = document.getElementById("initials");
        var editNameTrigger = document.getElementById("edit-name-trigger");
        var editNameBox = document.getElementById("edit-name-box");
        var newNameInput = document.getElementById("new-name-input");
        var saveNameBtn = document.getElementById("save-name-btn");
        var cancelNameBtn = document.getElementById("cancel-name-btn");
        var profileMsg = document.getElementById("profile-msg");

        var activeGuestName = "";
        var currentUserRef = null;

        function translate(key) {
            return (typeof window.getTranslation === "function") ? window.getTranslation(key) : key;
        }
        function clearMessages() { authError.textContent = ""; authInfo.textContent = ""; }
        function setError(msg) { authInfo.textContent = ""; authError.textContent = msg || ""; }
        function setInfo(msg) { authError.textContent = ""; authInfo.textContent = msg || ""; }
        function setProfileMessage(msg, isOk) { profileMsg.style.color = isOk ? "var(--success-color)" : "var(--danger-color)"; profileMsg.textContent = msg || ""; }

        function maskEmailForDisplay(email) {
            if (!email || email.indexOf("@") === -1) {
                return "";
            }
            var parts = email.split("@");
            var localPart = parts[0];
            var domainPart = parts[1].toLowerCase() === "gmail.com" ? "gmail.com" : parts[1];
            return localPart.slice(0, 3) + "@" + domainPart;
        }

        function applyPlayerName(nameValue) {
            var cleanName = (nameValue || translate("defaultPlayer")).trim();
            usernameDisplay.textContent = cleanName;
            initialsDisplay.textContent = cleanName.charAt(0) ? cleanName.charAt(0).toUpperCase() : "X";
            if (topProfileName) { topProfileName.textContent = cleanName; }
            if (popoverName) { popoverName.textContent = cleanName; }
            if (typeof window.setHumanPlayerName === "function") {
                window.setHumanPlayerName(cleanName);
            }
        }

        function isEnglishOnly(pass) { return /^[A-Za-z0-9!@#$%^&*()_+\-=[\]{};':"\\|,.<>/?~`]+$/.test(pass); }
        function hasUppercase(pass) { return /[A-Z]/.test(pass); }
        function hasLowerAndNumber(pass) { return /[a-z]/.test(pass) && /\d/.test(pass); }
        function hasMinLength8(pass) { return pass.length >= 8; }
        function isValidSignupPassword(pass) { return isEnglishOnly(pass) && hasUppercase(pass) && hasLowerAndNumber(pass) && hasMinLength8(pass); }
        function isValidEmailFormat(email) { return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email); }

        function updateRuleListUI(listId, passwordValue) {
            var listElement = document.getElementById(listId);
            if (!listElement) { return; }
            var checks = {
                eng: isEnglishOnly(passwordValue),
                upper: hasUppercase(passwordValue),
                lowernum: hasLowerAndNumber(passwordValue),
                len8: hasMinLength8(passwordValue)
            };
            var items = listElement.querySelectorAll("li[data-rule]");
            for (var i = 0; i < items.length; i++) {
                var li = items[i];
                var ok = Boolean(checks[li.getAttribute("data-rule")]);
                li.classList.toggle("rule-ok", ok);
                li.classList.toggle("rule-bad", !ok);
                var icon = li.querySelector(".pass-rule-icon");
                if (icon) { icon.textContent = ok ? "✓" : "✗"; }
            }
        }

        window.refreshAllPasswordRulesUI = function () {
            updateRuleListUI("signup-pass-rules", signupPassInput ? signupPassInput.value : "");
            updateRuleListUI("login-pass-rules", loginPassInput ? loginPassInput.value : "");
        };

        signupPassInput.addEventListener("input", function () { updateRuleListUI("signup-pass-rules", signupPassInput.value); });
        loginPassInput.addEventListener("input", function () { updateRuleListUI("login-pass-rules", loginPassInput.value); });

        function getSession() { try { return JSON.parse(localStorage.getItem(SESSION_KEY) || "null"); } catch (e) { return null; } }
        function setSession(user) { if (user) { localStorage.setItem(SESSION_KEY, JSON.stringify(user)); } else { localStorage.removeItem(SESSION_KEY); } }
        function getLeaderboardRows() { try { return JSON.parse(localStorage.getItem(LB_KEY) || "[]"); } catch (e) { return []; } }
        function saveLeaderboardRows(rows) { localStorage.setItem(LB_KEY, JSON.stringify(rows)); }

        function syncPlayerToGlobalLeaderboard(pointsOverride) {
            if (!currentUserRef || !currentUserRef.isAnonymous) { return; }
            var pts = (typeof pointsOverride === "number") ? pointsOverride : ((typeof window.getCurrentPlayerPoints === "function") ? window.getCurrentPlayerPoints() : 0);
            var entry = { uid: currentUserRef.uid, name: usernameDisplay.textContent.trim() || translate("defaultPlayer"), points: pts, isGuest: true };
            var rows = getLeaderboardRows().filter(function (row) { return row.uid !== entry.uid; });
            rows.push(entry);
            saveLeaderboardRows(rows);
        }
        window.syncPlayerToGlobalLeaderboard = syncPlayerToGlobalLeaderboard;

        async function fetchGlobalLeaderboard() {
            var tbody = document.getElementById("global-leaderboard-body");
            if (!tbody) { return; }
            var rows = getLeaderboardRows().slice();
            if (currentUserRef && !currentUserRef.isAnonymous) {
                var lbResult = await supabaseClient.from("profiles").select("id, username, points").order("points", { ascending: false }).limit(10);
                if (lbResult.error) { console.error("Leaderboard load failed:", lbResult.error.message); }
                else { rows = (lbResult.data || []).map(function (p) { return { uid: p.id, name: p.username, points: p.points || 0, isGuest: false }; }); }
            }
            var currentPts = (typeof window.getCurrentPlayerPoints === "function") ? window.getCurrentPlayerPoints() : 0;
            var currentName = usernameDisplay.textContent.trim() || translate("defaultPlayer");
            var currentUid = currentUserRef ? currentUserRef.uid : "local-user";
            var foundCurrent = false;
            for (var i = 0; i < rows.length; i++) {
                if (rows[i].uid === currentUid) {
                    rows[i].name = currentName;
                    rows[i].points = currentPts;
                    foundCurrent = true;
                }
            }
            if (!foundCurrent) {
                rows.push({ uid: currentUid, name: currentName, points: currentPts, isGuest: currentUserRef ? Boolean(currentUserRef.isAnonymous) : false });
            }
            rows.sort(function (a, b) { return (b.points || 0) - (a.points || 0); });
            rows = rows.slice(0, 10);
            if (rows.length === 0) {
                tbody.innerHTML = '<tr><td colspan="4" style="text-align:center;color:var(--muted-text);">' + translate("lbEmpty") + '</td></tr>';
                return;
            }
            var htmlChunks = [];
            for (var j = 0; j < rows.length; j++) {
                var entry = rows[j];
                var pos = j + 1;
                var posClass = (pos === 1) ? "rank-pos-1" : ((pos === 2) ? "rank-pos-2" : ((pos === 3) ? "rank-pos-3" : ""));
                var tierName = (typeof window.getRankNameForPoints === "function") ? window.getRankNameForPoints(entry.points || 0) : "";
                var isCurrent = (entry.uid === currentUid);
                var safeName = String(entry.name || translate("defaultPlayer")).replace(/[<>&"']/g, "");
                var youSuffix = isCurrent ? (" • " + translate("youTag")) : "";
                htmlChunks.push(
                    '<tr class="' + (isCurrent ? "current-user-row" : "") + '">' +
                        '<td><span class="rank-pos-badge ' + posClass + '">' + pos + '</span></td>' +
                        '<td>' + safeName + youSuffix + '</td>' +
                        '<td>' + tierName + '</td>' +
                        '<td style="color:var(--accent-color);font-weight:bold;">' + (entry.points || 0) + '</td>' +
                    '</tr>'
                );
            }
            tbody.innerHTML = htmlChunks.join("");
        }
        window.fetchGlobalLeaderboard = fetchGlobalLeaderboard;

        document.getElementById("refresh-leaderboard-btn").addEventListener("click", function () {
            syncPlayerToGlobalLeaderboard();
            fetchGlobalLeaderboard();
        });

        async function handleSignedInUser(user) {
            currentUserRef = user;
            if (user) {
                authScreen.style.display = "none";
                appScreen.style.display = "flex";
                if (profileTopWrapper) { profileTopWrapper.style.display = "inline-block"; }
                if (authQuickControls) { authQuickControls.style.display = "none"; }
                editNameBox.style.display = "none";
                setProfileMessage("");
                if (user.isAnonymous) {
                    if (typeof window.wipeUserProgress === "function") { window.wipeUserProgress(user.uid); }
                    var guestMasked = translate("guestTag");
                    userEmailDisplay.textContent = guestMasked;
                    if (popoverEmail) { popoverEmail.textContent = guestMasked; }
                    applyPlayerName(activeGuestName || user.displayName || "Guest");
                    syncPlayerToGlobalLeaderboard();
                } else {
                    var fallbackName = user.user_metadata && user.user_metadata.username ? user.user_metadata.username : (user.email ? user.email.split("@")[0] : translate("defaultPlayer"));
                    var profileResult = await supabaseClient.from("profiles").select("id, username, points, coins").eq("id", user.id).maybeSingle();
                    if (profileResult.error) {
                        console.error("Profile load failed:", profileResult.error.message);
                        setError("تعذر تحميل ملف اللاعب: " + profileResult.error.message);
                    }
                    if (typeof window.loadUserProgress === "function") { window.loadUserProgress(user.id); }
                    if (profileResult.data) {
                        coins = Number(profileResult.data.coins) || 0;
                        playerPoints = Number(profileResult.data.points) || 0;
                        if (typeof window.renderCoins === "function") { window.renderCoins(); }
                        if (typeof window.renderPlayerPointsAndRank === "function") { window.renderPlayerPointsAndRank(); }
                        fallbackName = profileResult.data.username || fallbackName;
                    }
                    var maskedEmail = maskEmailForDisplay(user.email);
                    userEmailDisplay.textContent = maskedEmail;
                    if (popoverEmail) { popoverEmail.textContent = maskedEmail; }
                    applyPlayerName(fallbackName);
                    fetchGlobalLeaderboard();
                }
                if (typeof window.openGamesHub === "function") { window.openGamesHub(); }
            } else {
                authScreen.style.display = "flex";
                appScreen.style.display = "none";
                if (profileTopWrapper) { profileTopWrapper.style.display = "none"; }
                if (authQuickControls) { authQuickControls.style.display = "flex"; }
                profilePopover.classList.remove("open");
                leaderboardPopover.classList.remove("open");
                window.refreshAllPasswordRulesUI();
            }
        }

        function updateGmailSuggestions(valueText) {
            var clean = valueText.trim();
            if (!clean) { gmailDatalist.innerHTML = ""; return; }
            var localPart = (clean.indexOf("@") !== -1) ? clean.split("@")[0] : clean;
            gmailDatalist.innerHTML = localPart ? ('<option value="' + localPart + '@gmail.com"></option>') : "";
        }

        loginEmailInput.addEventListener("input", function (event) { updateGmailSuggestions(event.target.value); });
        signupEmailInput.addEventListener("input", function (event) { updateGmailSuggestions(event.target.value); });

        function showSignupTab() { tabSignup.classList.add("active"); tabLogin.classList.remove("active"); signupForm.style.display = "block"; loginForm.style.display = "none"; clearMessages(); window.refreshAllPasswordRulesUI(); }
        function showLoginTab() { tabLogin.classList.add("active"); tabSignup.classList.remove("active"); loginForm.style.display = "block"; signupForm.style.display = "none"; clearMessages(); window.refreshAllPasswordRulesUI(); }
        tabSignup.addEventListener("click", showSignupTab);
        tabLogin.addEventListener("click", showLoginTab);

        var toggleButtons = document.querySelectorAll(".toggle-pass-btn");
        for (var tIdx = 0; tIdx < toggleButtons.length; tIdx++) {
            toggleButtons[tIdx].addEventListener("click", function () {
                var input = document.getElementById(this.dataset.target);
                var isHidden = (input.type === "password");
                input.type = isHidden ? "text" : "password";
                this.textContent = isHidden ? translate("hidePass") : translate("showPass");
            });
        }

        loginForm.addEventListener("submit", async function (event) {
            event.preventDefault();
            clearMessages();
            var email = loginEmailInput.value.trim().toLowerCase();
            var password = loginPassInput.value;
            if (!email || !isValidEmailFormat(email)) { setError(translate("errEnterEmail")); return; }
            if (!password || !isEnglishOnly(password) || !hasUppercase(password)) { setError(translate("errPasswordError")); return; }
            if (!document.getElementById("login-agree").checked) { setError(translate("errAgreeTerms")); return; }
            var result = await supabaseClient.auth.signInWithPassword({ email: email, password: password });
            if (result.error) { setError(result.error.message || translate("errLoginFailed")); return; }
            if (result.data.user) { await handleSignedInUser(result.data.user); }
        });

        forgotPassBtn.addEventListener("click", async function () {
            clearMessages();
            if (!loginEmailInput.value.trim()) { setError(translate("errForgotEmpty")); return; }
            var resetResult = await supabaseClient.auth.resetPasswordForEmail(loginEmailInput.value.trim().toLowerCase(), { redirectTo: window.location.origin + window.location.pathname });
            if (resetResult.error) { setError(resetResult.error.message); return; }
            setInfo(translate("infoForgotSent"));
        });

        signupForm.addEventListener("submit", async function (event) {
            event.preventDefault();
            clearMessages();
            var name = document.getElementById("signup-name").value.trim();
            var email = signupEmailInput.value.trim().toLowerCase();
            var password = signupPassInput.value;
            var confirm = document.getElementById("signup-confirm").value;
            if (!name) { setError(translate("errEnterName")); return; }
            if (!email || !isValidEmailFormat(email)) { setError(translate("errEnterEmail")); return; }
            if (!isValidSignupPassword(password)) { setError(translate("errPasswordError")); return; }
            if (password !== confirm) { setError(translate("errPassMismatch")); return; }
            if (!document.getElementById("signup-agree").checked) { setError(translate("errAgreeTerms")); return; }
            var result = await supabaseClient.auth.signUp({
                email: email,
                password: password,
                options: { data: { username: name } }
            });
            if (result.error) { setError(result.error.message); return; }
            if (result.data.session && result.data.user) {
                await handleSignedInUser(result.data.user);
            } else {
                setInfo("تم إنشاء الحساب. افتح بريدك الإلكتروني واضغط رابط التأكيد، ثم سجّل الدخول.");
                showLoginTab();
            }
        });

        anonBtn.addEventListener("click", function () {
            clearMessages();
            var guestName = guestNameInput.value.trim();
            if (!guestName) { setError(translate("errGuestEmpty")); return; }
            if (!/^[A-Za-z0-9]+$/.test(guestName)) { setError(translate("errGuestInvalid")); return; }
            if (!document.getElementById("guest-agree").checked) { setError(translate("errAgreeTerms")); return; }
            var guestUser = { uid: "guest_" + Date.now(), displayName: guestName, email: "", isAnonymous: true };
            if (typeof window.wipeUserProgress === "function") { window.wipeUserProgress(guestUser.uid); }
            activeGuestName = guestName;
            setSession(guestUser);
            handleSignedInUser(guestUser);
        });

        editNameTrigger.addEventListener("click", function () {
            var isOpen = (editNameBox.style.display === "block");
            editNameBox.style.display = isOpen ? "none" : "block";
            newNameInput.value = usernameDisplay.textContent;
            setProfileMessage("");
            if (!isOpen) { newNameInput.focus(); }
        });

        cancelNameBtn.addEventListener("click", function () { editNameBox.style.display = "none"; setProfileMessage(""); });

        saveNameBtn.addEventListener("click", async function () {
            var updatedName = newNameInput.value.trim();
            if (!updatedName) { setProfileMessage(translate("errValidName")); return; }
            if (currentUserRef && currentUserRef.isAnonymous && !/^[A-Za-z0-9]+$/.test(updatedName)) { setProfileMessage(translate("errGuestInvalid")); return; }
            if (currentUserRef && !currentUserRef.isAnonymous) {
                var nameResult = await supabaseClient.from("profiles").update({ username: updatedName }).eq("id", currentUserRef.id);
                if (nameResult.error) { setProfileMessage(nameResult.error.message); return; }
                var metadataResult = await supabaseClient.auth.updateUser({ data: { username: updatedName } });
                if (metadataResult.error) { setProfileMessage(metadataResult.error.message); return; }
                currentUserRef = metadataResult.data.user || currentUserRef;
            } else if (currentUserRef) {
                activeGuestName = updatedName;
                currentUserRef.displayName = updatedName;
                setSession(currentUserRef);
            }
            applyPlayerName(updatedName);
            syncPlayerToGlobalLeaderboard();
            fetchGlobalLeaderboard();
            editNameBox.style.display = "none";
            setProfileMessage(translate("infoNameUpdated"), true);
        });

        logoutBtn.addEventListener("click", function () {
            profilePopover.classList.remove("open");
            logoutConfirmDesc.textContent = (currentUserRef && currentUserRef.isAnonymous) ? translate("logoutGuestConfirmMsg") : translate("logoutConfirmMsg");
            logoutConfirmModal.classList.add("open");
        });

        confirmLogoutNo.addEventListener("click", function () { logoutConfirmModal.classList.remove("open"); });
        logoutConfirmModal.addEventListener("click", function (event) { if (event.target === logoutConfirmModal) { logoutConfirmModal.classList.remove("open"); } });

        confirmLogoutYes.addEventListener("click", async function () {
            logoutConfirmModal.classList.remove("open");
            var wasGuest = Boolean(currentUserRef && currentUserRef.isAnonymous);
            var previousUid = currentUserRef ? currentUserRef.uid : null;
            activeGuestName = "";
            guestNameInput.value = "";
            editNameBox.style.display = "none";
            if (wasGuest) { setSession(null); }
            else {
                var signOutResult = await supabaseClient.auth.signOut();
                if (signOutResult.error) { setError(signOutResult.error.message); return; }
            }
            if (wasGuest && previousUid) {
                var filtered = [];
                var currentRows = getLeaderboardRows();
                for (var i = 0; i < currentRows.length; i++) {
                    if (currentRows[i].uid !== previousUid) { filtered.push(currentRows[i]); }
                }
                saveLeaderboardRows(filtered);
                if (typeof window.wipeUserProgress === "function") { window.wipeUserProgress(previousUid); }
            }
            handleSignedInUser(null);
            showSignupTab();
        });

        (async function restoreAuthSession() {
            var authResult = await supabaseClient.auth.getSession();
            if (authResult.error) { console.error("Session restore failed:", authResult.error.message); }
            if (authResult.data && authResult.data.session && authResult.data.session.user) {
                await handleSignedInUser(authResult.data.session.user);
            } else {
                var guestSession = getSession();
                if (guestSession && guestSession.isAnonymous) { await handleSignedInUser(guestSession); }
                else { handleSignedInUser(null); }
            }
        })();
        supabaseClient.auth.onAuthStateChange(function (event, session) {
            if (event === "SIGNED_IN" && session && session.user && (!currentUserRef || currentUserRef.id !== session.user.id)) {
                handleSignedInUser(session.user);
            } else if (event === "SIGNED_OUT" && currentUserRef && !currentUserRef.isAnonymous) {
                handleSignedInUser(null);
            }
        });
    })();
</script>

</body>
</html>
