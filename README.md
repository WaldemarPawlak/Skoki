
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#070d1b">
<title>Ski Jumping Manager Ultimate Pro 2026/2027+</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root {
    --bg-main: #070d1b; --bg-card: #131b2e; --bg-card-hover: #1e293b; --bg-panel: #0f172a; --bg-input: #09111f;
    --accent-blue: #2563eb; --accent-blue-hover: #1d4ed8; --accent-blue-light: #60a5fa;
    --text-main: #f8fafc; --text-muted: #94a3b8; --text-dark: #64748b;
    --border-color: #334155; --border-light: #475569;
    --success: #22c55e; --success-light: #4ade80; --danger: #ef4444; --danger-hover: #dc2626;
    --warning: #f59e0b; --warning-light: #fbbf24;
    --purple: #8b5cf6; --purple-light: #c084fc;
    --fc-color: #a855f7; --fc-color-light: #d8b4fe;
    --cyan: #06b6d4;
    --radius-small: 4px; --radius: 6px; --radius-large: 10px;
    --shadow-card: 0 2px 8px rgba(0,0,0,.15); --shadow-blue: 0 2px 10px rgba(37,99,235,.2);
}
* { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', sans-serif; -webkit-tap-highlight-color: transparent; }
html { min-height: 100%; background: var(--bg-main); }
body { background: var(--bg-main); color: var(--text-main); min-height: 100vh; overflow-x: hidden; font-size: 11px; }
button { font-family: inherit; } button:focus { outline: none; }
::-webkit-scrollbar { width: 4px; height: 4px; }
::-webkit-scrollbar-track { background: #0b1220; }
::-webkit-scrollbar-thumb { background: #334155; border-radius: 10px; }
.phone-container { width: 100%; max-width: 480px; margin: 0 auto; min-height: 100vh; background-color: var(--bg-main); display: flex; flex-direction: column; position: relative; }
.main-menu-screen { position: fixed; inset: 0; z-index: 3000; display: flex; align-items: center; justify-content: center; overflow: hidden; }
.main-menu-screen.hidden { display: none !important; }
.main-menu-bg { position: absolute; inset: 0; background: linear-gradient(180deg, rgba(7,13,27,0.40) 0%, rgba(7,13,27,0.65) 45%, rgba(7,13,27,0.88) 100%), url('skocznia-bg.jpg') center 35% / cover no-repeat; transform: scale(1.03); }
.main-menu-bg::after { content: ''; position: absolute; inset: 0; background: radial-gradient(ellipse at center, transparent 15%, rgba(0,0,0,0.55) 100%); }
.main-menu-card { position: relative; z-index: 2; width: calc(100% - 48px); max-width: 300px; background: rgba(15, 23, 42, 0.92); border: 1px solid rgba(71, 85, 105, 0.6); border-radius: 14px; padding: 22px 18px 18px; box-shadow: 0 20px 50px rgba(0,0,0,0.55), 0 0 0 1px rgba(255,255,255,0.03) inset; backdrop-filter: blur(12px); text-align: center; }
.main-menu-title { font-size: 15px; font-weight: 800; letter-spacing: 0.5px; color: #f1f5f9; line-height: 1.2; margin-bottom: 2px; }
.main-menu-year { font-size: 15px; font-weight: 800; color: #f1f5f9; margin-bottom: 6px; }
.main-menu-subtitle { font-size: 8px; color: #64748b; letter-spacing: 0.4px; text-transform: uppercase; margin-bottom: 16px; font-weight: 500; }
.main-menu-btn { width: 100%; background: rgba(30, 41, 59, 0.9); border: 1px solid rgba(71, 85, 105, 0.7); color: #e2e8f0; padding: 11px 12px; border-radius: 8px; font-size: 10px; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; cursor: pointer; margin-bottom: 8px; transition: background 0.15s, border-color 0.15s, transform 0.1s; }
.main-menu-btn:last-child { margin-bottom: 0; }
.main-menu-btn:hover { background: rgba(51, 65, 85, 0.95); border-color: rgba(100, 116, 139, 0.8); }
.main-menu-btn:active { transform: scale(0.98); }
.menu-panel { position: absolute; inset: 0; z-index: 3; display: none; align-items: center; justify-content: center; background: rgba(0,0,0,0.55); padding: 16px; }
.menu-panel.show { display: flex; }
.menu-panel-card { width: 100%; max-width: 340px; background: rgba(15, 23, 42, 0.96); border: 1px solid rgba(71, 85, 105, 0.65); border-radius: 12px; padding: 16px; max-height: 85vh; overflow-y: auto; box-shadow: 0 16px 40px rgba(0,0,0,0.5); }
.menu-panel-title { font-size: 12px; font-weight: 800; margin-bottom: 4px; color: #f1f5f9; }
.menu-panel-desc { font-size: 9px; color: var(--text-muted); margin-bottom: 12px; line-height: 1.4; }
.app-header { background: rgba(15,23,42,.96); backdrop-filter: blur(10px); padding: 8px 12px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid var(--border-color); position: sticky; top: 0; z-index: 200; }
.brand-area { display: flex; align-items: center; gap: 8px; }
.brand-logo { background: linear-gradient(135deg, var(--accent-blue), #1d4ed8); color: white; font-weight: 800; font-size: 11px; padding: 5px 8px; border-radius: 5px; }
.brand-title { font-size: 12px; font-weight: 700; color: var(--text-main); }
.brand-subtitle { font-size: 8px; color: var(--text-muted); }
.header-status { display: flex; align-items: center; gap: 4px; font-size: 8px; color: var(--success-light); }
.status-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--success); }
.content-body { flex: 1; padding: 8px; padding-bottom: 75px; overflow-y: auto; }
.view-section { display: none; animation: fadeIn .12s ease; }
.view-section.active { display: block; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(2px); } to { opacity: 1; transform: translateY(0); } }
.card { background: var(--bg-card); border-radius: var(--radius-large); padding: 10px; margin-bottom: 8px; border: 1px solid var(--border-color); box-shadow: var(--shadow-card); }
.card:last-child { margin-bottom: 0; }
.card-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px; }
.card-title { font-size: 12px; font-weight: 800; }
.card-subtitle { font-size: 9px; color: var(--text-muted); margin-top: 2px; }
.section-title { font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: .5px; color: var(--text-muted); display: flex; align-items: center; gap: 5px; margin-bottom: 8px; }
.btn-action { width: 100%; background: var(--accent-blue); color: white; border: none; padding: 8px; border-radius: 6px; font-weight: 700; font-size: 10px; cursor: pointer; transition: background .15s, transform .1s; display: flex; align-items: center; justify-content: center; gap: 5px; box-shadow: var(--shadow-blue); margin-bottom: 5px; }
.btn-action:last-child { margin-bottom: 0; }
.btn-action:hover { background: var(--accent-blue-hover); }
.btn-action:active { transform: scale(.98); }
.btn-action:disabled { background: #334155; color: #94a3b8; cursor: not-allowed; box-shadow: none; opacity: .6; }
.btn-secondary { background: #334155; box-shadow: none; }
.btn-secondary:hover { background: #475569; }
.btn-danger { background: var(--danger); box-shadow: none; }
.btn-danger:hover { background: var(--danger-hover); }
.btn-success { background: var(--success); box-shadow: none; }
.btn-success:hover { background: #16a34a; }
.btn-warning { background: var(--warning); color: #111827; box-shadow: none; }
.btn-warning:hover { background: #d97706; }
.btn-purple { background: var(--purple); box-shadow: none; }
.btn-fc { background: var(--fc-color); box-shadow: none; color: white; }
.btn-fc:hover { background: #9333ea; }
.btn-small { background: var(--accent-blue); color: white; border: none; padding: 4px 7px; border-radius: 4px; font-size: 8px; font-weight: 700; cursor: pointer; }
.btn-small:hover { background: var(--accent-blue-hover); }
.btn-small.btn-fc { background: var(--fc-color); }
.btn-small.btn-fc:hover { background: #9333ea; }
.mode-select-grid { display: grid; grid-template-columns: 1fr; gap: 8px; width: 100%; margin-bottom: 10px; }
.mode-card { background: var(--bg-card); border: 1.5px solid var(--border-color); border-radius: 8px; padding: 10px; cursor: pointer; transition: all .15s; text-align: left; }
.mode-card:hover, .mode-card.selected { border-color: var(--accent-blue-light); background: rgba(37,99,235,.08); }
.mode-card-title { font-size: 11px; font-weight: 800; margin-bottom: 3px; color: var(--accent-blue-light); }
.mode-card-desc { font-size: 8px; color: var(--text-muted); line-height: 1.3; }
.builder-box { background: rgba(15,23,42,.6); border: 1px solid var(--border-color); border-radius: 6px; padding: 8px; margin-bottom: 8px; }
.builder-item { display: flex; justify-content: space-between; align-items: center; background: var(--bg-input); padding: 5px 6px; border-radius: 4px; margin-bottom: 4px; font-size: 9px; }
.save-slots-grid { display: grid; grid-template-columns: 1fr; gap: 6px; width: 100%; margin-bottom: 10px; }
.save-slot-card { background: var(--bg-card); border: 1px solid var(--border-color); border-radius: 6px; padding: 8px 10px; display: flex; justify-content: space-between; align-items: center; text-align: left; }
.save-slot-info { font-size: 9px; }
.save-slot-title { font-weight: 800; color: var(--accent-blue-light); margin-bottom: 2px; }
.save-slot-desc { font-size: 7px; color: var(--text-muted); }
.next-event-card { background: linear-gradient(145deg, #131b2e, #0c1425); border: 1px solid rgba(59,130,246,.3); }
.event-badge-row { display: flex; align-items: center; gap: 6px; font-size: 13px; font-weight: 800; margin-bottom: 3px; }
.event-location { font-size: 9px; color: var(--text-muted); margin-bottom: 8px; }
.event-extra { display: grid; grid-template-columns: repeat(3,1fr); gap: 4px; margin-bottom: 8px; }
.event-extra-box { background: rgba(15,23,42,.6); border: 1px solid var(--border-color); border-radius: 5px; padding: 5px; text-align: center; }
.event-extra-label { font-size: 6px; color: var(--text-muted); text-transform: uppercase; }
.event-extra-value { font-size: 9px; font-weight: 800; margin-top: 1px; }
.home-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: 5px; }
.home-stat { background: rgba(15,23,42,.6); border: 1px solid var(--border-color); border-radius: 6px; padding: 6px; text-align: center; }
.home-stat-value { font-size: 13px; font-weight: 800; }
.home-stat-label { font-size: 7px; color: var(--text-muted); margin-top: 1px; }
.calendar-table { width: 100%; border-collapse: collapse; font-size: 9px; }
.calendar-table th { color: var(--text-muted); text-align: left; padding: 5px; border-bottom: 1px solid var(--border-color); font-weight: 700; font-size: 7px; }
.calendar-table td { padding: 6px 5px; border-bottom: 1px solid rgba(51,65,85,.3); vertical-align: middle; }
.calendar-table tr.active-event { background: rgba(37,99,235,.08); }
.calendar-clickable { cursor: pointer; transition: background .15s; }
.calendar-clickable:hover { background: rgba(59,130,246,.1); }
.badge-cykl { background: rgba(59,130,246,.12); color: var(--accent-blue-light); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; }
.badge-pk { background: rgba(245,158,11,.18); color: var(--warning-light); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; }
.badge-team { background: rgba(139,92,246,.18); color: #c084fc; padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; }
.badge-fc { background: rgba(168,85,247,.22); color: var(--fc-color-light); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; }
.badge-finished { background: rgba(34,197,94,.12); color: var(--success-light); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; display: inline-flex; align-items: center; gap: 3px; }
.badge-cancelled { background: rgba(239,68,68,.12); color: var(--danger); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; display: inline-flex; align-items: center; gap: 3px; }
.badge-nat { background: rgba(6,182,212,.18); color: var(--cyan); padding: 2px 5px; border-radius: 3px; font-weight: 800; font-size: 7px; }
.live-wrapper { display: flex; flex-direction: column; gap: 6px; }
.live-jumper-panel { background: linear-gradient(135deg, #131b2e, #090e1a); border: 1px solid rgba(59,130,246,.25); border-radius: 8px; padding: 8px; display: flex; flex-direction: column; gap: 5px; }
.jumper-active-header { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-color); padding-bottom: 4px; }
.active-jumper-name { font-size: 11px; font-weight: 800; color: var(--accent-blue-light); }
.live-hill-badge { font-size: 7px; background: rgba(59,130,246,.12); color: var(--accent-blue-light); padding: 2px 5px; border-radius: 3px; font-weight: 800; text-align: right; }
.next-up-info { font-size: 8px; color: var(--text-muted); background: rgba(15,23,42,.6); padding: 4px 6px; border-radius: 4px; border: 1px solid var(--border-color); display: flex; justify-content: space-between; align-items: center; }
.leader-target-box { font-size: 8px; color: var(--warning-light); background: rgba(245,158,11,.08); padding: 4px 6px; border-radius: 4px; border: 1px solid rgba(245,158,11,.25); display: flex; justify-content: space-between; align-items: center; }
.control-row { display: grid; grid-template-columns: 1fr 1fr; gap: 5px; }
.gate-box, .wind-direction-box { background: rgba(15,23,42,.6); border: 1px solid var(--border-color); border-radius: 5px; padding: 4px 6px; display: flex; justify-content: space-between; align-items: center; font-size: 8px; }
.gate-controls { display: flex; gap: 3px; }
.gate-btn { background: var(--accent-blue); color: white; border: none; width: 20px; height: 20px; border-radius: 3px; font-weight: 800; cursor: pointer; font-size: 10px; }
.gate-btn:hover { background: var(--accent-blue-hover); }
.live-stats-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 4px; }
.stat-box { background: rgba(15,23,42,.5); border: 1px solid var(--border-color); border-radius: 5px; padding: 4px; text-align: center; }
.stat-label { font-size: 6px; color: var(--text-muted); text-transform: uppercase; font-weight: 700; }
.stat-value { font-size: 10px; font-weight: 800; margin-top: 1px; }
.active-details-bar { display: flex; justify-content: space-between; align-items: center; background: rgba(15,23,42,.7); padding: 4px 6px; border-radius: 5px; font-size: 8px; border: 1px solid var(--border-color); }
.judges-notes-row { display: flex; gap: 3px; flex-wrap: wrap; justify-content: flex-end; }
.judge-badge { background: #334155; padding: 1px 4px; border-radius: 3px; font-size: 7px; font-weight: 700; display: flex; align-items: center; gap: 2px; }
.live-table-panel { background: var(--bg-card); border-radius: 6px; border: 1px solid var(--border-color); display: flex; flex-direction: column; overflow: hidden; margin-top: 6px; }
.table-mode-header { padding: 6px 8px; background: var(--bg-panel); font-size: 9px; font-weight: 800; border-bottom: 1px solid var(--border-color); display: flex; justify-content: space-between; align-items: center; }
.competition-status { font-size: 7px; }
.fis-table-container { overflow-x: auto; overflow-y: auto; max-height: 42vh; }
.fis-table { width: 100%; border-collapse: collapse; font-size: 8px; min-width: 380px; }
.fis-table th { background: #0f172a; color: var(--text-muted); padding: 5px 6px; text-align: left; position: sticky; top: 0; z-index: 10; font-weight: 700; border-bottom: 1px solid var(--border-color); }
.fis-table td { padding: 5px 6px; border-bottom: 1px solid rgba(51,65,85,.3); vertical-align: middle; }
.fis-table tr.current-skier-row { background: rgba(59,130,246,.2); }
.wind-pos { color: var(--success); } .wind-neg { color: var(--danger); }
.squads-header-info { font-size: 8px; color: var(--text-muted); margin-bottom: 10px; line-height: 1.45; background: linear-gradient(135deg, rgba(37,99,235,.12), rgba(139,92,246,.08)); padding: 8px 10px; border-radius: 8px; border: 1px solid rgba(59,130,246,.25); }
.country-accordion { background: var(--bg-card); border-radius: 8px; margin-bottom: 6px; border: 1px solid var(--border-color); overflow: hidden; box-shadow: 0 2px 5px rgba(0,0,0,.1); }
.country-accordion-header { display: flex; align-items: center; justify-content: space-between; padding: 9px 10px; background: rgba(15,23,42,.7); cursor: pointer; user-select: none; transition: background .15s; }
.country-accordion-header:hover { background: rgba(30,41,59,.8); }
.country-title-area { display: flex; align-items: center; gap: 7px; font-weight: 800; font-size: 10px; color: var(--text-main); }
.country-meta-badges { display: flex; align-items: center; gap: 5px; }
.country-count { font-size: 7.5px; font-weight: 700; color: var(--text-muted); background: var(--bg-input); padding: 3px 6px; border-radius: 4px; border: 1px solid var(--border-color); }
.accordion-arrow { font-size: 9px; color: var(--text-muted); transition: transform 0.2s ease; }
.country-accordion.open .accordion-arrow { transform: rotate(180deg); }
.country-accordion-body { display: none; padding: 8px; background: var(--bg-main); border-top: 1px solid var(--border-color); }
.country-accordion.open .country-accordion-body { display: block; }
.jumper-list-item { display: flex; justify-content: space-between; align-items: center; background: rgba(15,23,42,.55); padding: 7px 8px; border-radius: 7px; margin-bottom: 5px; font-size: 9px; border: 1px solid rgba(51,65,85,.35); transition: background .12s; }
.jumper-list-item:hover { background: rgba(30,41,59,.7); }
.jumper-list-item:last-child { margin-bottom: 0; }
.jumper-left { display: flex; align-items: center; gap: 7px; cursor: pointer; flex: 1; border-radius: 5px; padding: 2px 4px; transition: background .12s; }
.jumper-left:hover { background: rgba(59,130,246,.15); }
.jumper-number { color: var(--text-dark); font-size: 7px; min-width: 16px; font-weight: 700; }
.jumper-meta-info { display: flex; flex-direction: column; gap: 1px; }
.jumper-name-text { font-weight: 700; color: var(--text-main); font-size: 9.5px; }
.jumper-pot-text { font-size: 7px; color: var(--text-muted); }
.jumper-toggles-group { display: flex; gap: 3px; align-items: center; flex-wrap: wrap; justify-content: flex-end; }
.toggle-switch { cursor: pointer; padding: 3px 5px; border-radius: 5px; font-size: 7px; font-weight: 800; user-select: none; transition: all .12s; border: 1px solid transparent; display: inline-flex; align-items: center; gap: 2px; justify-content: center; }
.toggle-on { background: rgba(34,197,94,.18); color: var(--success-light); border-color: rgba(34,197,94,.35); }
.toggle-off { background: rgba(51,65,85,.45); color: var(--text-muted); border-color: var(--border-color); }
.toggle-team.toggle-on { background: rgba(139,92,246,.25); color: #c084fc; border-color: rgba(139,92,246,.4); }
.toggle-pk.toggle-on { background: rgba(245,158,11,.25); color: var(--warning-light); border-color: rgba(245,158,11,.4); }
.toggle-fc.toggle-on { background: rgba(168,85,247,.28); color: var(--fc-color-light); border-color: rgba(168,85,247,.45); }
.standings-tabs { display: flex; flex-direction: column; gap: 6px; margin-bottom: 8px; }
.standings-tab-row { display: flex; gap: 4px; flex-wrap: wrap; }
.standings-tab-btn { flex: 1; min-width: 30%; background: var(--bg-panel); border: 1px solid var(--border-color); color: var(--text-muted); padding: 5px; border-radius: 5px; font-size: 8px; font-weight: 800; cursor: pointer; text-align: center; }
.standings-tab-btn.active { background: var(--accent-blue); color: white; border-color: var(--accent-blue-light); }
.standings-tab-btn.fc-tab.active { background: var(--fc-color); border-color: var(--fc-color-light); }
.standings-header { display: grid; grid-template-columns: 28px 1fr 45px 50px; padding: 5px; background: var(--bg-panel); color: var(--text-muted); font-size: 7px; font-weight: 800; border-bottom: 1px solid var(--border-color); }
.standings-header-team { display: grid; grid-template-columns: 28px 1fr 50px; padding: 5px; background: var(--bg-panel); color: var(--text-muted); font-size: 7px; font-weight: 800; border-bottom: 1px solid var(--border-color); }
.standing-row { display: grid; grid-template-columns: 28px 1fr 45px 50px; padding: 6px 5px; border-bottom: 1px solid rgba(51,65,85,.3); align-items: center; font-size: 8px; cursor: pointer; transition: background .12s; }
.standing-row:hover { background: rgba(59,130,246,.12); }
.standing-row-team { display: grid; grid-template-columns: 28px 1fr 50px; padding: 6px 5px; border-bottom: 1px solid rgba(51,65,85,.3); align-items: center; font-size: 8px; }
.standing-position { font-weight: 800; } .standing-name { font-weight: 700; } .standing-country { color: var(--text-muted); }
.standing-points { text-align: right; color: var(--accent-blue-light); font-weight: 800; }
.standing-points-fc { text-align: right; color: var(--fc-color-light); font-weight: 800; }
.modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,.7); backdrop-filter: blur(4px); display: none; align-items: center; justify-content: center; z-index: 1000; padding: 15px; }
.modal-overlay.show { display: flex; }
.modal { width: 100%; max-width: 380px; background: #131b2e; border: 1px solid var(--border-color); border-radius: 10px; padding: 14px; box-shadow: 0 15px 40px rgba(0,0,0,.6); max-height: 80vh; display: flex; flex-direction: column; overflow-y: auto; }
.modal-title { font-size: 12px; font-weight: 800; margin-bottom: 5px; }
.modal-text { font-size: 9px; color: var(--text-muted); line-height: 1.4; margin-bottom: 10px; }
.modal-buttons { display: grid; grid-template-columns: 1fr; gap: 5px; margin-top: 8px; }
.modal-btn { border: none; border-radius: 5px; padding: 8px; font-size: 9px; font-weight: 800; cursor: pointer; }
.modal-cancel { background: #334155; color: white; }
.toast-container { position: fixed; left: 50%; bottom: 65px; transform: translateX(-50%); width: calc(100% - 20px); max-width: 440px; z-index: 2000; pointer-events: none; }
.toast { background: #1e293b; border: 1px solid var(--border-light); border-radius: 6px; padding: 8px 10px; font-size: 9px; font-weight: 700; box-shadow: 0 5px 20px rgba(0,0,0,.4); margin-top: 5px; }
.toast.success { border-color: rgba(34,197,94,.4); } .toast.error { border-color: rgba(239,68,68,.4); } .toast.info { border-color: rgba(59,130,246,.4); }
.bottom-nav { background: rgba(15,23,42,.97); backdrop-filter: blur(10px); display: flex; justify-content: space-around; padding: 6px 0 calc(6px + env(safe-area-inset-bottom)); border-top: 1px solid var(--border-color); position: fixed; bottom: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 480px; z-index: 500; }
.nav-item { background: none; border: none; color: var(--text-muted); display: flex; flex-direction: column; align-items: center; font-size: 8px; gap: 2px; cursor: pointer; width: 25%; }
.nav-item.active { color: var(--accent-blue-light); }
.nav-item svg { width: 16px; height: 16px; fill: currentColor; }
.empty-state { text-align: center; padding: 20px 10px; color: var(--text-muted); }
.empty-state-icon { font-size: 24px; margin-bottom: 6px; }
.empty-state-title { color: var(--text-main); font-weight: 800; font-size: 10px; margin-bottom: 3px; }
.q-badge { background: rgba(34, 197, 94, 0.2); color: var(--success-light); border: 1px solid rgba(34, 197, 94, 0.4); font-size: 7px; font-weight: 800; padding: 1px 4px; border-radius: 3px; margin-left: 4px; display: inline-block; }
.dist-stack { line-height: 1.25; display: flex; flex-direction: column; gap: 1px; }
.dist-stack span { display: block; }
.season-end-list { max-height: 28vh; overflow-y: auto; background: var(--bg-input); border-radius: 6px; padding: 6px; margin-bottom: 8px; font-size: 8px; }
.season-end-item { padding: 4px 0; border-bottom: 1px solid rgba(51,65,85,.3); }
.season-end-item:last-child { border-bottom: none; }
.generated-tag { font-size: 6.5px; font-weight: 800; color: var(--cyan); letter-spacing: 0.3px; text-transform: uppercase; opacity: 0.85; margin-left: 8px; padding-left: 6px; white-space: nowrap; }
.nat-champ-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 8px; }
.nat-champ-btn { background: var(--bg-panel); border: 1px solid var(--border-color); color: var(--text-main); padding: 8px; border-radius: 6px; font-size: 9px; font-weight: 700; cursor: pointer; text-align: center; transition: all .15s; }
.nat-champ-btn:hover { border-color: var(--accent-blue-light); background: rgba(37,99,235,.1); }
.nat-champ-btn:disabled { opacity: .4; cursor: not-allowed; }
.nat-champ-btn.played { background: rgba(34,197,94,.12); border-color: rgba(34,197,94,.4); color: var(--success-light); }
.hill-choice-list { max-height: 40vh; overflow-y: auto; margin-bottom: 8px; }
.hill-choice-item { display: flex; justify-content: space-between; align-items: center; background: var(--bg-input); padding: 7px 8px; border-radius: 5px; margin-bottom: 4px; font-size: 9px; border: 1px solid var(--border-color); cursor: pointer; transition: all .12s; }
.hill-choice-item:hover { border-color: var(--accent-blue-light); background: rgba(37,99,235,.08); }
.hill-choice-item.selected { border-color: var(--accent-blue-light); background: rgba(37,99,235,.15); }
.hill-host-country { font-size: 7px; color: var(--text-muted); margin-left: 4px; }
.filter-header { display: flex; align-items: center; gap: 6px; margin-bottom: 8px; }
.filter-icon-btn { background: linear-gradient(135deg, var(--accent-blue), #1d4ed8); border: 1px solid rgba(96,165,250,.4); color: white; border-radius: 6px; padding: 4px 8px; font-size: 11px; cursor: pointer; transition: all .15s; box-shadow: 0 2px 6px rgba(37,99,235,.3); }
.filter-icon-btn:hover { transform: translateY(-1px); box-shadow: 0 4px 10px rgba(37,99,235,.4); }
.filter-icon-btn.active { background: linear-gradient(135deg, var(--warning), #d97706); box-shadow: 0 2px 6px rgba(245,158,11,.3); }
.filter-active-chip { display: inline-flex; align-items: center; gap: 5px; background: linear-gradient(135deg, rgba(37,99,235,.18), rgba(139,92,246,.12)); border: 1px solid rgba(96,165,250,.4); color: var(--accent-blue-light); padding: 4px 8px; border-radius: 20px; font-size: 8px; font-weight: 800; }
.filter-active-chip .chip-flag { font-size: 11px; }
.filter-active-chip .chip-remove { background: rgba(239,68,68,.15); color: var(--danger); border: none; border-radius: 50%; width: 14px; height: 14px; font-size: 9px; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; margin-left: 2px; }
.filter-modal-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; padding-bottom: 8px; border-bottom: 1px solid var(--border-color); }
.filter-modal-title { font-size: 12px; font-weight: 800; display: flex; align-items: center; gap: 6px; color: var(--accent-blue-light); }
.filter-modal-close { background: rgba(239,68,68,.15); color: var(--danger); border: 1px solid rgba(239,68,68,.3); border-radius: 5px; padding: 3px 8px; font-size: 9px; font-weight: 800; cursor: pointer; }
.filter-countries-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; max-height: 50vh; overflow-y: auto; padding-right: 2px; }
.filter-country-card { display: flex; align-items: center; gap: 6px; background: linear-gradient(135deg, rgba(30,41,59,.9), rgba(15,23,42,.9)); border: 1px solid var(--border-color); border-radius: 8px; padding: 7px 8px; cursor: pointer; transition: all .15s; text-align: left; position: relative; overflow: hidden; }
.filter-country-card:hover { border-color: var(--accent-blue-light); background: rgba(37,99,235,.12); transform: translateY(-1px); }
.filter-country-card.selected { border-color: var(--accent-blue-light); background: linear-gradient(135deg, rgba(37,99,235,.28), rgba(29,78,216,.15)); box-shadow: 0 0 0 1px rgba(96,165,250,.3) inset; }
.filter-country-card.selected::after { content: '✓'; position: absolute; top: 3px; right: 5px; color: var(--accent-blue-light); font-size: 9px; font-weight: 900; }
.filter-country-flag { font-size: 16px; line-height: 1; flex-shrink: 0; }
.filter-country-info { display: flex; flex-direction: column; gap: 1px; min-width: 0; flex: 1; }
.filter-country-name { font-size: 8.5px; font-weight: 800; color: var(--text-main); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.filter-country-count { font-size: 6.5px; color: var(--text-muted); font-weight: 700; }
.filter-clear-btn { width: 100%; background: rgba(51,65,85,.4); border: 1px dashed var(--border-light); color: var(--text-muted); padding: 7px; border-radius: 6px; font-size: 8.5px; font-weight: 800; cursor: pointer; margin-bottom: 8px; transition: all .15s; }
.filter-clear-btn:hover { background: rgba(51,65,85,.7); color: var(--text-main); border-color: var(--accent-blue-light); }
.filter-clear-btn.active { background: rgba(239,68,68,.12); color: var(--danger); border-color: rgba(239,68,68,.4); border-style: solid; }
.nav-item { width: 20%; }
.news-tabs { display:flex; gap:4px; flex-wrap:wrap; margin-bottom:8px; }
.news-tab { flex:1; min-width:22%; background:var(--bg-panel); border:1px solid var(--border-color); color:var(--text-muted); padding:5px; border-radius:5px; font-size:8px; font-weight:800; cursor:pointer; text-align:center; }
.news-tab.active { background:var(--accent-blue); color:#fff; border-color:var(--accent-blue-light); }
.paper-masthead { text-align:center; border-top:2px solid #e2e8f0; border-bottom:2px solid #e2e8f0; padding:6px 0; margin-bottom:8px; }
.paper-masthead-title { font-family:Georgia,'Times New Roman',serif; font-size:17px; font-weight:900; letter-spacing:1px; color:#f1f5f9; }
.paper-masthead-sub { font-size:7px; color:var(--text-muted); letter-spacing:.5px; text-transform:uppercase; margin-top:2px; }
.news-hero { background:linear-gradient(145deg,#1b2540,#0c1425); border:1px solid rgba(96,165,250,.35); border-radius:8px; padding:10px; margin-bottom:8px; }
.news-hero .news-headline { font-size:14px; }
.news-card { background:var(--bg-card); border:1px solid var(--border-color); border-left:3px solid var(--accent-blue); border-radius:7px; padding:8px 9px; margin-bottom:6px; }
.news-card.cat-tabloid { border-left-color:var(--danger); }
.news-card.cat-injury { border-left-color:var(--warning); }
.news-card.cat-interview { border-left-color:var(--purple); }
.news-card.cat-transfer { border-left-color:var(--success); }
.news-card.cat-pl { border-left-color:#f43f5e; }
.news-meta { display:flex; justify-content:space-between; align-items:center; font-size:7px; color:var(--text-muted); margin-bottom:4px; text-transform:uppercase; letter-spacing:.3px; }
.news-source { font-family:Georgia,serif; font-weight:800; color:var(--accent-blue-light); font-size:8px; }
.news-headline { font-family:Georgia,'Times New Roman',serif; font-size:11px; font-weight:800; line-height:1.25; color:#f8fafc; margin-bottom:4px; }
.news-lead { font-size:8.5px; font-weight:600; color:#cbd5e1; margin-bottom:3px; line-height:1.4; }
.news-body { font-size:8px; color:var(--text-muted); line-height:1.5; }
.paper-masthead { display:none; }
#view-news { background:#0b1220; margin:-8px; padding:10px; min-height:100vh; }
.news-tabs { display:flex; flex-wrap:nowrap; gap:0; overflow-x:auto; border-bottom:2px solid #2a3a66; margin-bottom:8px; }
.news-tab { flex:0 0 auto; min-width:0; background:none; border:none; border-bottom:3px solid transparent; color:#cdd6f0; font-weight:800; font-size:10px; padding:9px 10px; border-radius:0; font-family:inherit; letter-spacing:0; }
.news-tab.active { background:none; color:#8fb0ff; border-bottom-color:#4f7bff; }
.nw-brand { display:flex; gap:10px; align-items:center; margin-bottom:6px; }
.nw-logo { background:#2f55d4; color:#fff; font-weight:900; font-size:20px; padding:10px 12px; line-height:1; letter-spacing:-1px; }
.nw-logo small { display:block; font-size:7px; letter-spacing:2px; margin-top:3px; color:#b6d96a; }
.nw-title { font-family:Georgia,serif; font-weight:900; font-size:14px; color:#f3f6ff; letter-spacing:-.3px; }
.nw-sub { font-size:8.5px; color:#8793b5; line-height:1.4; margin-top:2px; }
.nw-count { display:flex; justify-content:space-between; font-size:8px; color:#8793b5; margin:2px 0 12px; }
.nw-count a { text-decoration:underline; cursor:pointer; color:#8fb0ff; }
.nw-tile { position:relative; background:linear-gradient(145deg,#2f55d4,#12236b); overflow:hidden; aspect-ratio:1/1; display:flex; align-items:center; justify-content:center; width:100%; }
.nw-tile::before { content:''; position:absolute; width:140%; height:140%; border-radius:50%; border:26px solid rgba(255,255,255,.06); left:-30%; top:-20%; }
.nw-tile-top { position:absolute; left:10px; top:9px; font-size:7px; letter-spacing:2px; font-weight:800; color:#dbe4ff; }
.nw-tile-big { font-size:64px; line-height:1; color:#b6d96a; font-weight:900; font-family:Georgia,serif; position:relative; }
.nw-tile-bar { position:absolute; left:0; right:0; bottom:0; background:rgba(8,16,48,.78); color:#cdd6f0; font-size:7px; letter-spacing:1.5px; padding:7px 10px; text-transform:uppercase; }
.nw-hero { background:#111a2e; border:1px solid #22305a; margin-bottom:14px; cursor:pointer; }
.nw-hero .nw-tile { aspect-ratio:16/10; }
.nw-hero .nw-tile-big { font-size:88px; }
.nw-hero-r { padding:12px; }
.nw-kick { font-size:8px; letter-spacing:1.6px; font-weight:800; color:#b6d96a; text-transform:uppercase; }
.nw-lead-k { font-size:8px; letter-spacing:1.6px; font-weight:800; color:#8fb0ff; margin-top:6px; }
.nw-hero-h { font-family:Georgia,serif; font-weight:900; font-size:23px; line-height:1.12; color:#f3f6ff; margin:6px 0; }
.nw-hero-l { font-size:11px; color:#b9c4e4; line-height:1.5; }
.nw-readmore { margin-top:12px; font-size:9px; letter-spacing:1.5px; font-weight:800; color:#f3f6ff; }
.nw-row3 { display:flex; gap:12px; overflow-x:auto; scroll-snap-type:x mandatory; margin-bottom:16px; padding-bottom:6px; }
.nw-card { flex:0 0 74%; scroll-snap-align:start; cursor:pointer; }
.nw-meta { display:flex; gap:7px; align-items:center; margin:8px 0 4px; font-size:8px; letter-spacing:1px; text-transform:uppercase; font-weight:800; color:#6f95ff; }
.nw-meta .d { color:#8793b5; font-weight:600; }
.nw-new { color:#b6d96a; }
.nw-h { font-family:Georgia,serif; font-weight:900; font-size:18px; line-height:1.15; color:#f3f6ff; margin-bottom:5px; }
.nw-l { font-size:10px; color:#9aa6c8; line-height:1.5; }
.nw-sect { font-size:10px; font-weight:900; letter-spacing:2px; color:#f3f6ff; border-bottom:3px solid #4f7bff; padding:8px 0; margin:6px 0 4px; }
.nw-row { display:flex; gap:11px; padding:12px 0; border-bottom:1px solid #22305a; cursor:pointer; }
.nw-row .nw-tile { flex:0 0 36%; width:36%; }
.nw-row .nw-tile-big { font-size:38px; }
.nw-row .nw-tile-top, .nw-row .nw-tile-bar { display:none; }
.nw-row-t { flex:1; min-width:0; }
.nw-row .nw-h { font-size:15px; }
.nw-trend { border-top:3px solid #4f7bff; padding-top:6px; margin-top:16px; }
.nw-trend-i { padding:11px 0; border-bottom:1px solid #22305a; cursor:pointer; }
.nw-trend-i .nw-h { font-size:15px; }
.np-kicker { font-size:7.5px; letter-spacing:1.6px; text-transform:uppercase; color:#b6d96a; font-weight:800; }
.np-a-top { display:flex; justify-content:space-between; align-items:center; border-bottom:3px solid #4f7bff; padding-bottom:6px; margin-bottom:10px; }
.np-a-src { font-weight:900; font-size:10px; color:#f3f6ff; letter-spacing:1.5px; }
.np-a-h { font-family:Georgia,serif; font-weight:900; font-size:21px; line-height:1.15; color:#f3f6ff; margin-bottom:6px; }
.np-a-by { font-size:8px; color:#8793b5; margin-bottom:8px; letter-spacing:.5px; }
.np-a-lead { font-size:12px; font-weight:600; line-height:1.5; color:#cdd6f0; border-left:3px solid #b6d96a; padding-left:9px; margin-bottom:12px; }
.np-p { font-family:Georgia,serif; font-size:11.5px; line-height:1.7; color:#b9c4e4; margin-bottom:10px; }
.np-first::first-letter { float:left; font-size:36px; line-height:.85; padding-right:5px; color:#b6d96a; font-weight:900; }
.np-q { font-family:Georgia,serif; font-style:italic; font-size:13px; line-height:1.45; color:#f3f6ff; border-top:2px solid #4f7bff; border-bottom:2px solid #4f7bff; padding:9px 4px; margin:12px 0; text-align:center; }
.news-tabs { display:none !important; }
.nw-h { font-size:19px !important; }
.nw-hero-h { font-size:25px !important; }
.nw-row .nw-h { font-size:16px !important; }
.nw-l { font-size:10.5px !important; }
#view-news, .nav-item[onclick*="'news'"] { display:none !important; }
.nav-item { width:25% !important; }
.wm-head { margin-bottom:8px; }
.wm-title { font-weight:900; font-size:13px; letter-spacing:.3px; }
.wm-sub { font-size:8.5px; color:var(--text-muted); margin-top:2px; }
.wm-tabs, .wm-chips { display:flex; gap:5px; flex-wrap:wrap; margin-bottom:6px; }
.wm-tab, .wm-chip { flex:0 0 auto; background:var(--bg-panel); border:1px solid var(--border-color); color:var(--text-muted); padding:5px 8px; border-radius:6px; font-size:8.5px; font-weight:800; cursor:pointer; }
.wm-tab.on, .wm-chip.on { background:var(--accent-blue); border-color:var(--accent-blue-light); color:#fff; }
.wm-list { display:grid; grid-template-columns:1fr 1fr; gap:6px; margin-top:8px; }
.wm-cty { background:var(--bg-input); border:1px solid var(--border-color); border-radius:7px; padding:7px 8px; cursor:pointer; display:flex; flex-direction:column; gap:2px; }
.wm-cty:hover { border-color:var(--accent-blue-light); }
.wm-cty strong { font-size:9.5px; }
.wm-cty span { font-size:7.5px; color:var(--text-muted); }
.wm-bar { display:flex; justify-content:space-between; align-items:center; margin-bottom:6px; }
.wm-title { font-weight:900; font-size:11px; letter-spacing:.3px; }
.wm-toggle { width:100%; background:var(--bg-panel); border:1px solid var(--border-color); color:var(--text-main); padding:7px; border-radius:7px; font-size:9px; font-weight:800; letter-spacing:.5px; cursor:pointer; margin:0 0 8px; }
.wm-mini { width:auto !important; padding:3px 8px !important; margin:0 !important; font-size:8px !important; }
.wm-tabs, .wm-chips { display:flex; gap:4px; overflow-x:auto; margin-bottom:5px; }
.wm-tab, .wm-chip { flex:0 0 auto; background:var(--bg-panel); border:1px solid var(--border-color); color:var(--text-muted); padding:3px 7px; border-radius:5px; font-size:7.5px; font-weight:800; cursor:pointer; }
.wm-tab.on, .wm-chip.on { background:var(--accent-blue); border-color:var(--accent-blue-light); color:#fff; }
.wm-sub { font-size:7.5px; color:var(--text-muted); margin:4px 0 6px; }
.wm-list { display:grid; grid-template-columns:1fr 1fr; gap:5px; margin-top:6px; }
.wm-cty { background:var(--bg-input); border:1px solid var(--border-color); border-radius:6px; padding:5px 7px; cursor:pointer; }
.wm-cty strong { font-size:8.5px; display:block; }
.wm-cty span { font-size:7px; color:var(--text-muted); }
/* ---- miganie: wyłączone rozmycie tła (częsta przyczyna migania na iPhone) i animacja zmiany widoku ---- */
.bottom-nav, .app-header, .modal-overlay { backdrop-filter:none !important; -webkit-backdrop-filter:none !important; }
.view-section { animation:none !important; }

/* ---- flagi: okrągłe i mniejsze ---- */
.ff { display:inline-flex; align-items:center; justify-content:center; width:18px; height:18px; border-radius:50%; overflow:hidden; font-size:20px; line-height:1; font-style:normal; vertical-align:middle; box-shadow:0 0 0 1px rgba(0,0,0,.35); flex-shrink:0; }
.ff.sm { width:12px; height:12px; font-size:13px; box-shadow:none; }

/* ---- klasyfikacja w stylu FIS: numer, nazwisko, okrągła flaga, punkty ---- */
.standing-row { padding:5px 6px; font-size:11px; }
.standing-row:nth-child(even) { background:rgba(15,23,42,.45); }
.standing-position { font-weight:900; color:#fff; }
.standing-name { font-weight:800; text-transform:uppercase; letter-spacing:.2px; font-size:11px; }
.standing-country { display:flex; justify-content:center; }
.standing-points { color:#fff; font-weight:900; font-size:11px; }
.standings-header { font-size:8px; }
</style>
</head>
<body>

<div class="main-menu-screen" id="main-menu-screen">
    <div class="main-menu-bg"></div>
    <div class="main-menu-card">
        <div class="main-menu-title">SKI JUMPING MANAGER</div>
        <div class="main-menu-year" id="menu-season-label">2026 / 2027</div>
        <div class="main-menu-subtitle">Zostań najlepszym menedżerem skoków</div>
        <button class="main-menu-btn" onclick="app.menuNewCareer()">NOWA KARIERA</button>
        <button class="main-menu-btn" onclick="app.menuLoadGame()">WCZYTAJ GRĘ</button>
        <button class="main-menu-btn" onclick="app.menuSettings()">USTAWIENIA (wkrótce)</button>
        <button class="main-menu-btn" onclick="app.menuExit()">WYJŚCIE</button>
    </div>
    <div class="menu-panel" id="panel-slots">
        <div class="menu-panel-card">
            <div class="menu-panel-title">💾 Wczytaj grę</div>
            <div class="menu-panel-desc">Wybierz jeden z 3 slotów zapisu.</div>
            <div class="save-slots-grid" id="save-slots-container"></div>
            <button class="btn-action btn-secondary" onclick="app.closeMenuPanel()" style="margin-top:8px;">← POWRÓT</button>
        </div>
    </div>
    <div class="menu-panel" id="panel-new-career">
        <div class="menu-panel-card">
            <div class="menu-panel-title">🚀 Nowa kariera</div>
            <div class="menu-panel-desc">Wybierz slot i typ kalendarza.</div>
            <div class="section-title" style="margin-top:4px;">Slot zapisu:</div>
            <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:6px; margin-bottom:12px;" id="new-career-slots"></div>
            <div class="section-title">Typ kalendarza:</div>
            <div class="mode-select-grid">
                <div class="mode-card" id="card-mode-real" onclick="app.selectMode('real')">
                    <div class="mode-card-title">📅 Prawdziwy Sezon 2026/2027</div>
                    <div class="mode-card-desc">Oficjalny harmonogram FIS ze skoczniami PŚ, PK, FC, TCS oraz konkursami drużynowymi.</div>
                </div>
                <div class="mode-card" id="card-mode-custom" onclick="app.selectMode('custom')">
                    <div class="mode-card-title">🛠 Własny Kalendarz Skoczni</div>
                    <div class="mode-card-desc">Ułóż własną sekwencję obiektów z bazy (Indywidualny PŚ / PK / FC lub Drużynowy).</div>
                </div>
            </div>
            <div id="custom-builder-container" style="display:none; width:100%; text-align:left; margin-bottom:10px;">
                <div class="section-title">Wybierz skocznie (min. 3):</div>
                <div class="builder-box" id="builder-pool-list" style="max-height:160px; overflow-y:auto;"></div>
                <div style="font-size:8px; color:var(--text-muted); margin-bottom:5px;" id="builder-counter">Wybrano: 0 skoczni</div>
            </div>
            <button class="btn-action" id="btn-start-game" onclick="app.initializeGameMode()" disabled>▶ ROZPOCZNIJ GRĘ</button>
            <button class="btn-action btn-secondary" onclick="app.closeMenuPanel()" style="margin-top:5px;">← POWRÓT</button>
        </div>
    </div>
</div>

<div class="phone-container" id="phone-container" style="display:none;">
    <header class="app-header">
        <div class="brand-area">
            <div class="brand-logo">SJM</div>
            <div>
                <div class="brand-title">Ski Jumping Manager</div>
                <div class="brand-subtitle" id="header-season">Sezon 2026/2027 Pro</div>
            </div>
        </div>
        <div class="header-status"><span class="status-dot"></span> ONLINE</div>
    </header>
    <div class="content-body">
        <div id="view-home" class="view-section active">
            <div class="card next-event-card">
                <div class="section-title">⏱ Najbliższy Konkurs</div>
                <div class="event-badge-row" id="home-event-title"><span>🇳🇴</span><span id="home-event-name">Lillehammer · HS 140 m</span></div>
                <div class="event-location" id="home-event-desc">Kwalifikacje + 1. Seria + Seria Finałowa</div>
                <div class="event-extra">
                    <div class="event-extra-box"><div class="event-extra-label">Skocznia</div><div class="event-extra-value" id="home-hill">HS 140</div></div>
                    <div class="event-extra-box"><div class="event-extra-label">Typ / Cykl</div><div class="event-extra-value" id="home-cycle">PŚ Indywidualny</div></div>
                    <div class="event-extra-box"><div class="event-extra-label">Warunki</div><div class="event-extra-value" id="home-weather">☀️ Stabilne</div></div>
                </div>
                <button class="btn-action" id="home-main-btn" onclick="app.startCompetition()">▶ ROZPOCZNIJ ZAWODY NA ŻYWO</button>
            </div>
            <div class="card">
                <div class="section-title">📊 Statystyki sezonu</div>
                <div class="home-stats">
                    <div class="home-stat"><div class="home-stat-value" id="home-stat-events">0</div><div class="home-stat-label">Konkursy</div></div>
                    <div class="home-stat"><div class="home-stat-value" id="home-stat-points">0</div><div class="home-stat-label">Punkty PŚ</div></div>
                    <div class="home-stat"><div class="home-stat-value" id="home-stat-active">10</div><div class="home-stat-label">Powołani PŚ</div></div>
                </div>
            </div>
            <div class="card">
                <div class="section-title">💾 Zarządzanie stanem gry</div>
                <button class="btn-action btn-secondary" onclick="app.manualSave()">💾 ZAPISZ DO AKTYWNEGO SLOTU</button>
                
                <button class="btn-action btn-danger" onclick="app.backToMainMenu()">🏠 MENU GŁÓWNE</button>
            </div>
            <div class="card">
                <div id="wmap-box" style="margin-bottom:10px;"></div>
                <div class="card-header"><div><div class="card-title">📅 Kalendarz Sezonu</div><div class="card-subtitle">Kliknij w ukończony konkurs, aby zobaczyć wyniki</div></div></div>
                <table class="calendar-table"><thead><tr><th>Gospodarz</th><th>Cykl</th><th>Skocznia</th><th>Akcja / Wyniki</th></tr></thead><tbody id="calendar-table-body"></tbody></table>
            </div>
        </div>
        <div id="view-live" class="view-section">
            <div class="live-wrapper">
                <div class="live-jumper-panel">
                    <div class="jumper-active-header"><div><span id="live-jumper-flag">🇳🇴</span><span class="active-jumper-name" id="live-jumper-name">Oczekiwanie</span></div><div id="live-hill-display" class="live-hill-badge">Lillehammer · HS 140</div></div>
                    <div class="next-up-info"><span>Kolejny na belce:</span><strong id="next-jumper-name" style="color:#60a5fa;">Brak</strong></div>
                    <div class="leader-target-box" id="leader-target-box"><span>Cel do 1. miejsca:</span><strong id="leader-target-text" style="color:var(--warning-light);">Oczekiwanie na lidera</strong></div>
                    <div class="control-row">
                        <div class="gate-box"><span>Belka: <strong id="current-gate" onclick="app.openGateModal()" style="color:#60a5fa; cursor:pointer; text-decoration:underline dotted; padding:2px 5px;" title="Kliknij, aby wpisać numer belki">15</strong></span><div class="gate-controls"><button class="gate-btn" onclick="app.changeGate(-1)">-</button><button class="gate-btn" onclick="app.changeGate(1)">+</button></div></div>
                        <div class="wind-direction-box"><span>Wiatr:</span><span id="wind-dir-indicator" style="font-weight:700; color:#60a5fa;">⬅️ 1.2 m/s</span></div>
                    </div>
                    <div class="live-stats-grid">
                        <div class="stat-box"><div class="stat-label">Odległość</div><div class="stat-value" id="live-stat-dist">- m</div></div>
                        <div class="stat-box"><div class="stat-label">Wiatr (pkt)</div><div class="stat-value" id="live-stat-wind">-</div></div>
                        <div class="stat-box"><div class="stat-label">Belka (pkt)</div><div class="stat-value" id="live-stat-comp">-</div></div>
                    </div>
                    <div class="active-details-bar"><div>Poz: <strong id="live-stat-rank" style="color:#60a5fa;">-</strong></div><div class="judges-notes-row" id="live-judges-row"><span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span></div></div>
                    <button class="btn-action" id="btn-next-jump" onclick="app.performNextJump()">PUŚĆ KOLEJNEGO SKOCZKA</button>
                    <button class="btn-action btn-purple" id="btn-simulate-series" onclick="app.simulateRemainingSeries()">⚡ SYMULUJ CAŁĄ SERIĘ NA RAZ</button>
                    <div style="display:grid; grid-template-columns: 1fr 1fr; gap: 4px; margin-top: 4px;">
                        <button class="btn-action btn-warning" onclick="app.cancelCurrentSeries()" style="margin-bottom:0; font-size:8px;">❌ ODWOŁAJ SERIĘ</button>
                        <button class="btn-action btn-danger" onclick="app.cancelEntireCompetition()" style="margin-bottom:0; font-size:8px;">🚫 ODWOŁAJ KONKURS</button>
                    </div>
                </div>
                <div class="live-table-panel">
                    <div class="table-mode-header"><span id="table-title-mode">Wyniki Kwalifikacji</span><span id="competition-status-badge" class="competition-status" style="color:var(--warning);">Trwa runda</span></div>
                    <div class="fis-table-container"><table class="fis-table"><thead><tr><th>#</th><th>Skoczek / Drużyna</th><th>Odległość</th><th>Nota</th><th>Wiatr</th><th>Łącznie</th></tr></thead><tbody id="fis-table-body"></tbody></table></div>
                </div>
            </div>
        </div>
        <div id="view-squads" class="view-section">
            <div class="card">
                <div class="section-title">👥 Powołania Kadrowe</div>
                <div class="squads-header-info">
                    <strong>Zasady powołań:</strong><br>
                    • <strong style="color:var(--success-light);">PŚ</strong> – Puchar Świata.<br>
                    • <strong style="color:var(--warning-light);">PK</strong> – Puchar Kontynentalny.<br>
                    • <strong style="color:var(--fc-color-light);">FC</strong> – FIS Cup (najniższy szczebel).<br>
                    • <strong style="color:#c084fc;">Team</strong> – skład drużynowy (min. 4).<br>
                    ⚠️ Przy upadku możliwa kontuzja (lekka / średnia / poważna np. ACL – nawet 18–22 konkursy).<br>
                    📅 Skoczkowie mają realny wiek – z czasem kończą kariery, pojawiają się nowi.<br>
                    🌍 Nowi skoczkowie pochodzą z różnych krajów (także egzotycznych – rzadziej i zwykle słabsi).<br>
                    💡 <strong>Kliknij nazwisko skoczka, aby zobaczyć historię.</strong>
                </div>
                <button class="btn-action btn-warning" onclick="app.openNationalChampionshipsModal()" style="margin-bottom:10px; font-weight:800;">🏆 MISTRZOSTWA KRAJU</button>
                <div id="squads-container"></div>
            </div>
        </div>
        <div id="view-news" class="view-section">
            <div class="paper-masthead"><div class="paper-masthead-title">SKOKI · KURIER</div><div class="paper-masthead-sub" id="news-masthead-sub">Sezon 2026/2027</div></div>
            <div class="news-tabs">
                <button class="news-tab active" onclick="app.setNewsFilter('all', this)">Wszystko</button>
                <button class="news-tab" onclick="app.setNewsFilter('result', this)">Wyniki</button>
                <button class="news-tab" onclick="app.setNewsFilter('pl', this)">🇵🇱 Polacy</button>
                <button class="news-tab" onclick="app.setNewsFilter('injury', this)">🏥 Kontuzje</button>
                <button class="news-tab" onclick="app.setNewsFilter('interview', this)">🎤 Wywiady</button>
                <button class="news-tab" onclick="app.setNewsFilter('tabloid', this)">🗞 Plotki</button>
                <button class="news-tab" onclick="app.setNewsFilter('transfer', this)">📈 Kariery</button>
            </div>
            <div id="news-container"></div>
        </div>
        <div id="view-standings" class="view-section">
            <div class="card">
                <div class="standings-tabs">
                    <div class="standings-tab-row">
                        <button class="standings-tab-btn active" id="tab-btn-individual" onclick="app.switchStandingsTab('individual')">🏆 PŚ</button>
                        <button class="standings-tab-btn" id="tab-btn-team" onclick="app.switchStandingsTab('team')">👥 PŚ Team</button>
                    </div>
                    <div class="standings-tab-row">
                        <button class="standings-tab-btn" id="tab-btn-pk-ind" onclick="app.switchStandingsTab('pk_individual')">🏆 PK</button>
                        <button class="standings-tab-btn" id="tab-btn-pk-team" onclick="app.switchStandingsTab('pk_team')">👥 PK Team</button>
                    </div>
                    <div class="standings-tab-row">
                        <button class="standings-tab-btn fc-tab" id="tab-btn-fc-ind" onclick="app.switchStandingsTab('fc_individual')">🏆 FC</button>
                        <button class="standings-tab-btn fc-tab" id="tab-btn-fc-team" onclick="app.switchStandingsTab('fc_team')">👥 FC Team</button>
                    </div>
                </div>
                <div class="filter-header">
                    <div style="font-size: 7.5px; color: var(--text-muted); flex: 1;" id="standings-hint">💡 Kliknij skoczka, aby zobaczyć historię.</div>
                    <button id="filter-icon-btn" class="filter-icon-btn" onclick="app.openFilterModal()" title="Filtruj po kraju">🌍</button>
                </div>
                <div id="active-filter-info" style="display: none; margin-bottom: 6px;"></div>
                <div id="standings-individual-view"><div class="standings-header"><span>#</span><span>Skoczek</span><span>Kraj</span><span style="text-align:right;">Punkty</span></div><div id="standings-body"></div></div>
                <div id="standings-team-view" style="display:none;"><div class="standings-header-team"><span>#</span><span>Kraj</span><span style="text-align:right;">Punkty</span></div><div id="standings-team-body"></div></div>
                <div id="standings-pk-individual-view" style="display:none;"><div class="standings-header"><span>#</span><span>Skoczek (PK)</span><span>Kraj</span><span style="text-align:right;">Punkty</span></div><div id="standings-pk-body"></div></div>
                <div id="standings-pk-team-view" style="display:none;"><div class="standings-header-team"><span>#</span><span>Kraj (PK)</span><span style="text-align:right;">Punkty</span></div><div id="standings-pk-team-body"></div></div>
                <div id="standings-fc-individual-view" style="display:none;"><div class="standings-header"><span>#</span><span>Skoczek (FC)</span><span>Kraj</span><span style="text-align:right;">Punkty</span></div><div id="standings-fc-body"></div></div>
                <div id="standings-fc-team-view" style="display:none;"><div class="standings-header-team"><span>#</span><span>Kraj (FC)</span><span style="text-align:right;">Punkty</span></div><div id="standings-fc-team-body"></div></div>
            </div>
        </div>
    </div>
    <nav class="bottom-nav" id="main-bottom-nav">
        <button class="nav-item active" onclick="app.switchTab('home', this)"><svg viewBox="0 0 24 24"><path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/></svg>Główna</button>
        <button class="nav-item" onclick="app.switchTab('live', this)"><svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z"/></svg>Konkurs</button>
        <button class="nav-item" onclick="app.switchTab('squads', this)"><svg viewBox="0 0 24 24"><path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z"/></svg>Kadra</button>
        <button class="nav-item" onclick="app.switchTab('standings', this)"><svg viewBox="0 0 24 24"><path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zM9 17H7v-7h2v7zm4 0h-2V7h2v10zm4 0h-2v-4h2v4z"/></svg>Generalna</button>
        <button class="nav-item" onclick="app.switchTab('news', this)"><svg viewBox="0 0 24 24"><path d="M4 4h13a2 2 0 012 2v12a2 2 0 002 2H6a2 2 0 01-2-2V4zm3 3v3h8V7H7zm0 5v1.5h8V12H7zm0 3v1.5h5V15H7z"/></svg>Newsy</button>
    </nav>
</div>

<div class="modal-overlay" id="general-modal"><div class="modal" id="general-modal-content"></div></div>
<div class="toast-container" id="toast-container"></div>

<script>
class SkiManagerUltimatePro2026 {
    constructor() {
        this.activeSlot = 1;
        this.selectedMode = null;
        this.customSelectedHills = [];
        this.currentStandingsTab = 'individual';
        this.defaultJumpers = this.createDefaultJumpers();
        this.availableHillsPool = this.createAvailableHillsPool();
        this.openCountriesState = {};
        this.injuryCatalog = this.createInjuryCatalog();
        this.seasonYearStart = 2026;
        this.seasonLabel = "2026/2027";
        this.nextJumperId = 1000;
        this.nationalChampionshipsPlayed = {};
        this.nationalChampionshipActive = false;
        this.nationalChampEvent = null;
        this.activeStandingsFilter = null;
        this.lastSeasonCalendar = null;
        this.calendarMode = null;
        this.pendingSeasonEndData = null;
        this.news = []; this.newsFilter = 'all'; this.recentLandings = []; this.gateCooldown = 0; this.manualGateLock = 0;
        this.apiKey = ""; try { this.apiKey = localStorage.getItem("sjm_api_key") || ""; } catch (e) {}
        this.resetToDefaults();
        this.renderSlotSelection();
        this.renderNewCareerSlots();
        this.updateSeasonLabels();
    }

    getElement(id) { return document.getElementById(id); }

    updateSeasonLabels() {
        const menu = this.getElement("menu-season-label");
        const header = this.getElement("header-season");
        if (menu) menu.innerText = this.seasonLabel.replace("/", " / ");
        if (header) header.innerText = `Sezon ${this.seasonLabel} Pro`;
    }

    menuNewCareer() {
        this.renderNewCareerSlots();
        this.renderCustomBuilderList();
        this.getElement("panel-new-career").classList.add("show");
        this.getElement("panel-slots").classList.remove("show");
    }
    menuLoadGame() {
        this.renderSlotSelection();
        this.getElement("panel-slots").classList.add("show");
        this.getElement("panel-new-career").classList.remove("show");
    }
    menuSettings() { this.showToast("⚙️ Ustawienia (wkrótce).", "info"); }
    menuExit() { this.showToast("👋 Do zobaczenia!", "info"); }
    closeMenuPanel() {
        this.getElement("panel-slots").classList.remove("show");
        this.getElement("panel-new-career").classList.remove("show");
    }
    backToMainMenu() {
        this.getElement("phone-container").style.display = "none";
        this.getElement("main-menu-screen").classList.remove("hidden");
        this.closeMenuPanel();
        this.showToast("🏠 Wrócono do menu głównego.", "info");
    }
    showMainAppView() {
        this.getElement("main-menu-screen").classList.add("hidden");
        this.getElement("phone-container").style.display = "flex";
        this.closeMenuPanel();
        this.updateSeasonLabels();
    }

    createInjuryCatalog() {
        return [
            { name: "Stłuczenie uda", weeks: 1, severity: "lekka", weight: 22 },
            { name: "Naciągnięcie mięśnia", weeks: 1, severity: "lekka", weight: 20 },
            { name: "Ból dolnego odcinka pleców", weeks: 2, severity: "lekka", weight: 18 },
            { name: "Lekkie stłuczenie kolana", weeks: 2, severity: "lekka", weight: 15 },
            { name: "Skręcenie kostki", weeks: 3, severity: "średnia", weight: 10 },
            { name: "Kontuzja kolana (naciągnięcie)", weeks: 4, severity: "średnia", weight: 8 },
            { name: "Uraz barku", weeks: 3, severity: "średnia", weight: 7 },
            { name: "Problemy z kręgosłupem", weeks: 5, severity: "średnia", weight: 5 },
            { name: "Zerwanie ACL", weeks: 20, severity: "poważna", weight: 2 },
            { name: "Poważne uszkodzenie więzadeł kolana", weeks: 16, severity: "poważna", weight: 2 },
            { name: "Złamanie kości piszczelowej", weeks: 14, severity: "poważna", weight: 1 },
            { name: "Poważny uraz kręgosłupa", weeks: 18, severity: "poważna", weight: 1 }
        ];
    }
    pickRandomInjury() {
        const totalWeight = this.injuryCatalog.reduce((s, i) => s + i.weight, 0);
        let r = Math.random() * totalWeight;
        for (const inj of this.injuryCatalog) { r -= inj.weight; if (r <= 0) return { ...inj }; }
        return { ...this.injuryCatalog[0] };
    }

    getJumperCharacteristics(name) {
        const map = {
            "Dawid Kubacki": { pos: "Mocne i agresywne wybicie z progu", neg: "Słabiej sobie radzi na obiektach mamucich" },
            "Piotr Żyła": { pos: "Ogromna dynamika i waleczność", neg: "Niestabilna sylwetka w locie i podatność na wiatr" },
            "Kacper Tomasiak": { pos: "Świetna technika i noszenie w locie", neg: "Brak doświadczenia na dużych obiektach" },
            "Domen Prevc": { pos: "Genialne czucie lotu, absolutna dominacja na mamutach", neg: "Czasami problem z lądowaniem przy ekstremalnych odległościach" },
            "Anže Lanišek": { pos: "Bardzo wysoka powtarzalność i styl", neg: "Podatny na gorszy dzień w trudnych warunkach" },
            "Timi Zajc": { pos: "Niesamowity błysk na mamutach, dalekie loty", neg: "Duża nierównomierność formy w sezonie" },
            "Stefan Kraft": { pos: "Niezwykła regularność, perfekcyjna pozycja dojazdowa", neg: "Bywa podatny na silny wiatr w plecy" },
            "Daniel Tschofenig": { pos: "Doskonałe lądowanie telemarkiem i stabilność", neg: "Czasami zbyt zachowawczy na progu" },
            "Ryōyū Kobayashi": { pos: "Genialny timing na progu, świetny TCS", neg: "Bywa chimeryczny, gdy sprzęt nie domaga" },
            "Andreas Wellinger": { pos: "Piękny, wysoki lot i wysokie noty za styl", neg: "Trudności z osiąganiem dalekich odległości przy mocnym wietrze z tyłu" },
            "Karl Geiger": { pos: "Świetna faza lotu, silny psychicznie", neg: "Słabsze prędkości początkowe na rozbiegu" },
            "Halvor Egner Granerud": { pos: "Potężna faza lotu w sprzyjających warunkach", neg: "Duże wahania formy i kłopoty w trudnym wietrze" },
            "Marius Lindvik": { pos: "Znakomity lotnik, świetny na mamutach", neg: "Nierówna dyspozycja w konkursach letnich/początku zimy" },
            "Gregor Deschwanden": { pos: "Ogromne doświadczenie i waleczność", neg: "Miewa problem z powtórzeniem dwóch równych skoków" }
        };
        return map[name] || { pos: "Solidna technika i rzetelna praca treningowa", neg: "Czasami brakuje błysku w rywalizacji z najlepszymi" };
    }

    getDefaultPersonalBest(name, skill) {
        const flyingGiants = ["Domen Prevc", "Timi Zajc", "Marius Lindvik", "Stefan Kraft", "Ryōyū Kobayashi", "Halvor Egner Granerud", "Johann André Forfang", "Žiga Jelar"];
        if (flyingGiants.includes(name)) return 235.0 + Math.floor(Math.random() * 15);
        else if (skill > 82) return 220.0 + Math.floor(Math.random() * 15);
        else if (skill > 75) return 195.0 + Math.floor(Math.random() * 20);
        else return 140.0 + Math.floor(Math.random() * 35);
    }

    getRealAge(name) {
        const realAges = {
            "Dawid Kubacki": 36, "Piotr Żyła": 39, "Kacper Tomasiak": 19, "Maciej Kot": 35, "Paweł Wąsek": 27,
            "Aleksander Zniszczoł": 32, "Klemens Joniak": 21, "Adam Niżnik": 22, "Jakub Wolny": 30, "Jarosław Krzak": 24,
            "Kamil Waszek": 23, "Łukasz Łukaszczyk": 22, "Kacper Juroszek": 22, "Konrad Tomasiak": 18, "Jan Galica": 21, "Tomasz Pilch": 26,
            "Daniel Tschofenig": 24, "Stephan Embacher": 22, "Jan Hörl": 27, "Stefan Kraft": 33, "Manuel Fettner": 40,
            "Maximilian Ortner": 24, "Jonas Schuster": 23, "Clemens Aigner": 32, "Markus Müller": 25, "Clemens Leitner": 28,
            "Niklas Bachlinger": 23, "Philipp Aschenwald": 30, "Lukas Haagen": 24, "Francisco Mörth": 25, "Hannes Landerer": 23,
            "Julijan Smid": 24, "Stefan Rainer": 25, "Raffael Zimmermann": 23, "Jakob Steinberger": 22, "Johannes Pölz": 21,
            "Janni Reisenauer": 24, "Peter Resinger": 23, "Marco Wörgötter": 22, "Simon Steinberger": 21, "Maximilian Steiner": 23, "Maximilian Gartner": 24,
            "Philipp Raimund": 25, "Felix Hoffmann": 27, "Andreas Wellinger": 31, "Karl Geiger": 33, "Pius Paschke": 35,
            "Luca Roth": 25, "Ben Bayer": 22, "Constantin Schmid": 27, "Martin Hamann": 28, "Adrian Tittel": 24,
            "Jannik Faißt": 23, "Max Unglaube": 22, "Lasse Deimel": 21, "Janne Holz": 22, "Finn Braun": 21, "Emanuel Schmid": 23, "Alex Reiter": 22,
            "Marius Lindvik": 28, "Johann André Forfang": 31, "Kristoffer Eriksen Sundal": 23, "Halvor Egner Granerud": 30,
            "Isak Andreas Langmo": 22, "Robin Pedersen": 26, "Jørgen Oliver Strøm": 23, "Benjamin Østvold": 22,
            "Adrian Thon Gundersrud": 22, "Fredrik Villumstad": 25, "Sindre Ulven Jørgensen": 24, "Oddvar Gunnerød": 23,
            "Richard Selbekk-Hansen": 22, "Johannes Aardal": 21, "Fredrik Gran": 23, "Anders Haare": 22, "Paal Haakon Bjørntomt": 21, "Bendik Jakobsen Heggli": 24,
            "Domen Prevc": 27, "Anže Lanišek": 30, "Timi Zajc": 26, "Rok Oblak": 23, "Žiga Jančar": 22, "Žak Mogel": 23,
            "Enej Faletič": 22, "Rok Masle": 21, "Gorazd Završnik": 24, "Žiga Jelar": 28, "Lovro Kos": 26, "Maksim Bartolj": 21,
            "Jaka Kramer": 22, "Nik Gostisa Lah": 21, "Jernej Presečnik": 25,
            "Ryōyū Kobayashi": 35, "Ren Nikaidō": 24, "Naoki Nakamura": 30, "Tomofumi Naito": 28, "Yukiya Satō": 31,
            "Sakutaro Kobayashi": 22, "Junshiro Kobayashi": 34, "Keiichi Satō": 30, "Go Yamamoto": 31, "Yuto Nakamura": 24,
            "Shinnosuke Fujita": 23, "Taku Takeuchi": 36, "Riki Kurita": 22, "Daimatsu Takehana": 23,
            "Gregor Deschwanden": 34, "Sandro Hauswirth": 26, "Killian Peier": 30, "Remo Imhof": 24, "Felix Trunz": 23,
            "Juri Kesseli": 22, "Yannick Wasser": 23, "Simon Ammann": 44,
            "Antti Aalto": 31, "Niko Kytösaho": 28, "Eetu Nousiainen": 28, "Jarkko Määttä": 33, "Vilho Palosaari": 21,
            "Paavo Romppainen": 22, "Tuomas Kinnunen": 24, "Tomas Kuisma": 23, "Henri Kavilo": 25, "Ilkka Herola": 31, "Timi Heiskanen": 22,
            "Valentin Foubert": 24, "Jules Chervet": 23, "Enzo Milesi": 22, "Alessandro Batby": 24, "Louis Obersteiner": 21, "Anoki Pouradier": 20, "Ari Repellin": 22,
            "Kevin Bickner": 30, "Jason Colby": 24, "Tate Frantz": 21, "Andrew Urlaub": 26, "Erik Belshaw": 22, "Bryce Kloc": 23, "Decker Dean": 24,
            "Giovanni Bresadola": 25, "Alex Insam": 28, "Francesco Cecon": 23, "Maximilian Gartner": 24,
            "Roman Koudelka": 37, "David Rygl": 23, "Daniel Skarka": 22, "Filip Křenek": 24, "Benedikt Holub": 21,
            "Danil Vassilyev": 26, "Ilya Mizernykh": 24, "Sergey Tkachenko": 28, "Nurshat Tursunzhanov": 23,
            "Hektor Kapustík": 22, "Vladimir Zografski": 33, "Artti Aigro": 28, "Kaimar Vagul": 24,
            "Yevhen Marusiak": 26, "Vitaliy Kalinichenko": 31, "Mackenzie Boyd-Clowes": 34, "Tarik VanWieren": 23, "Mitchell Penning": 24,
            "Fatih Arda İpcioğlu": 28, "Muhammed Ali Bedir": 24, "Daniel Andrei Cacina": 24,
            "Sunwoong Jang": 25, "Heung Chul Choi": 28, "Qiwu Song": 24, "Weijie Zhen": 23
        };
        return realAges[name] || (18 + Math.floor(Math.random() * 7));
    }

    createDefaultJumpers() {
        const rawData = [
            { country: "Austria", flag: "🇦🇹", names: [
                {n: "Daniel Tschofenig", s: 94}, {n: "Stephan Embacher", s: 92}, {n: "Jan Hörl", s: 90},
                {n: "Stefan Kraft", s: 89}, {n: "Manuel Fettner", s: 86}, {n: "Maximilian Ortner", s: 85},
                {n: "Jonas Schuster", s: 84}, {n: "Clemens Aigner", s: 78}, {n: "Markus Müller", s: 80},
                {n: "Clemens Leitner", s: 76}, {n: "Niklas Bachlinger", s: 74}, {n: "Philipp Aschenwald", s: 73},
                {n: "Lukas Haagen", s: 72}, {n: "Francisco Mörth", s: 71}, {n: "Hannes Landerer", s: 70},
                {n: "Julijan Smid", s: 69}, {n: "Stefan Rainer", s: 68}, {n: "Raffael Zimmermann", s: 67},
                {n: "Jakob Steinberger", s: 66}, {n: "Johannes Pölz", s: 65}, {n: "Janni Reisenauer", s: 64},
                {n: "Peter Resinger", s: 63}, {n: "Marco Wörgötter", s: 62}, {n: "Simon Steinberger", s: 61},
                {n: "Maximilian Steiner", s: 60}, {n: "Maximilian Gartner", s: 59}
            ]},
            { country: "Niemcy", flag: "🇩🇪", names: [
                {n: "Philipp Raimund", s: 91}, {n: "Felix Hoffmann", s: 88}, {n: "Andreas Wellinger", s: 87},
                {n: "Karl Geiger", s: 84}, {n: "Pius Paschke", s: 83}, {n: "Luca Roth", s: 78},
                {n: "Ben Bayer", s: 76}, {n: "Constantin Schmid", s: 77}, {n: "Martin Hamann", s: 74},
                {n: "Adrian Tittel", s: 75}, {n: "Jannik Faißt", s: 72}, {n: "Max Unglaube", s: 71},
                {n: "Lasse Deimel", s: 70}, {n: "Janne Holz", s: 69}, {n: "Finn Braun", s: 68},
                {n: "Emanuel Schmid", s: 67}, {n: "Alex Reiter", s: 66}
            ]},
            { country: "Norwegia", flag: "🇳🇴", names: [
                {n: "Marius Lindvik", s: 88}, {n: "Johann André Forfang", s: 87}, {n: "Kristoffer Eriksen Sundal", s: 85},
                {n: "Halvor Egner Granerud", s: 84}, {n: "Isak Andreas Langmo", s: 80}, {n: "Robin Pedersen", s: 79},
                {n: "Jørgen Oliver Strøm", s: 78}, {n: "Benjamin Østvold", s: 77}, {n: "Adrian Thon Gundersrud", s: 76},
                {n: "Fredrik Villumstad", s: 75}, {n: "Sindre Ulven Jørgensen", s: 74}, {n: "Oddvar Gunnerød", s: 72},
                {n: "Richard Selbekk-Hansen", s: 71}, {n: "Johannes Aardal", s: 70}, {n: "Fredrik Gran", s: 69},
                {n: "Anders Haare", s: 68}, {n: "Paal Haakon Bjørntomt", s: 67}, {n: "Bendik Jakobsen Heggli", s: 66}
            ]},
            { country: "Słowenia", flag: "🇸🇮", names: [
                {n: "Domen Prevc", s: 96}, {n: "Anže Lanišek", s: 93}, {n: "Timi Zajc", s: 87},
                {n: "Rok Oblak", s: 80}, {n: "Žiga Jančar", s: 78}, {n: "Žak Mogel", s: 77},
                {n: "Enej Faletič", s: 74}, {n: "Rok Masle", s: 73}, {n: "Gorazd Završnik", s: 72},
                {n: "Žiga Jelar", s: 81}, {n: "Lovro Kos", s: 82}, {n: "Maksim Bartolj", s: 71},
                {n: "Jaka Kramer", s: 70}, {n: "Nik Gostisa Lah", s: 69}, {n: "Jernej Presečnik", s: 68}
            ]},
            { country: "Japonia", flag: "🇯🇵", names: [
                {n: "Ryōyū Kobayashi", s: 94}, {n: "Ren Nikaidō", s: 93}, {n: "Naoki Nakamura", s: 88},
                {n: "Tomofumi Naito", s: 85}, {n: "Yukiya Satō", s: 83}, {n: "Sakutaro Kobayashi", s: 82},
                {n: "Junshiro Kobayashi", s: 78}, {n: "Keiichi Satō", s: 76}, {n: "Go Yamamoto", s: 74},
                {n: "Yuto Nakamura", s: 73}, {n: "Shinnosuke Fujita", s: 72}, {n: "Taku Takeuchi", s: 75},
                {n: "Riki Kurita", s: 71}, {n: "Daimatsu Takehana", s: 70}
            ]},
            { country: "Polska", flag: "🇵🇱", names: [
                {n: "Kacper Tomasiak", s: 84}, {n: "Piotr Żyła", s: 80}, {n: "Dawid Kubacki", s: 79},
                {n: "Maciej Kot", s: 77}, {n: "Paweł Wąsek", s: 76}, {n: "Aleksander Zniszczoł", s: 75},
                {n: "Klemens Joniak", s: 73}, {n: "Adam Niżnik", s: 72}, {n: "Jakub Wolny", s: 74},
                {n: "Jarosław Krzak", s: 70}, {n: "Kamil Waszek", s: 69}, {n: "Łukasz Łukaszczyk", s: 68},
                {n: "Kacper Juroszek", s: 71}, {n: "Konrad Tomasiak", s: 67}, {n: "Jan Galica", s: 66},
                {n: "Tomasz Pilch", s: 65}
            ]},
            { country: "Szwajcaria", flag: "🇨🇭", names: [
                {n: "Gregor Deschwanden", s: 86}, {n: "Sandro Hauswirth", s: 80}, {n: "Killian Peier", s: 79},
                {n: "Remo Imhof", s: 76}, {n: "Felix Trunz", s: 75}, {n: "Juri Kesseli", s: 74},
                {n: "Yannick Wasser", s: 73}, {n: "Simon Ammann", s: 72}
            ]},
            { country: "Finlandia", flag: "🇫🇮", names: [
                {n: "Antti Aalto", s: 83}, {n: "Niko Kytösaho", s: 81}, {n: "Eetu Nousiainen", s: 76},
                {n: "Jarkko Määttä", s: 75}, {n: "Vilho Palosaari", s: 74}, {n: "Paavo Romppainen", s: 73},
                {n: "Tuomas Kinnunen", s: 71}, {n: "Tomas Kuisma", s: 70}, {n: "Henri Kavilo", s: 69},
                {n: "Ilkka Herola", s: 68}, {n: "Timi Heiskanen", s: 67}
            ]},
            { country: "Francja", flag: "🇫🇷", names: [
                {n: "Valentin Foubert", s: 82}, {n: "Jules Chervet", s: 76}, {n: "Enzo Milesi", s: 74},
                {n: "Alessandro Batby", s: 72}, {n: "Louis Obersteiner", s: 71}, {n: "Anoki Pouradier", s: 70},
                {n: "Ari Repellin", s: 69}
            ]},
            { country: "USA", flag: "🇺🇸", names: [
                {n: "Kevin Bickner", s: 80}, {n: "Jason Colby", s: 78}, {n: "Tate Frantz", s: 79},
                {n: "Andrew Urlaub", s: 76}, {n: "Erik Belshaw", s: 77}, {n: "Bryce Kloc", s: 72},
                {n: "Decker Dean", s: 73}
            ]},
            { country: "Włochy", flag: "🇮🇹", names: [
                {n: "Giovanni Bresadola", s: 78}, {n: "Alex Insam", s: 76}, {n: "Francesco Cecon", s: 74},
                {n: "Daniele Lorenzi", s: 70}
            ]},
            { country: "Czechy", flag: "🇨🇿", names: [
                {n: "Roman Koudelka", s: 77}, {n: "David Rygl", s: 72}, {n: "Daniel Skarka", s: 71},
                {n: "Filip Křenek", s: 70}, {n: "Benedikt Holub", s: 69}
            ]},
            { country: "Kazachstan", flag: "🇰🇿", names: [
                {n: "Danil Vassilyev", s: 76}, {n: "Ilya Mizernykh", s: 73}, {n: "Sergey Tkachenko", s: 72},
                {n: "Nurshat Tursunzhanov", s: 70}
            ]},
            { country: "Słowacja", flag: "🇸🇰", names: [{n: "Hektor Kapustík", s: 68}] },
            { country: "Bułgaria", flag: "🇧🇬", names: [{n: "Vladimir Zografski", s: 84}] },
            { country: "Estonia", flag: "🇪🇪", names: [{n: "Artti Aigro", s: 79}, {n: "Kaimar Vagul", s: 74}] },
            { country: "Ukraina", flag: "🇺🇦", names: [{n: "Yevhen Marusiak", s: 72}, {n: "Vitaliy Kalinichenko", s: 71}] },
            { country: "Kanada", flag: "🇨🇦", names: [{n: "Mackenzie Boyd-Clowes", s: 80}, {n: "Tarik VanWieren", s: 73}, {n: "Mitchell Penning", s: 70}] },
            { country: "Turcja", flag: "🇹🇷", names: [{n: "Fatih Arda İpcioğlu", s: 74}, {n: "Muhammed Ali Bedir", s: 69}] },
            { country: "Rumunia", flag: "🇷🇴", names: [{n: "Daniel Andrei Cacina", s: 70}] },
            { country: "Korea Południowa", flag: "🇰🇷", names: [{n: "Sunwoong Jang", s: 68}, {n: "Heung Chul Choi", s: 66}] },
            { country: "Chiny", flag: "🇨🇳", names: [{n: "Qiwu Song", s: 69}, {n: "Weijie Zhen", s: 67}] }
        ];
        let idCounter = 1;
        let jumpersList = [];
        rawData.forEach(group => {
            group.names.forEach((entry, index) => {
                const name = typeof entry === "string" ? entry : entry.n;
                const skill = typeof entry === "string" ? 70 : entry.s;
                const chars = this.getJumperCharacteristics(name);
                const pb = this.getDefaultPersonalBest(name, skill);
                const age = this.getRealAge(name);
                const baseForm = Number((0.92 + Math.random() * 0.16).toFixed(2));
                jumpersList.push({
                    id: idCounter++, name: name,
                    country: `${group.flag} ${group.country}`, countryName: group.country, flag: group.flag,
                    active: true, squadPK: false, squadFC: false, squadTeam: index < 4,
                    pointsWC: 0, pointsPK: 0, pointsFC: 0,
                    skillBase: skill, form: baseForm, formBase: baseForm,
                    age: age, retired: false, retirementReason: null,
                    injuryWeeks: 0, injuryName: null, injurySeverity: null,
                    chars: chars, personalBest: pb, history: [], generated: false
                });
            });
        });
        this.nextJumperId = idCounter;
        return jumpersList;
    }

    createAvailableHillsPool() {
        return [
            { id: 201, city: "Kulm", flag: "🇦🇹", country: "Austria", cycle: "PŚ", hill: "HS 235", hs: 235, defaultGate: 12 },
            { id: 202, city: "Bischofshofen", flag: "🇦🇹", country: "Austria", cycle: "TCS", hill: "HS 142", hs: 142, defaultGate: 13 },
            { id: 203, city: "Innsbruck", flag: "🇦🇹", country: "Austria", cycle: "TCS", hill: "HS 128", hs: 128, defaultGate: 11 },
            { id: 204, city: "Stams", flag: "🇦🇹", country: "Austria", cycle: "PK", hill: "HS 115", hs: 115, defaultGate: 10 },
            { id: 205, city: "Hinzenbach", flag: "🇦🇹", country: "Austria", cycle: "PK", hill: "HS 90", hs: 90, defaultGate: 9 },
            { id: 206, city: "Tschagguns", flag: "🇦🇹", country: "Austria", cycle: "PK", hill: "HS 108", hs: 108, defaultGate: 10 },
            { id: 207, city: "Seefeld", flag: "🇦🇹", country: "Austria", cycle: "PŚ", hill: "HS 109", hs: 109, defaultGate: 10 },
            { id: 208, city: "Oberstdorf (Loty)", flag: "🇩🇪", country: "Niemcy", cycle: "PŚ", hill: "HS 235", hs: 235, defaultGate: 12 },
            { id: 209, city: "Oberstdorf", flag: "🇩🇪", country: "Niemcy", cycle: "TCS", hill: "HS 137", hs: 137, defaultGate: 12 },
            { id: 210, city: "Garmisch-Partenkirchen", flag: "🇩🇪", country: "Niemcy", cycle: "TCS", hill: "HS 142", hs: 142, defaultGate: 13 },
            { id: 211, city: "Klingenthal", flag: "🇩🇪", country: "Niemcy", cycle: "PŚ", hill: "HS 140", hs: 140, defaultGate: 12 },
            { id: 212, city: "Willingen", flag: "🇩🇪", country: "Niemcy", cycle: "PŚ", hill: "HS 147", hs: 147, defaultGate: 14 },
            { id: 213, city: "Titisee-Neustadt", flag: "🇩🇪", country: "Niemcy", cycle: "PK", hill: "HS 142", hs: 142, defaultGate: 13 },
            { id: 214, city: "Oberhof", flag: "🇩🇪", country: "Niemcy", cycle: "PK", hill: "HS 100", hs: 100, defaultGate: 9 },
            { id: 215, city: "Oberwiesenthal", flag: "🇩🇪", country: "Niemcy", cycle: "FC", hill: "HS 105", hs: 105, defaultGate: 10 },
            { id: 216, city: "Hinterzarten", flag: "🇩🇪", country: "Niemcy", cycle: "PK", hill: "HS 111", hs: 111, defaultGate: 10 },
            { id: 217, city: "Pöhla", flag: "🇩🇪", country: "Niemcy", cycle: "FC", hill: "HS 66", hs: 66, defaultGate: 8 },
            { id: 218, city: "Vikersund", flag: "🇳🇴", country: "Norwegia", cycle: "PŚ", hill: "HS 240", hs: 240, defaultGate: 12 },
            { id: 219, city: "Lillehammer", flag: "🇳🇴", country: "Norwegia", cycle: "PŚ", hill: "HS 140", hs: 140, defaultGate: 12 },
            { id: 220, city: "Oslo", flag: "🇳🇴", country: "Norwegia", cycle: "PŚ", hill: "HS 134", hs: 134, defaultGate: 12 },
            { id: 221, city: "Trondheim", flag: "🇳🇴", country: "Norwegia", cycle: "PK", hill: "HS 138", hs: 138, defaultGate: 12 },
            { id: 222, city: "Planica", flag: "🇸🇮", country: "Słowenia", cycle: "PŚ", hill: "HS 240", hs: 240, defaultGate: 12 },
            { id: 223, city: "Kranj", flag: "🇸🇮", country: "Słowenia", cycle: "PK", hill: "HS 109", hs: 109, defaultGate: 10 },
            { id: 224, city: "Ljubno", flag: "🇸🇮", country: "Słowenia", cycle: "FC", hill: "HS 94", hs: 94, defaultGate: 9 },
            { id: 225, city: "Villach", flag: "🇸🇮", country: "Słowenia", cycle: "PK", hill: "HS 98", hs: 98, defaultGate: 9 },
            { id: 226, city: "Ruka", flag: "🇫🇮", country: "Finlandia", cycle: "PŚ", hill: "HS 142", hs: 142, defaultGate: 13 },
            { id: 227, city: "Lahti", flag: "🇫🇮", country: "Finlandia", cycle: "PK", hill: "HS 130", hs: 130, defaultGate: 11 },
            { id: 228, city: "Zakopane", flag: "🇵🇱", country: "Polska", cycle: "PŚ", hill: "HS 140", hs: 140, defaultGate: 12 },
            { id: 229, city: "Wisła", flag: "🇵🇱", country: "Polska", cycle: "PK", hill: "HS 134", hs: 134, defaultGate: 12 },
            { id: 230, city: "Szczyrk", flag: "🇵🇱", country: "Polska", cycle: "FC", hill: "HS 104", hs: 104, defaultGate: 10 },
            { id: 231, city: "Sapporo", flag: "🇯🇵", country: "Japonia", cycle: "PŚ", hill: "HS 137", hs: 137, defaultGate: 12 },
            { id: 232, city: "Zao", flag: "🇯🇵", country: "Japonia", cycle: "FC", hill: "HS 102", hs: 102, defaultGate: 9 },
            { id: 233, city: "Hakuba", flag: "🇯🇵", country: "Japonia", cycle: "PK", hill: "HS 131", hs: 131, defaultGate: 11 },
            { id: 234, city: "Engelberg", flag: "🇨🇭", country: "Szwajcaria", cycle: "PŚ", hill: "HS 140", hs: 140, defaultGate: 12 },
            { id: 235, city: "Einsiedeln", flag: "🇨🇭", country: "Szwajcaria", cycle: "PK", hill: "HS 117", hs: 117, defaultGate: 10 },
            { id: 236, city: "Kandersteg", flag: "🇨🇭", country: "Szwajcaria", cycle: "FC", hill: "HS 106", hs: 106, defaultGate: 10 },
            { id: 237, city: "Liberec", flag: "🇨🇿", country: "Czechy", cycle: "PK", hill: "HS 136", hs: 136, defaultGate: 11 },
            { id: 238, city: "Frenštát", flag: "🇨🇿", country: "Czechy", cycle: "FC", hill: "HS 106", hs: 106, defaultGate: 10 },
            { id: 239, city: "Harrachov", flag: "🇨🇿", country: "Czechy", cycle: "PK", hill: "HS 142", hs: 142, defaultGate: 12 },
            { id: 240, city: "Courchevel", flag: "🇫🇷", country: "Francja", cycle: "PK", hill: "HS 135", hs: 135, defaultGate: 11 },
            { id: 241, city: "Chaux-Neuve", flag: "🇫🇷", country: "Francja", cycle: "FC", hill: "HS 118", hs: 118, defaultGate: 10 },
            { id: 242, city: "Prémanon", flag: "🇫🇷", country: "Francja", cycle: "FC", hill: "HS 90", hs: 90, defaultGate: 9 },
            { id: 243, city: "Lake Placid", flag: "🇺🇸", country: "USA", cycle: "PŚ", hill: "HS 128", hs: 128, defaultGate: 11 },
            { id: 244, city: "Park City", flag: "🇺🇸", country: "USA", cycle: "PK", hill: "HS 134", hs: 134, defaultGate: 11 },
            { id: 245, city: "Iron Mountain", flag: "🇺🇸", country: "USA", cycle: "FC", hill: "HS 133", hs: 133, defaultGate: 11 },
            { id: 246, city: "Whistler", flag: "🇨🇦", country: "Kanada", cycle: "PK", hill: "HS 140", hs: 140, defaultGate: 12 },
            { id: 247, city: "Râșnov", flag: "🇷🇴", country: "Rumunia", cycle: "FC", hill: "HS 97", hs: 97, defaultGate: 9 },
            { id: 248, city: "Ałmaty", flag: "🇰🇿", country: "Kazachstan", cycle: "FC", hill: "HS 106", hs: 106, defaultGate: 10 }
        ];
    }

    createRealCalendar() {
        return [
            { id: 0, city: "Ruka", flag: "🇫🇮", country: "Finlandia", cycle: "PŚ", type: "individual", hill: "HS 142", hs: 142, defaultGate: 13, status: "pending", results: [] },
            { id: 1, city: "Lillehammer (PK)", flag: "🇳🇴", country: "Norwegia", cycle: "PK", type: "individual", hill: "HS 140", hs: 140, defaultGate: 12, status: "pending", results: [] },
            { id: 2, city: "Wisła", flag: "🇵🇱", country: "Polska", cycle: "PŚ", type: "team", hill: "HS 134", hs: 134, defaultGate: 12, status: "pending", results: [] },
            { id: 3, city: "Szczyrk (FC)", flag: "🇵🇱", country: "Polska", cycle: "FC", type: "individual", hill: "HS 104", hs: 104, defaultGate: 10, status: "pending", results: [] },
            { id: 4, city: "Wisła Ind.", flag: "🇵🇱", country: "Polska", cycle: "PŚ", type: "individual", hill: "HS 134", hs: 134, defaultGate: 12, status: "pending", results: [] },
            { id: 5, city: "Oberstdorf", flag: "🇩🇪", country: "Niemcy", cycle: "TCS", type: "individual", hill: "HS 137", hs: 137, defaultGate: 12, status: "pending", results: [] },
            { id: 6, city: "Garmisch-Partenkirchen", flag: "🇩🇪", country: "Niemcy", cycle: "TCS", type: "individual", hill: "HS 142", hs: 142, defaultGate: 13, status: "pending", results: [] },
            { id: 7, city: "Innsbruck", flag: "🇦🇹", country: "Austria", cycle: "TCS", type: "individual", hill: "HS 128", hs: 128, defaultGate: 11, status: "pending", results: [] },
            { id: 8, city: "Bischofshofen", flag: "🇦🇹", country: "Austria", cycle: "TCS", type: "individual", hill: "HS 142", hs: 142, defaultGate: 13, status: "pending", results: [] },
            { id: 9, city: "Pöhla (FC)", flag: "🇩🇪", country: "Niemcy", cycle: "FC", type: "individual", hill: "HS 66", hs: 66, defaultGate: 8, status: "pending", results: [] },
            { id: 10, city: "Zakopane", flag: "🇵🇱", country: "Polska", cycle: "PŚ", type: "team", hill: "HS 140", hs: 140, defaultGate: 12, status: "pending", results: [] },
            { id: 11, city: "Zakopane Ind.", flag: "🇵🇱", country: "Polska", cycle: "PŚ", type: "individual", hill: "HS 140", hs: 140, defaultGate: 12, status: "pending", results: [] },
            { id: 12, city: "Planica", flag: "🇸🇮", country: "Słowenia", cycle: "PŚ", type: "individual", hill: "HS 240", hs: 240, defaultGate: 14, status: "pending", results: [] }
        ];
    }

    resetToDefaults() {
        this.jumpers = JSON.parse(JSON.stringify(this.defaultJumpers));
        this.jumpers.forEach(j => {
            if (!j.chars) j.chars = this.getJumperCharacteristics(j.name);
            if (!j.personalBest) j.personalBest = this.getDefaultPersonalBest(j.name, j.skillBase);
            if (j.injuryName === undefined) j.injuryName = null;
            if (j.injurySeverity === undefined) j.injurySeverity = null;
            if (j.age === undefined) j.age = this.getRealAge(j.name);
            if (j.retired === undefined) j.retired = false;
            if (j.retirementReason === undefined) j.retirementReason = null;
            if (j.generated === undefined) j.generated = false;
            if (j.pointsFC === undefined) j.pointsFC = 0;
            if (j.squadFC === undefined) j.squadFC = false;
            if (j.formBase === undefined) j.formBase = j.form || 1.0;
        });
        this.news = [];
        this.coaches = this.createCoaches();
        this.calendar = [];
        this.activeCompetitionIndex = 0;
        this.phase = "QUAL";
        this.currentList = [];
        this.currentIndex = 0;
        this.currentGate = 12; this.baseGate = 12;
        this.windSpeed = 0.0; this.windDirectionLabel = "➡️";
        this.currentWeatherProfile = { name: "Stabilne", volatility: 0.05, maxWind: 0.7 };
        this.currentJuryFlags = ["🇵🇱", "🇳🇴", "🇦🇹", "🇩🇪", "🇸🇮"];
        this.teamStandings = {};
        this.pkTeamStandings = {};
        this.fcTeamStandings = {};
        this.seasonYearStart = 2026;
        this.seasonLabel = "2026/2027";
        this.nationalChampionshipsPlayed = {};
        this.nationalChampionshipActive = false;
        this.nationalChampEvent = null;
        this.activeStandingsFilter = null;
        this.lastSeasonCalendar = null;
        this.calendarMode = null;
        this.pendingSeasonEndData = null;
        this.updateSeasonLabels();
    }

    getSaveKey(slot) { return `ski_manager_slot_${slot}_2026_2027_v47_physics_news`; }

    loadGame(slot) {
        this.activeSlot = slot;
        const saved = localStorage.getItem(this.getSaveKey(slot));
        if (!saved) return false;
        try {
            const data = JSON.parse(saved);
            if (data && typeof data === "object") {
                this.selectedMode = data.selectedMode || 'real';
                this.customSelectedHills = data.customSelectedHills || [];
                this.jumpers = data.jumpers || this.jumpers;
                this.jumpers.forEach(j => {
                    if (!j.chars) j.chars = this.getJumperCharacteristics(j.name);
                    if (!j.personalBest) j.personalBest = this.getDefaultPersonalBest(j.name, j.skillBase);
                    if (j.form === undefined) j.form = 1.0;
                    if (j.formBase === undefined) j.formBase = j.form;
                    if (j.injuryName === undefined) j.injuryName = null;
                    if (j.injurySeverity === undefined) j.injurySeverity = null;
                    if (j.age === undefined) j.age = this.getRealAge(j.name);
                    if (j.retired === undefined) j.retired = false;
                    if (j.retirementReason === undefined) j.retirementReason = null;
                    if (j.generated === undefined) j.generated = false;
                    if (j.pointsFC === undefined) j.pointsFC = 0;
                    if (j.squadFC === undefined) j.squadFC = false;
                });
                this.calendar = data.calendar || [];
                this.activeCompetitionIndex = data.activeCompetitionIndex || 0;
                this.phase = data.phase || "QUAL";
                this.currentList = data.currentList || [];
                this.currentIndex = data.currentIndex || 0;
                this.currentGate = data.currentGate || 12;
                this.baseGate = data.baseGate || 12;
                this.windSpeed = data.windSpeed || 0.0;
                this.windDirectionLabel = data.windDirectionLabel || "➡️";
                this.currentWeatherProfile = data.currentWeatherProfile || { name: "Stabilne", volatility: 0.05, maxWind: 0.7 };
                this.currentJuryFlags = data.currentJuryFlags || ["🇵🇱", "🇳🇴", "🇦🇹", "🇩🇪", "🇸🇮"];
                this.teamStandings = data.teamStandings || {};
                this.pkTeamStandings = data.pkTeamStandings || {};
                this.fcTeamStandings = data.fcTeamStandings || {};
                this.seasonYearStart = data.seasonYearStart || 2026;
                this.seasonLabel = data.seasonLabel || `${this.seasonYearStart}/${this.seasonYearStart + 1}`;
                this.nextJumperId = data.nextJumperId || 1000;
                this.nationalChampionshipsPlayed = data.nationalChampionshipsPlayed || {};
                this.activeStandingsFilter = data.activeStandingsFilter || null;
                this.lastSeasonCalendar = data.lastSeasonCalendar || null;
                this.calendarMode = data.calendarMode || (data.selectedMode || 'real');
                this.pendingSeasonEndData = null;
                this.news = data.news || [];
                this.coaches = data.coaches || this.createCoaches();
                if (this.coaches.Polska && /Thurnbichler/.test(this.coaches.Polska.name)) this.coaches.Polska = { name: "Maciej Maciusiak", real: true, since: this.seasonLabel };
                if (this.coaches.Niemcy && !this.coaches.Niemcy.real && /Thurnbichler/.test(this.coaches.Niemcy.name) === false) this.coaches.Niemcy = { name: "Thomas Thurnbichler", real: true, since: this.seasonLabel };
                this.updateSeasonLabels();
                return true;
            }
        } catch (e) { return false; }
        return false;
    }

    saveGame() {
        const gameState = {
            selectedMode: this.selectedMode, customSelectedHills: this.customSelectedHills, jumpers: this.jumpers,
            calendar: this.calendar, activeCompetitionIndex: this.activeCompetitionIndex, phase: this.phase,
            currentList: this.currentList, currentIndex: this.currentIndex, currentGate: this.currentGate,
            baseGate: this.baseGate, windSpeed: this.windSpeed, windDirectionLabel: this.windDirectionLabel,
            currentWeatherProfile: this.currentWeatherProfile, currentJuryFlags: this.currentJuryFlags,
            teamStandings: this.teamStandings, pkTeamStandings: this.pkTeamStandings, fcTeamStandings: this.fcTeamStandings,
            seasonYearStart: this.seasonYearStart, seasonLabel: this.seasonLabel, nextJumperId: this.nextJumperId,
            nationalChampionshipsPlayed: this.nationalChampionshipsPlayed,
            activeStandingsFilter: this.activeStandingsFilter,
            lastSeasonCalendar: this.lastSeasonCalendar,
            calendarMode: this.calendarMode,
            news: (this.news || []).slice(-120),
            coaches: this.coaches
        };
        try { localStorage.setItem(this.getSaveKey(this.activeSlot), JSON.stringify(gameState)); return true; }
        catch (e) { return false; }
    }

    manualSave() {
        if (this.saveGame()) this.showToast(`💾 Zapisano w slocie #${this.activeSlot}`, "success");
        else this.showToast("❌ Błąd zapisu.", "error");
    }

    renderSlotSelection() {
        const container = this.getElement("save-slots-container");
        if (!container) return;
        container.innerHTML = "";
        for (let i = 1; i <= 3; i++) {
            const raw = localStorage.getItem(this.getSaveKey(i));
            let desc = "Pusty slot / Nowa gra";
            let hasSave = false;
            if (raw) {
                try {
                    const parsed = JSON.parse(raw);
                    const finished = (parsed.calendar || []).filter(e => e.status === "finished" || e.status === "cancelled").length;
                    const total = (parsed.calendar || []).length;
                    const season = parsed.seasonLabel || "2026/2027";
                    desc = `${season} · ${finished}/${total}`;
                    hasSave = true;
                } catch(e) {}
            }
            const card = document.createElement("div");
            card.className = "save-slot-card";
            card.innerHTML = `<div class="save-slot-info"><div class="save-slot-title">💾 Slot #${i}</div><div class="save-slot-desc">${desc}</div></div><div style="display:flex; gap:4px;">${hasSave ? `<button class="btn-small btn-success" onclick="app.loadSlot(${i})">Wczytaj</button>` : `<span style="font-size:8px;color:var(--text-muted);">Pusty</span>`}</div>`;
            container.appendChild(card);
        }
    }

    renderNewCareerSlots() {
        const container = this.getElement("new-career-slots");
        if (!container) return;
        container.innerHTML = "";
        for (let i = 1; i <= 3; i++) {
            const btn = document.createElement("button");
            btn.className = "btn-small";
            btn.style.width = "100%"; btn.style.padding = "8px";
            if (this.activeSlot === i) { btn.style.background = "var(--accent-blue)"; btn.style.border = "1px solid var(--accent-blue-light)"; }
            else btn.style.background = "#334155";
            btn.innerText = `Slot #${i}`;
            btn.onclick = () => { this.activeSlot = i; this.renderNewCareerSlots(); };
            container.appendChild(btn);
        }
    }

    loadSlot(slot) {
        if (this.loadGame(slot)) {
            this.showMainAppView();
            this.renderAll();
            this.switchTab('home', document.querySelectorAll(".nav-item")[0]);
            this.showToast(`Wczytano zapis #${slot}`, "success");
        } else this.showToast("Błąd wczytywania / pusty slot.", "error");
    }

    selectMode(mode) {
        this.selectedMode = mode;
        const realCard = this.getElement("card-mode-real");
        const customCard = this.getElement("card-mode-custom");
        const builderBox = this.getElement("custom-builder-container");
        const startBtn = this.getElement("btn-start-game");
        if (realCard) realCard.classList.remove("selected");
        if (customCard) customCard.classList.remove("selected");
        if (mode === 'real') {
            if (realCard) realCard.classList.add("selected");
            if (builderBox) builderBox.style.display = "none";
            if (startBtn) startBtn.disabled = false;
        } else if (mode === 'custom') {
            if (customCard) customCard.classList.add("selected");
            if (builderBox) builderBox.style.display = "block";
            this.updateCustomBuilderValidation();
        }
    }

    renderCustomBuilderList() {
        const poolList = this.getElement("builder-pool-list");
        if (!poolList) return;
        poolList.innerHTML = "";
        this.availableHillsPool.forEach(hill => {
            const count = this.customSelectedHills.filter(h => h.id === hill.id).length;
            const item = document.createElement("div");
            item.className = "builder-item";
            item.innerHTML = `<div><span>${hill.flag}</span> <strong>${hill.city}</strong> (${hill.hill}) ${count > 0 ? `<span style="color:var(--success-light); font-weight:700;">(${count})</span>` : ""}</div><div style="display:flex; gap:3px;">${count > 0 ? `<button class="btn-small btn-danger" onclick="app.removeCustomHillInstance(${hill.id})">-</button>` : ""}<button class="btn-small btn-success" onclick="app.addCustomHillInstance(${hill.id}, 'PŚ', 'individual')">+PŚ</button><button class="btn-small btn-warning" onclick="app.addCustomHillInstance(${hill.id}, 'PK', 'individual')" style="color:#111827;">+PK</button><button class="btn-small btn-fc" onclick="app.addCustomHillInstance(${hill.id}, 'FC', 'individual')">+FC</button><button class="btn-small btn-purple" onclick="app.addCustomHillInstance(${hill.id}, 'PŚ', 'team')">+Team</button></div>`;
            poolList.appendChild(item);
        });
    }

    addCustomHillInstance(id, forcedCycle, forcedType) {
        const found = this.availableHillsPool.find(h => h.id === id);
        if (found) {
            let newHill = JSON.parse(JSON.stringify(found));
            newHill.cycle = forcedCycle; newHill.type = forcedType;
            this.customSelectedHills.push(newHill);
            this.renderCustomBuilderList();
            this.updateCustomBuilderValidation();
        }
    }
    removeCustomHillInstance(id) {
        const idx = this.customSelectedHills.findIndex(h => h.id === id);
        if (idx > -1) this.customSelectedHills.splice(idx, 1);
        this.renderCustomBuilderList();
        this.updateCustomBuilderValidation();
    }
    updateCustomBuilderValidation() {
        const counter = this.getElement("builder-counter");
        const startBtn = this.getElement("btn-start-game");
        if (counter) counter.innerText = `Wybrano: ${this.customSelectedHills.length} (min. 3)`;
        if (startBtn) {
            if (this.selectedMode === 'real') startBtn.disabled = false;
            else startBtn.disabled = this.customSelectedHills.length < 3;
        }
    }

    initializeGameMode() {
        if (!this.selectedMode) { this.showToast("Wybierz typ kalendarza!", "error"); return; }
        this.resetToDefaults();
        if (this.selectedMode === 'real') this.calendar = this.createRealCalendar();
        else {
            this.calendar = this.customSelectedHills.map((hill, idx) => ({
                id: idx, city: hill.city, flag: hill.flag, country: hill.country || "", cycle: hill.cycle || "PŚ",
                type: hill.type, hill: hill.hill, hs: hill.hs || 140,
                defaultGate: hill.defaultGate || 12, status: "pending", results: []
            }));
        }
        this.calendarMode = this.selectedMode;
        this.activeCompetitionIndex = 0;
        this.teamStandings = {};
        this.pkTeamStandings = {};
        this.fcTeamStandings = {};
        this.nationalChampionshipsPlayed = {};
        this.activeStandingsFilter = null;
        this.lastSeasonCalendar = null;
        this.saveGame();
        this.showMainAppView();
        this.renderAll();
        this.switchTab('home', document.querySelectorAll(".nav-item")[0]);
        this.showToast(`🚀 Nowa gra w slocie #${this.activeSlot}! Sezon ${this.seasonLabel}`, "success");
    }

    isSeasonFinished() {
        return this.calendar.length > 0 && this.calendar.every(e => e.status === "finished" || e.status === "cancelled");
    }

    findNextPendingEvent() {
        for (let i = 0; i < this.calendar.length; i++) {
            if (this.calendar[i].status === "pending") { this.activeCompetitionIndex = i; return; }
        }
        this.activeCompetitionIndex = this.calendar.length;
    }

    generateNameForCountry(countryName) {
        const namePools = {
            "Austria": {
                first: ["Lukas","Jonas","Max","Felix","Niklas","Simon","David","Tobias","Paul","Jakob","Florian","Matthias","Stefan","Clemens","Philipp","Sebastian","Michael","Andreas","Thomas","Manuel","Alexander","Martin","Christian","Patrick","Daniel","Fabian","Dominik","Marcel","Raphael","Bernhard","Gerhard","Wolfgang","Gerald","Harald","Reinhard","Ernst","Karl","Franz","Josef","Anton","Leopold","Rudolf","Heinrich","Otto"],
                last: ["Müller","Schmidt","Huber","Wagner","Steiner","Bauer","Fischer","Gruber","Hofer","Mayr","Winkler","Berger","Eder","Schwarz","Leitner","Wallner","Aigner","Pichler","Reiter","Brunner","Lang","Baumgartner","Moser","Weber","Koch","Richter","Klein","Wolf","Schröder","Neumann","Zimmermann","Braun","Krüger","Hartmann","Lange","Werner","Krause","Meier","Lehmann","Schmid","Schulze","Köhler","Herrmann","Walter","König","Mayer","Kaiser","Fuchs","Peters","Scholz","Möller","Weiß","Jung","Hahn","Vogel","Friedrich","Keller","Günther","Frank","Roth","Beck","Lorenz","Baumann","Franke","Albrecht","Schuster","Ludwig","Böhm","Winter","Kraus","Schumacher","Krämer","Vogt","Stein","Jäger","Sommer","Groß","Seidel","Heinrich","Brandt","Haas","Schreiber","Graf","Schulte","Dietrich","Ziegler","Kuhn","Pohl","Engel","Horn","Busch","Bergmann","Voigt","Sauer","Arnold","Wolff","Pfeiffer","Wendt"],
            },
            "Niemcy": {
                first: ["Lukas","Jonas","Max","Felix","Niklas","Tim","Paul","Leon","Finn","Ben","Julian","Moritz","Erik","Luca","Adrian","Sebastian","Michael","Andreas","Thomas","Manuel","Alexander","Martin","Christian","Patrick","Daniel","Fabian","Dominik","Marcel","Raphael","Bernhard","Gerhard","Wolfgang","Gerald","Harald","Reinhard","Ernst","Karl","Franz","Josef","Anton","Heinrich","Otto","Friedrich","Wilhelm","Hans","Peter","Klaus","Dieter","Uwe","Jürgen","Helmut"],
                last: ["Müller","Schmidt","Schneider","Fischer","Weber","Meyer","Wagner","Becker","Schulz","Hoffmann","Schäfer","Koch","Bauer","Richter","Klein","Wolf","Schröder","Neumann","Schwarz","Zimmermann","Braun","Krüger","Hofmann","Hartmann","Lange","Schmitt","Werner","Schmitz","Krause","Meier","Lehmann","Schmid","Schulze","Köhler","Herrmann","Walter","König","Mayer","Huber","Kaiser","Fuchs","Peters","Lang","Scholz","Möller","Weiß","Jung","Hahn","Schubert","Vogel","Friedrich","Keller","Günther","Frank","Berger","Winkler","Roth","Beck","Lorenz","Baumann","Franke","Albrecht","Schuster","Simon","Ludwig","Böhm","Winter","Kraus","Martin","Schumacher","Krämer","Vogt","Stein","Jäger","Otto","Sommer","Groß","Seidel","Heinrich","Brandt","Haas","Schreiber","Graf","Schulte","Dietrich","Ziegler","Kuhn","Pohl","Engel","Horn","Busch","Bergmann","Voigt","Sauer","Arnold","Wolff","Pfeiffer","Wendt"],
            },
            "Norwegia": {
                first: ["Jonas","Marius","Halvor","Kristoffer","Fredrik","Anders","Sindre","Robin","Adrian","Bendik","Johannes","Oddvar","Isak","Benjamin","Paal","Espen","Håkon","Eirik","Magnus","Sverre","Ola","Lars","Even","Simen","Trygve","Kjetil","Øystein","Trond","Geir","Arne","Knut","Bjørn","Tor","Håvard","Jørgen","Steinar","Rune","Egil","Terje","Svein","Olav","Harald","Sigurd","Erik","Nils","Per","Jan","Odd","Ragnar","Leif","Kåre","Bård","Torbjørn","Vegard","Gaute","Eivind","Jostein","Torgeir","Hallvard","Audun"],
                last: ["Hansen","Johansen","Olsen","Larsen","Andersen","Pedersen","Nilsen","Kristiansen","Jensen","Karlsen","Berg","Haugen","Hagen","Johannessen","Andreassen","Jacobsen","Dahl","Jørgensen","Halvorsen","Lund","Moen","Nygård","Bakken","Solberg","Iversen","Strand","Eriksen","Holm","Kristoffersen","Mathisen","Sørensen","Rasmussen","Amundsen","Danielsen","Berge","Fredriksen","Aas","Sæther","Bjerke","Gundersen","Christensen","Engebretsen","Simonsen","Svendsen","Thoresen","Tveit","Vik","Ødegård","Aasen","Bøe","Dalen","Eide","Fjeld","Gjerde","Hauge","Hovland","Kvam","Lie","Myhre","Nordby","Rød","Sande","Skogen","Torp","Ulvestad","Wold","Aune","Bråten","Ellingsen","Fossum","Gulbrandsen","Helland","Isaksen","Kolstad","Løken","Mikkelsen","Nordhagen","Opdal","Røstad","Stokke","Tangen","Vold"],
            },
            "Słowenia": {
                first: ["Luka","Anže","Timi","Žiga","Rok","Enej","Maksim","Jaka","Nik","Jernej","Lovro","Žak","Matej","Jan","Nejc","Mark","David","Grega","Tomaž","Aleš","Borut","Mitja","Matjaž","Boštjan","Robert","Peter","Andrej","Igor","Sašo","Dejan","Damjan","Uroš","Jure","Gašper","Miha","Klemen","Primož","Tadej"],
                last: ["Novak","Horvat","Kovačič","Krajnc","Zupančič","Potočnik","Mlakar","Vidmar","Kos","Golob","Kolar","Kralj","Turk","Zajc","Oblak","Rozman","Hribar","Kovač","Kmetec","Kastelic","Bevc","Božič","Mohorič","Šimenc","Puconja","Pavlin","Jereb","Kavčič","Šeruga","Vovk","Kramar","Zorman","Sedej","Kozjek","Bajc","Cesar","Debeljak","Erjavec","Ferk","Gaber","Hafner","Ivančič","Jazbec","Klančnik","Logar","Mravlje","Nemec","Oražem","Pirc","Ravnikar","Sitar","Šinkovec","Tratnik","Uršič","Vodopivec","Zajec","Žnidar","Benedik","Cerar","Dolinar","Furlan","Grm","Hvala","Iršič","Jarc","Kobal","Lah","Miklavčič","Povh","Rus","Smodiš","Tomažič","Zalar","Žagar"],
            },
            "Japonia": {
                first: ["Yuki","Ren","Naoki","Tomofumi","Sakutaro","Yuto","Shinnosuke","Riki","Daimatsu","Keiichi","Go","Junshiro","Ryota","Haruto","Sota","Kaito","Riku","Takumi","Hiroto","Yamato","Sora","Daiki","Kenta","Sho","Yuma","Kazuki","Tatsuya","Masaki","Hiroki","Kazuma","Ryusei","Taiga","Itsuki","Minato","Aoto","Hinata"],
                last: ["Kobayashi","Sato","Suzuki","Takahashi","Tanaka","Watanabe","Ito","Yamamoto","Nakamura","Saito","Kato","Yoshida","Yamada","Sasaki","Yamaguchi","Matsumoto","Inoue","Kimura","Hayashi","Shimizu","Yamazaki","Mori","Abe","Ikeda","Hashimoto","Ishikawa","Ogawa","Goto","Okada","Hasegawa","Murakami","Kondo","Ishii","Sakamoto","Endo","Aoki","Fujita","Ohno","Fukuda","Nishimura","Miura","Fujiwara","Okamoto","Matsuda","Nakagawa","Nakano","Harada","Ono","Taniguchi","Maeda","Ueda","Fujii","Nishikawa","Hirano","Kubo","Kuroda","Sano","Shibata","Tanabe","Uchida","Yamashita","Yokoyama","Sugiyama","Miyazaki","Miyamoto","Nakajima","Inagaki","Iwata","Kikuchi","Matsui","Mizuno","Morita","Nagai","Noguchi","Ohta","Sakai","Shibuya","Sugimoto","Takagi","Takeuchi","Tamura","Terada","Tsuji","Uehara","Wada","Wakabayashi","Yagi","Yoshikawa","Yoshimura"],
            },
            "Polska": {
                first: ["Kacper","Piotr","Dawid","Jakub","Adam","Szymon","Bartosz","Mateusz","Maciej","Paweł","Aleksander","Klemens","Jan","Tomasz","Konrad","Michał","Marcin","Łukasz","Marek","Wojciech","Grzegorz","Krzysztof","Andrzej","Stanisław","Józef","Zbigniew","Ryszard","Tadeusz","Henryk","Kazimierz","Marian","Jerzy","Wiesław","Rafał","Dariusz","Mariusz","Jacek","Robert","Sławomir","Artur","Sebastian","Przemysław","Arkadiusz","Waldemar","Zdzisław","Bogdan","Czesław","Radosław","Norbert","Damian","Patryk","Kamil","Filip","Wiktor","Antoni","Franciszek","Leon","Ignacy","Aleks","Nikodem","Miłosz","Oskar","Fabian","Alan","Igor","Borys","Bruno","Julian","Marcel","Tymon","Natan"],
                last: ["Kowalski","Nowak","Wiśniewski","Wójcik","Kamiński","Lewandowski","Zieliński","Szymański","Woźniak","Dąbrowski","Kozłowski","Jankowski","Mazur","Kwiatkowski","Krawczyk","Piotrowski","Grabowski","Nowakowski","Pawłowski","Michalski","Nowicki","Adamczyk","Dudek","Zając","Wieczorek","Jabłoński","Król","Majewski","Olszewski","Jaworski","Wróbel","Malinowski","Pawlak","Witkowski","Walczak","Stępień","Górski","Rutkowski","Michalak","Sikora","Ostrowski","Baran","Duda","Szewczyk","Tomaszewski","Pietrzak","Marciniak","Wróblewski","Zalewski","Jakubowski","Jasiński","Zawadzki","Bąk","Chmielewski","Włodarczyk","Borkowski","Czarnecki","Sawicki","Sokołowski","Urbański","Kubiak","Maciejewski","Szczepański","Kucharski","Wilk","Kalinowski","Lis","Mazurek","Wysocki","Adamski","Kaźmierczak","Wasilewski","Sobczak","Czerwiński","Andrzejewski","Cieślak","Głowacki","Zakrzewski","Kołodziej","Sikorski","Krupa","Ziółkowski","Baranowski","Laskowski","Brzeziński","Makowski","Zaborowski","Sadowski","Domański","Karpiński","Wnuk","Bednarek","Cieślik","Mróz","Wójtowicz","Kowalczyk","Piątek","Kaczmarek","Sobolewski","Kaczmarczyk","Górecki","Kubicki","Bielecki"],
            },
            "Szwajcaria": {
                first: ["Lukas","Jonas","Simon","Felix","Remo","Juri","Yannick","Sandro","Killian","Gregor","Pascal","Marco","Fabian","Reto","Adrian","Sebastian","Michael","Andreas","Thomas","Manuel","Alexander","Martin","Christian","Patrick","Daniel","Dominik","Marcel","Raphael","Bernhard","Gerhard","Wolfgang","Gerald","Harald","Reinhard","Ernst","Karl","Franz","Josef","Anton","Heinrich","Otto","Urs","Beat","Rolf","Peter","Hans","Werner","Kurt","Bruno","Ruedi","Toni"],
                last: ["Müller","Meier","Schmid","Keller","Weber","Huber","Schneider","Steiner","Fischer","Brunner","Gerber","Baumann","Frei","Zimmermann","Graf","Berger","Bühler","Hofer","Kaufmann","Lehmann","Lüthi","Marti","Moser","Roth","Suter","Widmer","Aebi","Bachmann","Bieri","Bolliger","Bürgi","Egger","Furrer","Gasser","Gfeller","Gisler","Grossenbacher","Gut","Häberli","Haller","Hess","Hofmann","Hug","Iten","Jäggi","Kälin","Kobel","Kohler","Kunz","Landolt","Lang","Lanz","Lüscher","Maurer","Meyer","Moor","Näf","Nussbaum","Oberli","Odermatt","Peter","Pfister","Riedo","Rufener","Rüegg","Schär","Scherrer","Schlatter","Schmutz","Schnyder","Schürch","Schwab","Siegfried","Sigrist","Sonderegger","Staub","Stauffer","Stettler","Stocker","Streit","Studer","Stucki","Thoma","Tobler","Tschumi","Vogel","Vogt","Wälchli","Wanner","Weber","Wegmüller","Weibel","Wenger","Wettstein","Widmer","Wirth","Wyss","Zaugg","Zehnder","Zemp","Zollinger","Zünd","Zwicker"],
            },
            "Finlandia": {
                first: ["Antti","Niko","Eetu","Jarkko","Vilho","Paavo","Tuomas","Tomi","Henri","Ilkka","Timi","Aleksi","Joonas","Mikko","Juho","Matti","Juhani","Olavi","Antero","Tapio","Kalevi","Veikko","Ensio","Eino","Toivo","Onni","Väinö","Arvo","Sulo","Yrjö","Lauri","Kalle","Oskari","Eemeli","Joel","Niilo","Leevi","Otto","Elias"],
                last: ["Korhonen","Virtanen","Mäkinen","Nieminen","Mäkelä","Hämäläinen","Laine","Heikkinen","Koskinen","Järvinen","Lehtonen","Salminen","Kettunen","Aalto","Rantanen","Turunen","Nurmi","Mattila","Salo","Saarinen","Lahtinen","Lehtinen","Kinnunen","Miettinen","Hiltunen","Väänänen","Pitkänen","Manninen","Räsänen","Toivonen","Karjalainen","Koponen","Ojala","Hakala","Kivelä","Ahonen","Kallio","Rissanen","Leinonen","Mustonen","Pesonen","Vainio","Hänninen","Jokinen","Mikkonen","Nurminen","Partanen","Rantala","Rautio","Savolainen","Seppänen","Sillanpää","Tuominen","Vartiainen"],
            },
            "Francja": {
                first: ["Valentin","Jules","Enzo","Louis","Anoki","Ari","Alexandre","Maxime","Théo","Hugo","Léo","Nathan","Mathis","Lucas","Gabriel","Antoine","Baptiste","Clément","Damien","Étienne","Florian","Guillaume","Henri","Isaac","Jacques","Kylian","Lorenzo","Mathieu","Nicolas","Olivier","Pierre","Quentin","Romain","Sébastien","Thomas","Ulysse","Victor","William","Xavier","Yann","Zacharie","Adrien","Benoît","Charles","David","Emmanuel","François","Gaspard","Hippolyte","Ivan","Jean","Kévin","Laurent","Marcel","Noé","Oscar","Paul","Raphaël","Samuel","Tristan","Vincent"],
                last: ["Martin","Bernard","Dubois","Thomas","Robert","Richard","Petit","Durand","Leroy","Moreau","Simon","Laurent","Lefebvre","Michel","Garcia","David","Bertrand","Roux","Vincent","Fournier","Morel","Girard","André","Lefèvre","Mercier","Dupont","Lambert","Bonnet","François","Martinez","Legrand","Garnier","Faure","Rousseau","Blanc","Guerin","Muller","Henry","Roussel","Nicolas","Perrin","Morin","Mathieu","Clément","Gauthier","Dumont","Lopez","Fontaine","Chevalier","Robin","Masson","Sanchez","Gérard","Nguyen","Boyer","Denis","Lemaire","Duval","Joly","Gautier","Roger","Roche","Roy","Noel","Meyer","Meunier","Brun","Blanchard","Giraud","Riviere","Brunet","Gaillard","Barbier","Arnaud","Renard","Schmitt","Colin","Moulin","Renaud","Baron","Lacroix","Carpentier","Menard","Fleury","Rey","Pons","Aubert","Charpentier","Philippe","Leclerc"],
            },
            "USA": {
                first: ["Kevin","Jason","Tate","Andrew","Erik","Bryce","Decker","Casey","Logan","Tyler","Hunter","Cole","Ethan","Mason","Noah","Liam","Jacob","William","James","Benjamin","Lucas","Henry","Alexander","Michael","Daniel","Matthew","Joseph","David","Jackson","Samuel","Owen","Wyatt","Carter","Jayden","Gabriel","Ryan","Isaac","Nathan","Caleb","Christian","Elijah","Josiah","Levi","Isaiah","Jeremiah","Austin","Colton","Connor","Dominic","Gavin","Grayson","Ian","Jaxon","Jonah","Jordan","Julian","Justin","Kayden","Landon","Leo","Lincoln","Luke","Miles","Nathaniel","Nicholas","Oliver","Parker","Robert","Roman","Ryder","Sawyer","Sebastian","Silas","Theodore","Thomas","Tristan","Tucker","Waylon","Wesley","Weston","Zachary","Aiden","Asher","Brody","Cameron","Chase","Colin","Damian","Declan","Emmett","Everett","Finn","George","Harrison","Hudson","Jace"],
                last: ["Smith","Johnson","Williams","Brown","Jones","Miller","Davis","Wilson","Anderson","Taylor","Thomas","Moore","Jackson","Martin","Lee","Perez","Thompson","White","Harris","Sanchez","Clark","Ramirez","Lewis","Robinson","Walker","Young","Allen","King","Wright","Scott","Torres","Nguyen","Hill","Flores","Green","Adams","Nelson","Baker","Hall","Rivera","Campbell","Mitchell","Carter","Roberts","Gomez","Phillips","Evans","Turner","Diaz","Parker","Cruz","Edwards","Collins","Reyes","Stewart","Morris","Morales","Murphy","Cook","Rogers","Gutierrez","Ortiz","Morgan","Cooper","Peterson","Bailey","Reed","Kelly","Howard","Ramos","Kim","Cox","Ward","Richardson","Watson","Brooks","Chavez","Wood","Bennett","Gray","Mendoza","Ruiz","Hughes","Price","Alvarez","Castillo","Sanders","Patel","Myers","Long","Ross","Foster","Jimenez","Powell","Jenkins","Perry","Russell","Sullivan","Bell","Coleman","Butler"],
            },
            "Włochy": {
                first: ["Giovanni","Alex","Francesco","Marco","Luca","Andrea","Matteo","Alessandro","Davide","Simone","Federico","Nicola","Riccardo","Tommaso","Lorenzo","Giuseppe","Antonio","Salvatore","Vincenzo","Gaetano","Pietro","Paolo","Stefano","Roberto","Massimo","Fabio","Claudio","Sergio","Maurizio","Cristian","Emanuele","Daniele","Michele","Giacomo","Edoardo","Leonardo","Gabriele","Filippo","Samuele","Diego","Mattia","Nicolò","Jacopo","Manuel","Cristiano","Enrico","Alberto","Gianluca","Fabrizio","Raffaele","Domenico","Pasquale","Carmine","Luigi","Rocco","Mario","Carlo","Franco","Angelo","Bruno","Mauro","Renato","Sandro","Dino","Aldo","Nino","Ugo","Renzo","Gino","Tullio","Ezio","Vito","Cosimo","Rosario","Calogero","Damiano","Mirko","Ivan","Alan","Denis","Patrick","Christian","Kevin","Jonathan","Steve","Brian"],
                last: ["Rossi","Russo","Ferrari","Esposito","Bianchi","Romano","Colombo","Ricci","Marino","Greco","Bruno","Gallo","Conti","De Luca","Mancini","Costa","Giordano","Rizzo","Lombardi","Moretti","Barbieri","Fontana","Santoro","Mariani","Rinaldi","Caruso","Ferrara","Galli","Martini","Leone","Longo","Gentile","Martinelli","Vitale","Lombardo","Serra","Coppola","De Santis","D'Angelo","Marchetti","Parisi","Villa","Conte","Ferraro","Ferri","Fabbri","Bianco","Marini","Grasso","Valentini","Messina","Sala","De Angelis","Gatti","Pellegrini","Palumbo","Sanna","Farina","Rizzi","Monti","Cattaneo","Morelli","Amato","Silvestri","Mazza","Testa","Grassi","Pellegrino","Carbone","Giuliani","Benedetti","Barone","Rossetti","Caputo","Montanari","Guerra","Palmieri","Bernardi","Martino","Fiore","De Rosa","Ferretti","Bellini","Basile","Riva","Donati","Piras","Vitali","Battaglia","Sartori","Neri","Costantini","Fumagalli","Ruggiero","Rosi","Gentili","Pagnotta","Bianchini"],
            },
            "Czechy": {
                first: ["Roman","David","Daniel","Filip","Benedikt","Jan","Tomáš","Petr","Martin","Jakub","Ondřej","Lukáš","Vojtěch","Matěj","Adam","Šimon","Jonáš","Marek","Michal","Pavel","Josef","Karel","Václav","Miroslav","Zdeněk","František","Jaroslav","Ladislav","Rudolf","Stanislav","Miloš","Bohumil","Vlastimil","Květoslav","Jiří","Antonín","Alois","Eduard","Ivan","Kamil","Lubomír","Luboš","Milan","Oldřich","Otakar","Přemysl","Radim","Radek","Richard","Robert","Rostislav","Svatopluk","Štěpán","Teodor","Vít","Vladimír","Vladislav","Zbyněk","Aleš","Bedřich","Blahoslav","Bohuslav","Boris","Ctirad","Čeněk","Dalibor","Drahomír","Emil","Hynek","Igor","Ivo","Jáchym","Jindřich","Kryštof","Leoš","Lubor","Matyáš","Norbert","Oskar","Patrik"],
                last: ["Novák","Svoboda","Novotný","Dvořák","Černý","Procházka","Kučera","Veselý","Horák","Němec","Marek","Pokorný","Pospíšil","Hájek","Jelínek","Král","Růžička","Beneš","Fiala","Sedláček","Doležal","Zeman","Kolář","Navrátil","Čermák","Vaněk","Urban","Blažek","Kříž","Kovář","Králíček","Hruška","Šimek","Konečný","Musil","Sýkora","Vlček","Polák","Kratochvíl","Bartoš","Holub","Dostál","Kopecký","Štěpánek","Souček","Vávra","Malý","Šťastný","Kubíček","Havlíček","Kubík","Říha","Šmíd","Tichý","Vodička","Zach","Žák","Bureš","Cihlář","Doubrava","Exner","Fojtík","Gregor","Havel","Chalupa","Janda","Klíma","Linhart","Matoušek","Nedvěd","Ondráček","Pavlík","Rada","Slavík","Toman","Uhlíř","Vondra","Wagner","Zelený","Brabec","Čech","Daněk","Fischer","Hrabě","Jaroš","Kadlec","Louda","Mlčoch","Nosek","Orság","Pátek","Ryba","Sedlák","Trnka","Válek","Zapletal"],
            },
            "Estonia": {
                first: ["Artti","Kaimar","Mart","Jaan","Kristjan","Andres","Markus","Rasmus","Karl","Oliver","Henri","Sander","Robert","Erik","Kevin","Tarmo","Urmas","Priit","Indrek","Margus","Toomas","Aivar","Rein","Peeter","Ants","Jüri","Mati","Enn","Heino","Vello","Ülo","Tiit","Aare","Meelis","Raivo","Tõnu","Villu","Kalju","Endel","Arvo","Henn","Ivar","Kalev","Lembit","Olev","Sulev","Valdur","Ago","Ain","Alar","Andrus","Argo","Erki","Gert","Hannes","Ivo","Jaanus","Kaarel","Kalle","Kristo","Lauri","Madis","Marko","Martin","Mihkel","Mikk","Olavi","Rauno","Riho","Siim","Taavi","Tanel","Vahur","Veiko"],
                last: ["Tamm","Saar","Sepp","Mägi","Kask","Kukk","Rebane","Ilves","Pärn","Koppel","Kivi","Lepik","Oja","Sild","Lepp","Männik","Kuusk","Kaasik","Puu","Küngas","Jõgi","Järv","Mets","Nurm","Põld","Rand","Roos","Rätsep","Sarap","Siim","Soosaar","Talts","Toom","Tõnisson","Uibo","Vaher","Vaino","Valge","Vares","Veski","Viik","Vill","Viru","Õun","Ääremaa","Allik","Arula","Eller","Haas","Hansen","Held","Herman","Hunt","Jakobson","Jürgenson","Kalda","Kallas","Kangur","Kapp","Karu","Kase","Kelder","Kiisk","Kikas","Kirs","Klaas","Kokk","Kolk","Kont","Kruus","Kull","Kuningas","Laan","Laanemets","Laur","Liiv","Lind","Lokk","Lõhmus","Maasik","Maidla","Mandel","Metsis","Mihkelson","Möldre","Muru","Must","Nõmm","Nurk","Ojala","Oks","Ots","Paal","Paju","Palm","Parts","Peterson","Pihlak","Piir","Post","Põder"],
            },
            "Kazachstan": {
                first: ["Danil","Ilya","Sergey","Nurshat","Alikhan","Dias","Timur","Ayan","Rustem","Yerlan","Askar","Nurlan","Bolat","Daniyar","Arman","Bekzat","Yerbol","Samat","Kairat","Marlen","Rinat","Marat","Ruslan","Murat","Azamat","Talant","Adil","Nurbek","Almas","Yerzhan","Kanat","Serik","Talgat","Aibek","Zhandos","Meiram","Daulet","Sanzhar","Arsen","Islam","Damir","Eldar","Ilyas","Madi","Sultan","Temirlan","Ulan","Zhanibek","Aidos","Bauyrzhan","Duman","Erlan","Galym","Kuanysh","Miras","Nurzhan","Olzhas","Rauan","Sabyr","Yerkin","Zhasulan","Aibar","Bekzod","Doszhan","Yerbolat","Zhandarbek","Asylbek","Bakyt","Ermek","Saken","Tolegen","Amanzhol","Nursultan","Rakhim","Temir","Zhanserik"],
                last: ["Vassilyev","Mizernykh","Tkachenko","Tursunzhanov","Suleimenov","Nurgaliyev","Abdrakhmanov","Omarov","Ibragimov","Aliyev","Kadyrov","Bekov","Zhussupov","Smagulov","Tolegenov","Akhmetov","Baizhanov","Dzhakupov","Erzhanov","Faizullin","Gabbasov","Ibrayev","Ismailov","Kenzhebayev","Khamitov","Kim","Kudaibergenov","Mukhtarov","Nazarbayev","Ospanov","Rakhimov","Sagyndykov","Serikov","Sultanov","Tazhibayev","Uspanov","Yermekov","Zhumabayev","Amanzholov","Bekmuratov","Doszhanov","Zhaksylykov","Aitbayev","Beketov","Dzhaksybekov","Ergaliev","Frolov","Grebennikov","Ivanov","Kalinin","Kuznetsov","Lukyanov","Makarov","Novikov","Orlov","Petrov","Romanov","Sidorov","Sokolov","Stepanov","Titov","Volkov","Yakovlev","Zaytsev","Bekzhanov","Daniyarov","Esimov","Kairatov","Madiyarov","Nurlanov","Orazov","Rysbekov","Saparov","Uskenbayev","Zholdasov"],
            },
            "Kanada": {
                first: ["Mackenzie","Tarik","Mitchell","Liam","Noah","Ethan","Lucas","Mason","Logan","Jacob","William","James","Benjamin","Henry","Alexander","Michael","Daniel","Matthew","Joseph","David","Jackson","Samuel","Owen","Wyatt","Carter","Jayden","Gabriel","Ryan","Isaac","Nathan","Caleb","Christian","Elijah","Josiah","Levi","Isaiah","Jeremiah","Austin","Colton","Connor","Dominic","Gavin","Grayson","Ian","Jaxon","Jonah","Jordan","Julian","Justin","Kayden","Landon","Leo","Lincoln","Luke","Miles","Nathaniel","Nicholas","Oliver","Parker","Robert","Roman","Ryder","Sawyer","Sebastian","Silas","Theodore","Thomas","Tristan","Tucker","Waylon","Wesley","Weston","Zachary","Aiden","Asher","Brody","Cameron","Chase","Colin","Damian","Declan","Emmett","Everett","Finn","George","Harrison","Hudson","Jace"],
                last: ["Smith","Brown","Tremblay","Martin","Roy","Gagnon","Lee","Wilson","Johnson","Williams","Taylor","Anderson","Thomas","Jackson","White","Miller","Davis","Jones","Thompson","Moore","Clark","Lewis","Walker","Hall","Young","King","Wright","Scott","Green","Baker","Adams","Nelson","Hill","Campbell","Mitchell","Roberts","Carter","Phillips","Evans","Turner","Parker","Collins","Edwards","Stewart","Morris","Murphy","Cook","Rogers","Morgan","Cooper","Peterson","Bailey","Reed","Kelly","Howard","Ramos","Kim","Cox","Ward","Richardson","Watson","Brooks","Chavez","Wood","James","Bennett","Gray","Mendoza","Ruiz","Hughes","Price","Alvarez","Castillo","Sanders","Patel","Myers","Long","Ross","Foster","Jimenez","Powell","Jenkins","Perry","Russell","Sullivan","Bell","Coleman","Butler","Bouchard","Cote","Fortin","Gagné","Gauthier","Girard","Lavoie","Leblanc","Lévesque","Morin","Ouellet","Pelletier","Poirier","Simard"],
            },
            "Łotwa": {
                first: ["Kristaps","Andris","Jānis","Rihards","Mārtiņš","Edgars","Kārlis","Roberts","Artūrs","Toms","Emīls","Ralfs","Gustavs","Reinis","Oskars","Uldis","Aivars","Ilmārs","Valdis","Juris","Andrejs","Pēteris","Vladimirs","Anatolijs","Sergejs","Igors","Oļegs","Dmitrijs","Nikolajs","Aleksandrs","Viktors","Jevgeņijs","Mihails","Vitālijs","Edvīns","Aldis","Arnis","Gints","Māris","Uģis","Aigars","Dainis","Ivars","Jāzeps","Krišjānis","Laimonis","Modris","Normunds","Raimonds","Sandris","Viesturs","Zigurds","Armands","Ervīns","Gundars","Inesis","Jānis","Kārlis","Laimonis","Mārtiņš"],
                last: ["Bērziņš","Kalniņš","Ozols","Jansons","Liepiņš","Balodis","Eglītis","Pētersons","Zariņš","Kļaviņš","Krastiņš","Lapsa","Vītols","Sproģis","Rudzītis","Bērzkalns","Cīrulis","Dzenis","Ezergailis","Gailis","Grīnbergs","Ikaunieks","Jaunzems","Kalējs","Kauliņš","Kokars","Krieviņš","Krūmiņš","Ķesteris","Lagzdiņš","Lielais","Līcis","Mucenieks","Niedra","Osis","Paegle","Priede","Puķītis","Riekstiņš","Roze","Salmiņš","Saulītis","Skujiņš","Strazdiņš","Šmits","Tauriņš","Upītis","Vagalis","Vanags","Veinbergs","Vilks","Zeltiņš","Ziedonis","Zvaigzne","Āboltiņš","Briedis","Celmins","Dūmiņš","Freimanis","Grīslis"],
            },
            "Litwa": {
                first: ["Tomas","Mantas","Darius","Lukas","Matas","Rokas","Ignas","Paulius","Vytautas","Gediminas","Andrius","Marius","Dainius","Saulius","Arūnas","Jonas","Petras","Antanas","Juozas","Stasys","Kazys","Pranas","Vladas","Algirdas","Algimantas","Bronius","Romualdas","Rimantas","Gintaras","Kęstutis","Mindaugas","Rolandas","Valdas","Arvydas","Egidijus","Evaldas","Giedrius","Linas","Rytis","Sigitas","Tadas","Vaidas","Vilius","Žydrūnas","Aurimas","Deividas","Edgaras","Karolis","Laurynas","Martynas","Naglis","Orestas","Povilas","Raimundas","Šarūnas","Tauras","Ugnius","Vakaris","Žygimantas","Aistis","Benas","Dovydas","Emilis","Faustas","Gvidas","Henrikas","Irmantas","Jokūbas","Kastytis","Liudvikas","Mykolas","Nojus","Oskaras"],
                last: ["Kazlauskas","Jankauskas","Petrauskas","Stankevičius","Vasiliauskas","Žukauskas","Butkus","Paulauskas","Urbonas","Kavaliauskas","Balčiūnas","Ramanauskas","Grigas","Sakalauskas","Vaitkus","Adomaitis","Aleksandravičius","Bagdonas","Bernotas","Brazauskas","Daukantas","Gedminas","Grigaitis","Ivanauskas","Jakštas","Jasinskas","Jonaitis","Kalvaitis","Kaminskas","Kazakevičius","Kubilius","Landsbergis","Lukšys","Maciulevičius","Malinauskas","Matulis","Mickevičius","Mikulskis","Navickas","Norkus","Paleckis","Pavlovič","Petkevičius","Pocius","Radzevičius","Rimkus","Sadauskas","Simanavičius","Smetona","Stankus","Strazdas","Šimkus","Šimėnas","Šleževičius","Tamošaitis","Tarvydas","Urbanavičius","Vaišvila","Valiukas","Venckus","Vilimas","Zabiela","Zinkevičius","Žilinskas","Žemaitis","Adomavičius","Bagdonavičius","Čeponis","Daukša","Gaidamavičius","Gustaitis","Jankūnas","Kairys","Klimas","Laurinavičius","Masiulis","Nenėnas","Petrulis"],
            },
            "Węgry": {
                first: ["Bence","Márk","Dávid","Balázs","Gergő","Ádám","Levente","Zsombor","Péter","Máté","Dániel","Tamás","István","Zoltán","László","József","János","Sándor","Gábor","Ferenc","Attila","Csaba","Tibor","Imre","György","Károly","Miklós","Béla","Gyula","Lajos","Antal","Mihály","András","Barnabás","Bendegúz","Botond","Dénes","Domonkos","Előd","Endre","Gergely","Győző","Hunor","Kálmán","Krisztián","Lóránt","Márton","Mátyás","Nándor","Olivér","Ottó","Pál","Richárd","Róbert","Roland","Sámuel","Szabolcs","Tivadar","Vencel","Viktor","Vilmos","Zalán","Zsolt"],
                last: ["Nagy","Kovács","Tóth","Szabó","Horváth","Varga","Kiss","Molnár","Németh","Farkas","Balogh","Papp","Takács","Juhász","Lakatos","Mészáros","Oláh","Simon","Rácz","Fekete","Szilágyi","Török","Fehér","Balázs","Gál","Kis","Szűcs","Kocsis","Orsós","Pintér","Fodor","Szalai","Sipos","Magyar","Lukács","Gulyás","Biró","Király","Katona","Jakab","Bogdán","Vincze","Deák","Somogyi","Borús","Fülöp","Vass","Barna","Major","Balla","Végh","Fábián","Boros","Bodnár","Halász","Pap","Székely","Antal","Budai","Hegedűs","Kelemen","Nemes","Orosz","Pásztor","Sárközi","Sebestyén","Sós","Szekeres","Váradi","Veres","Vida","Zsigmond"],
            },
            "Chorwacja": {
                first: ["Ivan","Marko","Luka","Josip","Matej","Filip","Petar","Ante","Nikola","Karlo","David","Tomislav","Stjepan","Hrvoje","Dario","Damir","Goran","Zoran","Mario","Miroslav","Dražen","Krešimir","Željko","Boris","Vedran","Domagoj","Dinko","Ivica","Jure","Kristijan","Lovro","Marin","Mate","Mislav","Nikša","Ozren","Pavao","Roko","Siniša","Slaven","Šime","Tin","Vinko","Vjekoslav","Vladimir","Zdravko","Zlatko","Žarko","Borna","Bruno","Duje","Fran","Gabrijel","Ivano","Jakov","Lovre","Mateo","Mihael","Patrik","Stipe","Šimun","Toma","Tonči","Vice","Zvonimir"],
                last: ["Horvat","Kovačević","Marić","Novak","Jurić","Kovačić","Vuković","Babić","Perić","Radić","Šimić","Božić","Blažević","Grgić","Pavlović","Barišić","Knežević","Vukić","Matić","Tomić","Marković","Filipović","Kovač","Bošnjak","Milić","Klarić","Vidović","Lovrić","Kralj","Bilić","Lukić","Mikulić","Perković","Rukavina","Šarić","Vrdoljak","Jukić","Katić","Pejić","Sabljak","Šimunović","Tadić","Vlašić","Zorić","Balen","Cindrić","Dujmović","Erceg","Franić","Galić","Hrgović","Ivanković","Jelić","Katičić","Leko","Ljubičić","Mandić","Nekić","Oreški","Prpić","Rimac","Skoko","Tolić","Ujević","Vukojević","Zovko","Živković","Antić","Buljan","Cvitković","Dragičević","Gudelj","Hrstić","Ivić","Juras","Lasić"],
            },
            "Serbia": {
                first: ["Nikola","Marko","Luka","Stefan","Dušan","Miloš","Nemanja","Aleksandar","Filip","Vuk","Uroš","Đorđe","Lazar","Pavle","Mihajlo","Bogdan","Nenad","Milan","Dragan","Zoran","Goran","Dejan","Ivan","Bojan","Vladimir","Saša","Predrag","Nebojša","Slobodan","Miroslav","Radovan","Tomislav","Vojislav","Zlatko","Branislav","Bratislav","Budimir","Čedomir","Damjan","Darko","Dimitrije","Dobrica","Dragiša","Gvozden","Ilija","Jovan","Kosta","Kristijan","Ljubiša","Miloje","Miodrag","Mladen","Momčilo","Novak","Obrad","Ognjen","Petar","Rade","Radoslav","Rajko","Ranko","Ratomir","Siniša","Slavko","Srećko","Stanoje","Strahinja","Todor","Vasilije","Veljko","Vidoje","Viktor","Vladan","Vlastimir","Vojin","Zdravko","Željko","Živorad"],
                last: ["Jovanović","Petrović","Nikolić","Ilić","Marković","Đorđević","Stojanović","Pavlović","Milić","Ristić","Simić","Popović","Todorović","Lazić","Mitrović","Kostić","Stanković","Radovanović","Đurić","Vasić","Antić","Babić","Bogdanović","Cvetković","Dimitrijević","Đukić","Filipović","Gavrilović","Gligorijević","Ivanović","Janković","Jović","Kovačević","Lukić","Maksimović","Marić","Matić","Milošević","Mladenović","Nedeljković","Nenadić","Novaković","Obradović","Pantić","Pejović","Perić","Petković","Popadić","Radosavljević","Rajić","Ranković","Savanović","Stajić","Stevanović","Stojković","Tadić","Tomić","Trajković","Veljković","Vidojević","Vukić","Vuković","Živković","Đoković","Krstić","Marinković","Milovanović","Nedić","Ognjenović","Radulović","Šarić","Urošević"],
            },
            "Holandia": {
                first: ["Daan","Sem","Lars","Thijs","Bram","Jesse","Sven","Ruben","Tim","Niels","Koen","Thomas","Milan","Joris","Stijn","Jan","Pieter","Willem","Hendrik","Johannes","Cornelis","Gerrit","Jacob","Dirk","Klaas","Arie","Leen","Bas","Rick","Roy","Dennis","Kevin","Patrick","Michael","Robert","Mark","Peter","Paul","Erik","Hans","Frank","Marco","Marcel","Martin","Stefan","Sander","Jeroen","Martijn","Randy","Remco","Wouter","Rens","Luuk","Tijn","Mees","Finn","Levi","Jayden","Ties","Teun","Gijs","Joep","Guus","Pepijn","Hidde","Jelte","Jurre","Kaj","Meine","Rik","Sjoerd","Sytse","Tjeerd","Wessel","Wibe","Yannick"],
                last: ["de Jong","Jansen","de Vries","van den Berg","van Dijk","Bakker","Janssen","Visser","Smit","Meijer","de Boer","Mulder","de Groot","Bos","Vos","Peters","Hendriks","van Leeuwen","Dekker","Brouwer","de Wit","Dijkstra","Smits","de Graaf","van der Meer","van der Linden","Kok","Jacobs","de Haan","Vermeulen","van den Heuvel","van der Veen","van den Broek","de Bruijn","de Bruin","van der Heijden","Schouten","van Beek","Willems","van Vliet","van de Ven","Hoekstra","Maas","Verhoeven","Koster","van Dam","van der Wal","Prins","Blom","Huisman","Peeters","de Jonge","Kuipers","Post","Kramer","Veenstra","van der Laan","Bosch","van der Burg","van der Meulen","van der Steen","Vink","de Kok","van Es","Boersma","van der Velde","Sanders","van der Zwaan","van der Woude","Wolters","Timmermans","Hermans","Willemsen","Driessen","van der Pas","Klaassen","Verbeek","van Dalen","van der Horst"],
            },
            "Belgia": {
                first: ["Lucas","Louis","Arthur","Jules","Victor","Maxime","Thomas","Simon","Nicolas","Antoine","Quentin","Baptiste","Martin","Hugo","Romain","Jan","Pieter","Willem","Hendrik","Johannes","Cornelis","Gerrit","Jacob","Dirk","Klaas","Arie","Leen","Bas","Rick","Roy","Dennis","Kevin","Patrick","Michael","Robert","Mark","Peter","Paul","Erik","Hans","Frank","Marco","Marcel","Stefan","Sander","Jeroen","Martijn","Daan","Sem","Lars","Thijs","Bram","Jesse","Sven","Ruben","Tim","Niels","Koen","Arnaud","Loïc","Gauthier","Corentin","Florian","Jonathan","Anthony","Christophe","Frédéric","Grégory","Jean","Laurent","Olivier","Pascal","Philippe","Pierre","Sébastien","Thierry","Vincent","Xavier","Yves","Bruno","Damien"],
                last: ["Peeters","Janssens","Maes","Jacobs","Mertens","Willems","Claes","Goossens","Wouters","De Smet","Vermeulen","Lambert","Dupont","Leclercq","Simon","Van Damme","De Clercq","De Vos","Van den Broeck","De Backer","Van Hoof","De Wit","De Meyer","De Cock","De Ridder","Van Acker","Van den Berghe","De Pauw","De Vries","Vandenberghe","Van de Velde","Van Hecke","De Waele","De Sutter","Van Dam","De Meester","Van Den Bossche","De Clerck","De Groote","De Leeuw","Van der Linden","De Coninck","De Munck","De Roo","De Schrijver","De Vriendt","De Wolf","Dumoulin","Dubois","Dupuis","Fournier","Gérard","Gilles","Gobert","Grégoire","Guillaume","Henrard","Hermans","Jacques","Janssen","Joseph","Lebrun","Lefebvre","Legrand","Leroy","Lejeune","Noël","Petit","Renard","Robert","Rousseau"],
            },
            "Wielka Brytania": {
                first: ["Oliver","Harry","Jack","George","Charlie","Thomas","Oscar","Leo","Alfie","Freddie","Archie","Henry","Arthur","Theo","Max","James","William","Benjamin","Alexander","Michael","Daniel","Matthew","Joseph","David","Jackson","Samuel","Owen","Wyatt","Carter","Jayden","Gabriel","Ryan","Isaac","Nathan","Caleb","Christian","Elijah","Josiah","Levi","Isaiah","Jeremiah","Austin","Colton","Connor","Dominic","Gavin","Grayson","Ian","Jaxon","Jonah","Jordan","Julian","Justin","Kayden","Landon","Lincoln","Luke","Miles","Nathaniel","Nicholas","Parker","Robert","Roman","Ryder","Sawyer","Sebastian","Silas","Theodore","Tristan","Tucker","Waylon","Wesley","Weston","Zachary","Aiden","Asher","Brody","Cameron","Chase","Colin","Damian","Declan","Emmett","Everett","Finn"],
                last: ["Smith","Jones","Taylor","Brown","Williams","Wilson","Johnson","Davies","Robinson","Wright","Thompson","Evans","Walker","White","Roberts","Green","Hall","Wood","Harris","Martin","Jackson","Clarke","Clark","Turner","Hill","Baker","Cooper","Morris","Ward","Bell","Watson","Bennett","Price","Cox","Gray","James","Hughes","Morgan","Russell","Foster","Powell","Barnes","Fisher","Henderson","Cole","Simpson","Holmes","Murray","Rogers","Palmer","Ellis","Marshall","Knight","Ford","Chapman","Barker","Hunt","Reid","West","Newton","Gibson","Bryant","Fox","Pearson","Barnett","Hart","Lloyd","Harrison","Wallace","Woods","Webb","Wells","Rose","Cameron","Matthews","Kennedy","Grant","Fraser","Campbell","Duncan","Stewart"],
            },
            "Szwecja": {
                first: ["Erik","Lars","Karl","Anders","Johan","Magnus","Nils","Oskar","Gustav","Axel","Filip","Viktor","Hugo","Anton","Elias","Sven","Per","Jan","Bo","Bengt","Ulf","Kjell","Stig","Rolf","Leif","Göran","Håkan","Mats","Stefan","Peter","Mikael","Fredrik","Andreas","Daniel","Henrik","Martin","Jonas","Robert","Patrik","Tobias","Marcus","Niklas","Mattias","Simon","Emil","Lucas","Liam","Noah","William","Alexander","Oscar","Adam","Arvid","Casper","Edvin","Elliot","Folke","Hampus","Hannes","Isak","Ivar","Joel","Jonatan","Kalle","Kasper","Leo","Linus","Ludvig","Malte","Melker","Milton","Noel","Olle","Otto","Pontus","Rasmus","Sixten","Teodor","Vidar","Vilhelm"],
                last: ["Andersson","Johansson","Karlsson","Nilsson","Eriksson","Larsson","Olsson","Persson","Svensson","Gustafsson","Pettersson","Jonsson","Jansson","Hansson","Bengtsson","Berg","Lindberg","Lindqvist","Lund","Lindström","Lundberg","Bergström","Eklund","Holm","Björk","Berglund","Sundberg","Sjöberg","Nyberg","Engström","Hedlund","Forsberg","Sandberg","Wallin","Danielsson","Nyström","Holmberg","Fredriksson","Löfgren","Bergman","Månsson","Norberg","Åberg","Öberg","Söderberg","Hermansson","Håkansson","Isaksson","Jonasson","Karlsen","Magnusson","Mattsson","Nilson","Norén","Palm","Rydberg","Sandström","Söderström","Strand","Ström","Sundin","Sundqvist","Thorsell","Wikström","Åkesson","Åström","Östlund"],
            },
            "Dania": {
                first: ["Magnus","Mikkel","Rasmus","Frederik","Emil","Oliver","Lucas","Malthe","Noah","William","Alfred","Viggo","Carl","Valdemar","Anton","Jens","Niels","Peter","Lars","Henrik","Anders","Søren","Mads","Thomas","Martin","Jesper","Morten","Kasper","Christian","Nikolaj","Simon","Andreas","Daniel","Jonas","Mathias","Victor","Alexander","Benjamin","August","Bertram","Elias","Felix","Gustav","Hugo","Ivan","Johan","Karl","Laurits","Ludvig","Marius","Oskar","Otto","Philip","Silas","Storm","Theodor","Villads","Villum"],
                last: ["Nielsen","Jensen","Hansen","Pedersen","Andersen","Christensen","Larsen","Sørensen","Rasmussen","Jørgensen","Petersen","Madsen","Kristensen","Olsen","Thomsen","Christiansen","Poulsen","Johansen","Møller","Mortensen","Knudsen","Jakobsen","Mikkelsen","Frederiksen","Laursen","Holm","Henriksen","Lund","Schmidt","Eriksen","Clausen","Simonsen","Svendsen","Andreasen","Iversen","Bech","Dahl","Danielsen","Ellingsen","Frandsen","Gregersen","Hedegaard","Ibsen","Jeppesen","Kjeldsen","Lassen","Mathiesen","Nørgaard","Overgaard","Paulsen","Ravn","Riis","Skov","Steffensen","Toft","Ussing","Vestergaard","Winther","Østergaard","Aagaard","Bjerre","Christoffersen","Damsgaard","Enevoldsen","Fogh","Gade","Hjort","Ilsøe","Juhl","Krogh","Lyng","Munk","Nørregaard","Olesen","Præst","Qvist","Rask","Skovgaard","Thygesen","Uggerhøj","Vinther","Wagner","Zachariassen"],
            },
            "Argentyna": {
                first: ["Santiago","Matías","Juan","Lautaro","Tomás","Facundo","Agustín","Nicolás","Franco","Joaquín","Bruno","Thiago","Bautista","Valentino","Benjamín","Alejandro","Andrés","Carlos","Daniel","Diego","Eduardo","Emiliano","Enzo","Esteban","Federico","Felipe","Fernando","Gabriel","Gastón","Gonzalo","Guillermo","Gustavo","Héctor","Hernán","Ignacio","Iván","Javier","Jorge","José","Lucas","Luis","Manuel","Marcelo","Mariano","Martín","Mateo","Mauricio","Maximiliano","Miguel","Nahuel","Norberto","Oscar","Pablo","Pedro","Rafael","Ramón","Raúl","Ricardo","Roberto","Rodrigo","Rubén","Salvador","Sergio","Simón","Víctor","Walter","Ariel","Cristian","Damián","Ezequiel","Jonathan","Leonardo","Leandro","Mauro","Néstor","Ramiro","Rogelio","Silvio"],
                last: ["González","Rodríguez","Gómez","Fernández","López","Díaz","Martínez","Pérez","García","Sánchez","Romero","Sosa","Torres","Álvarez","Benítez","Acosta","Aguirre","Alonso","Arias","Ávila","Baez","Blanco","Bogado","Bravo","Bustos","Cabrera","Cáceres","Campos","Cardozo","Carrizo","Castillo","Castro","Chávez","Contreras","Coronel","Correa","Cortés","Cruz","Cuello","Dominguez","Duarte","Escobar","Esquivel","Ferreyra","Figueroa","Flores","Franco","Funes","Gaitán","Gallardo","Giménez","Godoy","Gutiérrez","Herrera","Ibarra","Juárez","Leiva","Ledesma","Leguizamón","Luna","Maldonado","Mansilla","Marchetti","Medina","Méndez","Molina","Montenegro","Morales","Moreno","Moyano","Muñoz","Navarro","Núñez","Ojeda","Olivera","Ortega","Ortiz","Paz","Peralta","Pereyra","Quiroga","Ramírez","Ramos","Reyes","Ríos","Rivero","Rojas","Rosales","Ruiz","Salazar","Silva","Suárez","Toledo","Vargas","Vega","Velázquez","Vera","Villalba","Zárate"],
            },
            "Australia": {
                first: ["Jack","Oliver","William","Noah","Thomas","Liam","James","Ethan","Lucas","Mason","Logan","Hunter","Cooper","Riley","Harrison","Xavier","Jacob","Henry","Alexander","Michael","Daniel","Matthew","Joseph","David","Jackson","Samuel","Owen","Wyatt","Carter","Jayden","Gabriel","Ryan","Isaac","Nathan","Caleb","Christian","Elijah","Josiah","Levi","Isaiah","Jeremiah","Austin","Colton","Connor","Dominic","Gavin","Grayson","Ian","Jaxon","Jonah","Jordan","Julian","Justin","Kayden","Landon","Lincoln","Luke","Miles","Nathaniel","Nicholas","Parker","Robert","Roman","Ryder","Sawyer","Sebastian","Silas","Theodore","Tristan","Tucker","Waylon","Wesley","Weston","Zachary","Aiden","Asher","Brody","Cameron","Chase","Colin","Damian","Declan","Emmett","Everett","Finn"],
                last: ["Smith","Jones","Williams","Brown","Wilson","Taylor","Johnson","Martin","White","Anderson","Thompson","Nguyen","Thomas","Walker","Harris","Lee","Ryan","Robinson","Kelly","King","Young","Wright","Scott","Green","Baker","Adams","Nelson","Hill","Campbell","Mitchell","Roberts","Carter","Phillips","Evans","Turner","Parker","Collins","Edwards","Stewart","Morris","Murphy","Cook","Rogers","Morgan","Cooper","Peterson","Bailey","Reed","Howard","Ramos","Kim","Cox","Ward","Richardson","Watson","Brooks","Chavez","Wood","James","Bennett","Gray","Mendoza","Ruiz","Hughes","Price","Alvarez","Castillo","Sanders","Patel","Myers","Long","Ross","Foster","Jimenez","Powell","Jenkins","Perry","Russell","Sullivan","Bell","Coleman","Butler","Hughes","Ward","Murray","Fraser","McDonald","Hunter","Davidson","Gibson","Wallace","Hamilton","Webb","Simpson","Cameron","Duncan"],
            },
            "Brazylia": {
                first: ["João","Pedro","Lucas","Gabriel","Matheus","Rafael","Bruno","Felipe","Gustavo","Thiago","Vinícius","Leonardo","Daniel","Eduardo","Igor","Alexandre","André","Antônio","Augusto","Bernardo","Caio","Carlos","César","Davi","Diego","Diogo","Douglas","Éderson","Emerson","Enzo","Fábio","Fernando","Filipe","Flávio","Guilherme","Heitor","Henrique","Hugo","Ícaro","Isaac","Ivan","Joaquim","Jorge","José","Juan","Júlio","Kauã","Leandro","Léo","Lorenzo","Luan","Luiz","Marcelo","Márcio","Marco","Marcos","Mateus","Maurício","Miguel","Murilo","Nicolas","Otávio","Paulo","Raul","Renan","Ricardo","Roberto","Rodrigo","Samuel","Sérgio","Thales","Théo","Tiago","Tomás","Vicente","Victor","Vitor","Wesley","Yuri"],
                last: ["Silva","Santos","Oliveira","Souza","Rodrigues","Ferreira","Alves","Pereira","Lima","Gomes","Costa","Ribeiro","Martins","Carvalho","Almeida","Lopes","Soares","Fernandes","Vieira","Barbosa","Rocha","Dias","Nascimento","Andrade","Moreira","Nunes","Marques","Machado","Mendes","Freitas","Cardoso","Ramos","Gonçalves","Santana","Teixeira","Araújo","Correia","Cavalcanti","Monteiro","Moura","Batista","Campos","Castro","Cunha","Duarte","Farias","Fonseca","Guimarães","Leite","Macedo","Maia","Miranda","Moraes","Neves","Peixoto","Pinto","Queiroz","Rezende","Sales","Sampaio","Siqueira","Tavares","Vasconcelos","Veloso","Viana","Xavier","Zanetti","Bastos","Borges","Braga","Brito","Caldas","Camargo","Coelho","Furtado","Godoy","Lacerda","Magalhães","Mello","Paiva","Pires","Porto","Rangel","Reis","Rios","Salgado","Serra","Silveira","Valente"],
            },
            "Hiszpania": {
                first: ["Pablo","Álvaro","Javier","Sergio","Adrián","Carlos","Daniel","David","Diego","Iván","Jorge","Marcos","Mario","Rubén","Víctor","Alejandro","Andrés","Ángel","Antonio","Arturo","Borja","Bruno","César","Cristian","Eduardo","Emilio","Enrique","Ernesto","Esteban","Federico","Felipe","Fernando","Francisco","Gabriel","Gonzalo","Guillermo","Gustavo","Héctor","Hugo","Ignacio","Isaac","Jaime","Jesús","Joaquín","José","Juan","Julián","Leandro","Lorenzo","Lucas","Luis","Manuel","Marc","Marco","Martín","Mateo","Matías","Mauricio","Miguel","Nicolás","Óscar","Pedro","Rafael","Ramón","Raúl","Ricardo","Roberto","Rodrigo","Salvador","Samuel","Santiago","Saúl","Sebastián","Simón","Tomás","Valentín","Vicente","Xavier"],
                last: ["García","Rodríguez","González","Fernández","López","Martínez","Sánchez","Pérez","Gómez","Martín","Jiménez","Ruiz","Hernández","Díaz","Moreno","Muñoz","Álvarez","Romero","Alonso","Gutiérrez","Navarro","Torres","Domínguez","Vázquez","Ramos","Gil","Ramírez","Serrano","Blanco","Molina","Morales","Suárez","Ortega","Delgado","Castro","Ortiz","Rubio","Marín","Sanz","Núñez","Iglesias","Medina","Garrido","Cortés","Castillo","Santos","Lozano","Guerrero","Cano","Prieto","Méndez","Cruz","Calvo","Gallego","Vidal","León","Herrera","Márquez","Peña","Flores","Cabrera","Campos","Vega","Fuentes","Carrasco","Díez","Reyes","Caballero","Nieto","Aguilar","Pascual","Herrero","Montero","Lorenzo","Hidalgo","Giménez","Ibáñez","Ferrer","Duran","Benítez","Vargas","Mora","Arias","Carmona","Crespo","Román","Pastor","Soto","Velasco","Moya","Soler","Parra","Esteban","Bravo","Gallardo","Rojas"],
            },
            "Grecja": {
                first: ["Giorgos","Nikos","Dimitris","Kostas","Yannis","Vasilis","Panagiotis","Christos","Thanasis","Michalis","Petros","Stavros","Alexis","Andreas","Manolis","Antonis","Apostolos","Aris","Charalampos","Dionysis","Efthymios","Evangelos","Fotios","Grigoris","Ilias","Ioannis","Kleanthis","Lambros","Leonidas","Loukas","Marios","Markos","Miltiadis","Nikolaos","Odysseas","Pavlos","Periklis","Polychronis","Sotirios","Spyridon","Stefanos","Theodoros","Thomas","Vangelis","Vasileios","Viktoras","Xenofon","Zisis","Anastasios","Athanasios","Christoforos","Konstantinos","Kyriakos","Lefteris","Makis","Mihalis","Nektarios","Pantelis","Paris","Stelios","Tasos","Thodoris","Tolis","Tzanis","Vaggelis","Yiannis","Zaharias"],
                last: ["Papadopoulos","Georgiou","Dimitriou","Nikolaou","Ioannou","Vasileiou","Antoniou","Christou","Petrou","Karagiannis","Oikonomou","Makris","Athanasiou","Pappas","Konstantinidis","Alexiou","Anagnostou","Andreou","Angelopoulos","Apostolou","Arvanitis","Bakas","Chatzis","Diamantis","Doukas","Economou","Fotiadis","Galanis","Georgiadis","Giannopoulos","Hatzis","Iliadis","Kalogeropoulos","Kanellopoulos","Katsaros","Kazantzis","Kollias","Kostas","Kouris","Kyriakidis","Lambropoulos","Laskaris","Lekkas","Liakos","Manolopoulos","Markopoulos","Mavridis","Mihailidis","Mitsis","Moraitis","Nikolaidis","Oikonomidis","Papanikolaou","Papas","Papazoglou","Pavlidis","Petridis","Politis","Raptis","Roussos","Samaras","Sideris","Spyropoulos","Stavros","Stefanidis","Tsiaras","Tsoukalas","Vasilakis","Vlachos","Vrettos","Xenakis","Zachariadis","Zervas","Zisis"],
            },
            "Islandia": {
                first: ["Jón","Sigurður","Guðmundur","Ólafur","Einar","Kristján","Magnús","Björn","Árni","Stefán","Þór","Hafþór","Arnar","Baldur","Egill","Ari","Ásgeir","Benedikt","Birgir","Bjarni","Bragi","Eiríkur","Elías","Eyjólfur","Fannar","Friðrik","Gísli","Grétar","Guðjón","Gunnar","Halldór","Hannes","Haraldur","Haukur","Helgi","Hermann","Hilmar","Hjalti","Hrafn","Ingi","Ingólfur","Jakob","Jóhann","Jóhannes","Jónas","Karl","Ketill","Kjartan","Kolbeinn","Leifur","Logi","Marinó","Njáll","Oddur","Óttar","Páll","Pétur","Ragnar","Rúnar","Sigmundur","Sigurjón","Skúli","Snorri","Sveinn","Tómas","Tryggvi","Valur","Víðir","Vignir","Vilhjálmur","Þórarinn","Þórður","Þorsteinn","Þorvaldur"],
                last: ["Jónsson","Sigurðsson","Guðmundsson","Ólafsson","Einarsson","Kristjánsson","Magnússon","Björnsson","Árnason","Stefánsson","Þórðarson","Hafsteinsson","Arnarsson","Baldursson","Egilsson","Aðalsteinsson","Ágústsson","Andrésson","Antonsson","Benediktsson","Birgisson","Bjarnason","Bragason","Eiríksson","Elíasson","Eyjólfsson","Fannarsson","Friðriksson","Gíslason","Grétarsson","Guðjónsson","Gunnarsson","Halldórsson","Hannesson","Haraldsson","Haukssson","Helgason","Hermannsson","Hilmasson","Hjaltason","Hrafnsson","Ingason","Ingólfsson","Jakobsson","Jóhannsson","Jóhannesson","Jónasson","Karlsson","Ketilsson","Kjartansson","Kolbeinsson","Leifsson","Logason","Marinósson","Njálsson","Oddsson","Óttarsson","Pálsson","Pétursson","Ragnarsson","Rúnarsson","Sigmundsson","Sigurjónsson","Skúlason","Snorrason","Sveinsson","Tómasson","Tryggvason","Valsson","Víðirsson","Vignisson","Vilhjálmsson","Þórarinsson","Þorsteinsson","Þorvaldsson"],
            },
            "Irlandia": {
                first: ["Jack","Seán","Conor","Cian","Oisín","Liam","Fionn","Cillian","Darragh","Eoin","Ronan","Niall","Padraig","Cathal","Tadhg","Aidan","Aonghus","Barra","Brendan","Brian","Ciaran","Colm","Cormac","Dáire","Declan","Dermot","Diarmuid","Donnacha","Eamon","Eoghan","Fergal","Fiachra","Finbar","Gearóid","Lorcan","Mairtín","Micheál","Naoise","Oscar","Peadar","Piaras","Rían","Ruairí","Seamus","Senan","Shane","Tiarnán","Tomás","Ultan"],
                last: ["Murphy","Kelly","O'Sullivan","Walsh","Smith","O'Brien","Byrne","Ryan","O'Connor","O'Neill","O'Reilly","Doyle","McCarthy","Gallagher","Kennedy","Lynch","Murray","Quinn","Moore","McLoughlin","Brennan","Carroll","Connolly","Daly","Duffy","Fitzgerald","Fitzpatrick","Flanagan","Flynn","Griffin","Hayes","Hogan","Kavanagh","Keane","Kelleher","Kenny","Kinsella","Leahy","MacCarthy","Madden","Maguire","Maher","Malone","McBride","McCartney","McDonnell","McGrath","McGuinness","McLaughlin","McMahon","McNamara","Molloy","Moloney","Moran","Moriarty","Morrissey","Mulligan","Nolan","O'Callaghan","O'Connell","O'Donnell","O'Donoghue","O'Driscoll","O'Farrell","O'Grady","O'Hara","O'Keeffe","O'Leary","O'Mahony","O'Meara","O'Rourke","O'Shea","O'Toole","Power","Prendergast","Quigley","Regan","Sheehan","Sheridan","Slattery","Sullivan","Tobin","Whelan"],
            },
            "Nowa Zelandia": {
                first: ["Jack","Liam","Oliver","William","Noah","James","Lucas","Ethan","Mason","Logan","Hunter","Cooper","Riley","Toby","Finn","Xavier","Jacob","Henry","Alexander","Michael","Daniel","Matthew","Joseph","David","Jackson","Samuel","Owen","Wyatt","Carter","Jayden","Gabriel","Ryan","Isaac","Nathan","Caleb","Christian","Elijah","Josiah","Levi","Isaiah","Jeremiah","Austin","Colton","Connor","Dominic","Gavin","Grayson","Ian","Jaxon","Jonah","Jordan","Julian","Justin","Kayden","Landon","Lincoln","Luke","Miles","Nathaniel","Nicholas","Parker","Robert","Roman","Ryder","Sawyer","Sebastian","Silas","Theodore","Tristan","Tucker","Waylon","Wesley","Weston","Zachary","Aiden","Asher","Brody","Cameron","Chase","Colin","Damian","Declan","Emmett","Everett","Finn"],
                last: ["Smith","Wilson","Williams","Brown","Taylor","Thompson","Clark","Walker","Hall","Wright","Martin","Anderson","Harris","Lee","White","Davis","Jones","Miller","Johnson","Moore","Jackson","Thomas","Robinson","Lewis","Young","King","Scott","Green","Baker","Adams","Nelson","Hill","Campbell","Mitchell","Roberts","Carter","Phillips","Evans","Turner","Parker","Collins","Edwards","Stewart","Morris","Murphy","Cook","Rogers","Morgan","Cooper","Peterson","Bailey","Reed","Howard","Ramos","Kim","Cox","Ward","Richardson","Watson","Brooks","Chavez","Wood","James","Bennett","Gray","Mendoza","Ruiz","Hughes","Price","Alvarez","Castillo","Sanders","Patel","Myers","Long","Ross","Foster","Jimenez","Powell","Jenkins","Perry","Russell","Sullivan","Bell","Coleman","Butler","Hughes","Ward","Murray","Fraser","McDonald","Hunter","Davidson","Gibson","Wallace","Hamilton","Webb","Simpson","Cameron","Duncan"],
            },
            "RPA": {
                first: ["Pieter","Jan","Jacobus","Willem","Hendrik","Danie","Francois","Christiaan","Stefan","Ruan","Tiaan","Dylan","Ethan","Luke","Connor","Andries","Barend","Cornelius","Dawid","Dirk","Frans","Gerhard","Gert","Herman","Izak","Jacob","Johan","Johannes","Kobus","Lourens","Lucas","Marthinus","Michiel","Nico","Nicolaas","Petrus","Riaan","Roelof","Rudolf","Sarel","Schalk","Stephan","Theunis","Werner","Wessel","Wynand","Abel","Adam","Adriaan","Albert","Alwyn","Andre","Anton","Ben","Bernard","Bongani","Casper","Cobus","Danie","David","Dennis","Dewald","Eddie","Eugene","Fanie","Frik","Gawie","Gideon","Hannes","Hugo","Ivan","Jaco","Jannie","Karel","Klaas","Leon","Lourens","Lukas","Marius","Martin","Matthys","Ockert","Paul","Petrus","Riaan","Rudolf","Sarel","Schalk","Stefan","Stephan","Theunis","Werner"],
                last: ["van der Merwe","Botha","Pretorius","Coetzee","du Plessis","Venter","Kruger","Nel","Joubert","Smit","van Wyk","Meyer","Erasmus","Fourie","Swanepoel","van Niekerk","van der Walt","van den Berg","Malan","Olivier","Steyn","Kotze","du Toit","Jansen","van Zyl","Grobler","Mokoena","Naidoo","Pillay","Nkosi","Dlamini","Ndlovu","Khumalo","Mahlangu","Mthembu","Zulu","Sithole","Moyo","Nkomo","Mabaso","van Rooyen","Marais","Bezuidenhout","Jordaan","Roux","Strydom","Prinsloo","Oosthuizen","Viljoen","Gouws","Human","Lategan","Louw","Moolman","Muller","Myburgh","Naude","Oberholzer","Otto","Pienaar","Potgieter","Rautenbach","Rossouw","Scheepers","Scholtz","Schoeman","Steenkamp","Terblanche","Theron","Uys","van der Linde","van der Westhuizen","van Deventer","van Heerden","van Rensburg","van Vuuren","Vermeulen","Visser","Vlok","Vorster","Wessels","Wolmarans"],
            },
            "Ukraina": {
                first: ["Yevhen","Vitaliy","Oleksandr","Dmytro","Serhiy","Andriy","Volodymyr","Mykola","Ihor","Taras","Bohdan","Maksym","Denys","Roman","Artem","Anatoliy","Borys","Valeriy","Vasyl","Viktor","Vladyslav","Hryhoriy","Danylo","Yaroslav","Yuriy","Ivan","Kyrylo","Kostiantyn","Leonid","Lubomyr","Marko","Mykhailo","Nazar","Oleh","Ostap","Pavlo","Petro","Pylyp","Rostyslav","Ruslan","Stanislav","Stepan","Sviatoslav","Tymur","Valentyn","Vlad","Vyacheslav","Zakhar","Zinoviy"],
                last: ["Marusiak","Kalinichenko","Shevchenko","Kovalenko","Bondarenko","Tkachenko","Kravchenko","Melnyk","Boyko","Kovalchuk","Lysenko","Savchenko","Rudenko","Polishchuk","Havryliuk","Koval","Shevchuk","Kravets","Moroz","Tkachuk","Marchenko","Lysak","Romanenko","Kovalov","Petrenko","Klymenko","Pavlenko","Lytvynenko","Levchenko","Volkov","Sokolov","Popov","Lebedev","Kozlov","Novikov","Morozov","Petrov","Vasiliev","Zaytsev","Fedorov","Mikhailov","Belyaev","Tarasov","Belov","Komarov","Orlov","Kiselev","Makarov","Andreev","Kovalev","Ilin","Gusev","Titov","Kudryavtsev","Baranov","Kulikov","Alekseev","Stepanov","Yakovlev","Sorokin","Sergeev","Romanov","Zakharov","Borisov","Korolev","Gerasimov","Ponomarev","Grigorev","Lazarev","Medvedev","Ershov","Nikitin","Sobolev","Ryabov","Polyakov","Tsvetkov","Danilov","Zhukov","Frolov","Krylov","Alexandrov","Semenov","Egorov","Pavlov","Nikolaev"],
            },
            "Słowacja": {
                first: ["Jakub","Tomáš","Martin","Peter","Michal","Ján","Marek","Lukáš","Filip","Adam","Samuel","Matúš","Patrik","Šimon","Dávid","Andrej","Anton","Boris","Branislav","Drahoslav","Dušan","Eduard","Emil","František","Gabriel","Gustáv","Igor","Ivan","Jozef","Juraj","Kamil","Karol","Kazimír","Ladislav","Luboš","Marián","Matej","Milan","Miroslav","Ondrej","Pavol","Radovan","Radoslav","Rastislav","Róbert","Roman","Rudolf","Stanislav","Štefan","Svätopluk","Tibor","Vladimír","Vojtech","Zdenko","Zoltán","Alexander"],
                last: ["Horváth","Kováč","Varga","Tóth","Nagy","Baláž","Szabó","Molnár","Lukáč","Gajdoš","Hudák","Kollár","Mészáros","Šimko","Országh","Bartko","Bednár","Benc","Beňo","Blaho","Blažek","Boháč","Brezina","Bukovský","Cibuľa","Čech","Černák","Danko","Dobiaš","Dubovský","Ďurica","Fabian","Ferenc","Filip","Filo","Gális","Gašpar","Gregor","Hanzel","Hanák","Hlaváč","Hlavatý","Holub","Hrabovský","Hric","Hruška","Chovanec","Jakubec","Janík","Jánoš","Jánošík","Kalinčiak","Karas","Kmeť","Kolesár","Konečný","Kopecký","Kováčik","Kozák","Krajčí","Král","Kráľ","Križan","Kubica","Kubík","Kuchar","Kuchár","Lacko","Lehotský","Lipták","Mach","Macek","Majer","Marček","Masár","Mihálik","Michalík","Mikuláš","Mináč","Mráz","Mrázik","Nemec","Novák","Oravec","Pavlík","Petráš","Poliak","Polák","Porubský","Rusnák","Sedlák","Slovák","Sokol","Straka","Škriniar","Štefánik","Šulc","Valko","Vavro","Zeman","Žiak"],
            },
            "Rumunia": {
                first: ["Andrei","Mihai","Alexandru","Cristian","Daniel","Ionuț","Bogdan","Vlad","Ștefan","George","Robert","Raul","Darius","Denis","David","Adrian","Alin","Anton","Cătălin","Cezar","Claudiu","Constantin","Cornel","Cosmin","Cristi","Doru","Dragoș","Dumitru","Emil","Eugen","Florin","Gabi","Gelu","Gheorghe","Grigore","Ilie","Ioan","Ion","Laurențiu","Liviu","Lucian","Marian","Marius","Mihail","Mircea","Nicolae","Octavian","Petre","Radu","Răzvan","Remus","Sergiu","Silviu","Sorin","Teodor","Traian","Valentin","Vasile","Viorel","Virgil"],
                last: ["Popescu","Ionescu","Popa","Stan","Dumitru","Stoica","Gheorghe","Constantin","Marin","Voicu","Florea","Dobre","Munteanu","Călin","Cacina","Pop","Radu","Matei","Barbu","Nistor","Rusu","Roman","Moldovan","Lungu","Cristea","Ivan","Toma","Ștefan","Preda","Anghel","Enache","Sava","Nicolae","Diaconu","Dumitrescu","Georgescu","Marinescu","Mihai","Neagu","Oprea","Pavel","Petrescu","Sandu","Tudor","Vasile","Zamfir","Bălan","Bogdan","Bucur","Ciobanu","Cojocaru","Danciu","Dobre","Dumitrache","Filip","Grigore","Iancu","Ilie","Iordache","Lazăr","Manole","Mihalache","Moise","Moldoveanu","Moraru","Năstase","Olaru","Panaite","Pascu","Păun","Petre","Pintea","Popovici","Sava","Sorin","Stancu","Tănase","Toader","Ungureanu","Vasilescu","Zaharia"],
            },
            "Turcja": {
                first: ["Fatih","Muhammed","Emre","Ahmet","Mert","Burak","Cem","Barış","Efe","Kaan","Onur","Serkan","Tolga","Umuthan","Yiğit","Abdullah","Adem","Adnan","Ali","Alper","Arda","Arif","Aslan","Atakan","Aykut","Ayhan","Baran","Batuhan","Bekir","Berat","Berk","Bilal","Bora","Cemal","Cengiz","Cihat","Çağlar","Çetin","Deniz","Doğan","Doruk","Ege","Ekrem","Emir","Emrah","Engin","Enes","Erdal","Erdem","Eren","Erkan","Erol","Ertuğrul","Faruk","Ferdi","Ferhat","Fevzi","Fırat","Gökhan","Gürkan","Hakan","Halil","Hamza","Hasan","Hayri","Hikmet","Hüseyin","İbrahim","İlhan","İsmail","Kadir","Kemal","Kerem","Koray","Kubilay","Levent","Mahmut","Mehmet","Melih","Mete","Metin","Mithat","Murat","Mustafa","Necati","Nuri","Oğuz","Okan","Orhan","Osman","Ömer","Özgür","Ramazan","Recep","Rıza","Sabri","Sadık","Salih","Sedat","Selim","Serdar","Sinan","Süleyman","Şahin","Şükrü","Tahir","Tarık","Tayfun","Tufan","Tuncay","Turgut","Uğur","Ufuk","Volkan","Yasin","Yavuz","Yusuf","Zeki","Ziya"],
                last: ["İpcioğlu","Bedir","Yılmaz","Demir","Kaya","Çelik","Şahin","Yıldız","Aydın","Öztürk","Arslan","Doğan","Kılıç","Aslan","Koç","Kurt","Özdemir","Erdoğan","Yıldırım","Özkan","Aksoy","Ateş","Avcı","Bal","Balcı","Başar","Bayram","Bozkurt","Bulut","Büyük","Çakır","Çetin","Çiftçi","Demirci","Deniz","Duman","Ekinci","Erdem","Ergün","Eroğlu","Gül","Güler","Güneş","Güngör","Gürbüz","Işık","Kahraman","Kaplan","Kara","Karaca","Karagöz","Karataş","Keskin","Koca","Koçak","Korkmaz","Köse","Küçük","Mutlu","Öz","Özcan","Özden","Özer","Polat","Sarı","Şen","Şimşek","Taş","Tekin","Toprak","Turan","Türk","Uçar","Ulusoy","Ünal","Ünlü","Yalçın","Yavuz","Yücel","Yüksel"],
            },
            "Korea Południowa": {
                first: ["Sunwoong","Heung Chul","Min-Kyu","Ji-Won","Seong-Hoon","Dong-Hyun","Jun-Ho","Yong-Jin","Ho-Seong","Chang-Min","Tae-Hwan","Sung-Bin","Jae-Hyun","Woo-Jin","Hyun-Woo","Min-Jun","Ji-Hoon","Seung-Min","Dong-Wook","Jin-Woo","Sang-Hoon","Young-Ho","Kyung-Min","Sung-Min","Tae-Yang","Jae-Min","Seok-Hyun","Dae-Hyun","Byung-Ho","Jong-Su","Hyun-Jin","Chang-Ho","Won-Ho","Jae-Won","Sung-Ho","Dong-Jin","Kyung-Ho","Young-Jun","Tae-Woo","Seung-Hyun","Jin-Ho","Sang-Woo","Min-Ho","Ji-Ho","Dong-Ha","Yong-Ho","Seong-Min","Jae-Ho","Tae-Ho","Sung-Woo","Hyun-Seok","Ji-Min","Woo-Sung","Seung-Jae","Jun-Young","Yong-Joon","Ho-Jin","Chang-Woo","Tae-Jun","Sung-Jae","Jae-Sung","Min-Seok","Ji-Sung","Hyun-Tae","Woo-Hyuk","Seung-Woo","Dong-Ho","Jin-Woong","Sang-Hyun","Young-Min","Kyung-Soo","Sung-Jin","Tae-Hyun"],
                last: ["Kim","Lee","Park","Choi","Jung","Kang","Cho","Yoon","Jang","Lim","Han","Oh","Seo","Shin","Kwon","Hwang","Ahn","Song","Yoo","Hong","Jeon","Ko","Moon","Yang","Son","Baek","Bae","Cha","Chae","Chin","Chu","Ha","Heo","Hyun","Jin","Joo","Ki","Koo","Ku","Kwak","Kye","Ma","Min","Myung","Nam","Noh","Paek","Pyo","Ryu","Shim","Sim","Sin","So","Suh","Tak","Won","Yeom","Yeon","Yim","Yun","Chung","Chun","Do","Gil","Gim","Goo","Gwon","Huh","Hyeon","Jeong","Ji","Jo","Ju","Kil","Kyung","Myung","Paek","Pyo","Shim","Sin","Suh","Tak","Yeom","Yeon","Yim"],
            },
            "Chiny": {
                first: ["Qiwu","Weijie","Jian","Wei","Hao","Lei","Yang","Feng","Ming","Jun","Peng","Tao","Xin","Bo","Chao","An","Bai","Bing","Chang","Cheng","Chi","Chong","Da","Dan","Dong","Fang","Gang","Guang","Gui","Guo","Hai","Han","Heng","Hong","Hua","Huan","Hui","Ji","Jia","Jin","Jing","Kai","Kang","Ke","Kun","Liang","Lin","Long","Meng","Ning","Ping","Qi","Qian","Qiang","Qing","Quan","Rui","Shan","Shang","Shao","Shen","Sheng","Shi","Shu","Shun","Tian","Ting","Wan","Wen","Wu","Xi","Xia","Xian","Xiang","Xiao","Xie","Xing","Xiong","Xu","Xuan","Xun","Yan","Yao","Yi","Yin","Ying","Yong","You","Yu","Yuan","Yue","Yun","Zan","Zeng","Zhan","Zhen","Zheng","Zhi","Zhong","Zhou","Zhu","Zhuang","Zi","Zong","Zuo"],
                last: ["Song","Zhen","Wang","Li","Zhang","Liu","Chen","Yang","Huang","Zhao","Wu","Zhou","Xu","Sun","Ma","Zhu","Hu","Guo","He","Gao","Lin","Luo","Zheng","Liang","Xie","Tang","Han","Feng","Deng","Cao","Peng","Zeng","Xiao","Tian","Dong","Pan","Yuan","Cai","Jiang","Du","Ye","Cheng","Su","Lu","Ding","Ren","Shen","Yao","Jiang","Cui","Zhong","Tan"],
            }
        };
        const pool = namePools[countryName] || namePools["Austria"];
        const fn = pool.first[Math.floor(Math.random() * pool.first.length)];
        const ln = pool.last[Math.floor(Math.random() * pool.last.length)];
        return `${fn} ${ln}`;
    }

    getPointsTable(cycle) {
        // FIS Cup, PK i PŚ mają taką samą punktację: 1. = 100 pkt, 30. = 1 pkt
        return [100, 80, 60, 50, 45, 40, 36, 32, 29, 26, 24, 22, 20, 18, 16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1];
    }

    // ============ KONIEC SEZONU ============
    processEndOfSeason() {
        this.updateCoaches();
        const retired = [];
        const newJumpers = [];
        const formChanges = [];

        this.jumpers.forEach(j => {
            if (j.retired) return;
            j.age = (j.age || 20) + 1;
            let retireChance = 0.003;
            if (j.age >= 38) retireChance += 0.20;
            else if (j.age >= 36) retireChance += 0.10;
            else if (j.age >= 34) retireChance += 0.05;
            else if (j.age >= 32) retireChance += 0.02;
            else if (j.age <= 24) retireChance += 0.002;
            if (j.form < 0.84) retireChance += 0.025;
            if (j.skillBase < 64 && j.age > 29) retireChance += 0.03;
            if (j.injurySeverity === "poważna") retireChance += 0.07;
            const legends = ["Stefan Kraft", "Ryōyū Kobayashi", "Piotr Żyła", "Dawid Kubacki", "Andreas Wellinger", "Karl Geiger", "Simon Ammann", "Domen Prevc"];
            if (legends.includes(j.name) && j.age < 37) retireChance *= 0.4;
            if (Math.random() < retireChance) {
                j.retired = true;
                j.active = false;
                j.squadPK = false; j.squadFC = false; j.squadTeam = false;
                let reason;
                if (j.age >= 36) reason = `Naturalne zakończenie kariery w wieku ${j.age} lat`;
                else if (j.injurySeverity === "poważna") reason = "Poważna kontuzja uniemożliwiająca kontynuację";
                else if (j.form < 0.84) reason = "Długotrwały spadek formy i motywacji";
                else if (j.age <= 25) reason = "Wczesne zakończenie (kontuzje / decyzja osobista)";
                else reason = "Chęć skupienia się na życiu prywatnym i rodzinie";
                j.retirementReason = reason;
                retired.push({ name: j.name, flag: j.flag, age: j.age, reason: j.retirementReason, skill: j.skillBase });
            }
        });

        // Zmiany formy - forma bazowa zmienia się bardzo rzadko i nieznacznie,
        // forma bieżąca powoli dąży do bazy
        this.jumpers.forEach(j => {
            if (j.retired) return;
            const oldForm = j.form;
            // Forma bazowa: 30% szans na drobną zmianę
            if (Math.random() < 0.30) {
                const baseChange = (Math.random() - 0.5) * 0.06;
                j.formBase = Math.max(0.82, Math.min(1.18, (j.formBase || 1.0) + baseChange));
            }
            // Forma bieżąca dąży do bazy
            const formDrift = ((j.formBase || 1.0) - j.form) * 0.5;
            j.form = Math.max(0.78, Math.min(1.22, Number((j.form + formDrift).toFixed(2))));
            
            if (j.age >= 32 && Math.random() < 0.30) j.skillBase = Math.max(55, j.skillBase - (1 + Math.floor(Math.random() * 2)));
            else if (j.age <= 22 && Math.random() < 0.25) j.skillBase = Math.min(96, j.skillBase + (1 + Math.floor(Math.random() * 2)));
            if (Math.abs(j.form - oldForm) > 0.04) {
                formChanges.push({ name: j.name, flag: j.flag, old: (oldForm * 100).toFixed(0), neu: (j.form * 100).toFixed(0), better: j.form > oldForm });
            }
        });

        const newCount = 2 + Math.floor(Math.random() * 8);

        const coreCountries = [
            { country: "Austria", flag: "🇦🇹", weight: 10 }, { country: "Niemcy", flag: "🇩🇪", weight: 10 },
            { country: "Norwegia", flag: "🇳🇴", weight: 10 }, { country: "Słowenia", flag: "🇸🇮", weight: 10 },
            { country: "Japonia", flag: "🇯🇵", weight: 9 }, { country: "Polska", flag: "🇵🇱", weight: 9 },
            { country: "Szwajcaria", flag: "🇨🇭", weight: 8 }, { country: "Finlandia", flag: "🇫🇮", weight: 8 },
            { country: "Francja", flag: "🇫🇷", weight: 7 }, { country: "USA", flag: "🇺🇸", weight: 7 },
            { country: "Włochy", flag: "🇮🇹", weight: 6 }, { country: "Czechy", flag: "🇨🇿", weight: 6 },
            { country: "Estonia", flag: "🇪🇪", weight: 5 }, { country: "Kazachstan", flag: "🇰🇿", weight: 4 },
            { country: "Kanada", flag: "🇨🇦", weight: 5 }
        ];
        const exoticCountries = [
            { country: "Łotwa", flag: "🇱🇻", weight: 1 }, { country: "Litwa", flag: "🇱🇹", weight: 1 },
            { country: "Węgry", flag: "🇭🇺", weight: 1 }, { country: "Chorwacja", flag: "🇭🇷", weight: 1 },
            { country: "Serbia", flag: "🇷🇸", weight: 1 }, { country: "Holandia", flag: "🇳🇱", weight: 1 },
            { country: "Belgia", flag: "🇧🇪", weight: 1 }, { country: "Wielka Brytania", flag: "🇬🇧", weight: 1 },
            { country: "Szwecja", flag: "🇸🇪", weight: 2 }, { country: "Dania", flag: "🇩🇰", weight: 1 },
            { country: "Argentyna", flag: "🇦🇷", weight: 1 }, { country: "Australia", flag: "🇦🇺", weight: 1 },
            { country: "Brazylia", flag: "🇧🇷", weight: 1 }, { country: "Hiszpania", flag: "🇪🇸", weight: 1 },
            { country: "Grecja", flag: "🇬🇷", weight: 1 }, { country: "Islandia", flag: "🇮🇸", weight: 1 },
            { country: "Irlandia", flag: "🇮🇪", weight: 1 }, { country: "Nowa Zelandia", flag: "🇳🇿", weight: 1 },
            { country: "RPA", flag: "🇿🇦", weight: 1 }, { country: "Ukraina", flag: "🇺🇦", weight: 1 },
            { country: "Słowacja", flag: "🇸🇰", weight: 1 }, { country: "Rumunia", flag: "🇷🇴", weight: 1 },
            { country: "Turcja", flag: "🇹🇷", weight: 1 }, { country: "Korea Południowa", flag: "🇰🇷", weight: 1 },
            { country: "Chiny", flag: "🇨🇳", weight: 1 }
        ];
        const pickCountry = () => {
            const useExotic = Math.random() < 0.08;
            let pool = useExotic ? [...exoticCountries] : [...coreCountries];
            pool.forEach(c => {
                const countryJumpers = this.jumpers.filter(j => j.countryName === c.country && !j.retired);
                if (countryJumpers.length > 0) {
                    const bestJumper = countryJumpers.reduce((best, j) => j.pointsWC > best.pointsWC ? j : best, countryJumpers[0]);
                    if (bestJumper.pointsWC > 200) c.weight *= 2.5;
                    else if (bestJumper.pointsWC > 100) c.weight *= 1.8;
                    else if (bestJumper.pointsWC > 50) c.weight *= 1.3;
                    if (useExotic && bestJumper.pointsWC > 50) c.weight *= 1.5;
                }
            });
            const totalWeight = pool.reduce((s, c) => s + c.weight, 0);
            let r = Math.random() * totalWeight;
            for (const c of pool) { r -= c.weight; if (r <= 0) return c; }
            return pool[0];
        };
        for (let i = 0; i < newCount; i++) {
            const c = pickCountry();
            const name = this.generateNameForCountry(c.country);
            const isExotic = exoticCountries.some(e => e.country === c.country);
            let skill;
            const roll = Math.random();
            if (isExotic) {
                if (roll < 0.01) skill = 75 + Math.floor(Math.random() * 8);
                else if (roll < 0.06) skill = 65 + Math.floor(Math.random() * 8);
                else if (roll < 0.30) skill = 55 + Math.floor(Math.random() * 8);
                else skill = 45 + Math.floor(Math.random() * 10);
            } else {
                if (roll < 0.04) skill = 86 + Math.floor(Math.random() * 8);
                else if (roll < 0.16) skill = 76 + Math.floor(Math.random() * 7);
                else if (roll < 0.45) skill = 67 + Math.floor(Math.random() * 7);
                else skill = 58 + Math.floor(Math.random() * 8);
            }
            const age = 17 + Math.floor(Math.random() * 6);
            const chars = this.getJumperCharacteristics(name);
            const pb = this.getDefaultPersonalBest(name, skill);
            const newForm = Number((0.90 + Math.random() * 0.16).toFixed(2));
            const newJ = {
                id: this.nextJumperId++,
                name: name,
                country: `${c.flag} ${c.country}`, countryName: c.country, flag: c.flag,
                active: false, squadPK: false, squadFC: true, squadTeam: false,
                pointsWC: 0, pointsPK: 0, pointsFC: 0,
                skillBase: skill, form: newForm, formBase: newForm,
                age: age, retired: false, retirementReason: null,
                injuryWeeks: 0, injuryName: null, injurySeverity: null,
                chars: chars, personalBest: pb, history: [], generated: true
            };
            this.jumpers.push(newJ);
            newJumpers.push({ name: newJ.name, flag: newJ.flag, age: newJ.age, skill: newJ.skillBase, country: newJ.countryName });
        }

        this.lastSeasonCalendar = JSON.parse(JSON.stringify(this.calendar.filter(ev => ev.cycle !== 'MK')));

        this.jumpers.forEach(j => {
            j.pointsWC = 0; j.pointsPK = 0; j.pointsFC = 0; j.history = [];
            if (j.injuryWeeks > 0) {
                j.injuryWeeks = Math.max(0, j.injuryWeeks - 8);
                if (j.injuryWeeks <= 0) { j.injuryName = null; j.injurySeverity = null; }
            }
        });
        this.teamStandings = {};
        this.pkTeamStandings = {};
        this.fcTeamStandings = {};
        this.seasonYearStart += 1;
        this.seasonLabel = `${this.seasonYearStart}/${this.seasonYearStart + 1}`;
        this.updateSeasonLabels();
        this.nationalChampionshipsPlayed = {};
        this.phase = "QUAL";
        this.currentList = [];
        this.currentIndex = 0;
        this.activeCompetitionIndex = 0;

        retired.slice(0, 4).forEach(r => this.addNews({ cat: "transfer", source: "Skoki Kurier", flag: r.flag, headline: `${r.name} kończy karierę`, lead: `${r.age} lat. ${r.reason}.`, body: "Kibice pożegnają zawodnika owacjami. Federacja zapowiada ceremonię." }));
        newJumpers.slice(0, 3).forEach(n => this.addNews({ cat: "transfer", source: "Nordic Daily", flag: n.flag, headline: `Nowa twarz w FIS Cup: ${n.name}`, lead: `${n.age} lat, ${n.country}, skill ${n.skill}.`, body: "Młody talent trafia do kadry FC. Trenerzy mają go na oku." }));
        this.pendingSeasonEndData = { retired, newJumpers, formChanges };
        this.saveGame();
        this.showSeasonEndModal(retired, newJumpers, formChanges);
    }

    showSeasonEndModal(retired, newJumpers, formChanges) {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;

        let retiredHtml = retired.length === 0
            ? `<div style="color:var(--text-muted); padding:4px 0;">Nikt nie zakończył kariery.</div>`
            : retired.map(r => `<div class="season-end-item"><strong>${r.flag} ${r.name}</strong> (${r.age} lat, skill ${r.skill})<br><span style="color:var(--danger);">→ ${r.reason}</span></div>`).join("");

        let newHtml = newJumpers.length === 0
            ? `<div style="color:var(--text-muted); padding:4px 0;">Brak nowych skoczków.</div>`
            : newJumpers.map(n => `<div class="season-end-item"><strong>${n.flag} ${n.name}</strong> · ${n.age} lat · skill <strong style="color:var(--fc-color-light);">${n.skill}</strong> (${n.country})</div>`).join("");

        let formHtml = formChanges.slice(0, 10).map(f => `<div class="season-end-item">${f.flag} ${f.name}: ${f.old}% → <strong style="color:${f.better ? 'var(--success-light)' : 'var(--danger)'};">${f.neu}%</strong></div>`).join("") || `<div style="color:var(--text-muted);">Forma stabilna u większości.</div>`;

        content.innerHTML = `
            <div class="modal-title">🏁 Koniec sezonu ${this.seasonYearStart - 1}/${this.seasonYearStart}</div>
            <div class="modal-text">Witamy w sezonie <strong>${this.seasonLabel}</strong>! Nowi skoczkowie trafiają od razu do kadry <strong style="color:var(--fc-color-light);">FC</strong>.</div>
            <div style="font-size:8px; font-weight:800; color:var(--text-muted); margin-bottom:3px;">🏁 ZAKOŃCZENIA KARIER</div>
            <div class="season-end-list">${retiredHtml}</div>
            <div style="font-size:8px; font-weight:800; color:var(--text-muted); margin-bottom:3px;">🌟 NOWI SKOCZKOWIE (${newJumpers.length})</div>
            <div class="season-end-list">${newHtml}</div>
            <div style="font-size:8px; font-weight:800; color:var(--text-muted); margin-bottom:3px;">📈 ZMIANY FORMY (przykłady)</div>
            <div class="season-end-list" style="max-height:16vh;">${formHtml}</div>
            <div class="modal-buttons">
                <button class="modal-btn" style="background:var(--accent-blue); color:white;" onclick="app.showCalendarChoiceModal()">
                    ▶ DALEJ – WYBÓR KALENDARZA
                </button>
            </div>
        `;
        modal.classList.add("show");
    }

    showCalendarChoiceModal() {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        const lastCount = (this.lastSeasonCalendar || []).length;
        
        content.innerHTML = `
            <div class="modal-title">📅 Kalendarz na sezon ${this.seasonLabel}</div>
            <div class="modal-text">Wybierz, jak ma wyglądać harmonogram najbliższego sezonu:</div>

            <button class="btn-action" style="margin-bottom:6px; background:var(--success);"
                onclick="app.applySameCalendar()">
                🔁 TAKI SAM JAK W POPRZEDNIM SEZONIE
            </button>
            <div style="font-size:7.5px; color:var(--text-muted); margin:-2px 0 10px 0; text-align:center;">
                (${lastCount} konkursów – identyczna kolejność i skocznie)
            </div>

            <button class="btn-action" style="margin-bottom:6px; background:var(--warning); color:#111827;"
                onclick="app.showCustomCalendarBuilder()">
                🛠 NOWY – WŁASNY KALENDARZ
            </button>
            <div style="font-size:7.5px; color:var(--text-muted); margin:-2px 0 10px 0; text-align:center;">
                (ułóż własną sekwencję skoczni PŚ / PK / FC / Team)
            </div>
        `;
        modal.classList.add("show");
    }

    applySameCalendar() {
        if (!this.lastSeasonCalendar || this.lastSeasonCalendar.length === 0) {
            this.showToast("Brak zapisanego kalendarza z poprzedniego sezonu!", "error");
            return;
        }
        this.calendar = this.lastSeasonCalendar
            .filter(ev => ev.cycle !== 'MK')
            .map((ev, idx) => ({
                id: idx, city: ev.city, flag: ev.flag, country: ev.country, cycle: ev.cycle, type: ev.type,
                hill: ev.hill, hs: ev.hs, defaultGate: ev.defaultGate, status: "pending", results: []
            }));
        this.calendarMode = "repeat";
        this.activeCompetitionIndex = 0;
        this.saveGame();
        this.closeGeneralModal();
        this.renderAll();
        this.switchTab('home', document.querySelectorAll('.nav-item')[0]);
        this.showToast(`🔁 Kalendarz z poprzedniego sezonu (${this.calendar.length} konkursów).`, "success");
    }

    showCustomCalendarBuilder() {
        this.customSelectedHills = [];
        this.renderSeasonBuilderList();
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        content.innerHTML = `
            <div class="modal-title">🛠 Własny kalendarz na sezon ${this.seasonLabel}</div>
            <div class="modal-text">Dodaj min. 3 skocznie. Kolejność dodawania = kolejność w kalendarzu.</div>
            <div class="builder-box" id="season-builder-pool-list" style="max-height:40vh; overflow-y:auto;"></div>
            <div style="font-size:8px; color:var(--text-muted); margin:6px 0;" id="season-builder-counter">
                Wybrano: 0 skoczni (min. 3)
            </div>
            <button class="btn-action btn-success" id="btn-apply-custom-calendar" onclick="app.applyCustomCalendar()" disabled>
                ✅ ZATWIERDŹ KALENDARZ
            </button>
            <button class="btn-action btn-secondary" style="margin-top:5px;" onclick="app.showCalendarChoiceModal()">← WRÓĆ</button>
        `;
        modal.classList.add("show");
        this.renderSeasonBuilderList();
    }

    renderSeasonBuilderList() {
        const poolList = this.getElement("season-builder-pool-list");
        const counter = this.getElement("season-builder-counter");
        const applyBtn = this.getElement("btn-apply-custom-calendar");
        if (!poolList) return;
        poolList.innerHTML = "";
        this.availableHillsPool.forEach(hill => {
            const count = this.customSelectedHills.filter(h => h.id === hill.id).length;
            const item = document.createElement("div");
            item.className = "builder-item";
            item.innerHTML = `
                <div><span>${hill.flag}</span> <strong>${hill.city}</strong> (${hill.hill})${count > 0 ? ` <span style="color:var(--success-light); font-weight:700;">(${count})</span>` : ""}</div>
                <div style="display:flex; gap:2px; flex-wrap:wrap; justify-content:flex-end;">
                    ${count > 0 ? `<button class="btn-small btn-danger" onclick="app.removeSeasonHill(${hill.id})">-</button>` : ""}
                    <button class="btn-small btn-success" onclick="app.addSeasonHill(${hill.id}, 'PŚ', 'individual')">+PŚ</button>
                    <button class="btn-small btn-warning" style="color:#111827;" onclick="app.addSeasonHill(${hill.id}, 'PK', 'individual')">+PK</button>
                    <button class="btn-small btn-fc" onclick="app.addSeasonHill(${hill.id}, 'FC', 'individual')">+FC</button>
                    <button class="btn-small btn-purple" onclick="app.addSeasonHill(${hill.id}, 'PŚ', 'team')">+Team</button>
                </div>`;
            poolList.appendChild(item);
        });
        const n = this.customSelectedHills.length;
        if (counter) counter.innerText = `Wybrano: ${n} skoczni (min. 3)`;
        if (applyBtn) applyBtn.disabled = n < 3;
    }

    addSeasonHill(id, cycle, type) {
        const found = this.availableHillsPool.find(h => h.id === id);
        if (!found) return;
        const newHill = JSON.parse(JSON.stringify(found));
        newHill.cycle = cycle; newHill.type = type;
        this.customSelectedHills.push(newHill);
        this.renderSeasonBuilderList();
    }

    removeSeasonHill(id) {
        const idx = this.customSelectedHills.findIndex(h => h.id === id);
        if (idx > -1) this.customSelectedHills.splice(idx, 1);
        this.renderSeasonBuilderList();
    }

    applyCustomCalendar() {
        if (this.customSelectedHills.length < 3) { this.showToast("Potrzebujesz min. 3 skoczni!", "error"); return; }
        this.calendar = this.customSelectedHills.map((hill, idx) => ({
            id: idx, city: hill.city, flag: hill.flag, country: hill.country || "", cycle: hill.cycle || "PŚ",
            type: hill.type, hill: hill.hill, hs: hill.hs || 140, defaultGate: hill.defaultGate || 12,
            status: "pending", results: []
        }));
        this.calendarMode = "custom";
        this.activeCompetitionIndex = 0;
        this.saveGame();
        this.closeGeneralModal();
        this.renderAll();
        this.switchTab('home', document.querySelectorAll('.nav-item')[0]);
        this.showToast(`🛠 Nowy własny kalendarz (${this.calendar.length} konkursów).`, "success");
    }

    switchTab(tabId, element) {
        document.querySelectorAll(".view-section").forEach(el => el.classList.remove("active"));
        const target = this.getElement(`view-${tabId}`);
        if (target) target.classList.add("active");
        document.querySelectorAll(".nav-item").forEach(el => el.classList.remove("active"));
        if (element) element.classList.add("active");
        if (tabId === "standings") this.renderStandings();
        if (tabId === "squads") this.renderSquadsManagement();
        if (tabId === "home") { this.renderCalendar(); this.updateHomeCard(); this.renderWorldMap(); }
        if (tabId === "live") this.updateLiveInterface();
        if (tabId === "news") this.renderNews();
    }

    switchStandingsTab(tabType) {
        this.currentStandingsTab = tabType;
        const ids = ['tab-btn-individual','tab-btn-team','tab-btn-pk-ind','tab-btn-pk-team','tab-btn-fc-ind','tab-btn-fc-team'];
        const views = ['standings-individual-view','standings-team-view','standings-pk-individual-view','standings-pk-team-view','standings-fc-individual-view','standings-fc-team-view'];
        ids.forEach(i => { const b = this.getElement(i); if (b) b.classList.remove("active"); });
        views.forEach(v => { const el = this.getElement(v); if (el) el.style.display = "none"; });
        const hint = this.getElement("standings-hint");
        const map = {
            'individual': ['tab-btn-individual','standings-individual-view', true],
            'team': ['tab-btn-team','standings-team-view', false],
            'pk_individual': ['tab-btn-pk-ind','standings-pk-individual-view', true],
            'pk_team': ['tab-btn-pk-team','standings-pk-team-view', false],
            'fc_individual': ['tab-btn-fc-ind','standings-fc-individual-view', true],
            'fc_team': ['tab-btn-fc-team','standings-fc-team-view', false]
        };
        const cfg = map[tabType];
        if (cfg) {
            const btn = this.getElement(cfg[0]); if (btn) btn.classList.add("active");
            const view = this.getElement(cfg[1]); if (view) view.style.display = "block";
            if (hint) hint.style.display = cfg[2] ? "block" : "none";
        }
        this.renderStandings();
    }

    renderAll() {
        this.renderWorldMap();
        this.renderCalendar();
        this.renderSquadsManagement();
        this.renderStandings();
        this.updateHomeCard();
        this.updateHomeStats();
        this.updateLiveInterface();
        this.updateSeasonLabels();
    }

    updateHomeStats() {
        const finished = this.calendar.filter(e => e.status === "finished" || e.status === "cancelled").length;
        const totalPoints = this.jumpers.reduce((sum, j) => sum + Number(j.pointsWC || 0), 0);
        const active = this.jumpers.filter(j => j.active && !j.retired && j.injuryWeeks === 0).length;
        const evEl = this.getElement("home-stat-events");
        const ptEl = this.getElement("home-stat-points");
        const actEl = this.getElement("home-stat-active");
        if (evEl) evEl.innerText = finished;
        if (ptEl) ptEl.innerText = totalPoints;
        if (actEl) actEl.innerText = active;
    }

    renderCalendar() {
        const tbody = this.getElement("calendar-table-body");
        if (!tbody) return;
        tbody.innerHTML = "";
        this.calendar.forEach((event, index) => {
            const tr = document.createElement("tr");
            if (index === this.activeCompetitionIndex) tr.classList.add("active-event");
            let actionHtml = "";
            if (event.status === "finished") {
                tr.classList.add("calendar-clickable");
                tr.onclick = () => app.openArchivedResultsModal(index);
                actionHtml = `<span class="badge-finished"><span>🏆</span> Wyniki</span>`;
            } else if (event.status === "cancelled") {
                tr.classList.add("calendar-clickable");
                tr.onclick = () => app.openArchivedResultsModal(index);
                actionHtml = `<span class="badge-cancelled"><span>🚫</span> Odwołany</span>`;
            } else if (index === this.activeCompetitionIndex) {
                actionHtml = `<button class="btn-small" onclick="event.stopPropagation(); app.startCompetition(${index})">START</button>`;
            } else actionHtml = `<span style="font-size:7px; color:var(--text-muted);">Oczekuje</span>`;
            let cycleBadge = `<span class="badge-cykl">PŚ</span>`;
            if (event.cycle === 'PK') cycleBadge = `<span class="badge-pk">PK</span>`;
            if (event.cycle === 'FC') cycleBadge = `<span class="badge-fc">FC</span>`;
            if (event.cycle === 'TCS') cycleBadge = `<span class="badge-cykl" style="background:rgba(139,92,246,.2); color:#c084fc;">TCS</span>`;
            if (event.cycle === 'MK') cycleBadge = `<span class="badge-nat">MK</span>`;
            if (event.type === 'team') cycleBadge += ` <span class="badge-team">Team</span>`;
            tr.innerHTML = `<td><span>${event.flag || '📍'}</span> <strong>${event.city}</strong></td><td>${cycleBadge}</td><td>${event.hill}</td><td>${actionHtml}</td>`;
            tbody.appendChild(tr);
        });
    }

    openArchivedResultsModal(index) {
        const ev = this.calendar[index];
        if (!ev) return;
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        if (ev.status === "cancelled") {
            content.innerHTML = `<div class="modal-title">🚫 Konkurs Odwołany: ${ev.flag || ''} ${ev.city} (${ev.hill})</div><div class="modal-text">Konkurs odwołany przez jury. Brak punktów.</div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>`;
            modal.classList.add("show");
            return;
        }
        const isTeam = ev.type === 'team';
        let rowsHtml = "";
        (ev.results || []).forEach((res, i) => {
            if (isTeam) {
                rowsHtml += `<div style="padding:6px 0; border-bottom:1px solid rgba(51,65,85,.3); font-size:8px;"><div style="display:flex; justify-content:space-between; align-items:flex-start;"><div style="flex:1;"><strong>${i + 1}. ${res.flag || ''} ${res.name}</strong><div style="margin-top:3px; color:var(--text-muted); font-size:7px; line-height:1.4;">${res.distance || '-'}</div></div><span style="font-weight:800; color:var(--accent-blue-light); white-space:nowrap; margin-left:8px;">${res.totalScore} pkt</span></div></div>`;
            } else {
                rowsHtml += `<div style="display:grid; grid-template-columns: 24px 1fr 50px 50px; padding:4px 0; border-bottom:1px solid rgba(51,65,85,.3); font-size:8px; align-items:center;"><span style="font-weight:800;">${i + 1}.</span><span>${res.flag || ''} ${res.name}</span><span style="color:var(--text-muted);">${res.distance || '-'}</span><span style="text-align:right; font-weight:800; color:var(--accent-blue-light);">${res.totalScore} pkt</span></div>`;
            }
        });
        content.innerHTML = `<div class="modal-title">🏆 Wyniki: ${ev.flag || ''} ${ev.city} (${ev.hill}) [${ev.cycle}]${isTeam ? ' · Drużynowy' : ''}</div><div class="modal-text">Oficjalne końcowe rezultaty.</div><div style="max-height: 45vh; overflow-y: auto; margin-bottom: 8px; background:var(--bg-input); padding:6px; border-radius:5px;">${!isTeam ? `<div style="display:grid; grid-template-columns: 24px 1fr 50px 50px; padding-bottom:4px; border-bottom:1px solid var(--border-color); font-size:7px; font-weight:800; color:var(--text-muted);"><span>#</span><span>Skoczek</span><span>Odległość</span><span style="text-align:right;">Nota</span></div>` : ''}${rowsHtml}</div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>`;
        modal.classList.add("show");
    }

    openJumperHistoryModal(jumperId) {
        const jumper = this.jumpers.find(j => j.id === jumperId);
        if (!jumper) return;
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        const chars = jumper.chars || this.getJumperCharacteristics(jumper.name);
        const pb = jumper.personalBest ? jumper.personalBest.toFixed(1) : "Brak";
        const genTag = jumper.generated ? `<span class="generated-tag">SKOCZEK WYGENEROWANY</span>` : "";
        let historyRows = "";
        if (!jumper.history || jumper.history.length === 0) historyRows = `<div style="text-align:center; padding: 10px; color:var(--text-muted); font-size:8px;">Brak ukończonych konkursów.</div>`;
        else {
            jumper.history.forEach(h => {
                const ptsDisplay = h.points > 0 ? `+${h.points} pkt` : "0 pkt";
                const cycleColor = h.cycle === 'FC' ? 'var(--fc-color-light)' : (h.cycle === 'PK' ? 'var(--warning-light)' : 'var(--accent-blue-light)');
                historyRows += `<div style="display:grid; grid-template-columns: 24px 1fr 50px 50px; padding:4px 0; border-bottom:1px solid rgba(51,65,85,.3); font-size:8px; align-items:center;"><span style="font-weight:800; color:${cycleColor};">${h.rank}.</span><span>${h.flag || ''} <strong>${h.city}</strong> (${h.cycle})</span><span style="color:var(--text-muted); text-align:right;">${h.rank}.</span><span style="text-align:right; font-weight:800; color:${h.points > 0 ? 'var(--success-light)' : 'var(--text-muted)'};">${ptsDisplay}</span></div>`;
            });
        }
        let injuryInfo = "";
        if (jumper.injuryWeeks > 0 && jumper.injuryName) injuryInfo = `<div style="margin-top:4px; color:var(--danger); font-weight:700;">🏥 ${jumper.injuryName} (${jumper.injurySeverity || '?'}) · pauza ${jumper.injuryWeeks} kon.</div>`;
        let retiredInfo = "";
        if (jumper.retired) retiredInfo = `<div style="margin-top:4px; color:var(--danger); font-weight:700;">🏁 Zakończył karierę (${jumper.age} lat): ${jumper.retirementReason || "—"}</div>`;
        content.innerHTML = `<div class="modal-title">📊 ${jumper.flag} ${jumper.name}${genTag}</div><div class="modal-text" style="margin-bottom:6px;">Wiek: ${jumper.age || "?"} · Skill: ${jumper.skillBase} · Forma: ${(jumper.form * 100).toFixed(0)}%${injuryInfo}${retiredInfo}</div><div style="background: rgba(37,99,235,0.08); border: 1px solid rgba(59,130,246,0.25); border-radius: 5px; padding: 5px 7px; margin-bottom: 6px; font-size: 7.5px;"><div style="display:flex; justify-content:space-between; margin-bottom: 3px; border-bottom:1px solid rgba(59,130,246,0.15); padding-bottom:3px;"><span>🚀 <strong style="color:var(--accent-blue-light);">Rekord życiowy:</strong></span><strong style="color:var(--warning-light);">${pb} m</strong></div><div style="margin-bottom: 2px;">✅ <strong style="color:var(--success-light);">Zalety:</strong> ${chars.pos}</div><div>❌ <strong style="color:var(--danger);">Wady:</strong> ${chars.neg}</div></div><div style="font-size: 8px; font-weight: 800; margin-bottom: 4px; color:var(--text-muted);">HISTORIA:</div><div style="max-height: 30vh; overflow-y: auto; margin-bottom: 8px; background:var(--bg-input); padding:6px; border-radius:5px;"><div style="display:grid; grid-template-columns: 24px 1fr 50px 50px; padding-bottom:4px; border-bottom:1px solid var(--border-color); font-size:7px; font-weight:800; color:var(--text-muted);"><span>Poz</span><span>Konkurs</span><span style="text-align:right;">Lokata</span><span style="text-align:right;">Pkt</span></div>${historyRows}</div><div style="font-size:8px; color:var(--text-muted); margin-bottom: 6px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:4px;"><span>PŚ: <strong style="color:var(--accent-blue-light);">${jumper.pointsWC}</strong></span><span>PK: <strong style="color:var(--warning-light);">${jumper.pointsPK}</strong></span><span>FC: <strong style="color:var(--fc-color-light);">${jumper.pointsFC}</strong></span></div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>`;
        modal.classList.add("show");
    }

    closeGeneralModal() {
        const modal = document.getElementById("general-modal");
        if (modal) modal.classList.remove("show");
    }

    openFilterModal() {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        const countryMap = {};
        this.jumpers.filter(j => !j.retired).forEach(j => {
            if (!countryMap[j.countryName]) countryMap[j.countryName] = { flag: j.flag, count: 0, activeCount: 0 };
            countryMap[j.countryName].count++;
            if (j.active && j.injuryWeeks === 0) countryMap[j.countryName].activeCount++;
        });
        const countries = Object.keys(countryMap).sort((a, b) => a.localeCompare(b));
        let cardsHtml = "";
        countries.forEach(c => {
            const data = countryMap[c];
            const isSelected = this.activeStandingsFilter === c;
            cardsHtml += `<div class="filter-country-card ${isSelected ? 'selected' : ''}" onclick="app.setFilter('${c}')">
                <div class="filter-country-flag">${data.flag}</div>
                <div class="filter-country-info">
                    <div class="filter-country-name">${c}</div>
                    <div class="filter-country-count">${data.count} skoczków · ${data.activeCount} PŚ</div>
                </div>
            </div>`;
        });
        const allActive = !this.activeStandingsFilter;
        content.innerHTML = `
            <div class="filter-modal-header">
                <div class="filter-modal-title">🌍 Filtruj po kraju</div>
                <button class="filter-modal-close" onclick="app.closeGeneralModal()">✕</button>
            </div>
            <button class="filter-clear-btn ${allActive ? 'active' : ''}" onclick="app.setFilter(null)">${allActive ? '✓ ' : ''}Wszystkie kraje</button>
            <div class="filter-countries-grid">${cardsHtml}</div>
        `;
        modal.classList.add("show");
    }

    setFilter(countryName) {
        this.activeStandingsFilter = countryName;
        this.saveGame();
        this.closeGeneralModal();
        this.renderStandings();
    }

    clearFilter() {
        this.activeStandingsFilter = null;
        this.saveGame();
        this.renderStandings();
    }

    updateHomeCard() {
        if (!this.isSeasonFinished()) {
            const currentStatus = this.calendar[this.activeCompetitionIndex]?.status;
            if (currentStatus !== "pending") this.findNextPendingEvent();
        }
        const currentEv = this.calendar[this.activeCompetitionIndex];
        const title = this.getElement("home-event-title");
        const name = this.getElement("home-event-name");
        const desc = this.getElement("home-event-desc");
        const button = this.getElement("home-main-btn");
        const hill = this.getElement("home-hill");
        const cycle = this.getElement("home-cycle");
        const weather = this.getElement("home-weather");

        if (this.isSeasonFinished()) {
            if (title) title.innerHTML = `<span>🏁</span><span>Koniec sezonu ${this.seasonLabel}</span>`;
            if (name) name.innerText = "Wszystkie konkursy rozegrane";
            if (desc) desc.innerText = "Przejdź do kolejnego sezonu.";
            if (button) { button.innerText = "▶ PRZEJDŹ DO KOLEJNEGO SEZONU"; button.disabled = false; button.onclick = () => this.processEndOfSeason(); }
            if (hill) hill.innerText = "—";
            if (cycle) cycle.innerText = "Koniec";
            if (weather) weather.innerText = "—";
            return;
        }
        if (!currentEv || currentEv.status === "finished" || currentEv.status === "cancelled") {
            if (title) title.innerHTML = `<span>🏆</span><span>Koniec Sezonu</span>`;
            if (name) name.innerText = "Wszystkie konkursy rozegrane";
            if (desc) desc.innerText = "Sprawdź klasyfikację generalną.";
            if (button) { button.innerText = "ZAWODY ZAKOŃCZONE"; button.disabled = true; button.onclick = () => this.startCompetition(); }
            if (hill) hill.innerText = "—";
            if (cycle) cycle.innerText = "Koniec";
            if (weather) weather.innerText = "—";
            return;
        }
        const isTeam = currentEv.type === 'team';
        if (title) title.innerHTML = `<span>${currentEv.flag || '📍'}</span><span>${currentEv.city} · ${currentEv.hill}</span>`;
        if (desc) desc.innerText = isTeam ? "Konkurs Drużynowy · 2 serie (top 8 do finału)" : `Cykl: ${currentEv.cycle} · Kwalifikacje + Finał`;
        if (button) { button.innerText = "▶ ROZPOCZNIJ ZAWODY NA ŻYWO"; button.disabled = false; button.onclick = () => this.startCompetition(); }
        if (hill) hill.innerText = currentEv.hill;
        if (cycle) cycle.innerText = isTeam ? "PŚ Drużynowy" : `${currentEv.cycle} Indywidualny`;
        if (weather) weather.innerText = currentEv.weatherName || "☀️ Stabilne";
    }

    // ===== POWOŁANIA KADROWE =====
    renderSquadsManagement() {
        const container = this.getElement("squads-container");
        if (!container) return;
        container.innerHTML = "";
        const countries = {};
        this.jumpers.filter(j => !j.retired).forEach(j => {
            if (!countries[j.country]) countries[j.country] = [];
            countries[j.country].push(j);
        });
        Object.keys(countries).forEach(country => {
            const list = countries[country];
            const activeCount = list.filter(j => j.active && j.injuryWeeks === 0).length;
            const pkCount = list.filter(j => j.squadPK && j.injuryWeeks === 0).length;
            const fcCount = list.filter(j => j.squadFC && j.injuryWeeks === 0).length;
            const teamCount = list.filter(j => j.squadTeam && j.injuryWeeks === 0).length;
            if (this.openCountriesState[country] === undefined) this.openCountriesState[country] = country.includes("Polska");
            const isOpen = this.openCountriesState[country];
            const accordion = document.createElement("div");
            accordion.className = `country-accordion ${isOpen ? "open" : ""}`;
            const header = document.createElement("div");
            header.className = "country-accordion-header";
            header.onclick = () => { this.openCountriesState[country] = !this.openCountriesState[country]; this.renderSquadsManagement(); };
            header.innerHTML = `<div class="country-title-area"><span>${country}</span></div><div class="country-meta-badges"><span class="country-count">PŚ: ${activeCount} · PK: ${pkCount} · FC: ${fcCount} · Team: <strong style="color:${teamCount >= 4 ? 'var(--success-light)' : 'var(--danger)'};">${teamCount}/4</strong></span><span class="accordion-arrow">▼</span></div>`;
            accordion.appendChild(header);
            const body = document.createElement("div");
            body.className = "country-accordion-body";
            body.insertAdjacentHTML("afterbegin", this.coachBadge(country));
            list.forEach(jumper => {
                let formIcon = jumper.form > 1.08 ? "🔥" : (jumper.form < 0.92 ? "🌧️" : "☀️");
                let injuryText;
                if (jumper.injuryWeeks > 0) {
                    const sevColor = jumper.injurySeverity === "poważna" ? "var(--danger)" : (jumper.injurySeverity === "średnia" ? "var(--warning-light)" : "var(--text-muted)");
                    injuryText = `<span style="color:${sevColor}; font-weight:800;">🏥 ${jumper.injuryName || "Kontuzja"} (${jumper.injurySeverity || "?"}) · pauza ${jumper.injuryWeeks} kon.</span>`;
                } else injuryText = `Wiek: ${jumper.age || "?"} · Skill: ${jumper.skillBase} · PB: ${jumper.personalBest ? jumper.personalBest.toFixed(1) : '-'}m`;
                const item = document.createElement("div");
                item.className = "jumper-list-item";
                item.innerHTML = `<div class="jumper-left" onclick="app.openJumperHistoryModal(${jumper.id})"><span class="jumper-number">#${jumper.id}</span><div class="jumper-meta-info"><span class="jumper-name-text">${formIcon} ${jumper.name}</span><span class="jumper-pot-text">${injuryText}</span></div></div><div class="jumper-toggles-group"><span class="toggle-switch ${jumper.active && jumper.injuryWeeks === 0 ? "toggle-on" : "toggle-off"}" onclick="app.toggleJumperActive(${jumper.id}, event)">${jumper.injuryWeeks > 0 ? "🏥" : "PŚ"}</span><span class="toggle-switch toggle-pk ${jumper.squadPK && jumper.injuryWeeks === 0 ? "toggle-on" : "toggle-off"}" onclick="app.toggleJumperPK(${jumper.id}, event)">PK</span><span class="toggle-switch toggle-fc ${jumper.squadFC && jumper.injuryWeeks === 0 ? "toggle-on" : "toggle-off"}" onclick="app.toggleJumperFC(${jumper.id}, event)">FC</span><span class="toggle-switch toggle-team ${jumper.squadTeam && jumper.injuryWeeks === 0 ? "toggle-on" : "toggle-off"}" onclick="app.toggleJumperTeam(${jumper.id}, event)">Team</span></div>`;
                body.appendChild(item);
            });
            accordion.appendChild(body);
            container.appendChild(accordion);
        });
    }

    toggleJumperActive(id, event) {
        if(event) event.stopPropagation();
        const jumper = this.jumpers.find(item => item.id === id);
        if (!jumper || jumper.retired || jumper.injuryWeeks > 0) {
            if (jumper && jumper.injuryWeeks > 0) this.showToast("Zawodnik jest kontuzjowany!", "error");
            if (jumper && jumper.retired) this.showToast("Zawodnik zakończył karierę!", "error");
            return;
        }
        jumper.active = !jumper.active;
        this.renderSquadsManagement();
        this.updateHomeStats();
        this.saveGame();
    }
    toggleJumperPK(id, event) {
        if(event) event.stopPropagation();
        const jumper = this.jumpers.find(item => item.id === id);
        if (!jumper || jumper.retired || jumper.injuryWeeks > 0) return;
        jumper.squadPK = !jumper.squadPK;
        this.renderSquadsManagement();
        this.saveGame();
    }
    toggleJumperFC(id, event) {
        if(event) event.stopPropagation();
        const jumper = this.jumpers.find(item => item.id === id);
        if (!jumper || jumper.retired || jumper.injuryWeeks > 0) return;
        jumper.squadFC = !jumper.squadFC;
        this.renderSquadsManagement();
        this.saveGame();
    }
    toggleJumperTeam(id, event) {
        if(event) event.stopPropagation();
        const jumper = this.jumpers.find(item => item.id === id);
        if (!jumper || jumper.retired || jumper.injuryWeeks > 0) return;
        jumper.squadTeam = !jumper.squadTeam;
        this.renderSquadsManagement();
        this.saveGame();
    }

    // ===== MISTRZOSTWA KRAJU =====
    getCountriesWithAtLeastTwoJumpers() {
        const counts = {};
        this.jumpers.forEach(j => {
            if (!j.retired && !j.injuryWeeks) {
                if (!counts[j.countryName]) counts[j.countryName] = { flag: j.flag, count: 0 };
                counts[j.countryName].count++;
            }
        });
        return Object.keys(counts).filter(c => counts[c].count >= 2).map(c => ({ name: c, flag: counts[c].flag, count: counts[c].count }));
    }

    getHillsForCountry(countryName) {
        const ownHills = this.availableHillsPool.filter(h => h.country === countryName);
        if (ownHills.length > 0) return { hills: ownHills, hasOwn: true };
        return { hills: [...this.availableHillsPool], hasOwn: false };
    }

    openNationalChampionshipsModal() {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        const countries = this.getCountriesWithAtLeastTwoJumpers();
        if (countries.length === 0) { this.showToast("Brak krajów z min. 2 zdrowymi skoczkami!", "error"); return; }
        let countryButtons = countries.map(c => {
            const playedZima = this.nationalChampionshipsPlayed[`${c.name}_zima`];
            const playedLato = this.nationalChampionshipsPlayed[`${c.name}_lato`];
            return `<div style="margin-bottom:6px; padding:6px; background:var(--bg-input); border-radius:5px; border:1px solid var(--border-color);">
                <div style="font-weight:800; font-size:9px; margin-bottom:4px;">${c.flag} ${c.name} (${c.count} skoczków)</div>
                <div style="display:grid; grid-template-columns:1fr 1fr; gap:4px;">
                    <button class="nat-champ-btn ${playedZima ? 'played' : ''}" onclick="app.startNationalChampionship('${c.name}', 'zima')" ${playedZima ? 'disabled' : ''}>${playedZima ? '✅ Zima' : '❄️ Zima'}</button>
                    <button class="nat-champ-btn ${playedLato ? 'played' : ''}" onclick="app.startNationalChampionship('${c.name}', 'lato')" ${playedLato ? 'disabled' : ''}>${playedLato ? '✅ Lato' : '☀️ Lato'}</button>
                </div>
            </div>`;
        }).join("");
        content.innerHTML = `<div class="modal-title">🏆 Mistrzostwa Kraju</div>
            <div class="modal-text">Wybierz kraj i porę roku. Raz zima, raz lato na sezon. Min. 2 zdrowych skoczków.</div>
            <div style="max-height:50vh; overflow-y:auto; margin-bottom:8px;">${countryButtons}</div>
            <div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>`;
        modal.classList.add("show");
    }

    startNationalChampionship(countryName, seasonType) {
        const key = `${countryName}_${seasonType}`;
        if (this.nationalChampionshipsPlayed[key]) { this.showToast(`Mistrzostwa ${countryName} (${seasonType}) już rozegrane!`, "error"); return; }
        const jumpers = this.jumpers.filter(j => j.countryName === countryName && !j.retired && j.injuryWeeks === 0);
        if (jumpers.length < 2) { this.showToast(`Potrzebujesz min. 2 zdrowych skoczków z ${countryName}!`, "error"); return; }
        const result = this.getHillsForCountry(countryName);
        const hills = result.hills; const hasOwn = result.hasOwn;
        if (hills.length === 0) { this.showToast(`Brak skoczni w bazie!`, "error"); return; }
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        let sortedHills = [...hills];
        if (hasOwn) sortedHills.sort((a, b) => (a.country === countryName ? -1 : 1) - (b.country === countryName ? -1 : 1));
        let hillButtons = sortedHills.map(h => {
            const isForeign = h.country !== countryName;
            const hostInfo = isForeign ? `<span class="hill-host-country">(gospodarz: ${h.country})</span>` : "";
            return `<div class="hill-choice-item" onclick="app.confirmNationalChampionship('${countryName}', '${seasonType}', ${h.id})"><span>${h.flag} <strong>${h.city}</strong> (${h.hill})${hostInfo}</span><span style="font-size:7px; color:var(--text-muted);">${h.cycle} · HS ${h.hs}</span></div>`;
        }).join("");
        let headerInfo = hasOwn ? `🏔️ Skocznie w kraju <strong>${countryName}</strong>:` : `🌍 Kraj <strong>${countryName}</strong> nie ma własnej skoczni – wybierz dowolną z bazy:`;
        content.innerHTML = `<div class="modal-title">🏆 Mistrzostwa ${countryName} – ${seasonType === 'zima' ? '❄️ Zima' : '☀️ Lato'}</div>
            <div class="modal-text">${headerInfo}</div>
            <div class="hill-choice-list">${hillButtons}</div>
            <div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ANULUJ</button></div>`;
        modal.classList.add("show");
    }

    confirmNationalChampionship(countryName, seasonType, hillId) {
        const hill = this.availableHillsPool.find(h => h.id === hillId);
        if (!hill) return;
        const jumpers = this.jumpers.filter(j => j.countryName === countryName && !j.retired && j.injuryWeeks === 0);
        if (jumpers.length < 2) { this.showToast(`Potrzebujesz min. 2 zdrowych skoczków z ${countryName}!`, "error"); return; }
        const key = `${countryName}_${seasonType}`;
        const eventId = this.calendar.length + 1000;
        const newEvent = {
            id: eventId, city: hill.city, flag: hill.flag, country: countryName, cycle: "MK", type: "individual",
            hill: hill.hill, hs: hill.hs, defaultGate: hill.defaultGate || 12, status: "pending", results: [],
            isNationalChampionship: true, nationalCountry: countryName, nationalSeason: seasonType
        };
        this.calendar.push(newEvent);
        this.nationalChampionshipsPlayed[key] = true;
        this.saveGame();
        this.closeGeneralModal();
        const idx = this.calendar.length - 1;
        this.startNationalChampionshipCompetition(idx, jumpers, newEvent);
    }

    startNationalChampionshipCompetition(eventIndex, jumpers, event) {
        this.activeCompetitionIndex = eventIndex;
        this.generateJury();
        this.currentIndex = 0;
        this.assignWeatherProfile(event.city);
        this.updateWindConditions(true);
        this.recentLandings = []; this.gateCooldown = 0; this.manualGateLock = 0;
        this.phase = "ROUND1";
        let list = jumpers.map(j => ({
            id: j.id, name: j.name, pureName: j.name, country: j.country, countryName: j.countryName,
            flag: j.flag, isTeamEntry: false, skillBase: j.skillBase, form: j.form,
            distance: "-", round1Distance: "-", round1Score: 0, wind: "+0.0 pkt", comp: "+0.0 pkt",
            roundScore: 0, totalScore: 0, notes: Array(5).fill({val: "18.0", flag: "🏳️"}), rank: "-",
            rankingPoints: j.pointsWC || 0
        }));
        list.sort((a,b) => a.rankingPoints - b.rankingPoints);
        this.currentList = list;
        this.baseGate = this.chooseBaseGate(event, this.currentList);
        this.currentGate = this.baseGate;

        const button = this.getElement("btn-next-jump");
        if (button) { button.disabled = false; button.innerText = "PUŚĆ KOLEJNEGO SKOCZKA"; }
        const simBtn = this.getElement("btn-simulate-series");
        if (simBtn) simBtn.style.display = "flex";
        const status = this.getElement("competition-status-badge");
        if (status) { status.innerText = "1. Seria (MK)"; status.style.color = "var(--warning)"; }
        const hillBadge = this.getElement("live-hill-display");
        if (hillBadge) hillBadge.innerText = `${event.city} · ${event.hill} [MK ${event.nationalSeason === 'zima' ? 'Zima' : 'Lato'}] (Belka: ${this.baseGate})`;
        event.weatherName = this.currentWeatherProfile.name;
        this.saveGame();
        this.switchTab("live", document.querySelectorAll(".nav-item")[1]);
        this.updateLiveInterface();
        this.showToast(`🏆 Mistrzostwa ${event.nationalCountry} – ${event.nationalSeason}!`, "success");
    }

    // ===== KONKURS =====
    startCompetition(index = -1) {
        if (this.isSeasonFinished()) { this.processEndOfSeason(); return; }

        if (index === -1) {
            const currentStatus = this.calendar[this.activeCompetitionIndex]?.status;
            if (currentStatus === "finished" || currentStatus === "cancelled") this.findNextPendingEvent();
            if (this.activeCompetitionIndex >= this.calendar.length || this.calendar[this.activeCompetitionIndex]?.status !== "pending") this.findNextPendingEvent();
        } else this.activeCompetitionIndex = index;

        const currentEv = this.calendar[this.activeCompetitionIndex];
        if (!currentEv || currentEv.status === "finished" || currentEv.status === "cancelled") return;
        if (currentEv.isNationalChampionship) {
            const jumpers = this.jumpers.filter(j => j.countryName === currentEv.nationalCountry && !j.retired && j.injuryWeeks === 0);
            if (jumpers.length < 2) { this.showToast(`Potrzebujesz min. 2 zdrowych skoczków z ${currentEv.nationalCountry}!`, "error"); return; }
            this.startNationalChampionshipCompetition(this.activeCompetitionIndex, jumpers, currentEv);
            return;
        }
        this.jumpers.forEach(j => {
            if (j.injuryWeeks > 0) {
                j.injuryWeeks--;
                if (j.injuryWeeks <= 0) { j.injuryWeeks = 0; j.injuryName = null; j.injurySeverity = null; }
            }
        });
        const isTeamEvent = currentEv.type === 'team';
        const isPK = currentEv.cycle === 'PK';
        const isFC = currentEv.cycle === 'FC';
        if (isTeamEvent) {
            const countryGroups = {};
            this.jumpers.forEach(j => {
                if (j.squadTeam && !j.retired && j.injuryWeeks === 0) {
                    if (!countryGroups[j.country]) countryGroups[j.country] = [];
                    countryGroups[j.country].push(j);
                }
            });
            let teamsReady = Object.values(countryGroups).filter(g => g.length >= 4).length;
            if (teamsReady < 2) {
                this.showToast("Potrzebne są min. 2 drużyny po 4 zdrowych skoczków w Team!", "error");
                this.switchTab("squads", document.querySelectorAll(".nav-item")[2]);
                return;
            }
        } else {
            const activePool = this.jumpers.filter(j => {
                if (j.retired || j.injuryWeeks > 0) return false;
                if (isFC) return j.squadFC;
                if (isPK) return j.squadPK;
                return j.active;
            });
            if (activePool.length === 0) {
                this.showToast(`Brak zdrowych skoczków w cyklu ${currentEv.cycle}!`, "error");
                this.switchTab("squads", document.querySelectorAll(".nav-item")[2]);
                return;
            }
        }
        // STABILNA FORMA - drobny dryf w stronę bazy przed każdym konkursem
        this.jumpers.forEach(j => {
            if (!j.retired && j.injuryWeeks === 0) {
                const drift = ((j.formBase || 1.0) - j.form) * 0.08;
                const noise = (Math.random() - 0.5) * 0.015;
                j.form = Math.max(0.78, Math.min(1.22, (j.form || 1.0) + drift + noise));
            }
        });
        this.generateJury();
        this.currentIndex = 0;
        this.assignWeatherProfile(currentEv.city);
        this.updateWindConditions(true);
        this.recentLandings = []; this.gateCooldown = 0; this.manualGateLock = 0;
        if (isTeamEvent) {
            this.phase = "ROUND1";
            let teamList = [];
            const countryGroups = {};
            this.jumpers.forEach(j => {
                if (j.squadTeam && !j.retired && j.injuryWeeks === 0) {
                    if (!countryGroups[j.country]) countryGroups[j.country] = [];
                    countryGroups[j.country].push(j);
                }
            });
            Object.keys(countryGroups).forEach(country => {
                let groupJumpers = countryGroups[country];
                if (groupJumpers.length >= 4) {
                    for (let roundGroup = 0; roundGroup < 4; roundGroup++) {
                        let jumper = groupJumpers[roundGroup];
                        if (jumper) {
                            teamList.push({
                                id: jumper.id, name: `${jumper.countryName} (Grupa ${roundGroup + 1})`,
                                realJumpName: jumper.name, pureName: jumper.name,
                                country: jumper.country, countryName: jumper.countryName, flag: jumper.flag,
                                isTeamEntry: true, groupIndex: roundGroup + 1,
                                skillBase: jumper.skillBase, form: jumper.form,
                                distance: "-", round1Distance: "-", wind: "+0.0 pkt", comp: "+0.0 pkt",
                                roundScore: 0, totalScore: 0, notes: Array(5).fill({val: "18.0", flag: "🏳️"}), rank: "-"
                            });
                        }
                    }
                }
            });
            teamList.sort((a,b) => a.groupIndex - b.groupIndex);
            this.currentList = teamList;
        } else {
            this.phase = "QUAL";
            let activePool = this.jumpers.filter(j => {
                if (j.retired || j.injuryWeeks > 0) return false;
                if (isFC) return j.squadFC;
                if (isPK) return j.squadPK;
                return j.active;
            });
            this.currentList = activePool.map(jumper => ({
                id: jumper.id, name: jumper.name, pureName: jumper.name,
                country: jumper.country, countryName: jumper.countryName, flag: jumper.flag,
                isTeamEntry: false, skillBase: jumper.skillBase, form: jumper.form,
                distance: "-", round1Distance: "-", round1Score: 0, wind: "+0.0 pkt", comp: "+0.0 pkt",
                roundScore: 0, totalScore: 0, notes: Array(5).fill({val: "18.0", flag: "🏳️"}), rank: "-",
                rankingPoints: isFC ? (jumper.pointsFC || 0) : (isPK ? (jumper.pointsPK || 0) : (jumper.pointsWC || 0))
            }));
            this.currentList.sort((a, b) => a.rankingPoints - b.rankingPoints);
        }
        this.baseGate = this.chooseBaseGate(currentEv, this.currentList);
        this.currentGate = this.baseGate;

        const button = this.getElement("btn-next-jump");
        if (button) { button.disabled = false; button.innerText = "PUŚĆ KOLEJNEGO SKOCZKA"; }
        const simBtn = this.getElement("btn-simulate-series");
        if (simBtn) simBtn.style.display = "flex";
        const status = this.getElement("competition-status-badge");
        if (status) { status.innerText = isTeamEvent ? "1. Seria Drużynowa" : "Trwa runda"; status.style.color = "var(--warning)"; }
        const hillBadge = this.getElement("live-hill-display");
        if (hillBadge) hillBadge.innerText = `${currentEv.city} · ${currentEv.hill} [${currentEv.cycle}] (Belka: ${this.baseGate})`;
        currentEv.weatherName = this.currentWeatherProfile.name;
        this.saveGame();
        this.switchTab("live", document.querySelectorAll(".nav-item")[1]);
        this.updateLiveInterface();
        this.showToast(`🏁 Start (${currentEv.cycle}) w ${currentEv.city}! Belka: ${this.baseGate}`, "success");
    }

    assignWeatherProfile(cityName) {
        // STABILNIEJSZE WARUNKI - mniejsza zmienność, mniejszy max wiatr
        const isWindyHill = cityName.includes("Ruka") || cityName.includes("Oslo") || cityName.includes("Willingen");
        const profiles = isWindyHill ? [
            { name: "☀️ Stabilne warunki", volatility: 0.10, maxWind: 1.2 },
            { name: "🌤️ Zmienne warunki", volatility: 0.30, maxWind: 2.8 },
            { name: "💨 Silny wiatr", volatility: 0.60, maxWind: 4.5 }
        ] : [
            { name: "☀️ Stabilne warunki", volatility: 0.05, maxWind: 0.7 },
            { name: "🌤️ Lekki wiatr", volatility: 0.18, maxWind: 1.8 },
            { name: "💨 Zmienne warunki", volatility: 0.40, maxWind: 3.2 }
        ];
        this.currentWeatherProfile = profiles[Math.floor(Math.random() * profiles.length)];
    }

    generateJury() {
        const flags = ["🇵🇱", "🇳🇴", "🇦🇹", "🇩🇪", "🇸🇮", "🇫🇮", "🇯🇵", "🇨🇭", "🇫🇷", "🇮🇹"];
        this.currentJuryFlags = [];
        for (let i = 0; i < 5; i++) {
            let randomFlag;
            do { randomFlag = flags[Math.floor(Math.random() * flags.length)]; }
            while (this.currentJuryFlags.includes(randomFlag) && flags.length > 5);
            this.currentJuryFlags.push(randomFlag);
        }
    }

    // ===== PARAMETRY SKOCZNI =====
    getHillParams(hs) {
        const K = hs >= 200 ? 200 : Math.round(hs * 0.89);
        const meterValue = hs > 200 ? 1.2 : (hs > 130 ? 1.8 : 2.0);
        const metersPerGate = hs * 0.017;
        const gateFactor = meterValue * metersPerGate;
        return { K, meterValue, metersPerGate, gateFactor };
    }
    getWindMeters(hs, windSpeed) { return windSpeed * hs / 70; }
    // Model odległości zależny od rozmiaru skoczni (mamut HS240: skill 60 ~170 m, 75 ~195 m, 94 ~230 m)
    predictDistance(skillEff, hs, gate, windMeters, flyerBonus = false) {
        const ev = this.calendar[this.activeCompetitionIndex];
        const refGate = (ev && ev.defaultGate) ? ev.defaultGate : 12;
        const P = this.getHillParams(hs);
        const t = Math.max(0, Math.min(1.05, (skillEff - 45) / 55));
        let frac = hs > 200 ? (0.58 + 0.42 * t) : (0.68 + 0.34 * t);
        if (flyerBonus && hs > 200) frac += 0.025;
        return hs * frac + (gate - refGate) * P.metersPerGate + windMeters * 0.9;
    }
    // Automatyczny dobór belki startowej (czołówka ~95% HS, mamuty ~93%)
    chooseBaseGate(ev, pool) {
        const hs = ev.hs || 140;
        const arr = (pool || []).map(j => (j.skillBase || 70) * (j.form || 1)).sort((a, b) => b - a).slice(0, 8);
        const s = arr.length ? arr.reduce((a, b) => a + b, 0) / arr.length : 85;
        const target = hs * (hs > 200 ? 0.93 : 0.95);
        const windM = this.getWindMeters(hs, this.windSpeed);
        let best = ev.defaultGate || 12, bestDiff = Infinity;
        for (let g = 4; g <= 35; g++) {
            const d = Math.abs(this.predictDistance(s, hs, g, windM) - target);
            if (d < bestDiff) { bestDiff = d; best = g; }
        }
        return best;
    }
    // Jury koryguje belkę w trakcie serii
    juryGateCheck() {
        if (this.phase === "END") return;
        if (this.manualGateLock > 0) { this.manualGateLock--; return; }
        if (this.gateCooldown > 0) { this.gateCooldown--; return; }
        const ev = this.calendar[this.activeCompetitionIndex];
        if (!ev) return;
        const hs = ev.hs || 140;
        const recent = (this.recentLandings || []).slice(-3);
        const next = this.currentList[this.currentIndex];
        let change = 0, reason = "";
        if (recent.length >= 2 && recent.reduce((a, b) => a + b, 0) / recent.length > hs * 1.0) { change = -1; reason = "skoki zbyt daleko"; }
        else if (recent.length >= 3 && recent.reduce((a, b) => a + b, 0) / recent.length < hs * 0.80) { change = 1; reason = "skoki zbyt krótkie"; }
        if (change === 0 && next && next.skillBase) {
            const pred = this.predictDistance(next.skillBase * (next.form || 1), hs, this.currentGate, this.getWindMeters(hs, this.windSpeed));
            if (pred > hs * 1.04) { change = -1; reason = "ryzyko lądowania za bulą"; }
        }
        if (change !== 0) {
            const ng = this.currentGate + change;
            if (ng >= 4 && ng <= 35) {
                this.currentGate = ng; this.gateCooldown = 2;
                if (!this._simulating) this.showToast(`⚖️ Jury: belka ${change > 0 ? "w górę" : "w dół"} na ${ng} (${reason})`, "info");
            }
        }
    }
    openGateModal() {
        if (this.phase === "END" || !this.currentList || this.currentList.length === 0) { this.showToast("Belkę można zmieniać podczas konkursu.", "info"); return; }
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        content.innerHTML = `
            <div class="modal-title">🎿 Ustaw belkę</div>
            <div class="modal-text">Aktualna belka: <strong>${this.currentGate}</strong> · startowa: <strong>${this.baseGate}</strong>.<br>Wpisz numer (1–35). Jury nie zmieni belki automatycznie przez kilka kolejnych skoków.</div>
            <input id="gate-input" type="number" min="1" max="35" value="${this.currentGate}" style="width:100%; background:var(--bg-input); color:var(--text-main); border:1px solid var(--border-light); border-radius:6px; padding:10px; font-size:14px; font-weight:800; text-align:center; margin-bottom:8px;">
            <div class="modal-buttons">
                <button class="modal-btn" style="background:var(--accent-blue); color:white;" onclick="app.setGateFromInput()">✅ ZATWIERDŹ</button>
                <button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ANULUJ</button>
            </div>`;
        modal.classList.add("show");
        setTimeout(() => { const i = document.getElementById("gate-input"); if (i) { i.focus(); i.select(); } }, 60);
    }
    setGateFromInput() {
        const input = document.getElementById("gate-input");
        if (!input) return;
        const v = parseInt(input.value, 10);
        if (isNaN(v) || v < 1 || v > 35) { this.showToast("Podaj numer belki od 1 do 35!", "error"); return; }
        this.currentGate = v; this.manualGateLock = 4; this.gateCooldown = 0;
        this.closeGeneralModal(); this.updateLiveInterface(); this.saveGame();
        this.showToast(`🎿 Belka ustawiona na ${v}`, "success");
    }
    changeGate(value) {
        if (this.phase === "END") return;
        this.currentGate = Math.max(1, Math.min(35, this.currentGate + value));
        this.manualGateLock = 4;
        this.updateLiveInterface();
    }
    updateWindConditions(forceNew = false) {
        const volatility = this.currentWeatherProfile.volatility;
        const maxWind = this.currentWeatherProfile.maxWind;
        if (forceNew || Math.random() < volatility) {
            let base = (Math.random() - 0.5) * maxWind;
            if (Math.random() < 0.2) base *= 1.15; // Mniejszy mnożnik podmuchów
            this.windSpeed = Number(Math.max(-5.5, Math.min(5.5, base)).toFixed(1));
        }
        if (this.windSpeed > 0.5) this.windDirectionLabel = "➡️";
        else if (this.windSpeed < -0.5) this.windDirectionLabel = "⬅️";
        else this.windDirectionLabel = ["↗️", "↘️", "➡️", "⬅️"][Math.floor(Math.random() * 4)];
        const indicator = this.getElement("wind-dir-indicator");
        if (indicator) {
            const abs = Math.abs(this.windSpeed).toFixed(1);
            const label = this.windSpeed > 0.15 ? "HEAD" : (this.windSpeed < -0.15 ? "TAIL" : "SIDE");
            indicator.innerText = `${this.windDirectionLabel} ${abs} m/s (${label})`;
            indicator.style.color = this.windSpeed > 0.3 ? "var(--success-light)" : (this.windSpeed < -0.3 ? "var(--danger)" : "#60a5fa");
        }
        this.updateLiveInterface();
    }

    performNextJump() {
        if (this.phase === "END") return;
        if (!this.currentList || this.currentList.length === 0) return;
        if (this.currentIndex >= this.currentList.length) { this.advancePhase(); return; }
        if (Math.random() > 0.35) this.updateWindConditions(false);
        this.executeSingleJumpForIndex(this.currentIndex);
        this.currentIndex++;
        if (this.currentIndex < this.currentList.length) this.juryGateCheck();
        this.saveGame();
        this.updateLiveInterface();
        if (this.currentIndex >= this.currentList.length) {
            const currentEv = this.calendar[this.activeCompetitionIndex];
            const isTeam = currentEv && currentEv.type === 'team';
            const isNat = currentEv && currentEv.isNationalChampionship;
            if (isNat) {
                if (this.phase === "ROUND1") this.finishNationalRoundOne();
                else if (this.phase === "ROUND2") this.finishNationalCompetition();
            } else if (isTeam) {
                if (this.phase === "ROUND1") this.finishTeamRoundOne();
                else this.finishCompetition();
            } else if (this.phase === "ROUND2") this.finishCompetition();
            else {
                const btn = this.getElement("btn-next-jump");
                if (btn) btn.innerText = "PRZEJDŹ DO KOLEJNEJ FAZY";
            }
        }
    }

    simulateRemainingSeries() {
        if (this.phase === "END") return;
        this._simulating = true;
        while (this.currentIndex < this.currentList.length) {
            if (Math.random() > 0.4) this.updateWindConditions(false);
            this.executeSingleJumpForIndex(this.currentIndex);
            this.currentIndex++;
            if (this.currentIndex < this.currentList.length) this.juryGateCheck();
        }
        this._simulating = false;
        this.saveGame();
        this.updateLiveInterface();
        const currentEv = this.calendar[this.activeCompetitionIndex];
        const isTeam = currentEv && currentEv.type === 'team';
        const isNat = currentEv && currentEv.isNationalChampionship;
        if (isNat) {
            if (this.phase === "ROUND1") this.finishNationalRoundOne();
            else if (this.phase === "ROUND2") this.finishNationalCompetition();
        } else if (isTeam) {
            if (this.phase === "ROUND1") this.finishTeamRoundOne();
            else this.finishCompetition();
        } else if (this.phase === "ROUND2") this.finishCompetition();
        else {
            const btn = this.getElement("btn-next-jump");
            if (btn) btn.innerText = "PRZEJDŹ DO KOLEJNEJ FAZY";
        }
        this.showToast("⚡ Symulacja zakończona!", "success");
    }

    cancelCurrentSeries() {
        if (this.phase === "END") return;
        if (this.phase === "QUAL") { this.showToast("⚠️ Nie można odwołać kwalifikacji.", "error"); return; }
        if (this.phase === "ROUND2") {
            this.phase = "ROUND1";
            this.currentIndex = this.currentList.length;
            this.showToast("❌ Odwołano finał – wyniki z 1. serii.", "info");
            this.finishCompetition();
        } else if (this.phase === "ROUND1") this.cancelEntireCompetition();
    }

    cancelEntireCompetition() {
        const currentEv = this.calendar[this.activeCompetitionIndex];
        if (!currentEv) return;
        this.addNews({ cat: "result", source: "FIS Press", flag: "🚫", headline: `Konkurs w ${currentEv.city} odwołany`, lead: "Jury nie widziało szans na uczciwą rywalizację.", body: "Organizatorzy rozważają termin zastępczy. Punkty nie zostaną przyznane." });
        currentEv.status = "cancelled";
        currentEv.results = [];
        this.phase = "END";
        this.findNextPendingEvent();
        const btn = this.getElement("btn-next-jump");
        if (btn) { btn.innerText = "KONKURS ODWOŁANY"; btn.disabled = true; }
        const simBtn = this.getElement("btn-simulate-series");
        if (simBtn) simBtn.style.display = "none";
        const status = this.getElement("competition-status-badge");
        if (status) { status.innerText = "Odwołany"; status.style.color = "var(--danger)"; }
        this.saveGame();
        this.updateLiveInterface();
        this.renderCalendar();
        this.renderStandings();
        this.updateHomeCard();
        this.updateHomeStats();
        this.showToast("🚫 Konkurs odwołany!", "error");
    }

    executeSingleJumpForIndex(idx) {
        const jumper = this.currentList[idx];
        const currentEv = this.calendar[this.activeCompetitionIndex] || this.calendar[0];
        const hsLimit = currentEv.hs || 140;
        const P = this.getHillParams(hsLimit);
        const gateDiff = this.baseGate - this.currentGate;
        const gatePoints = Number((gateDiff * P.gateFactor).toFixed(1));
        const sideFactor = ["↗️","↘️","↖️","↙️"].includes(this.windDirectionLabel) ? (0.6 + Math.random() * 0.2) : 1.0;
        const dirMultiplier = this.windSpeed < 0 ? 1.15 : 1.0;
        const effectiveWindMeters = this.getWindMeters(hsLimit, this.windSpeed) * sideFactor * dirMultiplier;
        const windPointsVal = Number((-effectiveWindMeters * P.meterValue).toFixed(1));
        let effectiveForm = jumper.form;
        const origRef = this.jumpers.find(j => j.id === jumper.id);
        if (origRef) {
            const base = origRef.formBase || 1.0;
            if (base > 1.05) effectiveForm = base + (jumper.form - base) * 0.5;
            else if (base < 0.95) effectiveForm = base + (jumper.form - base) * 0.7;
        }
        const skillEff = jumper.skillBase * effectiveForm;
        const flyers = ["Domen Prevc", "Timi Zajc", "Marius Lindvik", "Stefan Kraft", "Ryōyū Kobayashi", "Halvor Egner Granerud", "Johann André Forfang", "Žiga Jelar"];
        const nm = jumper.realJumpName || jumper.name || "";
        const isFlyer = flyers.some(f => nm.includes(f));
        let rawDist = this.predictDistance(skillEff, hsLimit, this.currentGate, effectiveWindMeters, isFlyer);
        rawDist += (Math.random() + Math.random() - 1) * hsLimit * 0.045;
        let isFall = false;
        const over = rawDist - hsLimit;
        // miękki limit: skoki daleko za HS są "ściskane", upadki tylko przy naprawdę ryzykownych lotach
        if (rawDist > hsLimit * 1.05) rawDist = hsLimit * 1.05 + (rawDist - hsLimit * 1.05) * 0.2;
        const over2 = rawDist - hsLimit * 1.04;
        let fallChance = 0.002;
        if (over2 > 0) fallChance += Math.min(0.10, 0.02 + over2 * 0.01);
        if (Math.abs(this.windSpeed) > 6) fallChance += 0.01;
        if (Math.random() < fallChance) {
            isFall = true;
            
            if (Math.random() < 0.14) {
                const injury = this.pickRandomInjury();
                const originalJumper = this.jumpers.find(j => j.id === jumper.id);
                if (originalJumper) {
                    originalJumper.injuryWeeks = injury.weeks;
                    originalJumper.injuryName = injury.name;
                    originalJumper.injurySeverity = injury.severity;
                    this.showToast(`🏥 ${jumper.realJumpName || jumper.name}: ${injury.name} (${injury.severity}) – pauza ${injury.weeks} kon.!`, "error");
                    this.addInjuryNews(jumper.realJumpName || jumper.name, jumper.flag, injury);
                }
            }
        }
        rawDist = Math.max(hsLimit * 0.45, rawDist);
        const distVal = Math.round(rawDist * 2) / 2;
        const originalJumperRef = this.jumpers.find(j => j.id === jumper.id);
        if (!isFall && originalJumperRef && (!originalJumperRef.personalBest || distVal > originalJumperRef.personalBest)) originalJumperRef.personalBest = distVal;
        if (!this.recentLandings) this.recentLandings = [];
        if (!isFall) { this.recentLandings.push(distVal); if (this.recentLandings.length > 6) this.recentLandings.shift(); }
        const notes = [];
        let styleBonus = jumper.skillBase > 85 ? 1.0 : (jumper.skillBase > 75 ? 0.5 : 0.0);
        if (isFall) styleBonus = -9.0;
        for (let i = 0; i < 5; i++) {
            let baseStep = 18.0 + styleBonus + ((Math.floor(Math.random() * 5) - 2) * 0.5);
            if (isFall) baseStep = 8.0 + (Math.floor(Math.random() * 5) * 0.5);
            notes.push({ val: Math.max(3.0, Math.min(20.0, baseStep)).toFixed(1), flag: this.currentJuryFlags[i] });
        }
        const sortedNotes = notes.map(n => Number(n.val)).sort((a,b) => a-b);
        const judgesSum = sortedNotes[1] + sortedNotes[2] + sortedNotes[3];
        const distancePoints = (distVal - P.K) * P.meterValue;
        const finalJumpScore = Number((60 + distancePoints + judgesSum + windPointsVal + gatePoints).toFixed(1));
        jumper.distance = `${distVal.toFixed(1)} m${isFall ? " 💥" : ""}`;
        if (this.phase === "ROUND1" || this.phase === "QUAL") jumper.round1Distance = jumper.distance;
        jumper.wind = `${windPointsVal >= 0 ? "+" : ""}${windPointsVal.toFixed(1)} pkt`;
        jumper.comp = `${gatePoints >= 0 ? "+" : ""}${gatePoints.toFixed(1)} pkt`;
        jumper.notes = notes;
        jumper.roundScore = finalJumpScore;
        if (this.phase === "ROUND2") jumper.totalScore = Number((Number(jumper.round1Score || 0) + finalJumpScore).toFixed(1));
        else jumper.totalScore = finalJumpScore;
    }
    advancePhase() {
        const currentEv = this.calendar[this.activeCompetitionIndex];
        const isTeam = currentEv && currentEv.type === 'team';
        const isNat = currentEv && currentEv.isNationalChampionship;
        if (isNat) {
            if (this.phase === "ROUND1") this.finishNationalRoundOne();
            else if (this.phase === "ROUND2") this.finishNationalCompetition();
            return;
        }
        if (isTeam) {
            if (this.phase === "ROUND1") this.finishTeamRoundOne();
            else this.finishCompetition();
            return;
        }
        if (this.phase === "QUAL") this.finishQualification();
        else if (this.phase === "ROUND1") this.finishRoundOne();
    }

    finishNationalRoundOne() {
        this.currentList.sort((a,b) => Number(b.totalScore) - Number(a.totalScore));
        this.currentList.reverse();
        this.currentList.forEach(j => {
            j.round1Distance = j.distance;
            j.round1Score = Number(j.totalScore);
            j.distance = "-"; j.wind = "+0.0 pkt"; j.comp = "+0.0 pkt"; j.roundScore = 0;
            j.totalScore = j.round1Score;
            j.notes = Array(5).fill({val: "18.0", flag: "🏳️"});
        });
        this.phase = "ROUND2";
        this.currentIndex = 0;
        this.currentGate = this.baseGate;
        this.updateWindConditions(true);
        this.saveGame();
        this.updateLiveInterface();
        this.showToast("🏆 1. seria MK OK. Startuje Finał!", "success");
    }

    finishNationalCompetition() {
        this.phase = "END";
        const currentEv = this.calendar[this.activeCompetitionIndex];
        this.currentList.sort((a,b) => Number(b.totalScore) - Number(a.totalScore));
        this.currentList.forEach((j, index) => { j.calculatedRank = index + 1; });
        if (currentEv) {
            currentEv.status = "finished";
            currentEv.results = this.currentList.map((j, idx) => ({ id: j.id, name: j.name, flag: j.flag, country: j.country, distance: j.distance, totalScore: j.totalScore, rank: j.calculatedRank || (idx + 1) }));
            currentEv.results.forEach(res => {
                const jumperObj = this.jumpers.find(item => item.id === res.id);
                if (jumperObj) {
                    if (!jumperObj.history) jumperObj.history = [];
                    jumperObj.history.push({ city: currentEv.city, hill: currentEv.hill, flag: currentEv.flag, cycle: "MK", rank: res.rank, points: 0 });
                }
            });
        }
        this.findNextPendingEvent();
        const btn = this.getElement("btn-next-jump");
        if (btn) { btn.innerText = "MISTRZOSTWA ZAKOŃCZONE"; btn.disabled = true; }
        const simBtn = this.getElement("btn-simulate-series");
        if (simBtn) simBtn.style.display = "none";
        const status = this.getElement("competition-status-badge");
        if (status) { status.innerText = "Zakończony"; status.style.color = "var(--success)"; }
        this.saveGame();
        this.updateLiveInterface();
        this.renderCalendar();
        this.renderStandings();
        this.updateHomeCard();
        this.updateHomeStats();
        this.showToast("🏆 Mistrzostwa Kraju zakończone!", "success");
    }

    finishTeamRoundOne() {
        const teamScores = {};
        this.currentList.forEach(j => {
            if (!teamScores[j.countryName]) teamScores[j.countryName] = { countryName: j.countryName, flag: j.flag, totalScore: 0 };
            teamScores[j.countryName].totalScore += Number(j.totalScore || 0);
        });
        let sortedTeams = Object.values(teamScores).sort((a, b) => b.totalScore - a.totalScore);
        const advancing = sortedTeams.slice(0, Math.min(8, sortedTeams.length));
        const advancingNames = new Set(advancing.map(t => t.countryName));
        this.currentList = this.currentList.filter(j => advancingNames.has(j.countryName));
        this.currentList.forEach(j => {
            j.round1Distance = j.distance;
            j.round1Score = Number(j.totalScore || 0);
            j.distance = "-"; j.wind = "+0.0 pkt"; j.comp = "+0.0 pkt"; j.roundScore = 0;
            j.totalScore = j.round1Score;
            j.notes = Array(5).fill({val: "18.0", flag: "🏳️"});
        });
        this.currentList.reverse();
        this.phase = "ROUND2";
        this.currentIndex = 0;
        this.currentGate = this.baseGate;
        this.updateWindConditions(true);
        this.saveGame();
        this.updateLiveInterface();
        this.baseGate = this.chooseBaseGate(this.calendar[this.activeCompetitionIndex], this.currentList);
        this.currentGate = this.baseGate;
        this.updateLiveInterface();
        this.showToast(`🏆 1. seria drużynowa OK. Awans: ${advancing.length} zespołów. Finał!`, "success");
    }

    finishQualification() {
        this.currentList.sort((a,b) => Number(b.totalScore) - Number(a.totalScore));
        const currentEv = this.calendar[this.activeCompetitionIndex];
        if (this.currentList.length > 50) {
            const cut = this.currentList.slice(50);
            cut.forEach((j, i) => {
                const original = this.jumpers.find(item => item.id === j.id);
                if (original) {
                    if (!original.history) original.history = [];
                    original.history.push({ city: currentEv.city, hill: currentEv.hill, flag: currentEv.flag, cycle: currentEv.cycle, rank: 51 + i, points: 0 });
                }
            });
            this.currentList = this.currentList.slice(0, 50);
        }
        this.phase = "ROUND1";
        this.currentIndex = 0;
        this.currentGate = this.baseGate;
        this.currentList.forEach(j => {
            j.distance = "-"; j.wind = "+0.0 pkt"; j.comp = "+0.0 pkt"; j.roundScore = 0; j.totalScore = 0;
            j.notes = Array(5).fill({val: "18.0", flag: "🏳️"});
        });
        this.currentList.sort((a, b) => a.rankingPoints - b.rankingPoints);
        this.updateWindConditions(true);
        this.saveGame();
        this.updateLiveInterface();
        this.showToast("✅ Kwalifikacje OK (50). Startuje 1. seria!", "success");
    }

    finishRoundOne() {
        this.currentList.sort((a,b) => Number(b.totalScore) - Number(a.totalScore));
        const currentEv = this.calendar[this.activeCompetitionIndex];
        if (this.currentList.length > 30) {
            const cut = this.currentList.slice(30);
            cut.forEach((j, i) => {
                const original = this.jumpers.find(item => item.id === j.id);
                if (original) {
                    if (!original.history) original.history = [];
                    original.history.push({ city: currentEv.city, hill: currentEv.hill, flag: currentEv.flag, cycle: currentEv.cycle, rank: 31 + i, points: 0 });
                }
            });
            this.currentList = this.currentList.slice(0, 30);
        }
        this.currentList.reverse();
        this.currentList.forEach(j => {
            j.round1Distance = j.distance;
            j.round1Score = Number(j.totalScore);
            j.distance = "-"; j.wind = "+0.0 pkt"; j.comp = "+0.0 pkt"; j.roundScore = 0;
            j.totalScore = j.round1Score;
            j.notes = Array(5).fill({val: "18.0", flag: "🏳️"});
        });
        this.phase = "ROUND2";
        this.currentIndex = 0;
        this.currentGate = this.baseGate;
        this.updateWindConditions(true);
        this.saveGame();
        this.updateLiveInterface();
        this.showToast("🏆 1. seria OK. Startuje Finał!", "success");
    }

    finishCompetition() {
        this.phase = "END";
        const currentEv = this.calendar[this.activeCompetitionIndex];
        const isTeam = currentEv && currentEv.type === 'team';
        const isPK = currentEv && currentEv.cycle === 'PK';
        const isFC = currentEv && currentEv.cycle === 'FC';
        if (isTeam) {
            const teamScores = {};
            this.currentList.forEach(j => {
                if (!teamScores[j.country]) teamScores[j.country] = { country: j.country, countryName: j.countryName, flag: j.flag, totalScore: 0, jumpersDetail: [] };
                teamScores[j.country].totalScore += Number(j.totalScore || 0);
                teamScores[j.country].jumpersDetail.push({ name: j.realJumpName || j.pureName || j.name, d1: j.round1Distance || "-", d2: j.distance || "-" });
            });
            let aggregatedTeams = Object.values(teamScores).sort((a,b) => b.totalScore - a.totalScore);
            this.currentList = aggregatedTeams.map((t, idx) => {
                const distLines = t.jumpersDetail.map(jd => {
                    if (jd.d1 !== "-" && jd.d2 !== "-") return `${jd.name}: ${jd.d1} / ${jd.d2}`;
                    return `${jd.name}: ${jd.d2 !== "-" ? jd.d2 : jd.d1}`;
                }).join("<br>");
                return { id: idx, name: `${t.flag} ${t.countryName}`, country: t.country, countryName: t.countryName, flag: t.flag, distance: distLines, totalScore: Number(t.totalScore.toFixed(1)), rank: idx + 1 };
            });
            const teamWcTable = [400, 350, 300, 250, 200, 150, 100, 50];
            const targetStandings = isFC ? this.fcTeamStandings : this.teamStandings;
            this.currentList.forEach((teamRes, idx) => {
                if (idx < teamWcTable.length) {
                    if (!targetStandings[teamRes.countryName]) targetStandings[teamRes.countryName] = { country: teamRes.countryName, flag: teamRes.flag, points: 0 };
                    targetStandings[teamRes.countryName].points += teamWcTable[idx];
                }
            });
        } else {
            this.currentList.sort((a,b) => Number(b.totalScore) - Number(a.totalScore));
            this.currentList.forEach((j, index) => { j.calculatedRank = index + 1; });
            this.calculatePoints(isPK, isFC);
        }
        if (currentEv) {
            currentEv.status = "finished";
            currentEv.results = this.currentList.map((j, idx) => ({ id: j.id, name: j.name, flag: j.flag, country: j.country, distance: j.distance, totalScore: j.totalScore, rank: j.calculatedRank || (idx + 1) }));
            if (!isTeam) {
                currentEv.results.forEach(res => {
                    const jumperObj = this.jumpers.find(item => item.id === res.id);
                    if (jumperObj) {
                        if (!jumperObj.history) jumperObj.history = [];
                        const pointsTable = this.getPointsTable(currentEv.cycle);
                        jumperObj.history.push({ city: currentEv.city, hill: currentEv.hill, flag: currentEv.flag, cycle: currentEv.cycle, rank: res.rank, points: res.rank <= pointsTable.length ? pointsTable[res.rank - 1] : 0 });
                    }
                });
            }
        }
        this.generateNewsAfterCompetition(currentEv, isTeam);
        this.findNextPendingEvent();
        const btn = this.getElement("btn-next-jump");
        if (btn) { btn.innerText = "KONKURS ZAKOŃCZONY"; btn.disabled = true; }
        const simBtn = this.getElement("btn-simulate-series");
        if (simBtn) simBtn.style.display = "none";
        const status = this.getElement("competition-status-badge");
        if (status) { status.innerText = "Zakończony"; status.style.color = "var(--success)"; }
        this.saveGame();
        this.updateLiveInterface();
        this.renderCalendar();
        this.renderStandings();
        this.updateHomeCard();
        this.updateHomeStats();
        this.showToast("🏆 Konkurs zakończony!", "success");
    }

    calculatePoints(isPK, isFC) {
        const cycle = isFC ? 'FC' : (isPK ? 'PK' : 'PŚ');
        const pointsTable = this.getPointsTable(cycle);
        this.currentList.forEach((jumper, index) => {
            if (index >= pointsTable.length) return;
            const original = this.jumpers.find(item => item.id === jumper.id);
            if (original) {
                let pts = pointsTable[index];
                if (isFC) {
                    original.pointsFC += pts;
                    if (!this.fcTeamStandings[original.countryName]) this.fcTeamStandings[original.countryName] = { country: original.countryName, flag: original.flag, points: 0 };
                    this.fcTeamStandings[original.countryName].points += pts;
                } else if (isPK) {
                    original.pointsPK += pts;
                    if (!this.pkTeamStandings[original.countryName]) this.pkTeamStandings[original.countryName] = { country: original.countryName, flag: original.flag, points: 0 };
                    this.pkTeamStandings[original.countryName].points += pts;
                } else {
                    original.pointsWC += pts;
                    if (!this.teamStandings[original.countryName]) this.teamStandings[original.countryName] = { country: original.countryName, flag: original.flag, points: 0 };
                    this.teamStandings[original.countryName].points += pts;
                }
            }
        });
    }

    updateLiveInterface() {
        const currentEv = this.calendar[this.activeCompetitionIndex];
        const isTeam = currentEv && currentEv.type === 'team';
        const isNat = currentEv && currentEv.isNationalChampionship;
        let phaseTitle = isTeam ? "Konkurs Drużynowy – 1. Seria" : (isNat ? "Mistrzostwa Kraju – 1. Seria" : "Kwalifikacje");
        if (isNat) {
            if (this.phase === "ROUND2") phaseTitle = "Mistrzostwa Kraju – Finał";
            if (this.phase === "END") phaseTitle = "Koniec Mistrzostw Kraju";
        } else if (isTeam) {
            if (this.phase === "ROUND2") phaseTitle = "Konkurs Drużynowy – Finał";
            if (this.phase === "END") phaseTitle = "Koniec Konkursu Drużynowego";
        } else {
            if (this.phase === "ROUND1") phaseTitle = "1. Seria";
            if (this.phase === "ROUND2") phaseTitle = "Finał";
            if (this.phase === "END") phaseTitle = "Koniec Konkursu";
        }
        const title = this.getElement("table-title-mode");
        if (title) title.innerText = phaseTitle;
        const gate = this.getElement("current-gate");
        if (gate) gate.innerText = this.currentGate;
        const nextName = this.getElement("next-jumper-name");
        if (this.phase !== "END" && this.currentIndex < this.currentList.length) {
            const next = this.currentList[this.currentIndex];
            if (isTeam) { if (nextName) nextName.innerHTML = `${next.flag || ''} <strong>${next.countryName}</strong> (${next.realJumpName})`; }
            else { if (nextName) nextName.innerHTML = `${next.flag || ''} ${next.name}`; }
        } else { if (nextName) nextName.innerText = "Koniec rundy"; }

        let displaySorted = [];
        if (isTeam) {
            const liveTeamMap = {};
            this.currentList.forEach(j => {
                if (!liveTeamMap[j.countryName]) liveTeamMap[j.countryName] = { name: `${j.flag} ${j.countryName}`, flag: j.flag, totalScore: 0, distanceLines: [], countryName: j.countryName };
                if (j.distance !== "-") {
                    liveTeamMap[j.countryName].totalScore += Number(j.totalScore || 0);
                    const jumperName = j.realJumpName || j.pureName || j.name;
                    if (this.phase === "ROUND2" || this.phase === "END") liveTeamMap[j.countryName].distanceLines.push(`${jumperName}: ${j.round1Distance || "-"} / ${j.distance}`);
                    else liveTeamMap[j.countryName].distanceLines.push(`${jumperName}: ${j.distance}`);
                }
            });
            displaySorted = Object.values(liveTeamMap).map(t => ({ name: t.name, flag: t.flag, distance: t.distanceLines.length > 0 ? t.distanceLines.join("<br>") : "-", totalScore: Number(t.totalScore.toFixed(1)), roundScore: t.totalScore, countryName: t.countryName })).sort((a,b) => b.totalScore - a.totalScore);
        } else displaySorted = [...this.currentList].sort((a,b) => Number(b.totalScore || 0) - Number(a.totalScore || 0));
        displaySorted.forEach((j, idx) => j.rank = idx + 1);

        const targetBox = document.getElementById("leader-target-box");
        const targetText = document.getElementById("leader-target-text");
        if (this.phase !== "END" && this.currentIndex < this.currentList.length && !isTeam) {
            const leader = displaySorted.length > 0 ? displaySorted[0] : null;
            const nextJumper = this.currentList[this.currentIndex];
            if (leader && nextJumper) {
                if (leader.totalScore === 0) { if (targetText) targetText.innerText = "Oczekiwanie na pierwsze skoki"; }
                else {
                    const pointsNeeded = Number(leader.totalScore || 0) - Number(nextJumper.totalScore || 0);
                    if (pointsNeeded <= 0 && nextJumper.id === leader.id) { if (targetText) targetText.innerText = "Jesteś liderem!"; }
                    else {
                        const hsLimit = currentEv.hs || 140;
                        const P = this.getHillParams(hsLimit);
                        const gatePoints = Number(((this.baseGate - this.currentGate) * P.gateFactor).toFixed(1));
                        const sideFactor = ["↗️","↘️","↖️","↙️"].includes(this.windDirectionLabel) ? 0.7 : 1.0;
                        const dirMultiplier = this.windSpeed < 0 ? 1.15 : 1.0;
                        const windM = this.getWindMeters(hsLimit, this.windSpeed) * sideFactor * dirMultiplier;
                        const windPointsVal = Number((-windM * P.meterValue).toFixed(1));
                        let requiredDist = P.K + ((pointsNeeded + 0.1 - 60 - 54.0 - windPointsVal - gatePoints) / P.meterValue);
                        requiredDist = Math.round(requiredDist * 2) / 2;
                        requiredDist = Math.max(hsLimit * 0.45, Math.min(hsLimit * 1.06, requiredDist));                        if (targetText) targetText.innerHTML = `Musisz skoczyć ok. <strong>${requiredDist.toFixed(1)} m</strong>`;
                    }
                }
                if (targetBox) targetBox.style.display = "flex";
            } else { if (targetBox) targetBox.style.display = "none"; }
        } else { if (targetBox) targetBox.style.display = "none"; }

        if (this.phase !== "END" && this.currentIndex > 0 && this.currentIndex <= this.currentList.length) this.displayActiveJumper(this.currentList[this.currentIndex - 1], isTeam);
        else this.displayIdleJumper();
        this.renderFISTable(displaySorted, isTeam);
    }

    displayActiveJumper(jumper, isTeam) {
        const setText = (id, text) => { const el = this.getElement(id); if(el) el.innerText = text; };
        if (isTeam) setText("live-jumper-name", `${jumper.countryName} (${jumper.realJumpName})`);
        else setText("live-jumper-name", jumper.name);
        setText("live-jumper-flag", jumper.flag || '🏳️');
        setText("live-stat-dist", jumper.distance);
        setText("live-stat-comp", jumper.comp);
        setText("live-stat-rank", jumper.rank || "-");
        const wind = this.getElement("live-stat-wind");
        if (wind) {
            wind.innerText = jumper.wind || "+0.0 pkt";
            wind.className = `stat-value ${parseFloat(jumper.wind || 0) >= 0 ? "wind-pos" : "wind-neg"}`;
        }
        const judges = this.getElement("live-judges-row");
        if (judges && Array.isArray(jumper.notes)) {
            judges.innerHTML = "";
            jumper.notes.forEach(note => {
                const span = document.createElement("span");
                span.className = "judge-badge";
                span.innerHTML = `<i class="ff sm">${note.flag}</i> ${note.val}`;
                judges.appendChild(span);
            });
        }
    }

    displayIdleJumper() {
        const setText = (id, text) => { const el = this.getElement(id); if(el) el.innerText = text; };
        setText("live-jumper-name", "Oczekiwanie na skok");
        setText("live-jumper-flag", "⏳");
        setText("live-stat-dist", "- m");
        setText("live-stat-wind", "-");
        setText("live-stat-comp", "-");
        setText("live-stat-rank", "-");
        const judges = this.getElement("live-judges-row");
        if (judges) judges.innerHTML = `<span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span><span class="judge-badge">-</span>`;
    }

    renderFISTable(displaySorted, isTeam) {
        const tbody = this.getElement("fis-table-body");
        if (!tbody) return;
        tbody.innerHTML = "";
        displaySorted.forEach((jumper, idx) => {
            const tr = document.createElement("tr");
            if (this.phase !== "END" && this.currentIndex > 0 && !isTeam && this.currentList[this.currentIndex - 1] && this.currentList[this.currentIndex - 1].id === jumper.id) tr.classList.add("current-skier-row");
            let qBadgeHtml = "";
            if (!isTeam) {
                if (this.phase === "QUAL" && idx < 50 && jumper.totalScore > 0) qBadgeHtml = `<span class="q-badge">q</span>`;
                else if (this.phase === "ROUND1" && idx < 30 && jumper.totalScore > 0 && !this.calendar[this.activeCompetitionIndex]?.isNationalChampionship) qBadgeHtml = `<span class="q-badge">q</span>`;
                else if (this.phase === "ROUND2" && jumper.totalScore > 0) qBadgeHtml = `<span class="q-badge">q</span>`;
            }
            let distDisplay = jumper.distance || "-";
            if (!isTeam && (this.phase === "ROUND2" || this.phase === "END") && jumper.round1Distance && jumper.round1Distance !== "-") distDisplay = `<div class="dist-stack"><span>${jumper.round1Distance}</span><span>${jumper.distance || "-"}</span></div>`;
            tr.innerHTML = `<td><strong>${idx + 1}.</strong></td><td><i class="ff">${jumper.flag || ''}</i> <strong>${jumper.name}</strong> ${qBadgeHtml}</td><td style="font-size:7px; line-height:1.35;">${distDisplay}</td><td>${jumper.roundScore || jumper.totalScore}</td><td style="color:${parseFloat(jumper.wind || 0) >= 0 ? 'var(--success-light)' : 'var(--danger)'};">${jumper.wind || '+0.0 pkt'}</td><td><strong>${jumper.totalScore}</strong></td>`;
            tbody.appendChild(tr);
        });
    }

    renderStandings() {
        const indBody = this.getElement("standings-body");
        const teamBody = this.getElement("standings-team-body");
        const pkIndBody = this.getElement("standings-pk-body");
        const pkTeamBody = this.getElement("standings-pk-team-body");
        const fcIndBody = this.getElement("standings-fc-body");
        const fcTeamBody = this.getElement("standings-fc-team-body");
        const filterInfo = this.getElement("active-filter-info");
        const filterBtn = this.getElement("filter-icon-btn");

        if (filterInfo) {
            if (this.activeStandingsFilter) {
                const jumperWithFlag = this.jumpers.find(j => j.countryName === this.activeStandingsFilter && !j.retired);
                const flag = jumperWithFlag ? jumperWithFlag.flag : '🏳️';
                filterInfo.innerHTML = `<span class="filter-active-chip"><span class="chip-flag">${flag}</span> ${this.activeStandingsFilter} <button class="chip-remove" onclick="app.clearFilter()" title="Wyczyść filtr">✕</button></span>`;
                filterInfo.style.display = "block";
                if (filterBtn) filterBtn.classList.add("active");
            } else {
                filterInfo.style.display = "none";
                if (filterBtn) filterBtn.classList.remove("active");
            }
        }

        let filteredJumpers = [...this.jumpers].filter(j => !j.retired);
        if (this.activeStandingsFilter) filteredJumpers = filteredJumpers.filter(j => j.countryName === this.activeStandingsFilter);

        // PŚ Individual
        if (indBody) {
            indBody.innerHTML = "";
            const sorted = [...filteredJumpers].sort((a,b) => b.pointsWC - a.pointsWC);
            if (sorted.length === 0) indBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak zawodników</div></div>`;
            else sorted.forEach((j, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row";
                row.onclick = () => app.openJumperHistoryModal(j.id);
                row.innerHTML = `<span class="standing-position">${idx + 1}</span><span class="standing-name">${j.name}</span><span class="standing-country"><i class="ff">${j.flag}</i></span><span class="standing-points">${j.pointsWC}</span>`;
                indBody.appendChild(row);
            });
        }
        // PŚ Team
        if (teamBody) {
            teamBody.innerHTML = "";
            let sortedTeams = Object.values(this.teamStandings).sort((a,b) => b.points - a.points);
            if (this.activeStandingsFilter) sortedTeams = sortedTeams.filter(t => t.country === this.activeStandingsFilter);
            if (sortedTeams.length === 0) teamBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak drużyn</div></div>`;
            else sortedTeams.forEach((t, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row-team";
                row.innerHTML = `<span class="standing-position">${idx + 1}.</span><span class="standing-name">${t.flag} ${t.country}</span><span class="standing-points">${t.points} pkt</span>`;
                teamBody.appendChild(row);
            });
        }
        // PK Individual
        if (pkIndBody) {
            pkIndBody.innerHTML = "";
            const sorted = [...filteredJumpers].sort((a,b) => b.pointsPK - a.pointsPK);
            if (sorted.length === 0) pkIndBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak zawodników</div></div>`;
            else sorted.forEach((j, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row";
                row.onclick = () => app.openJumperHistoryModal(j.id);
                row.innerHTML = `<span class="standing-position">${idx + 1}.</span><span class="standing-name">${j.flag} ${j.name}</span><span class="standing-country">${j.countryName}</span><span class="standing-points" style="color:var(--warning-light);">${j.pointsPK} pkt</span>`;
                pkIndBody.appendChild(row);
            });
        }
        // PK Team
        if (pkTeamBody) {
            pkTeamBody.innerHTML = "";
            let sortedPkTeams = Object.values(this.pkTeamStandings).sort((a,b) => b.points - a.points);
            if (this.activeStandingsFilter) sortedPkTeams = sortedPkTeams.filter(t => t.country === this.activeStandingsFilter);
            if (sortedPkTeams.length === 0) pkTeamBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak drużyn</div></div>`;
            else sortedPkTeams.forEach((t, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row-team";
                row.innerHTML = `<span class="standing-position">${idx + 1}.</span><span class="standing-name">${t.flag} ${t.country}</span><span class="standing-points" style="color:var(--warning-light);">${t.points} pkt</span>`;
                pkTeamBody.appendChild(row);
            });
        }
        // FC Individual
        if (fcIndBody) {
            fcIndBody.innerHTML = "";
            const sorted = [...filteredJumpers].sort((a,b) => (b.pointsFC || 0) - (a.pointsFC || 0));
            if (sorted.length === 0) fcIndBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak zawodników</div></div>`;
            else sorted.forEach((j, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row";
                row.onclick = () => app.openJumperHistoryModal(j.id);
                row.innerHTML = `<span class="standing-position">${idx + 1}.</span><span class="standing-name">${j.flag} ${j.name}</span><span class="standing-country">${j.countryName}</span><span class="standing-points-fc">${j.pointsFC || 0} pkt</span>`;
                fcIndBody.appendChild(row);
            });
        }
        // FC Team
        if (fcTeamBody) {
            fcTeamBody.innerHTML = "";
            let sortedFcTeams = Object.values(this.fcTeamStandings).sort((a,b) => b.points - a.points);
            if (this.activeStandingsFilter) sortedFcTeams = sortedFcTeams.filter(t => t.country === this.activeStandingsFilter);
            if (sortedFcTeams.length === 0) fcTeamBody.innerHTML = `<div class="empty-state"><div class="empty-state-title">Brak drużyn</div></div>`;
            else sortedFcTeams.forEach((t, idx) => {
                const row = document.createElement("div");
                row.className = "standing-row-team";
                row.innerHTML = `<span class="standing-position">${idx + 1}.</span><span class="standing-name">${t.flag} ${t.country}</span><span class="standing-points-fc">${t.points} pkt</span>`;
                fcTeamBody.appendChild(row);
            });
        }
    }

    // ================= NEWSY / GAZETY =================
    pick(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
    addNews(n) { return; }
    addNewsLegacy(n) {
        if (!this.news) this.news = [];
        const done = this.calendar.filter(e => e.status === "finished" || e.status === "cancelled").length;
        const fill = {
            injury: ["Sztab medyczny zapowiada indywidualny plan rehabilitacji i regularne badania kontrolne.", "Federacja przypomina, że o powrocie do startów decydują lekarze, a nie trenerzy.", "Koledzy z kadry życzą szybkiego powrotu – w stawce nie brakuje podobnych historii."],
            transfer: ["Odejścia i debiuty to naturalny rytm każdej zimy – kadry się odmładzają, a doświadczeni zawodnicy oddają miejsce następcom.", "Trenerzy podkreślają, że sukcesy w skokach buduje się latami, od najniższego szczebla rywalizacji.", "Kibice już zapowiadają, że będą śledzić dalsze losy zawodnika w kolejnych sezonach."],
            result: ["Trenerzy po konkursie analizowali nagrania z progu i fazy lotu, szukając detali, które zdecydowały o układzie czołówki.", "Klasyfikacja generalna zaczyna nabierać kształtu, a każdy kolejny konkurs może wiele zmienić."],
            pl: ["Sztab szkoleniowy zapowiada pracę nad dojazdem i wybiciem z progu przed kolejnymi startami.", "Kibice liczą na przełamanie i powrót do czołówki już w najbliższych zawodach."],
            tabloid: ["Redakcja zastrzega, że informacje pochodzą z nieoficjalnych źródeł i nie zostały potwierdzone.", "Zapytani o komentarz przedstawiciele federacji nie chcieli odnosić się do doniesień."],
            interview: ["Rozmowa została autoryzowana. Zawodnik zapowiedział, że w kolejnych konkursach chce skupić się na stabilności skoków."]
        };
        const pool = fill[n.cat] || fill.result;
        const full = (n.full && n.full.length) ? n.full : [n.lead, n.body, this.pick(pool), this.pick(pool)].filter(Boolean);
        this.news.push({ id: Date.now() + Math.floor(Math.random() * 100000), cat: n.cat || "result", source: n.source, headline: n.headline, lead: n.lead || "", body: n.body || "", flag: n.flag || "", full,
            author: n.author || this.pick(["Marek Nowicki", "Anna Wolska", "Tomasz Rejman", "Katarzyna Lis", "Jonas Berger", "Lukas Haller", "Piotr Zalewski", "Ewa Mroczek"]),
            stamp: `${this.seasonLabel} · po ${done}. konkursie` });
        if (this.news.length > 150) this.news.shift();
    }
    setNewsFilter(f, btn) {
        this.newsFilter = f;
        document.querySelectorAll(".news-tab").forEach(b => b.classList.remove("active"));
        if (btn) btn.classList.add("active");
        this.renderNews();
    }
    // ===== MAPA KONKURSÓW =====
    countryLL() {
        return { "Austria":[14.5,47.5], "Niemcy":[10.5,51.2], "Norwegia":[9,61], "Słowenia":[14.8,46.1], "Finlandia":[26,64.5], "Polska":[19.4,52], "Japonia":[138,36], "Szwajcaria":[8.2,46.8], "Czechy":[15.5,49.8], "Francja":[2.5,46.6], "USA":[-98,39], "Kanada":[-106,56], "Rumunia":[25,45.9], "Kazachstan":[67,48], "Włochy":[12.5,42.5], "Estonia":[25.5,58.6], "Łotwa":[25,57], "Litwa":[24,55.2], "Węgry":[19.5,47.2], "Chorwacja":[16,45.1], "Serbia":[21,44], "Holandia":[5.3,52.1], "Belgia":[4.5,50.6], "Wielka Brytania":[-2,54], "Szwecja":[16,62], "Dania":[10,56], "Argentyna":[-64,-34], "Australia":[134,-25], "Brazylia":[-51,-10], "Hiszpania":[-3.7,40.4], "Grecja":[22,39], "Islandia":[-19,65], "Irlandia":[-8,53.4], "Nowa Zelandia":[174,-41], "RPA":[24,-29], "Ukraina":[31,49], "Słowacja":[19.5,48.7], "Turcja":[35,39], "Korea Południowa":[127.8,36.5], "Chiny":[104,35] };
    }
    loadMapLibs() {
        if (!this._mapLoad) {
            const load = src => new Promise((res, rej) => { const s = document.createElement("script"); s.src = src; s.onload = res; s.onerror = () => rej(new Error("CDN")); document.head.appendChild(s); });
            this._mapLoad = (window.d3 ? Promise.resolve() : load("https://cdnjs.cloudflare.com/ajax/libs/d3/7.9.0/d3.min.js"))
                .then(() => (window.topojson ? null : load("https://cdnjs.cloudflare.com/ajax/libs/topojson-client/3.1.0/topojson-client.min.js")))
                .then(() => fetch("https://cdn.jsdelivr.net/npm/world-atlas@2.0.2/countries-110m.json").then(r => r.json()))
                .then(t => { this._world = window.topojson.feature(t, t.objects.countries); });
        }
        return this._mapLoad;
    }
    renderWorldMapOld() {
        const box = document.getElementById("wmap-box");
        if (!box) return;
        const regions = { "Świat": { c: [10, 22], s: 150 }, "Europa": { c: [18, 52], s: 480 }, "Ameryki": { c: [-85, 20], s: 230 }, "Azja i Oceania": { c: [125, 12], s: 220 }, "Afryka": { c: [20, 2], s: 300 } };
        const reg = this.mapRegion || "Świat";
        const cyc = this.mapCycle || "all";
        const LL = this.countryLL();
        const groups = {};
        this.calendar.forEach((ev, idx) => {
            if (!ev.country || !LL[ev.country]) return;
            if (cyc !== "all" && ev.cycle !== cyc) return;
            (groups[ev.country] = groups[ev.country] || []).push({ ev, idx });
        });
        const chips = ["all", "PŚ", "PK", "FC", "MK"].map(c => `<button class="wm-chip ${cyc === c ? "on" : ""}" onclick="app.setMapCycle('${c}')">${c === "all" ? "Wszystkie" : c}</button>`).join("");
        const tabs = Object.keys(regions).map(r => `<button class="wm-tab ${reg === r ? "on" : ""}" onclick="app.setMapRegion('${r}')">${r}</button>`).join("");
        const list = Object.keys(groups).sort().map(c => {
            const g = groups[c];
            const done = g.filter(x => x.ev.status === "finished").length;
            return `<div class="wm-cty" onclick="app.openMapCountry('${c}')"><strong>${c}</strong><span>${g.length} konk. · ${done} rozegr.</span></div>`;
        }).join("");
        box.innerHTML = `<div class="wm-head"><div class="wm-title">🌍 Mapa konkursów</div><div class="wm-sub">Kropki = kraje z konkursami. Kliknij, aby zobaczyć wyniki.</div></div>
            <div class="wm-tabs">${tabs}</div><div class="wm-chips">${chips}</div><div id="wm-svg"></div>
            <div class="wm-list">${list || '<div class="wm-sub">Brak konkursów w tym filtrze.</div>'}</div>`;
        const draw = () => {
            const holder = document.getElementById("wm-svg");
            if (!holder) return;
            const W = 340, H = 210, R = regions[reg];
            const proj = d3.geoNaturalEarth1().center(R.c).scale(R.s).translate([W / 2, H / 2]);
            const path = d3.geoPath(proj);
            let s = `<svg viewBox="0 0 ${W} ${H}" width="100%" style="display:block; background:#0b1424; border:1px solid #22305a; border-radius:10px;">`;
            s += `<path d="${path({ type: "Sphere" })}" fill="#0b1424"/>`;
            this._world.features.forEach(f => { s += `<path d="${path(f)}" fill="#1c2a47" stroke="#2b3d66" stroke-width=".35"/>`; });
            Object.keys(groups).forEach(c => {
                const p = proj(LL[c]);
                if (!p) return;
                const g = groups[c];
                const col = g.some(x => x.ev.status === "pending") ? "#4f7bff" : (g.every(x => x.ev.status === "cancelled") ? "#ef4444" : "#22c55e");
                const rad = 5 + Math.min(7, g.length * 0.9);
                s += `<circle cx="${p[0].toFixed(1)}" cy="${p[1].toFixed(1)}" r="${rad.toFixed(1)}" fill="${col}" fill-opacity=".85" stroke="#f8fafc" stroke-width=".9" style="cursor:pointer" onclick="app.openMapCountry('${c}')"><title>${c}: ${g.length}</title></circle>`;
                s += `<text x="${p[0].toFixed(1)}" y="${(p[1] + 2.5).toFixed(1)}" text-anchor="middle" font-size="7" font-weight="800" fill="#fff" pointer-events="none">${g.length}</text>`;
            });
            s += `</svg><div class="wm-sub" style="margin-top:4px;">🔵 zaplanowane · 🟢 rozegrane · 🔴 odwołane</div>`;
            holder.innerHTML = s;
        };
        const holder = document.getElementById("wm-svg");
        if (window.d3 && this._world) draw();
        else {
            if (holder) holder.innerHTML = `<div class="wm-sub" style="padding:14px; text-align:center;">Ładowanie mapy…</div>`;
            this.loadMapLibs().then(draw).catch(() => { const h = document.getElementById("wm-svg"); if (h) h.innerHTML = `<div class="wm-sub" style="padding:14px; text-align:center;">Mapa wymaga internetu. Lista krajów poniżej działa bez niej.</div>`; });
        }
    }
    toggleMap() { this.mapOpen = !this.mapOpen; this.renderWorldMap(); }
    mapShapes() {
        return [
            [[-10,36],[-9,43],[-2,44],[-4,48],[2,51],[5,53],[9,55],[10,57],[12,55],[18,55],[22,60],[30,60],[25,65],[20,70],[30,71],[60,69],[80,73],[110,77],[140,72],[170,70],[180,66],[178,62],[162,60],[155,57],[140,54],[135,43],[128,39],[122,40],[120,30],[115,22],[108,21],[104,10],[100,13],[98,17],[92,22],[88,22],[80,15],[77,8],[72,20],[66,25],[58,25],[55,17],[43,13],[35,28],[33,31],[27,37],[23,36],[20,40],[15,38],[12,44],[8,44],[3,43],[-2,37]],
            [[-17,21],[-10,30],[-6,36],[10,37],[20,31],[32,31],[35,28],[43,12],[51,12],[40,-2],[40,-15],[35,-25],[27,-34],[18,-34],[12,-18],[13,-5],[9,4],[-8,4],[-17,14]],
            [[-168,66],[-140,70],[-95,72],[-80,70],[-62,60],[-55,50],[-66,44],[-76,36],[-81,30],[-82,25],[-97,26],[-97,20],[-88,21],[-83,10],[-78,8],[-92,15],[-105,20],[-117,32],[-124,40],[-124,49],[-140,60],[-165,60]],
            [[-55,60],[-40,62],[-20,70],[-20,82],[-60,82],[-70,76],[-55,68]],
            [[-80,10],[-60,11],[-50,0],[-35,-6],[-40,-22],[-58,-38],[-66,-55],[-74,-50],[-72,-20],[-81,-5],[-80,0]],
            [[114,-22],[122,-18],[130,-12],[137,-12],[142,-11],[146,-19],[153,-27],[150,-37],[141,-38],[131,-31],[115,-34]]
        ];
    }
    renderWorldMapV11() {
        const box = document.getElementById("wmap-box");
        if (!box) return;
        if (this.mapOpen && !this._hiStarted) { this._hiStarted = true; this.loadHiMap().then(() => this.renderWorldMap()).catch(() => {}); }
        if (!this.mapOpen) { box.innerHTML = `<button class="wm-toggle" onclick="app.toggleMap()">🌍 MAPA KONKURSÓW ▾</button>`; return; }
        const bounds = { "Świat": [-180,-58,180,80], "Europa": [-12,34,45,72], "Ameryki": [-170,-58,-30,75], "Azja i Oceania": [60,-48,180,75], "Afryka": [-20,-37,55,38] };
        const reg = this.mapRegion || "Świat";
        const cyc = this.mapCycle || "all";
        const LL = this.countryLL();
        const b = bounds[reg];
        const W = 340, H = Math.round(W * (b[3] - b[1]) / (b[2] - b[0]));
        const X = lon => (lon - b[0]) / (b[2] - b[0]) * W;
        const Y = lat => (b[3] - lat) / (b[3] - b[1]) * H;
        const groups = {};
        this.calendar.forEach((ev, idx) => {
            if (!ev.country || !LL[ev.country]) return;
            if (cyc !== "all" && ev.cycle !== cyc) return;
            (groups[ev.country] = groups[ev.country] || []).push({ ev, idx });
        });
        let s = `<svg viewBox="0 0 ${W} ${H}" width="100%" style="display:block; background:#0b1424; border:1px solid #22305a; border-radius:8px;">`;
        for (let lo = Math.ceil(b[0] / 30) * 30; lo <= b[2]; lo += 30) s += `<line x1="${X(lo).toFixed(1)}" y1="0" x2="${X(lo).toFixed(1)}" y2="${H}" stroke="#1a2a48" stroke-width=".4"/>`;
        for (let la = Math.ceil(b[1] / 30) * 30; la <= b[3]; la += 30) s += `<line x1="0" y1="${Y(la).toFixed(1)}" x2="${W}" y2="${Y(la).toFixed(1)}" stroke="#1a2a48" stroke-width=".4"/>`;
        if (this._hiCountries) s += this.hiLand(b, W, H); else this.mapShapes().forEach(poly => {
            s += `<path d="${this.smoothPath(poly.map(p => [X(p[0]), Y(p[1])]))}" fill="#1c2a47" stroke="#2b3d66" stroke-width=".5" stroke-linejoin="round"/>`;
        });
        Object.keys(groups).forEach(c => {
            const [lon, lat] = LL[c];
            if (lon < b[0] || lon > b[2] || lat < b[1] || lat > b[3]) return;
            const g = groups[c];
            const col = g.some(x => x.ev.status === "pending") ? "#4f7bff" : (g.every(x => x.ev.status === "cancelled") ? "#ef4444" : "#22c55e");
            const rad = 4 + Math.min(6, g.length * 0.8);
            s += `<circle cx="${X(lon).toFixed(1)}" cy="${Y(lat).toFixed(1)}" r="${rad.toFixed(1)}" fill="${col}" fill-opacity=".9" stroke="#f8fafc" stroke-width=".8" style="cursor:pointer" onclick="app.openMapCountry('${c}')"><title>${c}: ${g.length}</title></circle>`;
            s += `<text x="${X(lon).toFixed(1)}" y="${(Y(lat) + 2.5).toFixed(1)}" text-anchor="middle" font-size="6.5" font-weight="800" fill="#fff" pointer-events="none">${g.length}</text>`;
        });
        s += `</svg>`;
        const tabs = Object.keys(bounds).map(r => `<button class="wm-tab ${reg === r ? "on" : ""}" onclick="app.setMapRegion('${r}')">${r}</button>`).join("");
        const chips = ["all", "PŚ", "PK", "FC", "MK"].map(c => `<button class="wm-chip ${cyc === c ? "on" : ""}" onclick="app.setMapCycle('${c}')">${c === "all" ? "Wszystkie" : c}</button>`).join("");
        const list = Object.keys(groups).sort().map(c => {
            const g = groups[c];
            const done = g.filter(x => x.ev.status === "finished").length;
            return `<div class="wm-cty" onclick="app.openMapCountry('${c}')"><strong>${c}</strong><span>${g.length} konk. · ${done} rozegr.</span></div>`;
        }).join("");
        box.innerHTML = `<div class="wm-bar"><span class="wm-title">🌍 Mapa konkursów</span><button class="wm-toggle wm-mini" onclick="app.toggleMap()">zwiń ▴</button></div>
            <div class="wm-tabs">${tabs}</div><div class="wm-chips">${chips}</div>${s}
            <div class="wm-sub">🔵 zaplanowane · 🟢 rozegrane · 🔴 odwołane · kliknij kropkę, aby zobaczyć wyniki</div>
            <div class="wm-list">${list || '<div class="wm-sub">Brak konkursów w tym filtrze.</div>'}</div>`;
    }
    smoothPath(pts) {
        const n = pts.length;
        const mid = (a, b) => [(a[0] + b[0]) / 2, (a[1] + b[1]) / 2];
        const m0 = mid(pts[n - 1], pts[0]);
        let d = `M${m0[0].toFixed(1)} ${m0[1].toFixed(1)}`;
        for (let i = 0; i < n; i++) {
            const m = mid(pts[i], pts[(i + 1) % n]);
            d += ` Q${pts[i][0].toFixed(1)} ${pts[i][1].toFixed(1)} ${m[0].toFixed(1)} ${m[1].toFixed(1)}`;
        }
        return d + "Z";
    }
    loadHiMap() {
        const load = src => new Promise((res, rej) => { const s = document.createElement("script"); s.src = src; s.onload = res; s.onerror = () => rej(new Error("CDN")); document.head.appendChild(s); });
        const ready = window.d3 ? Promise.resolve() : load("https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js");
        return ready
            .then(() => (window.topojson ? null : load("https://cdn.jsdelivr.net/npm/topojson-client@3/dist/topojson-client.min.js")))
            .then(() => fetch("https://cdn.jsdelivr.net/npm/world-atlas@2/countries-50m.json").then(r => r.json()))
            .then(t => { this._hiCountries = window.topojson.feature(t, t.objects.countries); });
    }
    hiLand(b, W, H) {
        if (!this._hiCountries || !window.d3) return "";
        const box = { type: "Feature", geometry: { type: "Polygon", coordinates: [[[b[0], b[1]], [b[2], b[1]], [b[2], b[3]], [b[0], b[3]], [b[0], b[1]]]] } };
        const proj = d3.geoEquirectangular().fitExtent([[0, 0], [W, H]], box);
        const path = d3.geoPath(proj);
        return this._hiCountries.features.map(f => `<path d="${path(f) || ""}" fill="#1c2a47" stroke="#33507f" stroke-width=".3" stroke-linejoin="round"/>`).join("");
    }
    renderWorldMap() {
        const box = document.getElementById("wmap-box");
        if (!box) return;
        if (!this.mapOpen) { box.innerHTML = `<button class="wm-toggle" onclick="app.toggleMap()">🌍 MAPA KONKURSÓW ▾</button>`; return; }
        if (!this._hiStarted) { this._hiStarted = true; this.loadHiMap().then(() => this.renderWorldMap()).catch(() => this.renderWorldMap()); }
        const bounds = { "Świat": [-180,-58,180,80], "Europa": [-12,34,45,72], "Ameryki": [-170,-58,-30,75], "Azja i Oceania": [60,-48,180,75], "Afryka": [-20,-37,55,38] };
        const reg = this.mapRegion || "Świat";
        const cyc = this.mapCycle || "all";
        const LL = this.countryLL();
        const b = bounds[reg];
        const W = 340, H = Math.round(W * (b[3] - b[1]) / (b[2] - b[0]));
        const useD3 = !!(window.d3 && this._hiCountries);
        const boxGeo = { type: "Feature", geometry: { type: "Polygon", coordinates: [[[b[0], b[1]], [b[2], b[1]], [b[2], b[3]], [b[0], b[3]], [b[0], b[1]]]] } };
        const kScale = W / ((b[2] - b[0]) * Math.PI / 180);
        const proj = useD3 ? d3.geoEquirectangular().scale(kScale).center([(b[0] + b[2]) / 2, (b[1] + b[3]) / 2]).translate([W / 2, H / 2]) : null;
        const pt = (lon, lat) => useD3 ? proj([lon, lat]) : [(lon - b[0]) / (b[2] - b[0]) * W, (b[3] - lat) / (b[3] - b[1]) * H];
        const cycCol = { "PŚ": "#3b82f6", "PK": "#facc15", "FC": "#a855f7", "MK": "#7dd3fc" };
        const groups = {};
        this.calendar.forEach((ev, idx) => {
            if (!ev.country || !LL[ev.country]) return;
            if (cyc !== "all" && ev.cycle !== cyc) return;
            const g = (groups[ev.country] = groups[ev.country] || {});
            (g[ev.cycle] = g[ev.cycle] || []).push({ ev, idx });
        });
        let s = `<svg viewBox="0 0 ${W} ${H}" width="100%" style="display:block; background:#0b1424; border:1px solid #22305a; border-radius:8px;">`;
        s += `<rect width="${W}" height="${H}" fill="#0b1424"/>`;
        for (let lo = Math.ceil(b[0] / 30) * 30; lo <= b[2]; lo += 30) { const x = pt(lo, b[1])[0].toFixed(1); s += `<line x1="${x}" y1="0" x2="${x}" y2="${H}" stroke="#15233d" stroke-width=".5"/>`; }
        for (let la = Math.ceil(b[1] / 30) * 30; la <= b[3]; la += 30) { const y = pt(b[0], la)[1].toFixed(1); s += `<line x1="0" y1="${y}" x2="${W}" y2="${y}" stroke="#15233d" stroke-width=".5"/>`; }
        if (useD3) {
            const path = d3.geoPath(proj);
            this._hiCountries.features.forEach(f => { const d = path(f); if (d) s += `<path d="${d}" fill="#1c2a47" stroke="#33507f" stroke-width=".3" stroke-linejoin="round"/>`; });
        } else {
            this.mapShapes().forEach(poly => { s += `<path d="${this.smoothPath(poly.map(p => pt(p[0], p[1])))}" fill="#1c2a47" stroke="#2b3d66" stroke-width=".5"/>`; });
        }
        Object.keys(groups).forEach(c => {
            const cycles = Object.keys(groups[c]);
            const base = pt(LL[c][0], LL[c][1]);
            const n = cycles.length;
            cycles.forEach((cy, i) => {
                const list = groups[c][cy];
                const x = base[0] + (i - (n - 1) / 2) * 10;
                const y = base[1];
                if (x < 0 || x > W || y < 0 || y > H) return;
                const allCancel = list.every(z => z.ev.status === "cancelled");
                const r = 4.5 + Math.min(3, list.length * 0.6);
                s += `<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="${r.toFixed(1)}" fill="${cycCol[cy] || "#94a3b8"}" fill-opacity="${allCancel ? 0.35 : 0.95}" stroke="#f8fafc" stroke-width=".8" style="cursor:pointer" onclick="app.openMapCountry('${c}')"><title>${c} · ${cy}: ${list.length}</title></circle>`;
                s += `<text x="${x.toFixed(1)}" y="${(y + 2.2).toFixed(1)}" text-anchor="middle" font-size="6" font-weight="800" fill="#0b1424" pointer-events="none">${list.length}</text>`;
            });
        });
        s += `</svg>`;
        const tabs = Object.keys(bounds).map(r => `<button class="wm-tab ${reg === r ? "on" : ""}" onclick="app.setMapRegion('${r}')">${r}</button>`).join("");
        const chips = ["all", "PŚ", "PK", "FC", "MK"].map(c => `<button class="wm-chip ${cyc === c ? "on" : ""}" onclick="app.setMapCycle('${c}')">${c === "all" ? "Wszystkie" : c}</button>`).join("");
        const legend = `<span style="color:#3b82f6;">● PŚ</span> &nbsp; <span style="color:#facc15;">● PK</span> &nbsp; <span style="color:#a855f7;">● FC</span> &nbsp; <span style="color:#7dd3fc;">● MK</span> &nbsp; <span style="opacity:.7;">przygaszone = odwołane</span>`;
        const list = Object.keys(groups).sort().map(c => {
            const all = Object.values(groups[c]).flat();
            const done = all.filter(x => x.ev.status === "finished").length;
            return `<div class="wm-cty" onclick="app.openMapCountry('${c}')"><strong>${c}</strong><span>${all.length} konk. · ${done} rozegr.</span></div>`;
        }).join("");
        box.innerHTML = `<div class="wm-bar"><span class="wm-title">🌍 Mapa konkursów</span><button class="wm-toggle wm-mini" onclick="app.toggleMap()">zwiń ▴</button></div>
            <div class="wm-tabs">${tabs}</div><div class="wm-chips">${chips}</div>${s}
            <div class="wm-sub">${legend}<br>Kliknij kropkę, aby zobaczyć konkursy i wyniki.</div>
            <div class="wm-list">${list || '<div class="wm-sub">Brak konkursów w tym filtrze.</div>'}</div>`;
    }
    setMapRegion(r) { this.mapRegion = r; this.renderWorldMap(); }
    setMapRegion(r) { this.mapRegion = r; this.renderWorldMap(); }
    setMapRegion(r) { this.mapRegion = r; this.renderWorldMap(); }
    setMapCycle(c) { this.mapCycle = c; this.renderWorldMap(); }
    openMapCountry(c) {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        const rows = this.calendar.map((ev, idx) => ({ ev, idx })).filter(x => x.ev.country === c).map(({ ev, idx }) => {
            const st = ev.status === "finished" ? "Rozegrany" : (ev.status === "cancelled" ? "Odwołany" : "Zaplanowany");
            const stCol = ev.status === "finished" ? "var(--success-light)" : (ev.status === "cancelled" ? "var(--danger)" : "var(--accent-blue-light)");
            const btn = ev.status === "finished" ? `<button class="btn-small" onclick="app.openArchivedResultsModal(${idx})">Wyniki</button>` : "";
            return `<div style="display:flex; justify-content:space-between; align-items:center; padding:8px 0; border-bottom:1px solid var(--border-color);"><div><div style="font-weight:800; font-size:10px;">${ev.flag || ""} ${ev.city}</div><div style="font-size:8px; color:var(--text-muted); margin-top:2px;">${ev.hill} · ${ev.cycle}${ev.type === "team" ? " · Team" : ""} · <span style="color:${stCol}; font-weight:800;">${st}</span></div></div>${btn}</div>`;
        }).join("");
        content.innerHTML = `<div class="modal-title">🌍 ${c}</div><div class="modal-text">Konkursy w tym kraju.</div><div style="max-height:50vh; overflow-y:auto;">${rows || '<div class="modal-text">Brak konkursów.</div>'}</div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>`;
        modal.classList.add("show");
    }
    // ===== TRENERZY KADR =====
    // ===== TRENERZY KADR =====
    createCoaches() {
        // Stan wg. doniesień z marca 2025 (Polska: Maciusiak po odejściu Thurnbichlera; Niemcy: Thurnbichler). Sprawdź przed grą.
        const real = { "Polska": "Maciej Maciusiak", "Niemcy": "Thomas Thurnbichler", "Austria": "Andreas Widhölzl" };
        const map = {};
        [...new Set((this.defaultJumpers || []).map(j => j.countryName))].forEach(c => {
            map[c] = { name: real[c] || this.generateNameForCountry(c), real: !!real[c], since: this.seasonLabel };
        });
        return map;
    }
    // po sezonie: zmiana trenera zależy od wyniku kadry (słabe wyniki = większa szansa), prawdziwi trenerzy zmieniają się rzadziej
    updateCoaches() {
        if (!this.coaches) this.coaches = this.createCoaches();
        const pts = {};
        this.jumpers.forEach(j => { if (!j.retired) pts[j.countryName] = (pts[j.countryName] || 0) + (j.pointsWC || 0); });
        const nextSeason = `${this.seasonYearStart + 1}/${this.seasonYearStart + 2}`;
        [...new Set(this.jumpers.map(j => j.countryName))].forEach(c => {
            if (!this.coaches[c]) this.coaches[c] = { name: this.generateNameForCountry(c), real: false, since: this.seasonLabel };
        });
        Object.keys(this.coaches).forEach(c => {
            const co = this.coaches[c];
            const p = pts[c] || 0;
            let chance = p < 80 ? 0.30 : (p > 250 ? 0.03 : 0.10);
            if (co.real) chance *= 0.6;
            if (Math.random() < chance) {
                const old = co.name;
                const nw = this.generateNameForCountry(c);
                this.coaches[c] = { name: nw, real: false, since: nextSeason };
                this.addNews({ cat: "transfer", source: "Skoki Kurier", flag: "", headline: `Zmiana na ławce: ${c} ma nowego trenera`,
                    lead: `${nw} zastąpi dotychczasowego szkoleniowca ${old}.`,
                    full: [
                        `Związek skoków narciarskich w kraju ${c} poinformował o zmianie trenera kadry. Od sezonu ${nextSeason} stanowisko obejmie ${nw}, a dotychczasowy szkoleniowiec ${old} opuszcza zespół.`,
                        p < 80 ? `Powodem decyzji były słabe wyniki reprezentacji w minionym sezonie. Punkty zdobyte przez kadrę nie spełniły oczekiwań zarządu.` : `Decyzja zapadła po analizie całego sezonu. Związek podkreśla, że nowy trener ma przede wszystkim poprawić regularność skoczków.`,
                        `Nowy szkoleniowiec zapowiedział pracę nad dojazdem i wybiciem z progu oraz zmianę podejścia do przygotowań letnich.`
                    ] });
            }
        });
    }
    coachBadge(key) {
        const cn = String(key).split(" ").slice(1).join(" ");
        const c = this.coaches && this.coaches[cn];
        if (!c) return "";
        return `<div style="font-size:8px; color:var(--text-muted); margin-bottom:6px;">🎽 Trener kadry: <strong style="color:var(--text-main);">${c.name}</strong> · od sezonu ${c.since}</div>`;
    }
    // ===== AI NEWSY =====
    openAIKeyModal() {
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!modal || !content) return;
        content.innerHTML = `<div class="modal-title">🤖 Newsy generowane przez AI</div>
            <div class="modal-text">Wklej swój klucz API z konsoli Anthropic. Klucz zostaje tylko w tej przeglądarce i nie trafia do zapisu gry. ${this.apiKey ? "<br><strong style='color:var(--success-light);'>Klucz jest zapisany.</strong>" : "<br>Bez klucza newsy są generowane z szablonów."}</div>
            <input id="api-key-input" type="password" placeholder="sk-ant-..." style="width:100%; background:var(--bg-input); color:var(--text-main); border:1px solid var(--border-light); border-radius:6px; padding:9px; font-size:12px; margin-bottom:8px;">
            <div class="modal-buttons">
                <button class="modal-btn" style="background:var(--accent-blue); color:white;" onclick="app.saveAIKey(false)">✅ ZAPISZ KLUCZ</button>
                <button class="modal-btn" style="background:#7f1d1d; color:white;" onclick="app.saveAIKey(true)">USUŃ KLUCZ</button>
                <button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ANULUJ</button>
            </div>`;
        modal.classList.add("show");
    }
    saveAIKey(remove) {
        const inp = document.getElementById("api-key-input");
        const v = remove ? "" : ((inp && inp.value) || "").trim();
        if (!remove && !v) { this.showToast("Wpisz klucz albo wybierz „Usuń”.", "error"); return; }
        this.apiKey = v;
        try { localStorage.setItem("sjm_api_key", v); } catch (e) {}
        this.closeGeneralModal();
        this.showToast(v ? "🤖 Klucz zapisany – newsy po konkursie będą generowane przez AI" : "Klucz usunięty – newsy z szablonów", "success");
        this.refreshNewsView();
    }
    refreshNewsView() {
        const v = document.getElementById("view-news");
        if (v && v.classList.contains("active")) this.renderNews();
    }
    buildNewsContext(ev) {
        const L = this.currentList || [];
        const hs = ev.hs || 140;
        const rows = L.slice(0, 8).map((j, i) => `${i + 1}. ${j.name} (${j.countryName}) – ${j.totalScore} pkt, skok: ${j.distance}`).join("\n");
        const falls = L.filter(j => (j.distance || "").includes("💥")).map(j => j.name).join(", ") || "brak";
        const pl = L.map((j, i) => ({ j, r: i + 1 })).filter(x => x.j.countryName === "Polska").slice(0, 4).map(x => `${x.r}. ${x.j.name} (${x.j.totalScore} pkt)`).join(", ") || "brak Polaków w czołówce";
        const prev = (this.news || []).slice(-12).map(n => n.headline).join(" | ") || "brak";
        const cond = `${ev.weatherName || "stabilne"}, wiatr ${Number(this.windSpeed).toFixed(1)} m/s, belka startowa ${this.baseGate}, końcowa ${this.currentGate}`;
        return { city: ev.city, hill: ev.hill, hs, cycle: ev.cycle, season: this.seasonLabel, rows, falls, pl, prev, cond };
    }
    async generateNewsAI(ctx) {
        const prompt = `Jesteś redakcją polskiego portalu o skokach narciarskich. Napisz 4 różne artykuły po konkursie.
Dane konkursu:
- miejsce: ${ctx.city}, skocznia ${ctx.hill} (HS ${ctx.hs}), cykl ${ctx.cycle}, sezon ${ctx.season}
- warunki: ${ctx.cond}
- czołówka:
${ctx.rows}
- upadki: ${ctx.falls}
- Polacy: ${ctx.pl}
- ostatnie nagłówki (NIE powtarzaj tych tematów ani sformułowań): ${ctx.prev}

Zasady: po polsku, realistycznie i konkretnie (nazwiska, liczby z danych, belka, wiatr). Nie wymyślaj upadków spoza danych. Nagłówek max 12 słów, lead 1-2 zdania, 4-6 akapitów na artykuł. Jeden artykuł to wywiad z cytatem. Pierwszy artykuł to relacja z konkursu, pozostałe: Polacy, kulisy, analiza, plotka z obozu.
Odpowiedz WYŁĄCZNIE tablicą JSON, bez żadnego innego tekstu:
[{"cat":"result|pl|interview|tabloid|transfer|injury","source":"nazwa gazety","author":"imię nazwisko","headline":"...","lead":"...","paragraphs":["...","..."],"quote":"krótki cytat albo pusty string"}]`;
        let r = null;
        for (const model of ["claude-haiku-5-5", "claude-sonnet-5-5"]) {
        r = await fetch("https://api.anthropic.com/v1/messages", {
            method: "POST",
            headers: {
                "content-type": "application/json",
                "x-api-key": this.apiKey,
                "anthropic-version": "2023-06-01",
                "anthropic-dangerous-direct-browser-access": "true"
            },
            body: JSON.stringify({ model: model, max_tokens: 2500, messages: [{ role: "user", content: prompt }] })
        });
        if ((r.status === 400 || r.status === 404) && model !== "claude-sonnet-5-5") continue;
        break;
        }
        if (!r.ok) { const t = await r.text(); throw new Error("API " + r.status + " " + t.slice(0, 300)); }
        const data = await r.json();
        const text = (data.content || []).filter(b => b.type === "text").map(b => b.text).join("");
        const m = text.match(/\[[\s\S]*\]/);
        if (!m) return false;
        const arr = JSON.parse(m[0]);
        const catOk = ["result", "pl", "interview", "tabloid", "transfer", "injury"];
        arr.slice(0, 5).forEach(a => {
            const paras = (a.paragraphs || []).filter(Boolean);
            if (a.quote) paras.splice(Math.min(2, paras.length), 0, "> " + a.quote);
            this.addNews({ cat: catOk.includes(a.cat) ? a.cat : "result", source: a.source || "Skoki Kurier", flag: "", headline: a.headline, lead: a.lead || "", full: paras, author: a.author });
        });
        this.showToast(`🤖 AI napisało ${Math.min(arr.length, 5)} nowych artykułów`, "success");
        return arr.length > 0;
    }
    newsCatLabel(c) { return ({ result: "Wyniki", pl: "Polacy", injury: "Kontuzje", interview: "Wywiad", tabloid: "Plotki", transfer: "Kariery" })[c] || "Skoki"; }
    markAllRead() { (this.news || []).forEach(n => n.read = true); this.saveGame(); this.renderNews(); }
    newsTile(n) {
        const emo = { injury: "🏥", interview: "❝", tabloid: "?!", transfer: "★", result: "🏆", pl: "🇵🇱" };
        const big = /lider/i.test(n.headline) ? "#1" : ((n.flag && n.flag.length > 1) ? n.flag : (emo[n.cat] || "⛷"));
        return `<div class="nw-tile"><div class="nw-tile-top">SKOKI / ${this.newsCatLabel(n.cat).toUpperCase()}</div><div class="nw-tile-big">${big}</div><div class="nw-tile-bar">${n.source}</div></div>`;
    }
    renderNews() {
        const box = this.getElement("news-container");
        if (!box) return;
        const all = [...(this.news || [])].reverse();
        const unread = all.filter(n => !n.read).length;
        const f = "all";
        const list = f === "all" ? all : all.filter(n => n.cat === f);
        const head = `<div class="nw-brand"><div class="nw-logo">SJ<small>NEWS</small></div><div><div class="nw-title">WIADOMOŚCI SKOKI ŚWIAT</div><div class="nw-sub">Wyniki, punkty i rywalizacja kształtujące twój świat skoków.</div></div></div>
            <div class="nw-count"><span>${all.length} artykułów · ${unread} nieprzeczytanych</span><a onclick="app.markAllRead()">Oznacz wszystko jako przeczytane</a> <a onclick="app.openAIKeyModal()" style="margin-left:8px; opacity:.55; font-size:7px;">AI: ${this.apiKey ? "włączone" : "wyłączone"} ⚙</a></div>`;
        if (list.length === 0) { box.innerHTML = head + `<div class="empty-state"><div class="empty-state-icon">🗞</div><div class="empty-state-title">Brak wiadomości</div>Rozegraj konkurs, a redakcja zacznie pisać.</div>`; return; }
        const meta = n => `<div class="nw-meta"><span>${this.newsCatLabel(n.cat)}</span><span class="d">${n.stamp}</span>${n.read ? "" : '<span class="nw-new">NOWE</span>'}</div>`;
        const row = n => `<div class="nw-row" onclick="app.openNews(${n.id})">${this.newsTile(n)}<div class="nw-row-t">${meta(n)}<div class="nw-h">${n.headline}</div><div class="nw-l">${n.lead}</div></div></div>`;
        let html = head;
        if (f === "all") {
            const h = list[0];
            html += `<div class="nw-hero" onclick="app.openNews(${h.id})">${this.newsTile(h)}<div class="nw-hero-r"><div class="nw-kick">${this.newsCatLabel(h.cat)} · ${h.stamp}</div><div class="nw-lead-k">GŁÓWNY ARTYKUŁ</div><div class="nw-hero-h">${h.headline}</div><div class="nw-hero-l">${h.lead}</div><div class="nw-readmore">CZYTAJ ARTYKUŁ ↗</div></div></div>`;
            const feat = list.slice(1, 4);
            if (feat.length) html += `<div class="nw-row3">${feat.map(n => `<div class="nw-card" onclick="app.openNews(${n.id})">${this.newsTile(n)}${meta(n)}<div class="nw-h">${n.headline}</div><div class="nw-l">${n.lead}</div></div>`).join("")}</div>`;
            const rest = list.slice(4, 24);
            if (rest.length) html += `<div class="nw-sect">NAJNOWSZE WIADOMOŚCI</div>` + rest.map(row).join("");
            const trend = all.filter(n => ["pl", "interview", "tabloid"].includes(n.cat)).slice(0, 4);
            if (trend.length) html += `<div class="nw-trend"><div class="nw-sect" style="border:none;padding-top:2px;">POPULARNE ARTYKUŁY</div>` + trend.map(n => `<div class="nw-trend-i" onclick="app.openNews(${n.id})"><div class="nw-h">${n.headline}</div><div class="nw-l">${n.lead}</div><div class="nw-meta"><span class="d">${n.stamp}</span></div></div>`).join("") + `</div>`;
        } else {
            html += `<div class="nw-sect">${this.newsCatLabel(f).toUpperCase()}</div>` + list.slice(0, 60).map(row).join("");
        }
        box.innerHTML = html;
    }
    openNews(id) {
        const n = (this.news || []).find(x => x.id === id);
        const modal = document.getElementById("general-modal");
        const content = document.getElementById("general-modal-content");
        if (!n || !modal || !content) return;
        n.read = true; this.saveGame();
        content.style.background = "#0f1729"; content.style.borderColor = "#2a3a66";
        const paras = (n.full && n.full.length ? n.full : [n.lead, n.body]).map((p, i) =>
            String(p).startsWith(">") ? `<div class="np-q">${String(p).slice(1).trim()}</div>` : `<p class="np-p${i === 0 ? " np-first" : ""}">${p}</p>`).join("");
        content.innerHTML = `<div class="np-a-top"><span class="np-kicker">${this.newsCatLabel(n.cat)}</span><span class="np-a-src">${n.source}</span></div>
            <div class="np-a-h">${n.flag} ${n.headline}</div>
            <div class="np-a-by">Tekst: ${n.author} · ${n.stamp}</div>
            <div class="np-a-lead">${n.lead}</div>${paras}
            <button class="modal-btn" style="background:#4f7bff; color:#fff; margin-top:8px;" onclick="app.closeNews()">ZAMKNIJ ARTYKUŁ</button>`;
        modal.classList.add("show");
        content.scrollTop = 0;
    }
    closeNews() {
        const content = document.getElementById("general-modal-content");
        if (content) { content.style.background = ""; content.style.borderColor = ""; }
        this.closeGeneralModal();
        this.renderNews();
    }
    addInjuryNews(name, flag, injury) {
        const j = this.jumpers.find(x => x.name === name);
        const sev = injury.severity === "poważna";
        const ev = this.calendar[this.activeCompetitionIndex];
        const where = ev ? `${ev.city} (${ev.hill})` : "skoczni";
        this.addNews({ cat: "injury", source: this.pick(["Skoki Kurier", "Medycyna Sportowa", "Nordic Daily"]), flag,
            headline: `${name} wypada z gry: ${injury.name}`,
            lead: `Przerwa potrwa około ${injury.weeks} konkursów (stopień: ${injury.severity}).`,
            full: [
                `${name}${j ? ` (${j.age} lat, ${j.countryName})` : ""} doznał urazu podczas startu w ${where}. Lekarze zawodów zdiagnozowali: ${injury.name.toLowerCase()}.`,
                sev ? `To jedna z najpoważniejszych diagnoz, jakie można usłyszeć w środku sezonu. Rehabilitacja ma potrwać około ${injury.weeks} konkursów, a powrót do pełnej dyspozycji może zająć jeszcze dłużej.` : `Na szczęście uraz nie wygląda dramatycznie. Przerwa ma potrwać około ${injury.weeks} konkursów i zawodnik powinien wrócić do rywalizacji bez poważniejszych konsekwencji.`,
                `> „${sev ? "Wiem, że to będzie trudny czas, ale zrobię wszystko, żeby wrócić silniejszy" : "Ważne, żeby się nie spieszyć. Zdrowie jest najważniejsze"}” – przekazał zawodnik za pośrednictwem federacji.`,
                j ? `W dorobku zawodnika jest rekord życiowy ${j.personalBest ? j.personalBest.toFixed(1) : "—"} m. Jego absencja osłabia kadrę ${j.countryName}, a trenerzy muszą teraz przetasować skład na najbliższe starty.` : `Trenerzy muszą teraz przetasować skład na najbliższe starty.`,
                `Federacja przypomina, że decyzję o powrocie do startów podejmą lekarze po serii badań kontrolnych.`
            ] });
    }
    generateNewsAfterCompetition(ev, isTeam) {
        return;
        if (this.apiKey && !isTeam && this.currentList && this.currentList.length >= 2) {
            const ctx = this.buildNewsContext(ev);
            this.generateNewsAI(ctx)
                .then(ok => { if (!ok) { this.showToast("⚠️ AI nie zwróciło poprawnych artykułów – szablon", "error"); this.generateNewsTemplate(ev, isTeam); } })
                .catch(e => { this.showToast("⚠️ Błąd AI: " + (e && e.message ? e.message : e), "error"); this.generateNewsTemplate(ev, isTeam); })
                .finally(() => { this.saveGame(); this.refreshNewsView(); });
            return;
        }
        this.generateNewsTemplate(ev, isTeam);
    }
    generateNewsTemplate(ev, isTeam) {
        const L = this.currentList || [];
        if (L.length < 2 || !ev) return;
        const papers = ["Skoki Kurier", "Gazeta Narciarska", "Nordic Daily", "Der Skisprung-Bote", "Ski Jump Weekly", "Przegląd Skoczka"];
        const tabloids = ["Skok Fakt", "Super Belka", "Express Zimowy", "Ski-Plotkarz"];
        const w = L[0], s = L[1], t = L[2];
        const margin = (Number(w.totalScore) - Number(s.totalScore)).toFixed(1);
        const place = `${ev.city} (${ev.hill})`;
        const wind = `${this.windSpeed >= 0 ? "+" : ""}${Number(this.windSpeed).toFixed(1)} m/s`;
        const cond = `Warunki: ${ev.weatherName || "stabilne"}, wiatr ${wind}. Jury startowało z belki ${this.baseGate}, a konkurs kończono z belki ${this.currentGate}.`;
        if (isTeam) {
            const top = L.slice(0, 4).map((x, i) => `${i + 1}. ${x.name} (${x.totalScore} pkt)`).join(", ");
            this.addNews({ cat: "result", source: this.pick(papers), flag: w.flag,
                headline: this.pick([`${w.countryName} górą w konkursie drużynowym w ${ev.city}`, `Drużynowy triumf: ${w.countryName} pokonuje rywali`, `${w.countryName} bez rywala na skoczni ${ev.hill}`]),
                lead: `${w.name} wygrywa z przewagą ${margin} pkt nad ${s.name}.`,
                full: [
                    `${place} – ${w.name} wygrała konkurs drużynowy, zdobywając ${w.totalScore} pkt. Drugie miejsce zajął ${s.name}, tracąc ${margin} pkt.${t ? ` Podium uzupełnił ${t.name}.` : ""}`,
                    `Czołowa czwórka: ${top}.`,
                    `> „Cała czwórka wykonała swoją robotę. W drużynie liczy się każdy skok, a dziś nikt nas nie zawiódł” – powiedział trener zwycięskiej ekipy.`,
                    cond,
                    `Punkty z konkursu trafiają do klasyfikacji drużynowej. Rywale zapowiadają, że w kolejnym starcie zmienią kolejność skoczków.` ] });
            return;
        }
        const wn = w.pureName || w.name;
        const close = Number(margin) < 3;
        const r1 = (w.round1Distance && w.round1Distance !== "-") ? w.round1Distance : null;
        const quote = this.pick(["Czułem się na progu bardzo pewnie. Cieszę się, że udało się to przełożyć na wynik", "Skocznia dziś mi leżała, a warunki były uczciwe. Zespół odwalił świetną robotę ze sprzętem", "Nie myślałem o punktach, tylko o dobrym wyjściu z progu. To zadziałało", "Po pierwszej serii wiedziałem, że muszę po prostu powtórzyć ten skok"]);
        const top5 = L.slice(0, 5).map((x, i) => `${i + 1}. ${x.name} (${x.totalScore} pkt)`).join("; ");
        this.addNews({ cat: "result", source: this.pick(papers), flag: w.flag,
            headline: close ? this.pick([`Dramat do końca! ${wn} wygrywa o włos w ${ev.city}`, `${margin} pkt różnicy. Thriller w ${ev.city}`])
                            : this.pick([`${wn} dominuje w ${ev.city}`, `Pewne zwycięstwo ${wn}`, `${ev.city} należy do ${wn}`]),
            lead: `${w.flag} ${w.name} wygrał konkurs ${ev.cycle} na skoczni ${place}, wyprzedzając ${s.name} o ${margin} pkt.`,
            full: [
                `${ev.city} – ${w.name} (${w.countryName}) wygrał konkurs ${ev.cycle} na skoczni ${ev.hill}, zdobywając ${w.totalScore} pkt. O ${margin} pkt wyprzedził ${s.name}${t ? `, a trzecie miejsce zajął ${t.name} (${t.totalScore} pkt)` : ""}.`,
                `W decydującej próbie ${wn} skoczył ${String(w.distance).replace(" 💥", "")}${r1 ? `, po tym jak w pierwszej serii uzyskał ${String(r1).replace(" 💥", "")}` : ""}. ${close ? "O zwycięstwie decydowały ostatnie skoki, a emocje utrzymywały się do samego końca." : "Przewaga była na tyle wyraźna, że rywale musieli liczyć na błąd lidera, który jednak nie nadszedł."}`,
                `> „${quote}” – powiedział ${wn} po konkursie.`,
                `Czołowa piątka: ${top5}.`,
                cond
            ] });
        const pl = L.map((j, i) => ({ j, rank: i + 1 })).filter(x => x.j.countryName === "Polska");
        if (pl.length && ev.cycle !== "MK") {
            const best = pl[0];
            const list = pl.slice(0, 3).map(x => `${x.rank}. ${x.j.name} (${x.j.totalScore} pkt)`).join(", ");
            this.addNews({ cat: "pl", source: this.pick(["Skoki Kurier", "Przegląd Skoczka", "Biało-Czerwoni.pl"]), flag: "🇵🇱",
                headline: best.rank <= 5 ? `Polak w czołówce! ${best.j.name} ${best.rank}. w ${ev.city}`
                    : best.rank <= 15 ? `${best.j.name} w pierwszej piętnastce w ${ev.city}`
                    : `Trudny dzień Polaków w ${ev.city}. Najlepszy ${best.j.name} na ${best.rank}. miejscu`,
                lead: `Najlepszy z Biało-Czerwonych: ${best.j.name} (${best.rank}. miejsce, ${best.j.totalScore} pkt).`,
                full: [
                    `${place} – w konkursie ${ev.cycle} wystąpiło ${pl.length} polskich zawodników. Najlepiej spisał się ${best.j.name}, który zajął ${best.rank}. miejsce z notą ${best.j.totalScore} pkt.`,
                    `Najlepsi Polacy: ${list}.`,
                    `> „${best.rank <= 5 ? "Humory dopisują. Widać, że praca z zimy przynosi efekty, ale nie ma co świętować na zapas" : "Brakowało nam pewności na progu. Siądziemy, obejrzymy nagrania i wyciągniemy wnioski"}” – ocenił trener kadry.`,
                    best.rank <= 5 ? "Kibice w kraju z uwagą śledzą formę reprezentantów, a pozycja w klasyfikacji generalnej daje powody do optymizmu." : "W sztabie zapowiadają korekty w ustawieniu na belce oraz dodatkowe treningi techniczne przed kolejnym startem."
                ] });
        }
        const falls = L.filter(j => (j.distance || "").includes("💥"));
        if (falls.length) {
            const f = falls[0];
            this.addNews({ cat: "injury", source: this.pick(papers), flag: f.flag,
                headline: `Groźnie w ${ev.city}: upadek ${f.pureName || f.name}`,
                lead: `Zawodnik nie ustał skoku (${f.distance}).`,
                full: [
                    `${place} – ${f.name} (${f.countryName}) upadł po lądowaniu na odległości ${String(f.distance).replace(" 💥", "")}. Na miejscu natychmiast pojawiła się obsługa medyczna.`,
                    `Do wypadku doszło przy wietrze ${wind}. Jury przypomina, że dobór belki i warunków jest ciągle weryfikowany, a bezpieczeństwo zawodników ma pierwszeństwo przed regularnością konkursu.`,
                    `> „Najważniejsze, że zawodnik o własnych siłach opuścił zeskok” – przekazał delegat techniczny.`,
                    `Szczegóły ewentualnego urazu poznamy po badaniach kontrolnych.` ] });
        }
        if (ev.cycle === "PŚ" || ev.cycle === "TCS") {
            const top = [...this.jumpers].filter(j => !j.retired).sort((a, b) => b.pointsWC - a.pointsWC).slice(0, 3);
            if (top.length === 3 && top[0].pointsWC > 0) {
                this.addNews({ cat: "result", source: "Nordic Daily", flag: top[0].flag,
                    headline: `${top[0].name} liderem Pucharu Świata`,
                    lead: `${top[0].pointsWC} pkt, przewaga nad ${top[1].name}: ${top[0].pointsWC - top[1].pointsWC} pkt.`,
                    full: [
                        `Po konkursie w ${ev.city} na czele klasyfikacji generalnej Pucharu Świata znajduje się ${top[0].name} (${top[0].countryName}) z dorobkiem ${top[0].pointsWC} pkt.`,
                        `Za jego plecami plasują się ${top[1].name} (${top[1].pointsWC} pkt) oraz ${top[2].name} (${top[2].pointsWC} pkt). Przewaga lidera nad wiceliderem wynosi ${top[0].pointsWC - top[1].pointsWC} pkt.`,
                        `Eksperci przypominają, że przed nami jeszcze sporo konkursów, a jeden dobry weekend na mamucie potrafi całkowicie odmienić układ czołówki.` ] });
            }
        }
        const rnd = Math.random();
        const j1 = this.pick(L), j2 = this.pick(L);
        if (rnd < 0.28) {
            this.addNews({ cat: "interview", source: this.pick(papers), flag: w.flag,
                headline: `${wn}: "Czuję, że to dopiero początek"`,
                lead: "Zwycięzca opowiada o formie, sprzęcie i presji.",
                full: [
                    `Po zwycięstwie w ${ev.city} ${wn} znalazł chwilę na rozmowę z naszą redakcją.`,
                    `<b>Jak ocenia pan dzisiejszy konkurs?</b><br>Bardzo dobrze. Skocznia mi leży, a warunki były uczciwe. Cieszę się z każdego startu i staram się nie myśleć o punktach.`,
                    `<b>Co było kluczem do wygranej?</b><br>Rytm. Trener powtarza, że dobrze wykonane wybicie robi połowę roboty, a reszta to już lot.`,
                    `<b>Czy presja rośnie?</b><br>Pewnie, ale to miła presja. Dużo pracy w lecie przynosi efekty i nie zamierzam tracić głowy.` ] });
        } else if (rnd < 0.55) {
            const a = j1.pureName || j1.name, b = j2.pureName || j2.name;
            this.addNews({ cat: "tabloid", source: this.pick(tabloids), flag: j1.flag,
                headline: this.pick([`Sensacja! ${a} zmienia sprzęt?`, `Kulisy: poszło o kombinezon ${a}`, `Pożar w szatni? ${j1.countryName} milczy`, `${a} i ${b} pokłócili się po konkursie?`]),
                lead: "Nieoficjalnie: w sztabie jest nerwowo, a zawodnicy unikają dziennikarzy.",
                full: [
                    `Jak dowiedziała się nasza redakcja, po konkursie w ${ev.city} w obozie reprezentacji ${j1.countryName} doszło do nerwowej wymiany zdań. Według naszego informatora rozmowa dotyczyła sprzętu oraz planu startów.`,
                    `Zawodnik ${a} miał opuścić szatnię przed końcem odprawy. Świadkowie twierdzą, że atmosfera była napięta, choć nikt nie chce mówić na zapis.`,
                    `> „Nie komentujemy plotek. Skupiamy się na skakaniu” – usłyszeliśmy od rzecznika kadry.`,
                    `Redakcja zastrzega, że informacje pochodzą z nieoficjalnych źródeł i nie zostały potwierdzone. Będziemy śledzić sprawę.` ] });
        } else if (rnd < 0.75) {
            this.addNews({ cat: "result", source: "FIS Press", flag: "🌬️",
                headline: `Wiatr znów rozdawał karty w ${ev.city}`,
                lead: `Jury korygowało belkę, a warunki określano jako: ${ev.weatherName || "zmienne"}.`,
                full: [
                    `Konkurs w ${ev.city} upłynął pod znakiem zmiennego wiatru. ${cond}`,
                    `Zawodnicy skarżyli się na nierówne warunki między seriami, a część trenerów otwarcie mówiła o loterii. Jury tłumaczy, że każda zmiana belki była konsultowana z delegatem technicznym i wynikała z faktycznych pomiarów.`,
                    `Przepisy FIS przewidują punkty rekompensujące zarówno wiatr, jak i zmianę belki, dlatego wyniki – mimo kontrowersji – pozostają miarodajne.` ] });
        }
    }
    showToast(message, type = "info") {
        const container = this.getElement("toast-container");
        if (!container) return;
        const toast = document.createElement("div");
        toast.className = `toast ${type}`;
        toast.innerText = message;
        container.appendChild(toast);
        setTimeout(() => { toast.style.opacity = "0"; setTimeout(() => toast.remove(), 300); }, 2800);
    }
}

let app = null;
window.addEventListener("DOMContentLoaded", () => { app = new SkiManagerUltimatePro2026(); });
</script>
<!-- SJM PATCH: wklej ten blok tuż przed <style>
.ff,.ff.sm,.fl.r,.ff .fl.r{box-shadow:none!important}
.fis-table .ff{width:15px!important;height:15px!important}
</style>
<script>
(function(){
var P=SkiManagerUltimatePro2026.prototype;
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
function iso(e){return Array.from(String(e)).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function flagSvg(e){try{var s=window.SJM_flag?window.SJM_flag(e,false):'';return s.replace('class="fl q"','class="fl q" style="box-shadow:none"')}catch(x){return ''}}
function parts(n){var t=String(n).split(' ');if(t.length<2)return['',t[0]];var last=t.pop();return[t.join(' '),last]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
var LIST='background:#131b2e;border:1px solid #1e293b;border-radius:8px;overflow:hidden;margin-top:4px;box-shadow:0 1px 3px rgba(0,0,0,.35);';
var ROW='display:flex;align-items:center;gap:10px;padding:6px 10px 6px 8px;min-height:62px;border-bottom:1px solid #1e293b;color:#e2e8f0;cursor:pointer;';
var EMPTY='<div style="padding:16px;text-align:center;color:#94a3b8;font-size:11px">Brak danych</div>';
function row(pos,nm,flag,pts,id,alt){
 var p=parts(nm),isInd=(id!==null&&id!==undefined);
 var click=isInd?' onclick="app.openJumperHistoryModal('+id+')"':'';
 var name=isInd
  ?('<span style="font-size:14px;font-weight:900;color:#7fb1ff;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[1])+'</span><span style="font-size:13px;color:#94a3b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[0])+'</span>')
  :('<span style="font-size:14px;font-weight:900;color:#7fb1ff">'+esc(nm)+'</span>');
 var code=I3[iso(flag)]||'';
 return '<div'+click+' style="'+ROW+(alt?'background:rgba(15,23,42,.55);':'')+'">'
  +'<span style="flex:0 0 26px;font-weight:800;font-size:14px;color:#f8fafc;text-align:center">'+pos+'</span>'
  +'<span style="flex:0 0 52px;width:52px;height:52px;border-radius:6px;background:'+(isInd?'#1e293b':'transparent')+'"></span>'
  +'<span style="flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.15">'+name+'</span>'
  +'<span style="flex:0 0 46px;display:flex;flex-direction:column;align-items:center;gap:3px">'+flagSvg(flag)+'<i style="font-style:normal;font-size:10px;font-weight:700;color:#94a3b8">'+code+'</i></span>'
  +'<span style="flex:0 0 46px;text-align:right;font-size:17px;font-weight:900;color:#f8fafc">'+pts+'</span></div>';
}
function put(id,html){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText=LIST;el.innerHTML=html||EMPTY}
function renderInd(self,tab,f){
 var map={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var cfg=map[tab],k=cfg[1];
 var a=self.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
 var r=ranks(a,function(j){return j[k]||0});
 put(cfg[0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id,i%2===1)}).join(''));
}
function renderTeam(self,tab,f){
 var map={team:['standings-team-body','teamStandings'],pk_team:['standings-pk-team-body','pkTeamStandings'],fc_team:['standings-fc-team-body','fcTeamStandings']};
 var cfg=map[tab],d=self[cfg[1]]||{};
 var t=Object.keys(d).map(function(c){return d[c]}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
 var r=ranks(t,function(x){return x.points});
 put(cfg[0],t.map(function(x,i){return row(r[i],x.country,x.flag,x.points,null,i%2===1)}).join(''));
}
P.renderStandings=function(){
 var f=this.activeStandingsFilter,self=this;
 try{
  renderInd(self,'individual',f);renderInd(self,'pk_individual',f);renderInd(self,'fc_individual',f);
  renderTeam(self,'team',f);renderTeam(self,'pk_team',f);renderTeam(self,'fc_team',f);
 }catch(e){console.error(e);this.showToast('Błąd tabeli: '+(e&&e.message?e.message:e),'error')}
 var info=document.getElementById('active-filter-info');
 if(info){
  if(f){
   var fj=this.jumpers.find(function(j){return j.countryName===f});
   info.style.display='block';
   info.innerHTML='<span class="filter-active-chip"><span class="chip-flag">'+(fj?fj.flag:'🏳️')+'</span> '+esc(f)+' <button class="chip-remove" onclick="app.clearFilter()">✕</button></span>';
  } else info.style.display='none';
 }
 var fb=document.getElementById('filter-icon-btn');
 if(fb){ if(f) fb.classList.add('active'); else fb.classList.remove('active'); }
};
})();
</script>
<style>
/* flagi: bez białej obwódki (cień) w każdym miejscu */
.ff,.ff.sm,i.ff,.ff svg,.fl,.fl.r,.fl.q,svg.fl{box-shadow:none!important;outline:none!important;border:0!important}
/* wyniki na żywo: flagi mniejsze (13 px), więcej wierszy w zasięgu wzroku */
.fis-table .ff,.fis-table i.ff,.fis-table td .ff{width:13px!important;height:13px!important;font-size:0!important}
.judges-notes-row .ff,.judge-badge .ff{width:10px!important;height:10px!important}
</style>
<style>
/* flagi w wynikach na żywo: większe (16 px) */
.fis-table .ff,.fis-table i.ff{width:16px!important;height:16px!important;box-shadow:none!important;border:0!important}
/* flagi w klasyfikacji generalnej: większe, bez obwódki */
.fis-list svg.fl,.fis-list .fcn svg{width:30px!important;height:20px!important;box-shadow:none!important}
.fis-list .fcn{flex:0 0 52px!important}
/* bez białych obwódek w całym interfejsie */
.ff,.ff.sm,i.ff,.fl,.fl.r,.fl.q,svg.fl{box-shadow:none!important}
</style>
<script>
(function(){
var P=SkiManagerUltimatePro2026.prototype;
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
function iso(e){return Array.from(String(e)).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function flagSvg(e){try{var s=window.SJM_flag?window.SJM_flag(e,false):'';return s.replace('class="fl q"','class="fl q" style="box-shadow:none"')}catch(x){return ''}}
function parts(n){var t=String(n).split(' ');if(t.length<2)return['',t[0]];var last=t.pop();return[t.join(' '),last]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
var LIST='background:#131b2e;border:1px solid #1e293b;border-radius:8px;overflow:hidden;margin-top:4px;box-shadow:0 1px 3px rgba(0,0,0,.35);';
var ROW='display:flex;align-items:center;gap:10px;padding:6px 10px 6px 8px;min-height:62px;border-bottom:1px solid #1e293b;color:#e2e8f0;cursor:pointer;';
var EMPTY='<div style="padding:16px;text-align:center;color:#94a3b8;font-size:11px">Brak danych</div>';
function row(pos,nm,flag,pts,id,alt){
 var p=parts(nm),isInd=(id!==null&&id!==undefined);
 var click=isInd?' onclick="app.openJumperHistoryModal('+id+')"':'';
 var name=isInd
  ?('<span style="font-size:14px;font-weight:900;color:#7fb1ff;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[1])+'</span><span style="font-size:13px;color:#94a3b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[0])+'</span>')
  :('<span style="font-size:14px;font-weight:900;color:#7fb1ff">'+esc(nm)+'</span>');
 var code=I3[iso(flag)]||'';
 return '<div'+click+' style="'+ROW+(alt?'background:rgba(15,23,42,.55);':'')+'">'
  +'<span style="flex:0 0 26px;font-weight:800;font-size:14px;color:#f8fafc;text-align:center">'+pos+'</span>'
  +'<span style="flex:0 0 52px;width:52px;height:52px;border-radius:6px;background:'+(isInd?'#1e293b':'transparent')+'"></span>'
  +'<span style="flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.15">'+name+'</span>'
  +'<span style="flex:0 0 52px;display:flex;flex-direction:column;align-items:center;gap:3px">'+flagSvg(flag)+'<i style="font-style:normal;font-size:10px;font-weight:700;color:#94a3b8">'+code+'</i></span>'
  +'<span style="flex:0 0 46px;text-align:right;font-size:17px;font-weight:900;color:#f8fafc">'+pts+'</span></div>';
}
function put(id,html){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText=LIST;el.innerHTML=html||EMPTY}
function renderInd(self,tab,f){
 var map={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var cfg=map[tab],k=cfg[1];
 var a=self.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
 var r=ranks(a,function(j){return j[k]||0});
 put(cfg[0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id,i%2===1)}).join(''));
}
function renderTeam(self,tab,f){
 var map={team:['standings-team-body','teamStandings'],pk_team:['standings-pk-team-body','pkTeamStandings'],fc_team:['standings-fc-team-body','fcTeamStandings']};
 var cfg=map[tab],d=self[cfg[1]]||{};
 var t=Object.keys(d).map(function(c){return d[c]}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
 var r=ranks(t,function(x){return x.points});
 put(cfg[0],t.map(function(x,i){return row(r[i],x.country,x.flag,x.points,null,i%2===1)}).join(''));
}
P.renderStandings=function(){
 var f=this.activeStandingsFilter,self=this;
 try{
  renderInd(self,'individual',f);renderInd(self,'pk_individual',f);renderInd(self,'fc_individual',f);
  renderTeam(self,'team',f);renderTeam(self,'pk_team',f);renderTeam(self,'fc_team',f);
 }catch(e){console.error(e);this.showToast('Błąd tabeli: '+(e&&e.message?e.message:e),'error')}
 var info=document.getElementById('active-filter-info');
 if(info){
  if(f){
   var fj=this.jumpers.find(function(j){return j.countryName===f});
   info.style.display='block';
   info.innerHTML='<span class="filter-active-chip"><span class="chip-flag">'+(fj?fj.flag:'🏳️')+'</span> '+esc(f)+' <button class="chip-remove" onclick="app.clearFilter()">✕</button></span>';
  } else info.style.display='none';
 }
 var fb=document.getElementById('filter-icon-btn');
 if(fb){ if(f) fb.classList.add('active'); else fb.classList.remove('active'); }
};
})();
</script>
<style>
/* v52: większe flagi w wynikach na żywo */
.fis-table .ff,.fis-table i.ff{width:16px!important;height:16px!important;box-shadow:none!important;border:0!important}
/* v52: większe flagi w klasyfikacji generalnej */
.fis-list svg.fl,.fis-list .fcn svg{width:30px!important;height:20px!important;box-shadow:none!important}
.fis-list .fcn{flex:0 0 52px!important}
/* v52: bez białych obwódek */
.ff,.ff.sm,i.ff,.fl,.fl.r,.fl.q,svg.fl{box-shadow:none!important}
</style>
<script>
(function(){
var P=SkiManagerUltimatePro2026.prototype;
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
function iso(e){return Array.from(String(e)).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function flagSvg(e){try{var s=window.SJM_flag?window.SJM_flag(e,false):'';return s.replace('class="fl q"','class="fl q" style="box-shadow:none"')}catch(x){return ''}}
function parts(n){var t=String(n).split(' ');if(t.length<2)return['',t[0]];var last=t.pop();return[t.join(' '),last]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
var LIST='background:#131b2e;border:1px solid #1e293b;border-radius:8px;overflow:hidden;margin-top:4px;box-shadow:0 1px 3px rgba(0,0,0,.35);';
var ROW='display:flex;align-items:center;gap:10px;padding:6px 10px 6px 8px;min-height:62px;border-bottom:1px solid #1e293b;color:#e2e8f0;cursor:pointer;';
var EMPTY='<div style="padding:16px;text-align:center;color:#94a3b8;font-size:11px">Brak danych</div>';
function row(pos,nm,flag,pts,id,alt){
 var p=parts(nm),isInd=(id!==null&&id!==undefined);
 var click=isInd?' onclick="app.openJumperHistoryModal('+id+')"':'';
 var name=isInd
  ?('<span style="font-size:14px;font-weight:900;color:#7fb1ff;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[1])+'</span><span style="font-size:13px;color:#94a3b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[0])+'</span>')
  :('<span style="font-size:14px;font-weight:900;color:#7fb1ff">'+esc(nm)+'</span>');
 var code=I3[iso(flag)]||'';
 return '<div'+click+' style="'+ROW+(alt?'background:rgba(15,23,42,.55);':'')+'">'
  +'<span style="flex:0 0 26px;font-weight:800;font-size:14px;color:#f8fafc;text-align:center">'+pos+'</span>'
  +'<span style="flex:0 0 52px;width:52px;height:52px;border-radius:6px;background:'+(isInd?'#1e293b':'transparent')+'"></span>'
  +'<span style="flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.15">'+name+'</span>'
  +'<span style="flex:0 0 52px;display:flex;flex-direction:column;align-items:center;gap:3px">'+flagSvg(flag)+'<i style="font-style:normal;font-size:10px;font-weight:700;color:#94a3b8">'+code+'</i></span>'
  +'<span style="flex:0 0 46px;text-align:right;font-size:17px;font-weight:900;color:#f8fafc">'+pts+'</span></div>';
}
function put(id,html){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText=LIST;el.innerHTML=html||EMPTY}
function renderInd(self,tab,f){
 var map={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var cfg=map[tab],k=cfg[1];
 var a=self.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
 var r=ranks(a,function(j){return j[k]||0});
 put(cfg[0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id,i%2===1)}).join(''));
}
function renderTeam(self,tab,f){
 var map={team:['standings-team-body','teamStandings'],pk_team:['standings-pk-team-body','pkTeamStandings'],fc_team:['standings-fc-team-body','fcTeamStandings']};
 var cfg=map[tab],d=self[cfg[1]]||{};
 var t=Object.keys(d).map(function(c){return d[c]}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
 var r=ranks(t,function(x){return x.points});
 put(cfg[0],t.map(function(x,i){return row(r[i],x.country,x.flag,x.points,null,i%2===1)}).join(''));
}
P.renderStandings=function(){
 var f=this.activeStandingsFilter,self=this;
 try{
  renderInd(self,'individual',f);renderInd(self,'pk_individual',f);renderInd(self,'fc_individual',f);
  renderTeam(self,'team',f);renderTeam(self,'pk_team',f);renderTeam(self,'fc_team',f);
 }catch(e){console.error(e);this.showToast('Błąd tabeli: '+(e&&e.message?e.message:e),'error')}
 var info=document.getElementById('active-filter-info');
 if(info){
  if(f){
   var fj=this.jumpers.find(function(j){return j.countryName===f});
   info.style.display='block';
   info.innerHTML='<span class="filter-active-chip"><span class="chip-flag">'+(fj?fj.flag:'🏳️')+'</span> '+esc(f)+' <button class="chip-remove" onclick="app.clearFilter()">✕</button></span>';
  } else info.style.display='none';
 }
 var fb=document.getElementById('filter-icon-btn');
 if(fb){ if(f) fb.classList.add('active'); else fb.classList.remove('active'); }
};
/* v52: znacznik wersji w nagłówku, żeby było widać, że działa nowy plik */
window.addEventListener('DOMContentLoaded',function(){
 var hb=document.querySelector('.brand-subtitle');
 if(hb) hb.textContent='Sezon '+(window.app?window.app.seasonLabel:'')+' Pro · v52';
});
})();
</script>
<style>
.fis-table .ff,.fis-table i.ff{width:16px!important;height:16px!important;box-shadow:none!important;border:0!important}
.fis-list svg.fl,.fis-list .fcn svg{width:30px!important;height:20px!important;box-shadow:none!important}
.fis-list .fcn{flex:0 0 52px!important}
.ff,.ff.sm,i.ff,.fl,.fl.r,.fl.q,svg.fl{box-shadow:none!important}
</style>
<script>
(function(){
var P=SkiManagerUltimatePro2026.prototype;
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
function iso(e){return Array.from(String(e)).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function flagSvg(e){try{var s=window.SJM_flag?window.SJM_flag(e,false):'';return s.replace('class="fl q"','class="fl q" style="box-shadow:none"')}catch(x){return ''}}
function parts(n){var t=String(n).split(' ');if(t.length<2)return['',t[0]];var last=t.pop();return[t.join(' '),last]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
var LIST='background:#131b2e;border:1px solid #1e293b;border-radius:8px;overflow:hidden;margin-top:4px;box-shadow:0 1px 3px rgba(0,0,0,.35);';
var ROW='display:flex;align-items:center;gap:10px;padding:6px 10px 6px 8px;min-height:62px;border-bottom:1px solid #1e293b;color:#e2e8f0;cursor:pointer;';
var EMPTY='<div style="padding:16px;text-align:center;color:#94a3b8;font-size:11px">Brak danych</div>';
function row(pos,nm,flag,pts,id,alt){
 var p=parts(nm),isInd=(id!==null&&id!==undefined);
 var click=isInd?' onclick="app.openJumperHistoryModal('+id+')"':'';
 var name=isInd
  ?('<span style="font-size:14px;font-weight:900;color:#7fb1ff;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[1])+'</span><span style="font-size:13px;color:#94a3b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[0])+'</span>')
  :('<span style="font-size:14px;font-weight:900;color:#7fb1ff">'+esc(nm)+'</span>');
 var code=I3[iso(flag)]||'';
 return '<div'+click+' style="'+ROW+(alt?'background:rgba(15,23,42,.55);':'')+'">'
  +'<span style="flex:0 0 26px;font-weight:800;font-size:14px;color:#f8fafc;text-align:center">'+pos+'</span>'
  +'<span style="flex:0 0 52px;width:52px;height:52px;border-radius:6px;background:'+(isInd?'#1e293b':'transparent')+'"></span>'
  +'<span style="flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.15">'+name+'</span>'
  +'<span style="flex:0 0 52px;display:flex;flex-direction:column;align-items:center;gap:3px">'+flagSvg(flag)+'<i style="font-style:normal;font-size:10px;font-weight:700;color:#94a3b8">'+code+'</i></span>'
  +'<span style="flex:0 0 46px;text-align:right;font-size:17px;font-weight:900;color:#f8fafc">'+pts+'</span></div>';
}
function put(id,html){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText=LIST;el.innerHTML=html||EMPTY}
function renderInd(self,tab,f){
 var map={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var cfg=map[tab],k=cfg[1];
 var a=self.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
 var r=ranks(a,function(j){return j[k]||0});
 put(cfg[0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id,i%2===1)}).join(''));
}
function renderTeam(self,tab,f){
 var map={team:['standings-team-body','teamStandings'],pk_team:['standings-pk-team-body','pkTeamStandings'],fc_team:['standings-fc-team-body','fcTeamStandings']};
 var cfg=map[tab],d=self[cfg[1]]||{};
 var t=Object.keys(d).map(function(c){return d[c]}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
 var r=ranks(t,function(x){return x.points});
 put(cfg[0],t.map(function(x,i){return row(r[i],x.country,x.flag,x.points,null,i%2===1)}).join(''));
}
function marker(){
 var card=document.querySelector('#view-standings .card');
 if(!card) return;
 var m=document.getElementById('sjm-v53-marker');
 if(!m){ m=document.createElement('div'); m.id='sjm-v53-marker'; card.insertBefore(m,card.firstChild); }
 m.style.cssText='background:#16a34a;color:#fff;font-weight:800;font-size:12px;padding:6px 8px;border-radius:6px;margin-bottom:6px;text-align:center';
 m.textContent='RENDERER v53 działa';
}
P.renderStandings=function(){
 var f=this.activeStandingsFilter,self=this;
 try{
  renderInd(self,'individual',f);renderInd(self,'pk_individual',f);renderInd(self,'fc_individual',f);
  renderTeam(self,'team',f);renderTeam(self,'pk_team',f);renderTeam(self,'fc_team',f);
  marker();
 }catch(e){console.error(e);this.showToast('Błąd tabeli: '+(e&&e.message?e.message:e),'error')}
 var info=document.getElementById('active-filter-info');
 if(info){
  if(f){
   var fj=this.jumpers.find(function(j){return j.countryName===f});
   info.style.display='block';
   info.innerHTML='<span class="filter-active-chip"><span class="chip-flag">'+(fj?fj.flag:'🏳️')+'</span> '+esc(f)+' <button class="chip-remove" onclick="app.clearFilter()">✕</button></span>';
  } else info.style.display='none';
 }
 var fb=document.getElementById('filter-icon-btn');
 if(fb){ if(f) fb.classList.add('active'); else fb.classList.remove('active'); }
};
window.addEventListener('DOMContentLoaded',function(){
 var hb=document.querySelector('.brand-subtitle');
 if(hb) hb.textContent='Sezon '+(window.app?window.app.seasonLabel:'')+' Pro · v53';
});
})();
</script>
<style>
.fis-table .ff,.fis-table i.ff{width:16px!important;height:16px!important;box-shadow:none!important;border:0!important}
.fis-list svg.fl,.fis-list .fcn svg{width:30px!important;height:20px!important;box-shadow:none!important}
.fis-list .fcn{flex:0 0 52px!important}
.ff,.ff.sm,i.ff,.fl,.fl.r,.fl.q,svg.fl{box-shadow:none!important}
</style>
<script>
(function(){
var P=SkiManagerUltimatePro2026.prototype;
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
function iso(e){return Array.from(String(e)).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function flagSvg(e){try{var s=window.SJM_flag?window.SJM_flag(e,false):'';return s.replace('class="fl q"','class="fl q" style="box-shadow:none"')}catch(x){return ''}}
function parts(n){var t=String(n).split(' ');if(t.length<2)return['',t[0]];var last=t.pop();return[t.join(' '),last]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
var LIST='background:#131b2e;border:1px solid #1e293b;border-radius:8px;overflow:hidden;margin-top:4px;box-shadow:0 1px 3px rgba(0,0,0,.35);';
var ROW='display:flex;align-items:center;gap:10px;padding:6px 10px 6px 8px;min-height:62px;border-bottom:1px solid #1e293b;color:#e2e8f0;cursor:pointer;';
var EMPTY='<div style="padding:16px;text-align:center;color:#94a3b8;font-size:11px">Brak danych</div>';
function row(pos,nm,flag,pts,id,alt){
 var p=parts(nm),isInd=(id!==null&&id!==undefined);
 var click=isInd?' onclick="app.openJumperHistoryModal('+id+')"':'';
 var name=isInd
  ?('<span style="font-size:14px;font-weight:900;color:#7fb1ff;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[1])+'</span><span style="font-size:13px;color:#94a3b8;white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(p[0])+'</span>')
  :('<span style="font-size:14px;font-weight:900;color:#7fb1ff">'+esc(nm)+'</span>');
 var code=I3[iso(flag)]||'';
 return '<div'+click+' style="'+ROW+(alt?'background:rgba(15,23,42,.55);':'')+'">'
  +'<span style="flex:0 0 26px;font-weight:800;font-size:14px;color:#f8fafc;text-align:center">'+pos+'</span>'
  +'<span style="flex:0 0 52px;width:52px;height:52px;border-radius:6px;background:'+(isInd?'#1e293b':'transparent')+'"></span>'
  +'<span style="flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.15">'+name+'</span>'
  +'<span style="flex:0 0 52px;display:flex;flex-direction:column;align-items:center;gap:3px">'+flagSvg(flag)+'<i style="font-style:normal;font-size:10px;font-weight:700;color:#94a3b8">'+code+'</i></span>'
  +'<span style="flex:0 0 46px;text-align:right;font-size:17px;font-weight:900;color:#f8fafc">'+pts+'</span></div>';
}
function put(id,html){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText=LIST;el.innerHTML=html||EMPTY}
function renderInd(self,tab,f){
 var map={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var cfg=map[tab],k=cfg[1];
 var a=self.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
 var r=ranks(a,function(j){return j[k]||0});
 put(cfg[0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id,i%2===1)}).join(''));
}
function renderTeam(self,tab,f){
 var map={team:['standings-team-body','teamStandings'],pk_team:['standings-pk-team-body','pkTeamStandings'],fc_team:['standings-fc-team-body','fcTeamStandings']};
 var cfg=map[tab],d=self[cfg[1]]||{};
 var t=Object.keys(d).map(function(c){return d[c]}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
 var r=ranks(t,function(x){return x.points});
 put(cfg[0],t.map(function(x,i){return row(r[i],x.country,x.flag,x.points,null,i%2===1)}).join(''));
}
function marker(){
 var card=document.querySelector('#view-standings .card');
 if(!card) return;
 var m=document.getElementById('sjm-v54-marker');
 if(!m){ m=document.createElement('div'); m.id='sjm-v54-marker'; card.insertBefore(m,card.firstChild); }
 m.style.cssText='background:#16a34a;color:#fff;font-weight:800;font-size:12px;padding:6px 8px;border-radius:6px;margin-bottom:6px;text-align:center';
 m.textContent='RENDERER v54 działa';
}
P.renderStandings=function(){
 var f=this.activeStandingsFilter,self=this;
 try{
  renderInd(self,'individual',f);renderInd(self,'pk_individual',f);renderInd(self,'fc_individual',f);
  renderTeam(self,'team',f);renderTeam(self,'pk_team',f);renderTeam(self,'fc_team',f);
  marker();
 }catch(e){console.error(e);this.showToast('Błąd tabeli: '+(e&&e.message?e.message:e),'error')}
 var info=document.getElementById('active-filter-info');
 if(info){
  if(f){
   var fj=this.jumpers.find(function(j){return j.countryName===f});
   info.style.display='block';
   info.innerHTML='<span class="filter-active-chip"><span class="chip-flag">'+(fj?fj.flag:'🏳️')+'</span> '+esc(f)+' <button class="chip-remove" onclick="app.clearFilter()">✕</button></span>';
  } else info.style.display='none';
 }
 var fb=document.getElementById('filter-icon-btn');
 if(fb){ if(f) fb.classList.add('active'); else fb.classList.remove('active'); }
};
window.addEventListener('DOMContentLoaded',function(){
 var hb=document.querySelector('.brand-subtitle');
 if(hb) hb.textContent='Sezon '+(window.app?window.app.seasonLabel:'')+' Pro · v54';
});
})();
</script>
</body>
</body>
</body>
</body>
</body>
</body>
</body> (po istniejącym </script>) -->
<style>
.modal-overlay{z-index:4000}.toast-container{z-index:4500}
/* flagi */
.ff{width:13px;height:13px;font-size:0;background:none;box-shadow:none}
.ff.sm{width:10px;height:10px;box-shadow:none}
.fl{display:inline-block;vertical-align:middle}
.fl.r{width:16px;height:16px;border-radius:50%;box-shadow:none}
.fl.q{width:24px;height:16px;border-radius:2px;box-shadow:0 0 0 1px #d5d8e3}
.ff .fl.r{width:100%;height:100%;box-shadow:none;display:block}
.filter-country-flag .fl.r,.chip-flag .fl.r{width:22px;height:22px}
/* wyniki zawodów - gęściej */
.fis-table{font-size:7.5px;min-width:300px}
.fis-table th:nth-child(4),.fis-table td:nth-child(4){display:none}
.fis-table th{padding:3px 4px}.fis-table td{padding:3px 4px;line-height:1.2}
.fis-table-container{max-height:58vh}
.dist-stack{line-height:1.15}
/* klasyfikacja w stylu FIS */
.standings-header,.standings-header-team{display:none}
.fis-list{background:#fff;border-radius:8px;overflow:hidden;margin-top:4px}
.fr{display:flex;align-items:center;gap:8px;padding:4px 10px 4px 8px;border-bottom:1px solid #e3e4ea;min-height:50px;cursor:pointer;color:#1a237e}
.fr:active{background:#f1f3fb}
.fr:last-child{border-bottom:none}
.fp{flex:0 0 22px;font-weight:800;font-size:12px;color:#111}
.ph{flex:0 0 38px;width:38px;height:38px;border-radius:7px;background:#eceef4}
.fr.t .ph{display:none}
.fn{flex:1;min-width:0;display:flex;flex-direction:column;line-height:1.2}
.sn{font-size:12.5px;font-weight:800;text-transform:uppercase;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.gn{font-size:11.5px;font-weight:400;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.fcn{flex:0 0 38px;display:flex;flex-direction:column;align-items:center;gap:2px}
.fcn i{font-style:normal;font-size:9.5px;font-weight:500;color:#1a237e}
.fpts{flex:0 0 40px;text-align:right;font-weight:800;font-size:13px;color:#111;font-variant-numeric:tabular-nums}
@media (max-width:420px){.content-body{padding:6px;padding-bottom:70px}.card{padding:8px}}
</style>
<script>
(function(){
'use strict';
var P=SkiManagerUltimatePro2026.prototype;
/* ===== FLAGI SVG (płótno 30x20, kółko = środkowy kwadrat) ===== */
var R=function(x,y,w,h,f){return '<rect x="'+x+'" y="'+y+'" width="'+w+'" height="'+h+'" fill="'+f+'"/>'};
var HS=function(a){var h=20/a.length;return a.map(function(c,i){return R(0,i*h,30,h+.05,c)}).join('')};
var VS=function(a){var w=30/a.length;return a.map(function(c,i){return R(i*w,0,w+.05,20,c)}).join('')};
var CI=function(x,y,r,f){return '<circle cx="'+x+'" cy="'+y+'" r="'+r+'" fill="'+f+'"/>'};
var ST=function(cx,cy,r,f,s){var p=[];for(var i=0;i<10;i++){var a=Math.PI*i/5-Math.PI/2,q=i%2?r*.4:r;p.push((cx+q*Math.cos(a)).toFixed(2)+','+(cy+q*Math.sin(a)).toFixed(2))}return '<polygon points="'+p.join(' ')+'" fill="'+f+'"'+(s?' stroke="'+s+'" stroke-width=".4"':'')+'/>'};
var NX=function(bg,o,i,x,ow,iw){var s=R(0,0,30,20,bg);if(o)s+=R(x,0,ow,20,o)+R(0,10-ow/2,30,ow,o);if(i)s+=R(x+(ow-iw)/2,0,iw,20,i)+R(0,10-iw/2,30,iw,i);return s};
var UJ=function(bg){return '<g>'+R(0,0,30,20,bg)+'<path d="M0 0L30 20M30 0L0 20" stroke="#fff" stroke-width="4"/><path d="M0 0L30 20M30 0L0 20" stroke="#c8102e" stroke-width="1.3"/>'+R(12,0,6,20,'#fff')+R(0,7,30,6,'#fff')+R(13,0,4,20,'#c8102e')+R(0,8,30,4,'#c8102e')+'</g>'};
var us='';(function(){us=R(0,0,30,20,'#fff');for(var i=0;i<7;i++)us+=R(0,i*20/6.5,30,20/13,'#b22234');us+=R(0,0,13,10.8,'#3c3b6e');for(var x=0;x<5;x++)for(var y=0;y<4;y++)us+=CI(2.2+x*2.2,1.9+y*2.3,.45,'#fff')})();
var gr=R(0,0,30,20,'#0d5eaf');for(var gi=1;gi<9;gi+=2)gr+=R(0,gi*20/9,30,20/9,'#fff');gr+=R(0,0,11.1,11.1,'#0d5eaf')+R(4.45,0,2.2,11.1,'#fff')+R(0,4.45,11.1,2.2,'#fff');
var kr=R(0,0,30,20,'#fff')+'<path d="M10.5 10a4.5 4.5 0 0 1 9 0z" fill="#cd2e3a"/><path d="M10.5 10a4.5 4.5 0 0 0 9 0z" fill="#0047a0"/>'+CI(12.75,10,2.25,'#cd2e3a')+CI(17.25,10,2.25,'#0047a0');
[[6,4,-34],[24,4,34],[6,16,34],[24,16,-34]].forEach(function(t){kr+='<g transform="translate('+t[0]+' '+t[1]+') rotate('+t[2]+')">'+R(-3,-1.6,6,.8,'#000')+R(-3,-.4,6,.8,'#000')+R(-3,.8,6,.8,'#000')+'</g>'});
var F={
AT:HS(['#ed2939','#fff','#ed2939']),DE:HS(['#000','#dd0000','#ffce00']),
NO:NX('#ba0c2f','#fff','#00205b',7.5,5,2.5),
SI:HS(['#fff','#005da4','#ed1c24'])+'<path d="M3.5 2.5h6.5v6.5c0 2.3-3.2 3.4-3.2 3.4S3.5 11.300 3.5 9z" fill="#005da4" stroke="#ed1c24" stroke-width=".5"/><path d="M4.8 9l2-3 2 3z" fill="#fff"/>',
JP:R(0,0,30,20,'#fff')+CI(15,10,6,'#bc002d'),PL:HS(['#fff','#dc143c']),
CH:R(0,0,30,20,'#d52b1e')+R(13,4,4,12,'#fff')+R(9,8,12,4,'#fff'),
SK:HS(['#fff','#0b4ea2','#ee1c25'])+'<path d="M5 3.5h7v6.5c0 2.2-3.500 3.500-3.500 3.500S5 12.200 5 10z" fill="#ee1c25" stroke="#fff" stroke-width=".5"/>'+R(8.2,5.2,.6,5,'#fff')+R(7,6.4,3,.6,'#fff')+R(7,7.7,3,.6,'#fff')+'<path d="M6 11.400q2.500-2.500 5 0z" fill="#0b4ea2"/>',
FI:NX('#fff','#003580',null,6,4),FR:VS(['#0055a4','#fff','#ef4135']),US:us,IT:VS(['#009246','#fff','#ce2b37']),
CZ:HS(['#fff','#d7141a'])+'<path d="M0 0L15 10L0 20z" fill="#11457e"/>',
KZ:R(0,0,30,20,'#00afca')+CI(15,8,3.2,'#fec50c')+'<circle cx="15" cy="8" r="4.6" fill="none" stroke="#fec50c" stroke-width=".6" stroke-dasharray=".8 .8"/><ellipse cx="15" cy="14.500" rx="5" ry="1.500" fill="#fec50c"/>',
BG:HS(['#fff','#00966e','#d62612']),EE:HS(['#0072ce','#000','#fff']),UA:HS(['#0057b7','#ffd700']),
CA:R(0,0,30,20,'#fff')+R(0,0,7.5,20,'#f00')+R(22.5,0,7.5,20,'#f00')+'<path transform="translate(15 10) scale(.6) translate(-15 -15)" fill="#f00" d="M15 6l1.8 3.5 2.2-.8-.8 5 2.3-1.5.6 2 2.8-.7-1.1 3 1.2 1-4.6 4 .5 2.2-3.7-.6.1 3.6h-1.2l.1-3.6-3.7.6.5-2.2-4.6-4 1.2-1-1.1-3 2.8.7.6-2 2.3 1.5-.8-5 2.2.8z"/>',
TR:R(0,0,30,20,'#e30a17')+CI(11,10,5,'#fff')+CI(12.4,10,4,'#e30a17')+ST(16.3,10,2.2,'#fff'),
RO:VS(['#002b7f','#fcd116','#ce1126']),KR:kr,
CN:R(0,0,30,20,'#de2910')+ST(6,5,3,'#ffde00')+ST(11,2,1,'#ffde00')+ST(13,5,1,'#ffde00')+ST(13,8.5,1,'#ffde00')+ST(11,11,1,'#ffde00'),
LV:R(0,0,30,20,'#9e3039')+R(0,8,30,4,'#fff'),LT:HS(['#fdb913','#006a44','#c1272d']),HU:HS(['#ce2939','#fff','#477050']),
HR:HS(['#f00','#fff','#171796'])+R(12.5,6.5,5,6.500,'#fff')+R(12.5,6.5,1.700,1.700,'#f00')+R(15.8,6.5,1.700,1.700,'#f00')+R(14.1,8.2,1.700,1.700,'#f00')+R(12.5,9.9,1.700,1.700,'#f00')+R(15.8,9.9,1.700,1.700,'#f00'),
RS:HS(['#c6363c','#0c4076','#fff'])+R(4.5,4,5.500,8,'#c6363c')+R(5,4.5,4.500,7,'#fff')+R(5.5,5,3.500,6,'#c6363c'),
NL:HS(['#ae1c28','#fff','#21468b']),BE:VS(['#000','#fae042','#ed2939']),GB:UJ('#012169'),
SE:NX('#006aa7','#fecc00',null,7,4),DK:NX('#c8102e','#fff',null,7,4),
AR:HS(['#74acdf','#fff','#74acdf'])+CI(15,10,1.7,'#f6b40e'),
AU:R(0,0,30,20,'#012169')+'<g transform="scale(.5)">'+UJ('#012169')+'</g>'+ST(7.5,15,2.4,'#fff')+ST(22,3.5,1.1,'#fff')+ST(26,7.5,1.1,'#fff')+ST(22,16,1.1,'#fff')+ST(19,9,1.1,'#fff')+ST(24,11.5,.7,'#fff'),
BR:R(0,0,30,20,'#009b3a')+'<path d="M15 1.500L27.500 10L15 18.500L2.500 10z" fill="#fedf00"/>'+CI(15,10,4.4,'#002776')+'<path d="M10.800 9.200q4.500-1.600 8.800 1.300" stroke="#fff" stroke-width=".8" fill="none"/>',
ES:HS(['#aa151b','#f1bf00','#f1bf00','#aa151b']),GR:gr,
IS:NX('#02529c','#fff','#dc1e35',6.5,4.5,2.2),IE:VS(['#169b62','#fff','#ff883e']),
NZ:R(0,0,30,20,'#00247d')+'<g transform="scale(.5)">'+UJ('#00247d')+'</g>'+ST(22,5,1.5,'#cc142b','#fff')+ST(26.5,10,1.5,'#cc142b','#fff')+ST(22,16,1.5,'#cc142b','#fff')+ST(19,10,1.5,'#cc142b','#fff'),
ZA:R(0,0,30,10,'#e03c31')+R(0,10,30,10,'#001489')+'<path d="M0 0L11 10H30M0 20L11 10" stroke="#fff" stroke-width="5.600" fill="none"/><path d="M0 0L11 10H30M0 20L11 10" stroke="#007749" stroke-width="3.400" fill="none"/><path d="M0 2.500L7.500 10L0 17.500z" fill="#000" stroke="#ffb81c" stroke-width=".9"/>'
};
var I3={AT:'AUT',DE:'GER',NO:'NOR',SI:'SLO',JP:'JPN',PL:'POL',CH:'SUI',SK:'SVK',FI:'FIN',FR:'FRA',US:'USA',IT:'ITA',CZ:'CZE',KZ:'KAZ',BG:'BUL',EE:'EST',UA:'UKR',CA:'CAN',TR:'TUR',RO:'ROU',KR:'KOR',CN:'CHN',LV:'LAT',LT:'LTU',HU:'HUN',HR:'CRO',RS:'SRB',NL:'NED',BE:'BEL',GB:'GBR',SE:'SWE',DK:'DEN',AR:'ARG',AU:'AUS',BR:'BRA',ES:'ESP',GR:'GRE',IS:'ISL',IE:'IRL',NZ:'NZL',ZA:'RSA'};
var LEFT={SI:1,SK:1,CZ:1,FI:1,NO:1,DK:1,SE:1,IS:1,ZA:1,GR:1,US:1,GB:1,AU:1,NZ:1,CN:1,TR:1};
var RX=/^[\u{1F1E6}-\u{1F1FF}]{2}$/u,memo={};
function iso(e){return Array.from(e).map(function(c){return String.fromCharCode(c.codePointAt(0)-127397)}).join('')}
function flag(e,round){var k=e+(round?'r':'q');if(memo[k])return memo[k];var c=iso(e),b=F[c]||R(0,0,30,20,'#64748b');
 return memo[k]='<svg class="fl '+(round?'r':'q')+'" viewBox="'+(round?(LEFT[c]?2.5:5)+' 0 20 20':'0 0 30 20')+'" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">'+b+'</svg>'}
window.SJM_flag=flag;
var SEL='.ff,.filter-country-flag,.chip-flag,#live-jumper-flag,#calendar-table-body td>span:first-child,#home-event-title>span:first-child,.builder-item>div>span:first-child',sched=0;
function sweep(){sched=0;document.querySelectorAll(SEL).forEach(function(el){if(el.firstElementChild)return;if(RX.test(el.textContent.trim()))el.innerHTML=flag(el.textContent.trim(),true)});
 document.querySelectorAll('.country-title-area span').forEach(function(el){if(el.firstElementChild)return;var m=el.textContent.match(/^([\u{1F1E6}-\u{1F1FF}]{2})\s+(.*)$/u);if(m)el.innerHTML=flag(m[1],true)+' '+m[2]})}
function queue(){if(!sched){sched=1;requestAnimationFrame(sweep)}}
new MutationObserver(queue).observe(document.body,{childList:true,subtree:true});queue();

/* ===== KLASYFIKACJA GENERALNA W STYLU FIS ===== */
function splitName(n){var t=String(n).split(' '),i=t.length-1;while(i>0&&/^(van|von|de|der|den|du|di|da|le|la|ten|ter)$/.test(t[i-1]))i--;return[t.slice(0,i).join(' '),t.slice(i).join(' ')]}
function ranks(arr,get){var out=[],prev=null,pp=1;arr.forEach(function(x,i){var v=get(x);var p=(v>0&&i>0&&v===prev)?pp:i+1;out.push(p);prev=v;pp=p});return out}
function fill(id,html){var el=document.getElementById(id);if(!el)return;el.className='fis-list';el.innerHTML=html||'<div style="padding:16px;text-align:center;color:#64748b;font-size:11px">Brak danych</div>'}
function row(pos,nm,e,pts,id){var s=id==null?splitName(nm):null;
 return '<div class="fr'+(id==null?' t':'')+'"'+(id!=null?' onclick="app.openJumperHistoryModal('+id+')"':'')+'><span class="fp">'+pos+'</span><span class="ph"></span><span class="fn">'+(id!=null?'<b class="sn">'+s[1]+'</b><span class="gn">'+s[0]+'</span>':'<b class="sn">'+nm+'</b>')+'</span><span class="fcn">'+flag(e,false)+'<i>'+(I3[iso(e)]||'')+'</i></span><span class="fpts">'+pts+'</span></div>'}
P.fisStandings=function(){
 var f=this.activeStandingsFilter,tab=this.currentStandingsTab||'individual';
 var ind={individual:['standings-body','pointsWC'],pk_individual:['standings-pk-body','pointsPK'],fc_individual:['standings-fc-body','pointsFC']};
 var tm={team:['standings-team-body',this.teamStandings],pk_team:['standings-pk-team-body',this.pkTeamStandings],fc_team:['standings-fc-team-body',this.fcTeamStandings]};
 if(ind[tab]){var k=ind[tab][1];var a=this.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}).sort(function(x,y){return (y[k]||0)-(x[k]||0)});
  var r=ranks(a,function(j){return j[k]||0});fill(ind[tab][0],a.map(function(j,i){return row(r[i],j.name,j.flag,j[k]||0,j.id)}).join(''))}
 else if(tm[tab]){var t=Object.values(tm[tab][1]||{}).filter(function(x){return !f||x.country===f}).sort(function(x,y){return y.points-x.points});
  var r2=ranks(t,function(x){return x.points});fill(tm[tab][0],t.map(function(x,i){return row(r2[i],x.country,x.flag,x.points,null)}).join(''))}
};
var rs=P.renderStandings;P.renderStandings=function(){rs.apply(this,arguments);try{this.fisStandings()}catch(e){console.error(e)}};

/* ===== AUTOMATYCZNA BELKA (jury reaguje na warunki w kwalifikacjach i obu seriach) ===== */
var AUTO=true;try{AUTO=localStorage.getItem('sjm_gate_auto')!=='0'}catch(e){}
P.seriesGate=function(){
 if(this.phase!=='ROUND1'&&this.phase!=='ROUND2')return;
 this.manualGateLock=0;this.gateCooldown=0;this.recentLandings=[];
 if(!AUTO)return;
 var ev=this.calendar[this.activeCompetitionIndex],old=this.currentGate;
 if(ev&&ev.type!=='team'&&this.currentList.length)this.currentGate=Math.max(4,Math.min(35,this.chooseBaseGate(ev,this.currentList)));
 if(this.currentGate!==old)this.showToast('⚖️ Jury: belka startowa serii '+this.currentGate,'info');
 this.updateLiveInterface();
};
['finishQualification','finishRoundOne','finishTeamRoundOne','finishNationalRoundOne'].forEach(function(n){var o=P[n];if(!o)return;P[n]=function(){o.apply(this,arguments);try{this.seriesGate()}catch(e){console.error(e)}}});
P.juryGateCheck=function(){
 if(this.phase==='END'||!AUTO)return;
 if(this.manualGateLock>0){this.manualGateLock--;return}
 if(this.gateCooldown>0){this.gateCooldown--;return}
 var ev=this.calendar[this.activeCompetitionIndex];if(!ev)return;
 var hs=ev.hs||140,rec=(this.recentLandings||[]).slice(-3),nx=this.currentList[this.currentIndex],ch=0,why='';
 var avg=rec.length?rec.reduce(function(a,b){return a+b},0)/rec.length:0;
 if(rec.length>=2&&avg>hs){ch=-1;why='skoki zbyt daleko'}
 else if(rec.length>=3&&avg<hs*.8){ch=1;why='skoki zbyt krótkie'}
 else if(rec.length>=2&&this.windSpeed<=-1.2&&avg<hs*.9){ch=1;why='wiatr w plecy'}
 else if(rec.length>=2&&this.windSpeed>=1.5&&avg>hs*.97){ch=-1;why='wiatr pod narty'}
 if(!ch&&nx&&nx.skillBase){var pr=this.predictDistance(nx.skillBase*(nx.form||1),hs,this.currentGate,this.getWindMeters(hs,this.windSpeed));if(pr>hs*1.04){ch=-1;why='ryzyko lądowania za bulą'}}
 if(ch){var g=this.currentGate+ch;if(g>=4&&g<=35&&Math.abs(g-this.baseGate)<=6){this.currentGate=g;this.gateCooldown=2;if(!this._simulating)this.showToast('⚖️ Jury: belka '+(ch>0?'w górę':'w dół')+' na '+g+' ('+why+')','info')}}
};
var uli=P.updateLiveInterface;P.updateLiveInterface=function(){if(this._simulating)return;uli.apply(this,arguments);try{
 var t=document.getElementById('table-title-mode');if(t&&this.phase!=='END'&&this.currentList&&this.currentList.length)t.innerText+=' · belka '+this.currentGate}catch(e){}};
P.openSettings=P.menuSettings=function(){var m=document.getElementById('general-modal'),c=document.getElementById('general-modal-content');if(!m||!c)return;
 c.style.background='';c.style.borderColor='';
 c.innerHTML='<div class="modal-title">⚙️ Ustawienia</div><div class="modal-text">Automatyczne ustawianie belek: jury zmienia belkę w kwalifikacjach, 1. i 2. serii w zależności od wiatru i długości skoków. Po wyłączeniu belka zmienia się tylko ręcznie.</div><button class="btn-action '+(AUTO?'btn-success':'btn-danger')+'" onclick="app.toggleGate()">Automatyczna belka: '+(AUTO?'WŁĄCZONA':'WYŁĄCZONA')+'</button><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>';
 m.classList.add('show')};
P.toggleGate=function(){AUTO=!AUTO;try{localStorage.setItem('sjm_gate_auto',AUTO?'1':'0')}catch(e){}this.gateCooldown=0;this.openSettings()};
var mb=document.querySelector('[onclick="app.menuSettings()"]');if(mb)mb.textContent='USTAWIENIA';
var bk=document.querySelector('[onclick="app.backToMainMenu()"]');

})();
</script>

<script id="sjm60">(function PATCH(){
var P=SkiManagerUltimatePro2026.prototype;
var css=document.createElement('style');
css.textContent='#fis-table-body i.ff{width:20px!important;height:20px!important}#view-standings .standing-row{display:grid;grid-template-columns:30px 1fr 40px 46px;min-height:38px}#view-standings .standing-row i.ff{width:24px!important;height:24px!important}';
document.head.appendChild(css);

/* klasyfikacje: wszystkie 6 w wyglądzie PŚ */
var rs=P.renderStandings;
P.renderStandings=function(){
 try{rs.apply(this,arguments)}catch(e){console.error(e)}
 var f=this.activeStandingsFilter,J=this.jumpers;
 function put(id,list,ind,key){
  var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText='';
  list.sort(function(a,b){return (b[key]||0)-(a[key]||0)});
  el.innerHTML=list.map(function(x,i){return '<div class="standing-row"'+(ind?' onclick="app.openJumperHistoryModal('+x.id+')"':'')+'><span class="standing-position">'+(i+1)+'</span><span class="standing-name">'+(ind?x.name:x.country)+'</span><span class="standing-country"><i class="ff">'+x.flag+'</i></span><span class="standing-points">'+(x[key]||0)+'</span></div>'}).join('')||'<div class="empty-state">Brak wyników</div>';
 }
 [['standings-body','pointsWC'],['standings-pk-body','pointsPK'],['standings-fc-body','pointsFC']].forEach(function(c){put(c[0],J.filter(function(j){return !j.retired&&(!f||j.countryName===f)}),true,c[1])});
 [['standings-team-body',this.teamStandings],['standings-pk-team-body',this.pkTeamStandings],['standings-fc-team-body',this.fcTeamStandings]].forEach(function(c){put(c[0],Object.values(c[1]||{}).filter(function(x){return !f||x.country===f}),false,'points')});
};

/* plusy i minusy: nazwisko|plus|minus|bonus na mamutach */
var T={};
("Kubacki|Bardzo mocne wybicie|Słaby na mamutach|-4;Żyła|Świetny lotnik, waleczny|Nierówne lądowanie i noty|3;Tomasiak|Duży talent, dobra technika|Małe doświadczenie na mamutach|-2;Wąsek|Solidny na dużych skoczniach|Nierówna forma|0;Zniszczoł|Dobre czucie lotu|Gubi drugi skok|1;Kot|Świetne wybicie na mniejszych skoczniach|Krótko lata na mamutach|-2;Wolny|Mocny w locie|Niestabilny na progu|1;Domen Prevc|Fenomenalny lotnik|Ryzykowne lądowania|4;Lanišek|Równy i powtarzalny|Zbyt nerwowy w kluczowych skokach|0;Zajc|Błyszczy na mamutach|Huśtawka formy|4;Kos|Dynamiczne wybicie|Nierówny sezon|0;Jelar|Lotnik|Słabszy na normalnych skoczniach|3;Kraft|Perfekcyjna technika i regularność|Czasem krótkie lądowanie przy wietrze w plecy|2;Tschofenig|Znakomite noty i stabilność|Ostrożny na mamutach|0;Embacher|Odwaga i świeżość|Brak doświadczenia|1;Hörl|Siła i równa forma|Przeciętne noty|1;Fettner|Ogromne doświadczenie|Wiek i regeneracja|0;Ryōyū Kobayashi|Genialne wyjście z progu i lot|Wrażliwy na sprzęt|3;Nikaidō|Świetny timing|Mało startów na mamutach|0;Raimund|Eksplozywne wybicie|Emocje psują drugi skok|0;Wellinger|Wysokie noty za styl|Słabszy przy wietrze w plecy|1;Geiger|Mocna psychika|Wolny na rozbiegu|0;Paschke|Równy na dużych skoczniach|Wiek|0;Hoffmann|Stabilna technika|Brakuje błysku|0;Lindvik|Świetny lotnik|Kontuzje i wahania|3;Forfang|Mocny w locie|Nierówne lądowania|3;Granerud|Potrafi dominować seriami|Duże wahania formy|2;Sundal|Równa dyspozycja|Rzadko wygrywa|0;Deschwanden|Doświadczenie i równość|Krótszy lot na mamutach|-1;Ammann|Legendarne wyczucie|Słabe lądowanie i wiek|-1;Aalto|Dobre wybicie|Niestabilny|0;Foubert|Odważny lot|Nierówny|1;Zografski|Mocny na mniejszych skoczniach|Gorszy na mamutach|-2;Aigro|Lubi duże skocznie|Huśtawka formy|1").split(';').forEach(function(s){var a=s.split('|');T[a[0]]=a});
var PL=['Mocne wybicie','Długi lot','Ładny telemark','Odporny na stres','Szybki na rozbiegu','Radzi sobie z wiatrem w plecy','Świetny na normalnych skoczniach','Równa forma','Szybko się uczy','Lotnik na mamuty','Dobry w drużynie'];
var MI=['Spóźnia wybicie','Krótki lot','Słabe lądowanie','Spala się w finale','Wolny na rozbiegu','Traci przy wietrze w plecy','Słaby na mamutach','Nierówna forma','Podatny na kontuzje','Zbyt zachowawczy'];
function trait(n){
 n=String(n);for(var k in T)if(n.endsWith(k))return T[k];
 var h=7;for(var i=0;i<n.length;i++)h=(h*31+n.charCodeAt(i))>>>0;
 var a=h%PL.length,b=(h>>>5)%MI.length;
 return [n,PL[a],MI[b],a===9?3:(b===6?-3:0)];
}
P.getJumperCharacteristics=function(n){var t=trait(n);return{pos:t[1],neg:t[2]}};
var lg=P.loadGame;P.loadGame=function(){var ok=lg.apply(this,arguments);if(ok)this.jumpers.forEach(function(j){j.chars=this.getJumperCharacteristics(j.name)},this);return ok};
var ex=P.executeSingleJumpForIndex;
P.executeSingleJumpForIndex=function(i){
 var j=this.currentList[i],ev=this.calendar[this.activeCompetitionIndex]||{},old=j.skillBase;
 if(ev.hs>=200)j.skillBase=old+Number(trait(j.realJumpName||j.name)[3]);
 try{ex.apply(this,arguments)}finally{j.skillBase=old}
};

/* zmiana pokoleń */
function rnd(a,b){return a+Math.floor(Math.random()*(b-a+1))}
var end=P.processEndOfSeason;
P.processEndOfSeason=function(){
 var J=this.jumpers,cnt={};
 J.forEach(function(j){if(j.active&&!j.retired)cnt[j.countryName]=(cnt[j.countryName]||0)+1});
 var top=J.filter(function(j){return !j.retired&&j.pointsWC>0}).sort(function(a,b){return b.pointsWC-a.pointsWC}).slice(0,5);
 J.forEach(function(j){
  if(j.retired)return;
  if(!j.peak){j.peak=rnd(24,30);j.pot=Math.min(96,j.skillBase+(j.age<25?rnd(2,14)+(Math.random()<.1?8:0):2))}
  var s=j.skillBase,r=Math.random();
  if(j.age<j.peak&&j.pot>s)s+=Math.ceil((j.pot-s)*(.15+Math.random()*.3));
  else if(j.age>j.peak+3)s-=rnd(0,3)+(j.age>=36?1:0);
  if(r<.08)s+=rnd(3,6);else if(r<.18)s-=rnd(3,6);
  if(top.indexOf(j)>=0&&Math.random()<.4)s-=rnd(1,4);
  j.skillBase=Math.max(45,Math.min(96,s));
  j.formBase=((j.formBase||1)+.92+Math.random()*.16)/2;
  if(j.age>=43||(j.age>=36&&Math.random()<(j.age-35)*.14)){j.retired=true;j.active=j.squadPK=j.squadFC=j.squadTeam=false;j.retirementReason='Koniec kariery w wieku '+j.age+' lat'}
 });
 end.apply(this,arguments);
 this.jumpers.forEach(function(j){if(!j.retired&&j.generated&&!j.peak&&j.age<=22&&Math.random()<.2)j.skillBase=Math.max(j.skillBase,rnd(70,82))});
 this.saveGame();
};
var ul=P.updateSeasonLabels;P.updateSeasonLabels=function(){ul.apply(this,arguments);var h=document.getElementById('header-season');if(h)h.textContent+=' · v67'};
/* v61 */
var st=document.createElement('style');
st.textContent='#fis-table-body i.ff,#view-standings i.ff,.sjm-res i.ff{display:inline-block!important;width:15px!important;height:15px!important;border-radius:50%;overflow:hidden;vertical-align:middle;flex:none}.sjr{display:grid;grid-template-columns:30px 1fr 30px 46px;align-items:center;min-height:38px;padding:0 6px;border-bottom:1px solid #1e293b;font-size:11px;font-weight:800;color:#f8fafc}.sjr b:nth-child(2){text-transform:uppercase}.sjr b:last-child{text-align:right}';
document.head.appendChild(st);
var prev=P.renderStandings;
P.renderStandings=function(){
 try{prev.apply(this,arguments)}catch(e){console.error(e)}
 var f=this.activeStandingsFilter,J=this.jumpers;
 function put(id,l,ind,k){var el=document.getElementById(id);if(!el)return;el.className='';el.style.cssText='';
  l.sort(function(a,b){return (b[k]||0)-(a[k]||0)});
  el.innerHTML=l.map(function(x,i){return '<div class="sjr"'+(ind?' onclick="app.openJumperHistoryModal('+x.id+')"':'')+'><b>'+(i+1)+'</b><b>'+(ind?x.name:x.country)+'</b><i class="ff">'+x.flag+'</i><b>'+(x[k]||0)+'</b></div>'}).join('')||'<div class="empty-state">Brak wyników</div>'}
 [['standings-body','pointsWC'],['standings-pk-body','pointsPK'],['standings-fc-body','pointsFC']].forEach(function(c){put(c[0],J.filter(function(j){return !j.retired&&(!f||j.countryName===f)}),true,c[1])});
 [['standings-team-body',this.teamStandings],['standings-pk-team-body',this.pkTeamStandings],['standings-fc-team-body',this.fcTeamStandings]].forEach(function(c){put(c[0],Object.values(c[1]||{}).filter(function(x){return !f||x.country===f}),false,'points')});
};

/* 10 nowych skoczni */
var pool=P.createAvailableHillsPool;
P.createAvailableHillsPool=function(){return pool.call(this).concat("Predazzo|🇮🇹|Włochy|143;Falun|🇸🇪|Szwecja|134;Zhangjiakou|🇨🇳|Chiny|140;PyeongChang|🇰🇷|Korea Południowa|142;Otepää|🇪🇪|Estonia|100;Kuopio|🇫🇮|Finlandia|127;Eisenerz|🇦🇹|Austria|109;Ramsau|🇦🇹|Austria|98;Brotterode|🇩🇪|Niemcy|117;Notodden|🇳🇴|Norwegia|98".split(';').map(function(s,i){var a=s.split('|'),h=+a[3];return{id:301+i,city:a[0],flag:a[1],country:a[2],cycle:'PK',hill:'HS '+h,hs:h,defaultGate:h>130?12:10}}))};

/* wyniki: okrągłe flagi i obie serie */
['finishCompetition','finishNationalCompetition'].forEach(function(n){var o=P[n];P[n]=function(){
 var ev=this.calendar[this.activeCompetitionIndex],d={};
 (this.currentList||[]).forEach(function(j){d[j.id]=j.round1Distance});
 o.apply(this,arguments);
 if(ev&&ev.type!=='team'){(ev.results||[]).forEach(function(r){r.d1=d[r.id]});this.saveGame()}
}});
var arch=P.openArchivedResultsModal;
P.openArchivedResultsModal=function(i){
 var ev=this.calendar[i];if(!ev||ev.status!=='finished')return arch.call(this,i);
 var rows=(ev.results||[]).map(function(r,k){
  var dist=r.distance||'-';if(r.d1&&r.d1!=='-')dist=r.d1+'<br>'+dist;
  var nm=String(r.name).replace(/^[\u{1F1E6}-\u{1F1FF}]{2}\s*/u,'');
  return '<div style="display:grid;grid-template-columns:22px 18px 1fr auto 48px;gap:5px;align-items:center;padding:5px 0;border-bottom:1px solid #334155;font-size:9px"><b>'+(k+1)+'.</b><i class="ff">'+r.flag+'</i><span>'+nm+(ev.type==='team'?'<br><small>'+dist+'</small>':'')+'</span><span>'+(ev.type==='team'?'':dist)+'</span><b style="text-align:right">'+r.totalScore+'</b></div>'}).join('');
 document.getElementById('general-modal-content').innerHTML='<div class="modal-title">🏆 '+ev.city+' ('+ev.hill+')</div><div class="sjm-res" style="max-height:55vh;overflow-y:auto">'+rows+'</div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>';
 document.getElementById('general-modal').classList.add('show');
};

/* droga wygenerowanych: FC -> PK -> PŚ */
function mark(j){if(j.pointsFC>0)j.hadFC=true;if(j.pointsPK>0)j.hadPK=true}
[['toggleJumperPK','squadPK','hadFC','Najpierw musi zdobyć punkty w FIS Cup, żeby trafić do PK.'],['toggleJumperActive','active','hadPK','Najpierw musi zdobyć punkty w PK, żeby trafić do PŚ.'],['toggleJumperTeam','squadTeam','hadPK','Najpierw musi zdobyć punkty w PK, żeby trafić do drużyny PŚ.']].forEach(function(c){
 var o=P[c[0]];P[c[0]]=function(id,e){
  var j=this.jumpers.find(function(x){return x.id===id});
  if(j&&j.generated){mark(j);if(!j[c[1]]&&!j[c[2]]){if(e)e.stopPropagation();this.showToast(c[3],'error');return}}
  return o.apply(this,arguments)}});
var load2=P.loadGame;P.loadGame=function(){var ok=load2.apply(this,arguments);if(ok)this.jumpers.forEach(function(j){if(!j.generated)return;mark(j);if(!j.hadPK)j.active=j.squadTeam=false;if(!j.hadFC){j.squadPK=false;j.squadFC=true}});return ok};
var end2=P.processEndOfSeason;P.processEndOfSeason=function(){this.jumpers.forEach(mark);return end2.apply(this,arguments)};

/* więcej imion i nazwisk */
var X={
'Austria':'Elias Moritz Valentin Severin Kilian Laurin Vinzenz Lorenz|Obermair Kofler Haselsteiner Riedl Stadlober Pointner Zauner Lechner Kirchner Prantl Seiwald Unterberger Grasser Holzinger',
'Niemcy':'Jannis Henrik Lennart Mattis Malte Carlo Bastian Ruben|Eisenbichler Vogelsang Hartwig Brenner Reichert Steinbach Falkner Kießling Ostermann Wiedemann Lindner Sattler Rieger Thalmann',
'Norwegia':'Sander Tobias Henrik Vetle Aksel Sindre Ulrik Mathias|Brekke Sandvik Lunde Ruud Myklebust Haugland Kvalheim Fossheim Romsdal Grønvold Teigen Skaar Utne Nesse',
'Słowenia':'Urban Tilen Aljaž Vid Žan Gal Bor Anej|Jelovčan Pečnik Hočevar Ambrožič Bogataj Presetnik Gorenc Rupnik Strmšek Lipovšek Debevec Krvavica Zupan Meglič',
'Japonia':'Asahi Hayato Sosuke Rento Shota Kosei Ibuki Ryuji|Arai Takeda Onishi Sugawara Chiba Kurosawa Hirose Iwasaki Sakurai Hoshino Aizawa Komatsu Ogura Nishida',
'Polska':'Tymoteusz Hubert Krystian Oliwier Gabriel Mikołaj Cyprian Kajetan|Stoch Gąsienica Byrt Czyż Mietus Kastelik Habdas Bachleda Twardosz Skupień Ruda Zapotoczny Cieńciała Murańka',
'Szwajcaria':'Nico Janis Livio Noe Andrin Dario Silvan Flurin|Amstutz Zurbriggen Imboden Caduff Berchtold Feuz Aufdenblatten Kuster Niederberger Arnet Schuler Bissig',
'Finlandia':'Aapo Veeti Roope Santeri Arttu Kasperi Jesse Miro|Ylipulli Harju Puikkonen Kokkonen Lappalainen Rautiainen Niskanen Huttunen Ruuskanen Väisänen Peltola Sorsa',
'Francja':'Mathéo Timéo Elio Sacha Aubin Loris Titouan Marius|Perret Vuillet Mougin Grandclement Bourgeois Lacoste Delorme Chapuis Michaud Poirot Jacquet Vandel',
'USA':'Aidan Landis Gunnar Anders Colton Niklas Stellan Reed|Larsen Holloway Whitaker Sorensen Brandt Kimball Maddox Ellison Thorne Lockhart Mercer Vaughn',
'Włochy':'Andrea Elia Pietro Iacopo Martino Ruben Loris Sebastiano|Dellasega Ceconi Varesco Zorzi Pertile Delvai Bonapace Moroder Insam Obwexer Senoner Kostner',
'Czechy':'Vojtěch Matyáš Tobiáš Kryštof Dominik Štěpán Vilém Prokop|Sakala Hlava Mazoch Cikl Sedlacek Polášek Kožíšek Vančura Zelenka Matura Jiroutek Hrubý'};
var gen=P.generateNameForCountry;
P.generateNameForCountry=function(c){
 var used={};(this.jumpers||[]).forEach(function(j){used[String(j.name).split(' ').pop()]=1});
 var x=X[c]&&X[c].split('|').map(function(s){return s.split(' ')}),n='';
 function any(a){return a[Math.floor(Math.random()*a.length)]}
 for(var i=0;i<80;i++){
  n=gen.call(this,c);
  if(x&&Math.random()<.65){var p=n.split(' ');n=(Math.random()<.5?any(x[0]):p[0])+' '+any(x[1])}
  if(!used[n.split(' ').pop()])break;
 }
 return n;
};

/* v62 */
var st2=document.createElement('style');
st2.textContent='#view-standings .sjr i.ff{width:16px!important;height:16px!important}#view-standings [id*="team"] .sjr i.ff{width:22px!important;height:22px!important}#fis-table-body td i.ff{width:15px!important;height:15px!important}';
document.head.appendChild(st2);

/* skocznie pogrupowane krajami */
var pool2=P.createAvailableHillsPool;
P.createAvailableHillsPool=function(){return pool2.call(this).sort(function(a,b){return a.country.localeCompare(b.country,'pl')||a.city.localeCompare(b.city,'pl')})};

/* strażnik: PŚ, PK, FC zawsze w jednym wyglądzie, nawet gdy inny kod narysuje po swojemu */
var BOX=[['standings-body','pointsWC'],['standings-pk-body','pointsPK'],['standings-fc-body','pointsFC'],['standings-team-body','teamStandings'],['standings-pk-team-body','pkTeamStandings'],['standings-fc-team-body','fcTeamStandings']];
window.addEventListener('DOMContentLoaded',function(){
 var view=document.getElementById('view-standings');
 function draw(){
  if(typeof app==='undefined'||!app)return;
  var f=app.activeStandingsFilter;
  BOX.forEach(function(c,n){
   var el=document.getElementById(c[0]);if(!el)return;
   var first=el.firstElementChild;
   if(first&&/sjr|empty-state/.test(first.className))return;
   var ind=n<3,k=ind?c[1]:'points';
   var l=ind?app.jumpers.filter(function(j){return !j.retired&&(!f||j.countryName===f)}):Object.values(app[c[1]]||{}).filter(function(x){return !f||x.country===f});
   l.sort(function(a,b){return (b[k]||0)-(a[k]||0)});
   el.className='';el.style.cssText='';
   el.innerHTML=l.map(function(x,i){return '<div class="sjr"'+(ind?' onclick="app.openJumperHistoryModal('+x.id+')"':'')+'><b>'+(i+1)+'</b><b>'+(ind?x.name:x.country)+'</b><i class="ff">'+x.flag+'</i><b>'+(x[k]||0)+'</b></div>'}).join('')||'<div class="empty-state">Brak wyników</div>';
  });
 }
 new MutationObserver(draw).observe(view,{childList:true,subtree:true});
});

/* v63 */
var st3=document.createElement('style'),css3='#view-standings .sjr i.ff{width:20px!important;height:20px!important}#view-standings [id*="team"] .sjr i.ff{width:24px!important;height:24px!important}.sjw i.ff{display:inline-block!important;width:18px!important;height:18px!important;border-radius:50%;overflow:hidden;vertical-align:middle}';
st3.textContent=css3;document.head.appendChild(st3);

var hist=P.openJumperHistoryModal;
/* v64: czytelne wyniki */
var st4=document.createElement('style');
st4.textContent='.sjt i.ff{display:inline-block!important;width:13px!important;height:13px!important;border-radius:50%;overflow:hidden}.sjg{display:grid;gap:6px;align-items:center;padding:5px 2px;border-bottom:1px solid #263450;font-size:10px;font-variant-numeric:tabular-nums}.sjg span:nth-last-child(-n+3){text-align:right}.sjh{font-size:8px;color:#94a3b8}.sja{grid-template-columns:18px 13px 1fr 38px 38px 40px}.sjb{grid-template-columns:18px 1fr 38px 38px 40px}';
document.head.appendChild(st4);
var CUP={'PŚ':['Puchar Świata','#60a5fa'],TCS:['Puchar Świata · TCS','#60a5fa'],PK:['Puchar Kontynentalny','#facc15'],FC:['FIS Cup','#c084fc'],MK:['Mistrzostwa kraju','#22d3ee']},MED=['#facc15','#cbd5e1','#d08a4e'];
function m(d){return d&&d!=='-'?String(d).replace(' m','').replace(' 💥',' ✕'):'–'}
function pl(r){return '<span style="font-weight:800;color:'+(MED[r-1]||'#f8fafc')+'">'+r+'</span>'}
function cup(c,sub){var x=CUP[c]||[c,'#f8fafc'];return '<div style="padding:8px 2px 4px;border-bottom:2px solid '+x[1]+'"><div style="font-size:11px;font-weight:800;color:'+x[1]+'">'+x[0]+'</div><div style="font-size:9px;color:#94a3b8">'+sub+'</div></div>'}

var arch2=P.openArchivedResultsModal;
P.openArchivedResultsModal=function(i){
 var ev=this.calendar[i];if(!ev||ev.status!=='finished')return arch2.call(this,i);
 var team=ev.type==='team',k=team?'sjb':'sja';
 var head='<div class="sjg sjh '+k+'"><span>#</span>'+(team?'':'<span></span>')+'<span>'+(team?'Drużyna':'Skoczek')+'</span><span>I (m)</span><span>II (m)</span><span>Nota</span></div>';
 var rows=(ev.results||[]).map(function(r,n){
  var name=String(r.name).replace(/^[\u{1F1E6}-\u{1F1FF}]{2}\s*/u,''),score=Number(r.totalScore).toFixed(1);
  if(!team)return '<div class="sjg sja">'+pl(n+1)+'<i class="ff">'+r.flag+'</i><span>'+name+'</span><span>'+m(r.d1)+'</span><span>'+m(r.distance)+'</span><span style="font-weight:800">'+score+'</span></div>';
  return '<div class="sjg sjb" style="font-weight:800">'+pl(n+1)+'<div><i class="ff">'+r.flag+'</i> '+name+'</div><span></span><span></span><span>'+score+'</span></div>'+String(r.distance||'').split('<br>').map(function(line){
   var p=line.split(': '),d=String(p[1]||'').split(' / ');if(d.length<2)d=['-',d[0]];
   return '<div class="sjg sjb" style="color:#94a3b8;font-size:9px"><span></span><div>'+p[0]+'</div><span>'+m(d[0])+'</span><span>'+m(d[1])+'</span><span></span></div>'}).join('');
 }).join('');
 var c=document.getElementById('general-modal-content');
 c.style.background='';c.style.borderColor='';
 c.innerHTML=cup(ev.cycle,'<span class="sjt"><i class="ff">'+ev.flag+'</i></span> '+ev.city+' · '+ev.hill+(team?' · drużynowy':''))+'<div class="sjt" style="max-height:55vh;overflow-y:auto;margin-top:4px">'+head+rows+'</div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>';
 document.getElementById('general-modal').classList.add('show');
};

/* v65: stara historia, okrągłe flagi, nowa generalna */
P.openJumperHistoryModal=function(id){
 var j=this.jumpers.find(function(x){return x.id===id});if(!j)return;
 var old=j.history;
 j.history=(old||[]).filter(function(h){return !h.team});
 try{hist.call(this,id)}finally{j.history=old}
};
var st5=document.createElement('style');
st5.textContent='svg.fl.r{width:16px;height:16px;border-radius:50%}.ff svg.fl.r{width:100%;height:100%}#fis-table-body tr td i.ff{width:17px!important;height:17px!important}'
+'#view-standings div.sjr.sjn{grid-template-columns:26px 28px 1fr 46px;gap:10px;min-height:46px;padding:5px 8px;font-weight:400;border-bottom:1px solid #243150}#view-standings div.sjn:nth-child(even){background:rgba(148,163,184,.07)}#view-standings div.sjr.sjn i.ff{display:inline-block!important;width:26px!important;height:26px!important}'
+'.sjn .p{font-size:13px;font-weight:800;text-align:center}.sjn .n{font-size:12px;line-height:1.25;min-width:0}.sjn .n strong{text-transform:uppercase}.sjn .n small{display:block;font-size:9px;color:#94a3b8}.sjn .s{font-size:15px;font-weight:800;text-align:right;font-variant-numeric:tabular-nums}';
document.head.appendChild(st5);
var prev5=P.renderStandings;
P.renderStandings=function(){
 try{prev5.apply(this,arguments)}catch(e){console.error(e)}
 var f=this.activeStandingsFilter,J=this.jumpers,med=['#facc15','#cbd5e1','#d08a4e'];
 function put(id,l,ind,k,col){var el=document.getElementById(id);if(!el||!l.length)return;
  l.sort(function(a,b){return (b[k]||0)-(a[k]||0)});
  el.innerHTML=l.map(function(x,i){
   var name=x.country,sub='';
   if(ind){var p=String(x.name).split(' '),last=p.pop();name=p.join(' ')+' <strong>'+last+'</strong>';sub='<small>'+x.countryName+'</small>'}else name='<strong>'+name+'</strong>';
   var pts=x[k]||0;
   return '<div class="sjr sjn"'+(ind?' onclick="app.openJumperHistoryModal('+x.id+')"':'')+'><span class="p" style="color:'+(pts&&med[i]||'#f8fafc')+'">'+(i+1)+'</span><i class="ff">'+x.flag+'</i><span class="n">'+name+sub+'</span><span class="s" style="color:'+col+'">'+pts+'</span></div>'}).join('')}
 [['standings-body','pointsWC','#60a5fa'],['standings-pk-body','pointsPK','#facc15'],['standings-fc-body','pointsFC','#c084fc']].forEach(function(c){put(c[0],J.filter(function(j){return !j.retired&&(!f||j.countryName===f)}),true,c[1],c[2])});
 [['standings-team-body',this.teamStandings,'#60a5fa'],['standings-pk-team-body',this.pkTeamStandings,'#facc15'],['standings-fc-team-body',this.fcTeamStandings,'#c084fc']].forEach(function(c){put(c[0],Object.values(c[1]||{}).filter(function(x){return !f||x.country===f}),false,'points',c[2])});
};
/* wszystkie kwadratowe flagi emoji zamieniane na okrągłe */
window.addEventListener('DOMContentLoaded',function(){
 var rx=/([\u{1F1E6}-\u{1F1FF}]{2})/u;
 function round(){
  if(!window.SJM_flag)return;
  var w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT),list=[],n;
  while((n=w.nextNode())){var p=n.parentElement;if(p&&rx.test(n.nodeValue)&&!p.closest('script,style,svg,textarea,.ff'))list.push(n)}
  list.forEach(function(t){
   var box=document.createElement('template');
   box.innerHTML=t.nodeValue.split(rx).map(function(s,i){return i%2?window.SJM_flag(s,true):s.replace(/&/g,'&amp;').replace(/</g,'&lt;')}).join('');
   t.replaceWith(box.content);
  });
 }
 new MutationObserver(round).observe(document.body,{childList:true,subtree:true,characterData:true});round();
});

/* v66 */
var st6=document.createElement('style'),c6='';
[['individual','team','#60a5fa'],['pk-ind','pk-team','#facc15'],['fc-ind','fc-team','#c084fc']].forEach(function(g){
 var a='#tab-btn-'+g[0],b='#tab-btn-'+g[1];
 c6+=a+','+b+'{color:'+g[2]+'!important;border-color:var(--border-color)!important;background:var(--bg-panel)!important}'+a+'.active,'+b+'.active{background:#334155!important;border-color:#64748b!important}';
});
c6+='#view-standings div.sjr.sjn{grid-template-columns:22px 22px 1fr 40px;gap:8px;min-height:38px;padding:3px 6px}#view-standings div.sjr.sjn i.ff{width:22px!important;height:22px!important}#view-standings .sjn .p{font-size:11px}#view-standings .sjn .n{font-size:10.5px}#view-standings .sjn .n small{font-size:8px}#view-standings .sjn .s{font-size:12.5px}'
+'.fis-table.sjw4 th:nth-child(4),.fis-table.sjw4 td:nth-child(4){display:table-cell!important;text-align:right}.fis-table.sjw4 i.ff{display:inline-block!important;width:15px!important;height:15px!important;border-radius:50%;overflow:hidden;vertical-align:middle;margin-right:4px}';
st6.textContent=c6;document.head.appendChild(st6);

/* przycisk Wyniki: jak wyniki na żywo, bez rekompensat */
var arch6=P.openArchivedResultsModal;
P.openArchivedResultsModal=function(i){
 var ev=this.calendar[i];if(!ev||ev.status!=='finished')return arch6.call(this,i);
 var team=ev.type==='team';
 function stack(a){return '<div class="dist-stack">'+a.filter(function(d){return d&&d!=='-'}).map(function(d){return '<span>'+d+'</span>'}).join('')+'</div>'}
 function tr(n,name,dist,score){return '<tr><td><strong>'+n+'</strong></td><td>'+name+'</td><td style="font-size:7px">'+dist+'</td><td><strong>'+score+'</strong></td></tr>'}
 var rows=(ev.results||[]).map(function(r,n){
  var name=String(r.name).replace(/^[\u{1F1E6}-\u{1F1FF}]{2}\s*/u,''),head='<i class="ff">'+r.flag+'</i><strong>'+name+'</strong>',score=Number(r.totalScore).toFixed(1);
  if(!team)return tr((n+1)+'.',head,stack([r.d1,r.distance]),score);
  return tr((n+1)+'.',head,'',score)+String(r.distance||'').split('<br>').map(function(line){
   var p=line.split(': ');return tr('','<span style="color:#94a3b8">'+p[0]+'</span>',stack(String(p[1]||'').split(' / ')),'')}).join('');
 }).join('');
 var c=document.getElementById('general-modal-content');
 c.style.background='';c.style.borderColor='';
 c.innerHTML='<div class="modal-title">'+ev.city+' · '+ev.hill+'</div><div class="live-table-panel"><div class="table-mode-header"><span>Wyniki końcowe</span><span class="competition-status" style="color:var(--success)">Zakończony</span></div><div class="fis-table-container" style="max-height:55vh"><table class="fis-table sjw4"><thead><tr><th>#</th><th>'+(team?'Drużyna':'Skoczek')+'</th><th>Odległość</th><th>Łącznie</th></tr></thead><tbody>'+rows+'</tbody></table></div></div><div class="modal-buttons"><button class="modal-btn modal-cancel" onclick="app.closeGeneralModal()">ZAMKNIJ</button></div>';
 document.getElementById('general-modal').classList.add('show');
};

/* v67 */
var st7=document.createElement('style');
st7.textContent='.season-end-list svg.fl.r{width:10px!important;height:10px!important;vertical-align:-1px}';
document.head.appendChild(st7);
var MD=['#facc15','#cbd5e1','#d08a4e'];

/* 1. seria zapisywana od razu przy skoku */
var ex7=P.executeSingleJumpForIndex;
P.executeSingleJumpForIndex=function(i){
 ex7.apply(this,arguments);
 var ev=this.calendar[this.activeCompetitionIndex],j=this.currentList[i];
 if(ev&&j&&this.phase==='ROUND1')(ev.d1=ev.d1||{})[j.id]=j.distance;
};
var arch7=P.openArchivedResultsModal;
P.openArchivedResultsModal=function(i){
 var ev=this.calendar[i],L=this.currentList||[];
 if(ev&&ev.type!=='team')(ev.results||[]).forEach(function(r){
  if(r.d1&&r.d1!=='-')return;
  var c=L.find(function(x){return x.id===r.id&&x.totalScore===r.totalScore});
  r.d1=(ev.d1&&ev.d1[r.id])||(c&&c.round1Distance);
 });
 arch7.call(this,i);
 if(!ev||ev.status!=='finished')return;
 var n=0;document.querySelectorAll('#general-modal-content .sjw4 tbody tr').forEach(function(tr){
  var b=tr.querySelector('td strong');if(!b)return;
  var r=parseInt(b.textContent,10);if(MD[r-1]){b.style.color=MD[r-1];b.style.fontSize='11px'}
 });
};
var h7=P.openJumperHistoryModal;
P.openJumperHistoryModal=function(id){
 h7.apply(this,arguments);
 document.querySelectorAll('#general-modal-content [style*="30vh"]>div').forEach(function(row){
  var s=row.firstElementChild,r=s&&parseInt(s.textContent,10);if(MD[r-1])s.style.color=MD[r-1];
 });
};

})();</script>
</body>
</html>
