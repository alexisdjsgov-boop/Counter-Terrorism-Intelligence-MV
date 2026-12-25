<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MCIA // Personnel Portal &amp; Operations Console</title>
    <style>
        /* =====================================================================
           1. RESET & DESIGN TOKENS (SELF-CONTAINED NATIVE CSS)
           ===================================================================== */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        :root {
            --bg-canvas: #090d16;
            --bg-surface: #0f172a;
            --bg-subtle: #1e293b;
            --bg-navy: #060a12;
            --border-light: #1e293b;
            --border-mid: #334155;
            --text-primary: #f8fafc;
            --text-secondary: #cbd5e1;
            --text-muted: #94a3b8;
            --accent-blue: #0ea5e9;
            --accent-blue-bright: #38bdf8;
            --accent-blue-hover: #0284c7;
            --accent-blue-soft: rgba(14, 165, 233, 0.14);
            --status-green: #10b981;
            --status-green-bg: rgba(16, 185, 129, 0.14);
            --status-green-border: rgba(16, 185, 129, 0.35);
            --status-amber: #f59e0b;
            --status-amber-bg: rgba(245, 158, 11, 0.14);
            --status-amber-border: rgba(245, 158, 11, 0.35);
            --status-red: #ef4444;
            --status-red-bg: rgba(239, 68, 68, 0.14);
            --status-red-border: rgba(239, 68, 68, 0.35);
            --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
            --radius-sm: 6px;
            --radius-md: 8px;
            --radius-lg: 12px;
            --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
            --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.38);
            --shadow-lg: 0 12px 32px rgba(0, 0, 0, 0.5);
            --signin-grad-top: #0b1120;
            --signin-grad-bot: #060a12;
            --globe-stage-bg: radial-gradient(circle at 30% 25%, #172554 0%, #090d16 70%, #020617 100%);
        }

        html[data-theme="light"] {
            --bg-canvas: #f8fafc;
            --bg-surface: #ffffff;
            --bg-subtle: #f1f5f9;
            --bg-navy: #0f172a;
            --border-light: #e2e8f0;
            --border-mid: #cbd5e1;
            --text-primary: #0f172a;
            --text-secondary: #475569;
            --text-muted: #64748b;
            --accent-blue: #1e3a8a;
            --accent-blue-bright: #2563eb;
            --accent-blue-hover: #1d4ed8;
            --accent-blue-soft: #eff6ff;
            --status-green: #059669;
            --status-green-bg: #ecfdf5;
            --status-green-border: #a7f3d0;
            --status-amber: #b45309;
            --status-amber-bg: #fffbeb;
            --status-amber-border: #fde68a;
            --status-red: #dc2626;
            --status-red-bg: #fef2f2;
            --status-red-border: #fecaca;
            --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
            --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.14);
            --signin-grad-top: #f1f5f9;
            --signin-grad-bot: #f8fafc;
            --globe-stage-bg: radial-gradient(circle at 30% 25%, #dbeafe 0%, #93c5fd 65%, #3b82f6 100%);
        }

        html.compact-mode .card {
            padding: 16px;
            margin-bottom: 16px;
        }

        html.compact-mode .report-item {
            padding: 14px;
            margin-bottom: 12px;
        }

        html, body {
            min-height: 100%;
            background-color: var(--bg-canvas);
            color: var(--text-primary);
            font-family: var(--font-sans);
            font-size: 15px;
            line-height: 1.5;
            -webkit-font-smoothing: antialiased;
            overflow-x: hidden;
        }

        a {
            color: var(--accent-blue-bright);
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        button, input, select, textarea {
            font-family: inherit;
            font-size: inherit;
        }

        .hidden {
            display: none !important;
        }

        .mono {
            font-family: var(--font-mono);
        }

        /* =====================================================================
           2. TOP AGENCY & CONSTITUTIONAL ARCHIVE BANNERS
           ===================================================================== */
        .agency-top-bar {
            background-color: #090d16;
            color: #f8fafc;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            padding: 6px 16px;
            text-align: center;
            border-bottom: 1px solid #1e293b;
        }

        .dev-notice-bar {
            background-color: #1e293b;
            color: #cbd5e1;
            font-size: 12px;
            padding: 8px 16px;
            text-align: center;
            border-bottom: 1px solid #334155;
        }

        .dev-notice-bar strong {
            color: #ffffff;
            font-weight: 600;
        }

        .dev-notice-bar a {
            color: #93c5fd;
            text-decoration: underline;
        }

        /* =====================================================================
           3. SIGN-IN, CREATE ACCOUNT & LOCKOUT VIEW (#signin-view)
           ===================================================================== */
        #signin-view {
            min-height: calc(100vh - 68px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 24px 16px 56px;
            background: linear-gradient(180deg, var(--signin-grad-top) 0%, var(--signin-grad-bot) 100%);
        }

        .signin-card {
            width: 100%;
            max-width: 540px;
            background-color: var(--bg-surface);
            border: 1px solid var(--border-light);
            border-top: 4px solid var(--accent-blue);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-lg);
            padding: 28px 26px;
        }

        .lockout-card {
            border-top-color: var(--status-red);
            border-color: var(--status-red-border);
        }

        .signin-header {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            padding-bottom: 18px;
            margin-bottom: 18px;
            border-bottom: 1px solid var(--border-light);
        }

        .mcia-emblem {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            background-color: var(--bg-navy);
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 12px;
            box-shadow: var(--shadow-sm);
        }

        .signin-agency-label {
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.08em;
            text-transform: uppercase;
            color: var(--accent-blue);
            margin-bottom: 4px;
        }

        .signin-title {
            font-size: 20px;
            font-weight: 700;
            color: var(--text-primary);
            line-height: 1.25;
        }

        .signin-subtitle {
            font-size: 13px;
            color: var(--text-secondary);
            margin-top: 4px;
        }

        .auth-mode-switch {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 6px;
            background-color: var(--bg-subtle);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 4px;
            margin-bottom: 18px;
        }

        .auth-mode-btn {
            border: none;
            background: transparent;
            color: var(--text-secondary);
            font-size: 13px;
            font-weight: 600;
            padding: 8px 12px;
            border-radius: var(--radius-sm);
            cursor: pointer;
            transition: background-color 0.15s ease, color 0.15s ease;
        }

        .auth-mode-btn.active {
            background-color: var(--bg-surface);
            color: var(--accent-blue);
            box-shadow: var(--shadow-sm);
        }

        .form-group {
            margin-bottom: 14px;
        }

        .form-label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 6px;
        }

        .form-control {
            width: 100%;
            padding: 10px 12px;
            background-color: var(--bg-surface);
            border: 1px solid var(--border-mid);
            border-radius: var(--radius-md);
            color: var(--text-primary);
            font-size: 14px;
            transition: border-color 0.15s ease, box-shadow 0.15s ease;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--accent-blue-bright);
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.14);
        }

        .form-control::placeholder {
            color: #94a3b8;
        }

        .pin-input-wrap {
            position: relative;
            display: flex;
            align-items: center;
        }

        .pin-input-wrap .form-control {
            padding-right: 68px;
            font-family: var(--font-mono);
            letter-spacing: 0.04em;
        }

        .pin-toggle-btn {
            position: absolute;
            right: 8px;
            background: var(--bg-subtle);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-sm);
            color: var(--text-secondary);
            font-size: 11px;
            font-weight: 600;
            padding: 4px 8px;
            cursor: pointer;
        }

        .pin-toggle-btn:hover {
            background: var(--border-mid);
            color: var(--text-primary);
        }

        .form-helper {
            display: block;
            font-size: 12px;
            color: var(--text-muted);
            margin-top: 5px;
        }

        .checkbox-row {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 16px;
            cursor: pointer;
            user-select: none;
        }

        .checkbox-row input[type="checkbox"] {
            width: 16px;
            height: 16px;
            accent-color: var(--accent-blue-bright);
            cursor: pointer;
        }

        .checkbox-row span {
            font-size: 13px;
            color: var(--text-secondary);
        }

        .error-banner {
            background-color: var(--status-red-bg);
            border: 1px solid var(--status-red-border);
            color: var(--status-red);
            border-radius: var(--radius-md);
            padding: 10px 12px;
            font-size: 13px;
            font-weight: 500;
            margin-bottom: 14px;
        }

        .success-banner {
            background-color: var(--status-green-bg);
            border: 1px solid var(--status-green-border);
            color: var(--status-green);
            border-radius: var(--radius-md);
            padding: 12px 14px;
            font-size: 13px;
            font-weight: 500;
            margin-bottom: 14px;
        }

        .status-lookup-box {
            margin-top: 16px;
            padding: 14px;
            background-color: var(--bg-canvas);
            border-radius: var(--radius-md);
            border: 1px solid var(--border-light);
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 10px 16px;
            border-radius: var(--radius-md);
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid transparent;
            transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;
            text-decoration: none !important;
        }

        .btn-primary {
            background-color: var(--accent-blue);
            color: #ffffff;
        }

        .btn-primary:hover {
            background-color: var(--accent-blue-hover);
        }

        .btn-secondary {
            background-color: var(--bg-surface);
            color: var(--text-primary);
            border-color: var(--border-mid);
        }

        .btn-secondary:hover {
            background-color: var(--bg-subtle);
        }

        .btn-ghost {
            background-color: transparent;
            color: var(--text-secondary);
            border-color: transparent;
        }

        .btn-ghost:hover {
            background-color: var(--bg-subtle);
            color: var(--text-primary);
        }

        .btn-success {
            background-color: var(--status-green);
            color: #ffffff;
        }

        .btn-success:hover {
            background-color: #047857;
        }

        .btn-danger-outline {
            background-color: var(--bg-surface);
            color: var(--status-red);
            border-color: var(--status-red-border);
        }

        .btn-danger-outline:hover {
            background-color: var(--status-red-bg);
        }

        .btn-sm {
            padding: 6px 12px;
            font-size: 12px;
        }

        .btn-full {
            width: 100%;
            padding: 11px 16px;
        }

        .signin-footer {
            margin-top: 18px;
            padding-top: 14px;
            border-top: 1px solid var(--border-light);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
            text-align: center;
        }

        .link-btn {
            background: none;
            border: none;
            color: var(--accent-blue-bright);
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            padding: 2px 4px;
        }

        .link-btn:hover {
            text-decoration: underline;
        }

        .signin-disclaimer {
            font-size: 11px;
            color: var(--text-muted);
        }

        /* =====================================================================
           4. AUTHENTICATED WORKSPACE (#app-view)
           ===================================================================== */
        #app-view {
            display: none;
            min-height: calc(100vh - 68px);
            flex-direction: column;
        }

        .app-header {
            background-color: var(--bg-navy);
            color: #ffffff;
            border-bottom: 1px solid #1e293b;
        }

        .container {
            width: 100%;
            max-width: 1240px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .header-top {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
            padding: 16px 0;
        }

        .brand-block {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .brand-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            background-color: #1e293b;
            border: 1px solid #334155;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #93c5fd;
            flex-shrink: 0;
        }

        .brand-title {
            font-size: 16px;
            font-weight: 700;
            letter-spacing: 0.01em;
            color: #ffffff;
        }

        .brand-sub {
            font-size: 12px;
            color: #94a3b8;
        }

        .header-controls {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 10px;
        }

        .officer-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background-color: #1e293b;
            border: 1px solid #334155;
            border-radius: var(--radius-md);
            padding: 6px 12px;
            font-size: 12px;
        }

        .status-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background-color: #10b981;
            flex-shrink: 0;
        }

        .officer-name-text {
            font-weight: 600;
            color: #ffffff;
        }

        .officer-div-text {
            color: #93c5fd;
            font-family: var(--font-mono);
            font-size: 11px;
        }

        .header-btn {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background-color: #1e293b;
            border: 1px solid #334155;
            color: #e2e8f0;
            border-radius: var(--radius-md);
            padding: 6px 12px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.15s ease;
        }

        .header-btn:hover {
            background-color: #334155;
            color: #ffffff;
        }

        .utc-badge {
            background-color: #020617;
            border: 1px solid #1e293b;
            border-radius: var(--radius-md);
            padding: 6px 10px;
            font-family: var(--font-mono);
            font-size: 12px;
            color: #cbd5e1;
        }

        .nav-tabs {
            display: flex;
            gap: 4px;
            overflow-x: auto;
            border-top: 1px solid #1e293b;
            padding-top: 8px;
        }

        .tab-btn {
            background: transparent;
            border: none;
            border-bottom: 3px solid transparent;
            color: #94a3b8;
            font-size: 13px;
            font-weight: 600;
            padding: 10px 14px;
            cursor: pointer;
            white-space: nowrap;
            transition: color 0.15s ease, border-color 0.15s ease;
        }

        .tab-btn:hover {
            color: #ffffff;
        }

        .tab-btn.active {
            color: #ffffff;
            border-bottom-color: #3b82f6;
        }

        .workspace-main {
            flex: 1;
            padding: 26px 0 56px;
        }

        .card {
            background-color: var(--bg-surface);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-sm);
            padding: 24px;
            margin-bottom: 24px;
        }

        .card-header {
            display: flex;
            flex-wrap: wrap;
            align-items: flex-start;
            justify-content: space-between;
            gap: 16px;
            padding-bottom: 16px;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border-light);
        }

        .card-kicker {
            font-size: 11px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.06em;
            color: var(--accent-blue);
            margin-bottom: 4px;
        }

        .card-title {
            font-size: 18px;
            font-weight: 700;
            color: var(--text-primary);
        }

        .card-desc {
            font-size: 13px;
            color: var(--text-secondary);
            margin-top: 4px;
            max-width: 780px;
        }

        .btn-group {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
        }

        .two-col-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 24px;
        }

        @media (min-width: 960px) {
            .two-col-grid {
                grid-template-columns: 400px 1fr;
                align-items: start;
            }
            .globe-layout-grid {
                grid-template-columns: 1.45fr 1fr;
                align-items: start;
            }
        }

        .form-row-2 {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
        }

        @media (min-width: 560px) {
            .form-row-2 {
                grid-template-columns: 1fr 1fr;
            }
        }

        /* OSIRIS Layer Checkboxes */
        .layers-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
            gap: 10px;
            margin: 16px 0 20px;
        }

        .layer-item {
            display: flex;
            align-items: flex-start;
            gap: 10px;
            padding: 10px 12px;
            background-color: var(--bg-canvas);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            cursor: pointer;
            transition: border-color 0.15s ease, background-color 0.15s ease;
        }

        .layer-item:hover {
            border-color: var(--border-mid);
            background-color: var(--bg-subtle);
        }

        .layer-item input[type="checkbox"] {
            margin-top: 3px;
            accent-color: var(--accent-blue);
            cursor: pointer;
        }

        .layer-code {
            display: block;
            font-family: var(--font-mono);
            font-size: 12px;
            font-weight: 600;
            color: var(--text-primary);
        }

        .layer-domain {
            display: block;
            font-size: 11px;
            color: var(--text-muted);
        }

        .url-bar-box {
            background-color: var(--bg-subtle);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 14px;
        }

        .url-bar-row {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 8px;
        }

        .url-bar-row input {
            flex: 1;
            min-width: 240px;
            font-family: var(--font-mono);
            font-size: 12px;
            background-color: var(--bg-surface);
        }

        .iframe-wrap {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid var(--border-light);
        }

        .iframe-notice {
            background-color: var(--status-amber-bg);
            border: 1px solid var(--status-amber-border);
            color: var(--status-amber);
            border-radius: var(--radius-md);
            padding: 10px 14px;
            font-size: 12px;
            margin-bottom: 12px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
        }

        .osiris-iframe {
            width: 100%;
            height: 520px;
            border: 1px solid var(--border-mid);
            border-radius: var(--radius-md);
            background-color: #0f172a;
        }

        /* 3D Globe Canvas, Callout & Inspector */
        .globe-stage-wrap {
            position: relative;
            background: var(--globe-stage-bg);
            border: 1px solid var(--border-mid);
            border-radius: var(--radius-lg);
            overflow: hidden;
            min-height: 460px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        #globe-canvas {
            width: 100%;
            height: 470px;
            display: block;
            cursor: grab;
            touch-action: none;
        }

        #globe-canvas.dragging {
            cursor: grabbing;
        }

        .globe-hud-top {
            position: absolute;
            top: 12px;
            left: 12px;
            right: 12px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            pointer-events: none;
        }

        .globe-hud-pill {
            background-color: rgba(15, 23, 42, 0.86);
            border: 1px solid rgba(148, 163, 184, 0.25);
            color: #e2e8f0;
            font-family: var(--font-mono);
            font-size: 11px;
            padding: 5px 10px;
            border-radius: 999px;
            backdrop-filter: blur(4px);
        }

        .globe-pinned-callout {
            position: absolute;
            top: 52px;
            right: 12px;
            z-index: 10;
            width: 260px;
            max-width: calc(100% - 24px);
            background-color: rgba(15, 23, 42, 0.94);
            border: 1px solid rgba(96, 165, 250, 0.45);
            border-radius: var(--radius-md);
            padding: 12px;
            color: #f8fafc;
            box-shadow: var(--shadow-lg);
        }

        .globe-hud-bottom {
            position: absolute;
            bottom: 12px;
            left: 12px;
            right: 12px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            pointer-events: none;
        }

        .globe-legend {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            background-color: rgba(15, 23, 42, 0.86);
            border: 1px solid rgba(148, 163, 184, 0.22);
            padding: 6px 12px;
            border-radius: var(--radius-md);
            font-size: 11px;
            color: #cbd5e1;
        }

        .legend-dot {
            display: inline-block;
            width: 8px;
            height: 8px;
            border-radius: 50%;
            margin-right: 5px;
        }

        .globe-tooltip {
            position: fixed;
            z-index: 150;
            pointer-events: none;
            background-color: rgba(15, 23, 42, 0.96);
            color: #ffffff;
            border: 1px solid #334155;
            border-radius: var(--radius-md);
            padding: 8px 12px;
            font-size: 12px;
            box-shadow: var(--shadow-lg);
            max-width: 270px;
        }

        .event-feed-list {
            max-height: 280px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .event-row-item {
            text-align: left;
            width: 100%;
            background-color: var(--bg-canvas);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 10px 12px;
            cursor: pointer;
            transition: border-color 0.15s ease, background-color 0.15s ease;
        }

        .event-row-item:hover, .event-row-item.selected {
            border-color: var(--accent-blue-bright);
            background-color: var(--accent-blue-soft);
        }

        .inspector-box {
            background-color: var(--bg-canvas);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 16px;
        }

        /* Badges & Status */
        .badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 3px 8px;
            border-radius: 999px;
            font-size: 11px;
            font-weight: 600;
            border: 1px solid transparent;
        }

        .badge-blue {
            background-color: var(--accent-blue-soft);
            color: var(--accent-blue);
            border-color: #bfdbfe;
        }

        .badge-slate {
            background-color: var(--bg-subtle);
            color: var(--text-secondary);
            border-color: var(--border-light);
        }

        .badge-synced {
            background-color: var(--status-green-bg);
            color: var(--status-green);
            border-color: var(--status-green-border);
        }

        .badge-pending {
            background-color: var(--status-amber-bg);
            color: var(--status-amber);
            border-color: var(--status-amber-border);
        }

        .badge-failed {
            background-color: var(--status-red-bg);
            color: var(--status-red);
            border-color: var(--status-red-border);
        }

        .report-item {
            background-color: var(--bg-surface);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-lg);
            padding: 20px;
            margin-bottom: 16px;
            box-shadow: var(--shadow-sm);
        }

        .report-item-top {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            gap: 12px;
            padding-bottom: 12px;
            margin-bottom: 12px;
            border-bottom: 1px solid var(--border-light);
        }

        .report-title {
            font-size: 16px;
            font-weight: 700;
            color: var(--text-primary);
            margin-top: 8px;
        }

        .report-summary-box {
            background-color: var(--bg-subtle);
            border-left: 3px solid var(--accent-blue);
            padding: 8px 12px;
            font-size: 13px;
            color: var(--text-primary);
            margin-bottom: 12px;
            border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
        }

        .report-body {
            font-size: 14px;
            color: var(--text-secondary);
            white-space: pre-line;
            line-height: 1.6;
        }

        .report-footer {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            margin-top: 14px;
            padding-top: 12px;
            border-top: 1px solid var(--border-light);
            font-size: 12px;
            color: var(--text-muted);
        }

        .empty-state {
            background-color: var(--bg-surface);
            border: 1px dashed var(--border-mid);
            border-radius: var(--radius-lg);
            padding: 40px 24px;
            text-align: center;
        }

        .empty-state-title {
            font-size: 15px;
            font-weight: 600;
            color: var(--text-primary);
            margin-bottom: 4px;
        }

        .empty-state-sub {
            font-size: 13px;
            color: var(--text-muted);
        }

        .table-wrap {
            width: 100%;
            overflow-x: auto;
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 13px;
        }

        thead {
            background-color: var(--bg-subtle);
            border-bottom: 1px solid var(--border-light);
        }

        th {
            padding: 10px 14px;
            font-weight: 600;
            color: var(--text-primary);
            white-space: nowrap;
        }

        td {
            padding: 10px 14px;
            border-bottom: 1px solid var(--border-light);
            color: var(--text-secondary);
        }

        tbody tr:last-child td {
            border-bottom: none;
        }

        tbody tr:hover {
            background-color: var(--bg-subtle);
        }

        .code-block {
            background-color: #0f172a;
            color: #e2e8f0;
            font-family: var(--font-mono);
            font-size: 12px;
            line-height: 1.55;
            padding: 16px;
            border-radius: var(--radius-md);
            overflow-x: auto;
            white-space: pre;
        }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 100;
            background-color: rgba(15, 23, 42, 0.65);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 16px;
            overflow-y: auto;
        }

        .modal-card {
            background-color: var(--bg-surface);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-lg);
            width: 100%;
            max-width: 700px;
            max-height: 90vh;
            overflow-y: auto;
            padding: 24px 28px;
        }

        .toast-stack {
            position: fixed;
            bottom: 44px;
            right: 20px;
            z-index: 200;
            display: flex;
            flex-direction: column;
            gap: 8px;
            pointer-events: none;
        }

        .toast-item {
            background-color: var(--bg-navy);
            color: #ffffff;
            border-left: 4px solid #3b82f6;
            padding: 10px 16px;
            border-radius: var(--radius-md);
            font-size: 13px;
            font-weight: 500;
            box-shadow: var(--shadow-md);
        }

        .toast-item.success {
            border-left-color: #10b981;
        }

        .toast-item.warn {
            border-left-color: #f59e0b;
        }

        .wire-strip {
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid var(--border-light);
        }

        .wire-strip-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            margin-top: 12px;
        }

        @media (min-width: 820px) {
            .wire-strip-grid {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        .wire-mini-card {
            background-color: var(--bg-canvas);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 14px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 8px;
        }

        .wire-mini-title {
            font-size: 13px;
            font-weight: 700;
            color: var(--text-primary);
            line-height: 1.35;
        }

        .badge-agency-dhs {
            background-color: rgba(37, 99, 235, 0.14);
            color: #60a5fa;
            border-color: rgba(96, 165, 250, 0.35);
        }

        html[data-theme="light"] .badge-agency-dhs {
            background-color: #eff6ff;
            color: #1d4ed8;
            border-color: #bfdbfe;
        }

        .badge-agency-fbi {
            background-color: rgba(16, 185, 129, 0.14);
            color: #34d399;
            border-color: rgba(52, 211, 153, 0.35);
        }

        html[data-theme="light"] .badge-agency-fbi {
            background-color: #f0fdf4;
            color: #15803d;
            border-color: #bbf7d0;
        }

        .badge-agency-cia {
            background-color: rgba(139, 92, 246, 0.15);
            color: #c4b5fd;
            border-color: rgba(196, 181, 253, 0.35);
        }

        html[data-theme="light"] .badge-agency-cia {
            background-color: #faf5ff;
            color: #6d28d9;
            border-color: #ddd6fe;
        }

        .badge-agency-ic {
            background-color: rgba(249, 115, 22, 0.15);
            color: #fdba74;
            border-color: rgba(253, 186, 116, 0.35);
        }

        html[data-theme="light"] .badge-agency-ic {
            background-color: #fff7ed;
            color: #c2410c;
            border-color: #fed7aa;
        }

        .feed-health-row {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 14px;
        }

        .portal-cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
            gap: 12px;
            margin-top: 16px;
        }

        .portal-launch-card {
            background-color: var(--bg-canvas);
            border: 1px solid var(--border-light);
            border-radius: var(--radius-md);
            padding: 14px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 10px;
        }

        .app-footer {
            background-color: var(--bg-surface);
            border-top: 1px solid var(--border-light);
            padding: 16px 0 42px;
            font-size: 12px;
            color: var(--text-muted);
        }

        .footer-inner {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            gap: 8px;
        }

        #action-readout {
            position: fixed;
            bottom: 10px;
            left: 12px;
            z-index: 180;
            background-color: rgba(15, 23, 42, 0.9);
            color: #cbd5e1;
            border: 1px solid #334155;
            border-radius: var(--radius-sm);
            padding: 4px 10px;
            font-family: var(--font-mono);
            font-size: 11px;
            pointer-events: none;
            box-shadow: var(--shadow-sm);
            max-width: calc(100vw - 24px);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
    </style>
</head>
<body>

    <!-- Top Agency Banner -->
    <div class="agency-top-bar">
        MEROVANIAN CENTRAL INTELLIGENCE AGENCY (MCIA) // INDEPENDENT OF THE DEPARTMENT OF NATIONAL SECURITY
    </div>

    <!-- Constitutional & Legacy Archive Notice Banner -->
    <div class="dev-notice-bar">
        <strong>REPUBLIC OF MEROVANA CONSTITUTIONAL RECORDS:</strong> 46 active proclamations &bull; Legacy archive at
        <a href="https://sites.google.com/view/merovana/home" target="_blank" rel="noopener noreferrer">sites.google.com/view/merovana/home</a>
    </div>

    <!-- Toast Stack -->
    <div id="toast-stack" class="toast-stack" aria-live="polite"></div>

    <!-- Subtle Bottom-Left Action Readout -->
    <div id="action-readout" aria-live="polite">ACTION: READY // PORTAL INITIALIZED</div>

    <!-- 3D Globe Hover Tooltip -->
    <div id="globe-tooltip" class="globe-tooltip hidden"></div>

    <!-- =====================================================================
         1. PRE-AUTH GATE: SIGN-IN, CREATE ACCOUNT & LOCKOUT (#signin-view)
         ===================================================================== -->
    <main id="signin-view">
        <!-- Lockout View (Shown Only When 5 / 5 Failed Attempts Occur) -->
        <div id="lockout-view" class="signin-card lockout-card hidden" role="alert" aria-live="assertive">
            <div class="signin-header">
                <div class="mcia-emblem" style="background-color:#991b1b;" aria-hidden="true">
                    <svg width="26" height="26" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01M5.07 19h13.86c1.54 0 2.5-1.67 1.73-3L13.73 4c-.77-1.33-2.69-1.33-3.46 0L3.34 16c-.77 1.33.19 3 1.73 3z"/>
                    </svg>
                </div>
                <div class="signin-agency-label" style="color:var(--status-red);">Terminal Lockout</div>
                <h1 class="signin-title">5 / 5 Failed Sign-In Attempts</h1>
                <p class="signin-subtitle">Sign-in attempts on this terminal have reached 5 of 5.</p>
            </div>

            <div class="error-banner" style="margin-bottom:14px;">
                <div><strong>Event Logged:</strong> <span class="mono">PERMANENT_LOCKOUT_5_OF_5</span></div>
                <div id="lockout-timestamp" class="mono" style="font-size:11px; margin-top:4px;"></div>
                <div id="lockout-last-id" class="mono" style="font-size:11px; margin-top:2px;"></div>
            </div>

            <button type="button" id="reset-lockout-btn" class="btn btn-secondary btn-full" onclick="resetLockoutCounter()">
                Reset Attempt Counter
            </button>

            <div class="signin-footer">
                <span class="signin-disclaimer">Republic of Merovana Constitutional Records (46 active proclamations) &bull; <a href="https://sites.google.com/view/merovana/home" target="_blank" rel="noopener noreferrer">Legacy Archive</a></span>
            </div>
        </div>

        <!-- Active Sign-In & Create Account Card -->
        <div id="auth-card" class="signin-card">
            <div class="signin-header">
                <div class="mcia-emblem" aria-hidden="true">
                    <svg width="26" height="26" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 2L4 5.5v6.09c0 5.05 3.41 9.76 8 10.91 4.59-1.15 8-5.86 8-10.91V5.5L12 2z"/>
                        <circle cx="12" cy="11.5" r="2.6" stroke-width="1.8"/>
                    </svg>
                </div>
                <div class="signin-agency-label">Merovanian Central Intelligence Agency</div>
                <h1 class="signin-title">MCIA Personnel Access</h1>
                <p class="signin-subtitle">Operations, Micronation Tracker &amp; Intelligence Portal</p>
            </div>

            <!-- Mode Switcher -->
            <div class="auth-mode-switch" role="tablist">
                <button type="button" id="mode-signin-btn" class="auth-mode-btn active" onclick="switchAuthMode('signin')">Officer Sign-In</button>
                <button type="button" id="mode-register-btn" class="auth-mode-btn" onclick="switchAuthMode('register')">Create Account</button>
            </div>

            <!-- MODE A: OFFICER SIGN-IN FORM -->
            <form id="signin-form" novalidate onsubmit="return handleSignInSubmit(event)">
                <div id="signin-error" class="error-banner hidden" role="alert"></div>

                <div class="form-group">
                    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:6px;">
                        <label for="login-id" class="form-label" style="margin:0;">Officer ID / Handle</label>
                        <button type="button" id="fill-mcia01-btn" class="link-btn" onclick="fillMcia01Credentials()">Fill MCIA-01</button>
                    </div>
                    <input type="text" id="login-id" class="form-control mono" placeholder="MCIA-01" autocomplete="username">
                </div>

                <div class="form-group">
                    <label for="login-pass" class="form-label">Passcode</label>
                    <div class="pin-input-wrap">
                        <input type="password" id="login-pass" class="form-control" placeholder="Enter passcode" autocomplete="current-password">
                        <button type="button" id="toggle-pass-btn" class="pin-toggle-btn" aria-pressed="false">Show</button>
                    </div>
                </div>

                <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:14px;">
                    <label class="checkbox-row" style="margin:0;">
                        <input type="checkbox" id="remember-session" checked>
                        <span>Remember session on this device</span>
                    </label>
                </div>

                <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:16px;">
                    <span id="attempt-counter-label" class="mono" style="font-size:11px; color:var(--text-muted);">Failed attempts: 0 / 5</span>
                    <button type="button" id="reset-lockout-card-btn" class="link-btn" onclick="resetLockoutCounter()">Reset Lockout Counter</button>
                </div>

                <button type="submit" id="signin-btn" class="btn btn-primary btn-full">
                    Sign In to Portal
                </button>
            </form>

            <!-- MODE B: CREATE ACCOUNT (PENDING_APPROVAL WITH PROOF OF MCIA SERVICE) -->
            <form id="register-form" class="hidden" novalidate onsubmit="return handleRegisterSubmit(event)">
                <div id="reg-error" class="error-banner hidden" role="alert"></div>
                <div id="reg-success" class="success-banner hidden" role="status"></div>

                <div class="form-row-2">
                    <div class="form-group">
                        <label for="reg-name" class="form-label">Full Name</label>
                        <input type="text" id="reg-name" class="form-control" placeholder="e.g., Agent K. Vance">
                    </div>
                    <div class="form-group">
                        <label for="reg-handle" class="form-label">Officer ID / Handle</label>
                        <input type="text" id="reg-handle" class="form-control mono" placeholder="e.g., OFFICER-19">
                    </div>
                </div>

                <div class="form-row-2">
                    <div class="form-group">
                        <label for="reg-division" class="form-label">Rank / Role</label>
                        <select id="reg-division" class="form-control">
                            <option value="Intelligence Analyst">Intelligence Analyst</option>
                            <option value="Field Operations Officer">Field Operations Officer</option>
                            <option value="OSINT & Geospatial Officer">OSINT &amp; Geospatial Officer</option>
                            <option value="Proclamation & Legal Counsel">Proclamation &amp; Legal Counsel</option>
                            <option value="Senior Directorate Officer">Senior Directorate Officer</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="reg-service-type" class="form-label">MCIA Service Assignment</label>
                        <select id="reg-service-type" class="form-control">
                            <option value="Active Duty MCIA Service">Active Duty MCIA Service</option>
                            <option value="Field / Liaison Assignment">Field / Liaison Assignment</option>
                            <option value="Geospatial & Wire Analysis">Geospatial &amp; Wire Analysis</option>
                            <option value="Constitutional & Legal Review">Constitutional &amp; Legal Review</option>
                        </select>
                    </div>
                </div>

                <div class="form-group">
                    <label for="reg-ref" class="form-label">Credential / Order Reference ID</label>
                    <input type="text" id="reg-ref" class="form-control mono" placeholder="e.g., ORD-2026-046 / CRED-882">
                </div>

                <div class="form-group">
                    <label for="reg-proof" class="form-label">Service Proof</label>
                    <textarea id="reg-proof" class="form-control" rows="3" placeholder="MCIA unit, assignment history, authorizing order ID, and service verification details..."></textarea>
                </div>

                <div class="form-group">
                    <label for="reg-file" class="form-label">Service Proof Attachment (Optional)</label>
                    <input type="file" id="reg-file" class="form-control" style="padding:7px 10px; font-size:12px;" onchange="handleProofFileSelect(event)">
                    <span id="reg-file-label" class="form-helper">Text, document, or image verification file via FileReader.</span>
                </div>

                <div class="form-row-2">
                    <div class="form-group">
                        <label for="reg-pass" class="form-label">Create Passcode (4+ chars)</label>
                        <div class="pin-input-wrap">
                            <input type="password" id="reg-pass" class="form-control mono" placeholder="Min 4 characters">
                            <button type="button" id="toggle-reg-pass-btn" class="pin-toggle-btn" aria-pressed="false">Show</button>
                        </div>
                    </div>
                    <div class="form-group">
                        <label for="reg-pass-confirm" class="form-label">Confirm Passcode</label>
                        <input type="password" id="reg-pass-confirm" class="form-control mono" placeholder="Re-enter passcode">
                    </div>
                </div>

                <button type="submit" id="register-btn" class="btn btn-primary btn-full">
                    Submit Account (PENDING_APPROVAL)
                </button>

                <!-- Application Status Lookup Box -->
                <div class="status-lookup-box">
                    <label for="status-lookup-input" class="form-label" style="font-size:12px; margin-bottom:6px;">Application Status Lookup</label>
                    <div style="display:flex; gap:8px;">
                        <input type="text" id="status-lookup-input" class="form-control mono" style="font-size:12px; padding:8px 10px;" placeholder="Enter Officer ID / Handle">
                        <button type="button" id="status-lookup-btn" class="btn btn-secondary btn-sm" onclick="checkApplicationStatus()">Check Status</button>
                    </div>
                    <div id="status-lookup-result" class="form-helper" style="margin-top:8px;">Look up <span class="mono">PENDING_APPROVAL</span>, <span class="mono">APPROVED</span>, or <span class="mono">REJECTED</span> status.</div>
                </div>
            </form>

            <div class="signin-footer">
                <button type="button" id="signin-sheets-btn" class="link-btn" onclick="openSheetsModal()">
                    Google Sheets Sync
                </button>
                <span class="signin-disclaimer">MCIA &bull; Independent of the Department of National Security &bull; <a href="https://sites.google.com/view/merovana/home" target="_blank" rel="noopener noreferrer">Legacy Archive</a></span>
            </div>
        </div>
    </main>

    <!-- =====================================================================
         2. MAIN AUTHENTICATED WORKSPACE (#app-view)
         ===================================================================== -->
    <div id="app-view">
        <header class="app-header">
            <div class="container">
                <div class="header-top">
                    <div class="brand-block">
                        <div class="brand-icon" aria-hidden="true">
                            <svg width="22" height="22" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M12 2L4 5.5v6.09c0 5.05 3.41 9.76 8 10.91 4.59-1.15 8-5.86 8-10.91V5.5L12 2z"/>
                                <circle cx="12" cy="11.5" r="2.5" stroke-width="1.8"/>
                            </svg>
                        </div>
                        <div>
                            <div class="brand-title">MEROVANIAN CENTRAL INTELLIGENCE AGENCY (MCIA)</div>
                            <div class="brand-sub">Independent of Department of National Security &bull; 46 Active Proclamations</div>
                        </div>
                    </div>

                    <div class="header-controls">
                        <div class="officer-pill">
                            <span class="status-dot"></span>
                            <span id="hdr-officer-id" class="mono" style="color:#93c5fd; font-weight:700;">MCIA-01</span>
                            <span style="color:#475569;">&bull;</span>
                            <span id="hdr-officer-name" class="officer-name-text">Officer</span>
                            <span style="color:#475569;">|</span>
                            <span id="hdr-officer-role" class="officer-div-text">Role</span>
                        </div>

                        <button type="button" id="open-sheets-btn" class="header-btn" onclick="openSheetsModal()" title="Configure Google Sheets Webhook">
                            <span id="hdr-sync-dot" class="status-dot" style="background-color:#64748b;"></span>
                            <span>Google Sheets:</span>
                            <span id="hdr-sync-text" class="mono" style="color:#94a3b8;">Not Configured</span>
                        </button>

                        <button type="button" class="header-btn theme-toggle-btn" onclick="toggleThemeMode()">Theme: Dark</button>

                        <button type="button" id="open-settings-btn" class="header-btn" onclick="openSettingsModal()">Settings</button>

                        <div class="utc-badge" id="utc-clock">--:--:--Z</div>

                        <button type="button" id="signout-btn" class="header-btn" onclick="handleSignOut()">
                            Sign Out
                        </button>
                    </div>
                </div>

                <!-- 6 Clean Workspace Tabs -->
                <nav class="nav-tabs" aria-label="Primary Workspace Sections">
                    <button type="button" id="tab-btn-ops" class="tab-btn active" data-target="panel-ops" onclick="switchTab('panel-ops')">1. Operations &amp; 3D Globe</button>
                    <button type="button" id="tab-btn-micronations" class="tab-btn" data-target="panel-micronations" onclick="switchTab('panel-micronations')">2. Micronation Tracker &amp; Resources</button>
                    <button type="button" id="tab-btn-wire" class="tab-btn" data-target="panel-wire" onclick="switchTab('panel-wire')">3. External Intel Wire</button>
                    <button type="button" id="tab-btn-reports" class="tab-btn" data-target="panel-reports" onclick="switchTab('panel-reports')">4. Intelligence Reports &amp; Briefings</button>
                    <button type="button" id="tab-btn-approvals" class="tab-btn" data-target="panel-approvals" onclick="switchTab('panel-approvals')">5. MCIA-01 Console (<span id="pending-approvals-badge">0</span>)</button>
                    <button type="button" id="tab-btn-audit" class="tab-btn" data-target="panel-audit" onclick="switchTab('panel-audit')">6. Access Audit Log</button>
                </nav>
            </div>
        </header>

        <main class="workspace-main">
            <div class="container">

                <!-- ===========================================================
                     TAB 1: OPERATIONS & 3D GLOBE + OSIRIS 14-LAYER TERMINAL
                     =========================================================== -->
                <section id="panel-ops" class="tab-panel">
                    <!-- 3D Global Event & Micronation Globe -->
                    <div class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker">Spherical Telemetry &amp; Micronation Plotting</div>
                                <h2 class="card-title">3D Global Event &amp; Telemetry Globe</h2>
                                <p class="card-desc">
                                    Drag to orbit, scroll or use zoom buttons to scale, toggle auto-rotation and country labels, and click any marker to inspect or cite in an MCIA report.
                                </p>
                            </div>
                            <div class="btn-group">
                                <button type="button" id="globe-rot-btn" class="btn btn-primary btn-sm" onclick="toggleGlobeRotation()">Auto-Rotate: ON</button>
                                <button type="button" id="globe-labels-btn" class="btn btn-secondary btn-sm" onclick="toggleGlobeLabels()">Country Labels: ON</button>
                                <button type="button" id="globe-news-btn" class="btn btn-primary btn-sm" onclick="toggleGlobeNewsOverlay()">News Overlays: ON</button>
                                <button type="button" id="globe-zoom-in-btn" class="btn btn-secondary btn-sm" onclick="zoomGlobe(1.18)">Zoom +</button>
                                <button type="button" id="globe-zoom-out-btn" class="btn btn-secondary btn-sm" onclick="zoomGlobe(0.85)">Zoom &minus;</button>
                                <button type="button" id="globe-reset-btn" class="btn btn-secondary btn-sm" onclick="resetGlobeView()">Reset View</button>
                                <button type="button" id="globe-sync-btn" class="btn btn-secondary btn-sm" onclick="refreshGlobeTelemetry(true)">Sync Live Events</button>
                            </div>
                        </div>

                        <div class="two-col-grid globe-layout-grid">
                            <!-- Left: 3D Earth Canvas with Opaque Country Polygons & Callout -->
                            <div class="globe-stage-wrap">
                                <div class="globe-hud-top">
                                    <span class="globe-hud-pill" id="globe-coord-hud">CAM 0.0° / 0.0° • ZOOM 1.00x</span>
                                    <span class="globe-hud-pill" id="globe-count-hud">0 GLOBAL NODES</span>
                                </div>

                                <div id="globe-pinned-callout" class="globe-pinned-callout">
                                    <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; margin-bottom:4px;">
                                        <span id="callout-category" class="mono" style="font-size:10px; font-weight:700; color:#93c5fd;">NODE ACTIVE</span>
                                        <span id="callout-coords" class="mono" style="font-size:10px; color:#94a3b8;">0.0°, 0.0°</span>
                                    </div>
                                    <div id="callout-title" style="font-size:13px; font-weight:700; color:#ffffff; margin-bottom:4px;">Global Telemetry Node</div>
                                    <div id="callout-detail" style="font-size:11px; color:#cbd5e1; line-height:1.45; margin-bottom:8px;">Click any marker on the globe to inspect location details.</div>
                                    <button type="button" class="btn btn-primary btn-sm" style="width:100%; padding:5px 10px; font-size:11px;" onclick="citeSelectedGlobeEvent()">Cite in MCIA Report</button>
                                </div>

                                <canvas id="globe-canvas"></canvas>

                                <div class="globe-hud-bottom">
                                    <div class="globe-legend">
                                        <span><i class="legend-dot" style="background:#ef4444;"></i>Security / Incident</span>
                                        <span><i class="legend-dot" style="background:#38bdf8;"></i>Maritime / Cable</span>
                                        <span><i class="legend-dot" style="background:#f59e0b;"></i>Seismic / Alert</span>
                                        <span><i class="legend-dot" style="background:#10b981;"></i>Micronation Marker</span>
                                        <span><i class="legend-dot" style="background:#fb7185;"></i>Global &amp; Micronation News</span>
                                    </div>
                                    <span class="globe-hud-pill">Drag to Orbit &bull; Click Marker for Callout</span>
                                </div>
                            </div>

                            <!-- Right: Event Inspector + Global Event & News Feed -->
                            <div style="display:flex; flex-direction:column; gap:18px;">
                                <div class="inspector-box">
                                    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:8px;">
                                        <span class="card-kicker" style="margin:0;">Global Event, News &amp; Marker Inspector</span>
                                        <span id="inspector-badge" class="badge badge-blue mono">ACTIVE</span>
                                    </div>
                                    <h3 id="inspector-title" style="font-size:16px; font-weight:700; color:var(--text-primary);">Select a Marker</h3>
                                    <p id="inspector-meta" class="mono" style="font-size:11px; color:var(--text-muted); margin:4px 0 10px;">Coordinates &amp; Timestamp</p>
                                    <p id="inspector-summary" style="font-size:13px; color:var(--text-secondary); margin-bottom:10px;">Click any marker on the 3D globe or select an entry from the feed below.</p>
                                    <div id="inspector-situation" class="report-summary-box" style="margin-bottom:14px; font-size:12px;">Location notes and coordinates appear here when a marker is selected.</div>
                                    <div class="btn-group">
                                        <button type="button" id="cite-globe-event-btn" class="btn btn-primary btn-sm" onclick="citeSelectedGlobeEvent()">Cite in MCIA Report</button>
                                        <a id="open-osiris-globe-btn" href="https://www.osirisai.live/?layers=global_incidents,maritime,earthquakes,cables" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open in OSIRIS &#8599;</a>
                                    </div>
                                </div>

                                <div>
                                    <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:8px;">
                                        <span class="form-label" style="margin:0;">Globe News &amp; Telemetry Feed (<span id="globe-feed-count">0</span>)</span>
                                        <select id="globe-category-filter" class="form-control" style="width:auto; padding:5px 10px; font-size:12px;" onchange="renderGlobeFeedList()">
                                            <option value="ALL">All Globe Layers</option>
                                            <option value="NEWS_ALL">All News Overlays</option>
                                            <option value="Geopolitics & Diplomacy">Geopolitics &amp; Diplomacy</option>
                                            <option value="Micronation Summits & News">Micronation Summits &amp; News</option>
                                            <option value="Security & Policy">Security &amp; Policy</option>
                                            <option value="Security">Security / Incident</option>
                                            <option value="Maritime">Maritime / Cable</option>
                                            <option value="Seismic">Seismic / Alert</option>
                                            <option value="Micronation">Micronation Marker</option>
                                        </select>
                                    </div>
                                    <div id="globe-event-feed" class="event-feed-list"></div>
                                </div>

                                <details class="url-bar-box">
                                    <summary class="form-label" style="cursor:pointer; margin:0; font-size:12px;">+ Pin Custom News / Field Bulletin onto 3D Globe</summary>
                                    <div style="margin-top:12px;">
                                        <div class="form-group" style="margin-bottom:8px;">
                                            <input type="text" id="gn-headline" class="form-control" placeholder="News headline (e.g., Summit Communique Signed)">
                                        </div>
                                        <div class="form-row-2" style="margin-bottom:8px;">
                                            <select id="gn-category" class="form-control">
                                                <option value="Geopolitics & Diplomacy">Geopolitics &amp; Diplomacy</option>
                                                <option value="Micronation Summits & News">Micronation Summits &amp; News</option>
                                                <option value="Security & Policy">Security &amp; Policy</option>
                                            </select>
                                            <input type="text" id="gn-source" class="form-control" placeholder="Region / Source (e.g., Brussels / Reuters)">
                                        </div>
                                        <div class="form-row-2" style="margin-bottom:8px;">
                                            <input type="number" step="any" id="gn-lat" class="form-control mono" placeholder="Latitude (-90 to 90)">
                                            <input type="number" step="any" id="gn-lon" class="form-control mono" placeholder="Longitude (-180 to 180)">
                                        </div>
                                        <div class="form-group" style="margin-bottom:8px;">
                                            <textarea id="gn-summary" class="form-control" rows="2" placeholder="Brief summary of the dispatch..."></textarea>
                                        </div>
                                        <button type="button" class="btn btn-primary btn-sm" onclick="addCustomGlobeNews()">Plot News on 3D Globe</button>
                                    </div>
                                </details>
                            </div>
                        </div>
                    </div>

                    <!-- OSIRIS 14-Layer Terminal Configurator -->
                    <div class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker">Real-Time Geospatial &amp; Telemetry Feed</div>
                                <h2 class="card-title">OSIRIS Live OSINT Terminal (14 Layers)</h2>
                                <p class="card-desc">
                                    Configure and launch the 14-layer global OSINT interface (<span class="mono">osirisai.live</span>) across maritime AIS, orbital satellites, public CCTV nodes, submarine cables, global incidents, and atmospheric overlays.
                                </p>
                            </div>
                            <div class="btn-group">
                                <a id="launch-14-btn" href="https://www.osirisai.live/?layers=maritime,satellites,cctv,cctv_previews,live_news,earthquakes,global_incidents,day_night,cables,sdk_sea,sdk_air,sdk_naval,wind_controls,rain_controls" target="_blank" rel="noopener noreferrer" class="btn btn-primary" onclick="recordAction('LAUNCHED 14-LAYER OSIRIS LIVE MAP')">
                                    Launch OSIRIS Live Map (14 Layers) &#8599;
                                </a>
                                <button type="button" id="toggle-preview-btn" class="btn btn-secondary" onclick="toggleOsirisPreview()">
                                    Toggle Embedded Viewport
                                </button>
                            </div>
                        </div>

                        <div>
                            <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px; margin-bottom:10px;">
                                <span class="form-label" style="margin:0;">Layer Builder &amp; Mission Presets</span>
                                <span class="badge badge-blue mono" id="active-layer-badge">14 / 14 Layers Active</span>
                            </div>

                            <div class="btn-group">
                                <button type="button" class="btn btn-primary btn-sm preset-btn" data-preset="full" onclick="applyOsirisPreset('full', this)">Command Full 14-Layer</button>
                                <button type="button" class="btn btn-secondary btn-sm preset-btn" data-preset="maritime" onclick="applyOsirisPreset('maritime', this)">Maritime &amp; Naval</button>
                                <button type="button" class="btn btn-secondary btn-sm preset-btn" data-preset="air" onclick="applyOsirisPreset('air', this)">Air &amp; Satellite</button>
                                <button type="button" class="btn btn-secondary btn-sm preset-btn" data-preset="incidents" onclick="applyOsirisPreset('incidents', this)">Global Incidents &amp; News</button>
                                <button type="button" class="btn btn-ghost btn-sm preset-btn" data-preset="clear" onclick="applyOsirisPreset('clear', this)">Clear All</button>
                            </div>
                        </div>

                        <div id="layers-grid" class="layers-grid"></div>

                        <div class="url-bar-box">
                            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
                                <label for="osiris-url-output" class="form-label" style="margin:0; font-size:12px;">Configured OSIRIS Endpoint URL</label>
                                <span id="layer-load-note" class="mono" style="font-size:11px; color:var(--text-muted);">14 layers enabled</span>
                            </div>
                            <div class="url-bar-row">
                                <input type="text" id="osiris-url-output" class="form-control" readonly>
                                <button type="button" id="copy-osiris-url-btn" class="btn btn-secondary btn-sm" onclick="copyOsirisUrl()">Copy URL</button>
                                <a id="open-custom-osiris-btn" href="https://www.osirisai.live/?layers=maritime,satellites,cctv,cctv_previews,live_news,earthquakes,global_incidents,day_night,cables,sdk_sea,sdk_air,sdk_naval,wind_controls,rain_controls" target="_blank" rel="noopener noreferrer" class="btn btn-primary btn-sm" onclick="recordAction('OPENED CONFIGURED OSIRIS URL')">Open Configured Feed &#8599;</a>
                            </div>
                        </div>

                        <div id="embedded-preview-wrap" class="iframe-wrap hidden">
                            <div class="iframe-notice">
                                <span>If <span class="mono">osirisai.live</span> blocks embedded frames in your browser or sandbox, open it directly in a new tab.</span>
                                <a id="iframe-fallback-link" href="https://www.osirisai.live/?layers=maritime,satellites,cctv,cctv_previews,live_news,earthquakes,global_incidents,day_night,cables,sdk_sea,sdk_air,sdk_naval,wind_controls,rain_controls" target="_blank" rel="noopener noreferrer" style="font-weight:600; color:var(--status-amber);">Open in New Tab &#8599;</a>
                            </div>
                            <iframe id="osiris-iframe" class="osiris-iframe" title="OSIRIS Live Viewport" loading="lazy" referrerpolicy="no-referrer"></iframe>
                        </div>

                        <!-- Compact Live External Intel Wire Summary Strip -->
                        <div class="wire-strip">
                            <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px;">
                                <div>
                                    <span class="card-kicker" style="display:block; margin-bottom:2px;">Live Open-Source Agency Bulletins</span>
                                    <strong style="font-size:14px; color:var(--text-primary);">External Intel Wire Summary Strip</strong>
                                </div>
                                <div class="btn-group">
                                    <button type="button" id="strip-refresh-wire-btn" class="btn btn-secondary btn-sm" onclick="loadAllWireFeeds(true)">Refresh Wire</button>
                                    <button type="button" id="strip-open-wire-tab-btn" class="btn btn-primary btn-sm" onclick="switchTab('panel-wire')">Open Full Intel Wire &rarr;</button>
                                </div>
                            </div>
                            <div id="wire-strip-grid" class="wire-strip-grid">
                                <div class="wire-mini-card">
                                    <span class="mono" style="font-size:11px; color:var(--text-muted);">Loading external wire bulletins...</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- ===========================================================
                     TAB 2: MICRONATION TRACKER & RESOURCE DIRECTORY
                     =========================================================== -->
                <section id="panel-micronations" class="tab-panel hidden">
                    <div class="two-col-grid">
                        <!-- Left: Add / Track Micronation -->
                        <div class="card">
                            <div class="card-header">
                                <div>
                                    <div class="card-kicker">Micronation Registry</div>
                                    <h2 class="card-title">Track Micronation</h2>
                                    <p class="card-desc">Record micronation profiles, coordinates, status, and notes, and plot them onto the 3D globe.</p>
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="mn-name" class="form-label">Micronation Name</label>
                                <input type="text" id="mn-name" class="form-control" placeholder="e.g., Republic of Molossia">
                            </div>

                            <div class="form-row-2">
                                <div class="form-group">
                                    <label for="mn-status" class="form-label">Status</label>
                                    <select id="mn-status" class="form-control">
                                        <option value="Active">Active</option>
                                        <option value="Inactive">Inactive</option>
                                        <option value="Dissolved">Dissolved</option>
                                        <option value="Observing">Observing</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label for="mn-founded" class="form-label">Founded / Year</label>
                                    <input type="text" id="mn-founded" class="form-control mono" placeholder="e.g., 1977">
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="mn-location" class="form-label">Real-World Location / Region</label>
                                <input type="text" id="mn-location" class="form-control" placeholder="e.g., Dayton, Nevada, USA">
                            </div>

                            <div class="form-row-2">
                                <div class="form-group">
                                    <label for="mn-lat" class="form-label">Latitude (-90 to 90)</label>
                                    <input type="number" step="any" id="mn-lat" class="form-control mono" placeholder="39.24">
                                </div>
                                <div class="form-group">
                                    <label for="mn-lon" class="form-label">Longitude (-180 to 180)</label>
                                    <input type="number" step="any" id="mn-lon" class="form-control mono" placeholder="-119.53">
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="mn-notes" class="form-label">Notes &amp; References</label>
                                <textarea id="mn-notes" class="form-control" rows="3" placeholder="Governance model, diplomatic ties, wiki/archive links, or research notes..."></textarea>
                            </div>

                            <div id="mn-form-error" class="error-banner hidden"></div>

                            <button type="button" id="add-micronation-btn" class="btn btn-primary btn-full" onclick="addMicronationEntry()">
                                Save &amp; Track Micronation
                            </button>
                        </div>

                        <!-- Right: Tracked Micronations List + Resource Directory -->
                        <div style="display:flex; flex-direction:column; gap:24px;">
                            <div class="card" style="margin-bottom:0;">
                                <div class="card-header" style="margin-bottom:14px;">
                                    <div>
                                        <div class="card-kicker">Tracked Entities (<span id="mn-total-count">0</span>)</div>
                                        <h2 class="card-title">Micronation Tracker</h2>
                                    </div>
                                </div>

                                <div class="form-row-2" style="margin-bottom:16px;">
                                    <input type="search" id="mn-search-input" class="form-control" placeholder="Search name, location, or notes..." oninput="renderMicronations()">
                                    <select id="mn-status-filter" class="form-control" onchange="renderMicronations()">
                                        <option value="ALL">All Statuses</option>
                                        <option value="Active">Active</option>
                                        <option value="Inactive">Inactive</option>
                                        <option value="Dissolved">Dissolved</option>
                                        <option value="Observing">Observing</option>
                                    </select>
                                </div>

                                <div id="micronations-list"></div>
                            </div>

                            <div class="card" style="margin-bottom:0;">
                                <div class="card-header" style="margin-bottom:14px;">
                                    <div>
                                        <div class="card-kicker">Open References &amp; Directories</div>
                                        <h2 class="card-title">Micronation Resource Directory</h2>
                                        <p class="card-desc">Public wikis, lists, archives, and indexes for researching micronations.</p>
                                    </div>
                                </div>

                                <div class="btn-group" style="margin-bottom:14px;" id="res-category-filters">
                                    <button type="button" class="btn btn-primary btn-sm res-filter-btn" data-cat="ALL" onclick="setResourceCategory('ALL', this)">All Resources</button>
                                    <button type="button" class="btn btn-secondary btn-sm res-filter-btn" data-cat="Wikis & Lists" onclick="setResourceCategory('Wikis & Lists', this)">Wikis &amp; Lists</button>
                                    <button type="button" class="btn btn-secondary btn-sm res-filter-btn" data-cat="Archives" onclick="setResourceCategory('Archives', this)">Archives</button>
                                    <button type="button" class="btn btn-secondary btn-sm res-filter-btn" data-cat="Directories" onclick="setResourceCategory('Directories', this)">Directories</button>
                                </div>

                                <div id="resources-list" class="portal-cards-grid" style="margin-top:0; margin-bottom:18px;"></div>

                                <div class="url-bar-box">
                                    <div class="form-label" style="font-size:12px; margin-bottom:8px;">Add Custom Research Resource</div>
                                    <div class="form-row-2" style="margin-bottom:8px;">
                                        <input type="text" id="res-title-input" class="form-control" placeholder="Resource title">
                                        <select id="res-cat-input" class="form-control">
                                            <option value="Wikis & Lists">Wikis &amp; Lists</option>
                                            <option value="Archives">Archives</option>
                                            <option value="Directories">Directories</option>
                                        </select>
                                    </div>
                                    <div class="form-row-2" style="margin-bottom:8px;">
                                        <input type="url" id="res-url-input" class="form-control mono" style="font-size:12px;" placeholder="https://...">
                                        <input type="text" id="res-desc-input" class="form-control" placeholder="Short description">
                                    </div>
                                    <button type="button" class="btn btn-secondary btn-sm" onclick="addCustomResource()">Add Resource</button>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- ===========================================================
                     TAB 3: EXTERNAL INTEL WIRE
                     =========================================================== -->
                <section id="panel-wire" class="tab-panel hidden">
                    <div class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker">Official Open-Source Advisories &amp; Press Releases</div>
                                <h2 class="card-title">External Intelligence Wire</h2>
                                <p class="card-desc">
                                    Filterable open-source bulletins and advisories with one-click push into the Intelligence Reports &amp; Briefings composer.
                                </p>
                            </div>
                            <div class="btn-group">
                                <span id="wire-last-updated" class="badge badge-slate mono">Syncing feeds...</span>
                                <button type="button" id="refresh-wire-btn" class="btn btn-primary btn-sm" onclick="loadAllWireFeeds(true)">Refresh Live Feeds</button>
                            </div>
                        </div>

                        <div id="wire-health-row" class="feed-health-row"></div>

                        <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:12px;">
                            <div class="btn-group" id="wire-agency-filters">
                                <button type="button" class="btn btn-primary btn-sm wire-filter-btn" data-agency="ALL" onclick="setWireAgencyFilter('ALL', this)">All Sources</button>
                                <button type="button" class="btn btn-secondary btn-sm wire-filter-btn" data-agency="DHS / CISA" onclick="setWireAgencyFilter('DHS / CISA', this)">DHS / CISA</button>
                                <button type="button" class="btn btn-secondary btn-sm wire-filter-btn" data-agency="FBI" onclick="setWireAgencyFilter('FBI', this)">FBI</button>
                                <button type="button" class="btn btn-secondary btn-sm wire-filter-btn" data-agency="CIA" onclick="setWireAgencyFilter('CIA', this)">CIA</button>
                                <button type="button" class="btn btn-secondary btn-sm wire-filter-btn" data-agency="NSA / ODNI" onclick="setWireAgencyFilter('NSA / ODNI', this)">NSA / ODNI</button>
                                <button type="button" class="btn btn-secondary btn-sm wire-filter-btn" data-agency="STATE / UN" onclick="setWireAgencyFilter('STATE / UN', this)">STATE / UN</button>
                            </div>
                            <div style="flex:1; min-width:240px; max-width:360px;">
                                <input type="search" id="wire-search-input" class="form-control" placeholder="Filter bulletins by keyword, CVE, or topic..." oninput="renderWireItems()">
                            </div>
                        </div>
                    </div>

                    <div id="wire-items-container"></div>

                    <div class="card">
                        <div class="card-header" style="margin-bottom:8px;">
                            <div>
                                <div class="card-kicker">Direct Official Channels</div>
                                <h3 class="card-title">Primary Open-Source Reference Channels</h3>
                            </div>
                        </div>
                        <div class="portal-cards-grid">
                            <div class="portal-launch-card">
                                <div>
                                    <span class="badge badge-agency-dhs">DHS / NTAS</span>
                                    <div style="font-weight:700; font-size:14px; margin-top:6px;">National Terrorism Advisory System</div>
                                    <p style="font-size:12px; color:var(--text-secondary); margin-top:4px;">Public threat bulletins and advisories.</p>
                                </div>
                                <a href="https://www.dhs.gov/national-terrorism-advisory-system" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open DHS NTAS &#8599;</a>
                            </div>
                            <div class="portal-launch-card">
                                <div>
                                    <span class="badge badge-agency-dhs">CISA</span>
                                    <div style="font-weight:700; font-size:14px; margin-top:6px;">Cybersecurity Advisories &amp; KEV</div>
                                    <p style="font-size:12px; color:var(--text-secondary); margin-top:4px;">Vulnerability bulletins and Known Exploited Vulnerabilities.</p>
                                </div>
                                <a href="https://www.cisa.gov/news-events/cybersecurity-advisories" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open CISA Alerts &#8599;</a>
                            </div>
                            <div class="portal-launch-card">
                                <div>
                                    <span class="badge badge-agency-fbi">FBI</span>
                                    <div style="font-weight:700; font-size:14px; margin-top:6px;">FBI National Press Releases</div>
                                    <p style="font-size:12px; color:var(--text-secondary); margin-top:4px;">Public law enforcement and counterintelligence releases.</p>
                                </div>
                                <a href="https://www.fbi.gov/news/press-releases" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open FBI Newsroom &#8599;</a>
                            </div>
                            <div class="portal-launch-card">
                                <div>
                                    <span class="badge badge-agency-cia">CIA</span>
                                    <div style="font-weight:700; font-size:14px; margin-top:6px;">CIA Newsroom &amp; Reading Room</div>
                                    <p style="font-size:12px; color:var(--text-secondary); margin-top:4px;">Public statements and archival reading room entries.</p>
                                </div>
                                <a href="https://www.cia.gov/stories/view-all/" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open CIA Stories &#8599;</a>
                            </div>
                        </div>
                    </div>
                </section>

                <!-- ===========================================================
                     TAB 4: INTELLIGENCE REPORTS & BRIEFINGS
                     =========================================================== -->
                <section id="panel-reports" class="tab-panel hidden">
                    <div class="two-col-grid">
                        <div class="card">
                            <div class="card-header">
                                <div>
                                    <div class="card-kicker">Structured Filing</div>
                                    <h2 class="card-title">New Intelligence Report</h2>
                                    <p class="card-desc">Stamps your officer identity and syncs to <span class="mono">Intelligence_Reports</span> when a Google Sheets webhook is configured.</p>
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="rep-subject" class="form-label">Subject</label>
                                <input type="text" id="rep-subject" class="form-control" placeholder="e.g., North Atlantic AIS Vessel Deviation">
                            </div>

                            <div class="form-row-2">
                                <div class="form-group">
                                    <label for="rep-class" class="form-label">Classification</label>
                                    <select id="rep-class" class="form-control">
                                        <option value="UNCLASSIFIED">UNCLASSIFIED</option>
                                        <option value="INTERNAL / MCIA USE">INTERNAL / MCIA USE</option>
                                        <option value="RESTRICTED">RESTRICTED</option>
                                        <option value="CONFIDENTIAL">CONFIDENTIAL</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label for="rep-layer" class="form-label">Primary OSIRIS Layer</label>
                                    <select id="rep-layer" class="form-control mono" style="font-size:12px;">
                                        <option value="Full 14-Layer Feed">Full 14-Layer Feed</option>
                                        <option value="maritime">maritime</option>
                                        <option value="satellites">satellites</option>
                                        <option value="cctv / cctv_previews">cctv / cctv_previews</option>
                                        <option value="live_news">live_news</option>
                                        <option value="earthquakes">earthquakes</option>
                                        <option value="global_incidents">global_incidents</option>
                                        <option value="cables">cables</option>
                                        <option value="sdk_sea / sdk_naval">sdk_sea / sdk_naval</option>
                                        <option value="sdk_air">sdk_air</option>
                                        <option value="External / Non-OSIRIS">External / Non-OSIRIS</option>
                                    </select>
                                </div>
                            </div>

                            <div class="form-group">
                                <label for="rep-summary" class="form-label">Executive Summary</label>
                                <input type="text" id="rep-summary" class="form-control" placeholder="Concise summary for index &amp; spreadsheet...">
                            </div>

                            <div class="form-group">
                                <label for="rep-assessment" class="form-label">Detailed Assessment</label>
                                <textarea id="rep-assessment" class="form-control" rows="5" placeholder="Document verified observations, coordinates, timestamps, and source context..."></textarea>
                            </div>

                            <div id="rep-form-error" class="error-banner hidden"></div>

                            <button type="button" id="submit-report-btn" class="btn btn-primary btn-full" onclick="handleReportSubmit()">
                                Submit &amp; Sync Report
                            </button>
                        </div>

                        <div>
                            <div class="card">
                                <div class="card-header" style="margin-bottom:14px;">
                                    <div>
                                        <div class="card-kicker">MCIA Registry</div>
                                        <h2 class="card-title">Saved Briefings &amp; Intelligence Reports (<span id="reports-total">0</span>)</h2>
                                    </div>
                                    <div class="btn-group">
                                        <button type="button" id="bulk-sync-reports-btn" class="btn btn-secondary btn-sm" onclick="syncAllPendingReports()">
                                            Sync Pending (<span id="reports-pending-count">0</span>)
                                        </button>
                                        <button type="button" id="export-reports-md" class="btn btn-secondary btn-sm" onclick="exportReportsMarkdown()">Markdown</button>
                                        <button type="button" id="export-reports-json" class="btn btn-secondary btn-sm" onclick="exportReportsJson()">JSON</button>
                                    </div>
                                </div>

                                <div class="form-row-2">
                                    <input type="search" id="report-filter-search" class="form-control" placeholder="Search subject, summary, officer, or assessment..." oninput="renderReports()">
                                    <select id="report-filter-class" class="form-control" onchange="renderReports()">
                                        <option value="ALL">All Classifications</option>
                                        <option value="UNCLASSIFIED">UNCLASSIFIED</option>
                                        <option value="INTERNAL / MCIA USE">INTERNAL / MCIA USE</option>
                                        <option value="RESTRICTED">RESTRICTED</option>
                                        <option value="CONFIDENTIAL">CONFIDENTIAL</option>
                                    </select>
                                </div>
                            </div>

                            <div id="reports-container"></div>
                        </div>
                    </div>
                </section>

                <!-- ===========================================================
                     TAB 5: MCIA-01 CONSOLE & APPROVALS
                     =========================================================== -->
                <section id="panel-approvals" class="tab-panel hidden">
                    <div id="approvals-restricted-card" class="card hidden">
                        <div class="card-header" style="margin-bottom:8px;">
                            <div>
                                <div class="card-kicker">Account Restriction</div>
                                <h2 class="card-title">Restricted to <span class="mono">MCIA-01</span></h2>
                                <p class="card-desc">
                                    Account vetting and passcode rotation require signing in as <span class="mono">MCIA-01</span>.
                                </p>
                            </div>
                        </div>
                    </div>

                    <div id="approvals-admin-panel" class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker"><span class="mono">MCIA-01</span> Console</div>
                                <h2 class="card-title">Account Approvals &amp; Credential Controls (<span id="approvals-count">0</span>)</h2>
                                <p class="card-desc">
                                    Review <span class="mono">PENDING_APPROVAL</span> accounts and rotate the <span class="mono">MCIA-01</span> passcode.
                                </p>
                            </div>
                            <div class="btn-group">
                                <button type="button" class="btn btn-secondary btn-sm" onclick="switchAuthMode('register'); handleSignOut();">Open Registration Form</button>
                            </div>
                        </div>

                        <div class="url-bar-box" style="margin-bottom:20px;">
                            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:8px;">
                                <span class="form-label" style="margin:0; font-size:13px;"><span class="mono">MCIA-01</span> Passcode Rotation</span>
                                <span class="badge badge-synced mono">ACTIVE CREDENTIAL</span>
                            </div>
                            <div class="form-row-2" style="margin-bottom:8px;">
                                <input type="password" id="admin-new-pass" class="form-control mono" placeholder="New passcode (min 6 chars)">
                                <input type="password" id="admin-confirm-pass" class="form-control mono" placeholder="Confirm new passcode">
                            </div>
                            <div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:space-between; gap:8px;">
                                <span id="admin-rotate-status" class="mono" style="font-size:11px; color:var(--text-muted);">Ready</span>
                                <button type="button" class="btn btn-primary btn-sm" onclick="rotateAdminPasscode()">Rotate Passcode</button>
                            </div>
                        </div>

                        <div id="approvals-list-container"></div>
                    </div>
                </section>

                <!-- ===========================================================
                     TAB 6: ACCESS AUDIT LOG & GOOGLE SHEETS CODE.GS MODAL
                     =========================================================== -->
                <section id="panel-audit" class="tab-panel hidden">
                    <div class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker">Telemetry &amp; Spreadsheet Synchronization</div>
                                <h2 class="card-title">Google Sheets Webhook &amp; <span class="mono">Code.gs</span> Setup</h2>
                                <p class="card-desc">
                                    Configure a Google Apps Script Web App (<span class="mono">/exec</span>) endpoint to append rows to <span class="mono">Access_Log</span> and <span class="mono">Intelligence_Reports</span>.
                                </p>
                            </div>
                            <div class="btn-group">
                                <button type="button" class="btn btn-primary btn-sm" onclick="openSheetsModal()">Configure Webhook &amp; Code.gs</button>
                                <button type="button" class="btn btn-secondary btn-sm" onclick="testWebhookConnection()">Test Endpoint</button>
                            </div>
                        </div>

                        <div class="url-bar-box" style="margin-bottom:14px;">
                            <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
                                <span class="form-label" style="margin:0; font-size:12px;">Active Webhook Endpoint</span>
                                <span id="audit-panel-webhook-status" class="badge badge-slate mono">Not Configured</span>
                            </div>
                            <div style="margin-top:8px; font-family:var(--font-mono); font-size:12px; color:var(--text-secondary); word-break:break-all;" id="audit-panel-webhook-url">No webhook URL configured.</div>
                        </div>
                    </div>

                    <div class="card">
                        <div class="card-header">
                            <div>
                                <div class="card-kicker">Session &amp; Security Log</div>
                                <h2 class="card-title">Access Audit Log (<span id="audit-total">0</span>)</h2>
                                <p class="card-desc">Records sign-in/out events, account decisions, passcode rotations, and <span class="mono">PERMANENT_LOCKOUT_5_OF_5</span> events.</p>
                            </div>
                            <div class="btn-group">
                                <button type="button" id="bulk-sync-audit-btn" class="btn btn-secondary btn-sm" onclick="syncAllPendingAudit()">Retry Unsynced Entries</button>
                                <button type="button" id="export-audit-csv" class="btn btn-secondary btn-sm" onclick="exportAuditCsv()">Export Audit CSV</button>
                            </div>
                        </div>

                        <div class="table-wrap">
                            <table>
                                <thead>
                                    <tr>
                                        <th>Timestamp (UTC)</th>
                                        <th>Officer ID / Name</th>
                                        <th>Rank / Role</th>
                                        <th>Action</th>
                                        <th>Google Sheet Sync</th>
                                    </tr>
                                </thead>
                                <tbody id="audit-tbody"></tbody>
                            </table>
                        </div>
                    </div>
                </section>

            </div>
        </main>

        <footer class="app-footer">
            <div class="container footer-inner">
                <span>Merovanian Central Intelligence Agency (MCIA) &bull; Independent of Department of National Security &bull; 46 Active Proclamations</span>
                <span class="mono">3D Globe &bull; Micronations &bull; OSIRIS 14-Layer &bull; Intel Wire &bull; Reports &bull; Audit Log</span>
            </div>
        </footer>
    </div>

    <!-- =====================================================================
         3. SETTINGS MODAL (THEME, GLOBE OVERLAYS & UI PREFERENCES)
         ===================================================================== -->
    <div id="settings-modal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="settings-modal-title">
        <div class="modal-card" style="max-width:540px;">
            <div class="card-header">
                <div>
                    <div class="card-kicker">Portal &amp; Globe Preferences</div>
                    <h2 id="settings-modal-title" class="card-title">Display &amp; Globe Settings</h2>
                </div>
                <button type="button" class="btn btn-ghost btn-sm" onclick="closeSettingsModal()" aria-label="Close settings">&#10005;</button>
            </div>

            <div class="form-group">
                <span class="form-label">Appearance Theme</span>
                <div class="auth-mode-switch" style="margin-bottom:6px;">
                    <button type="button" id="set-theme-dark-btn" class="auth-mode-btn active" onclick="setThemeMode('dark')">Dark Mode (Tactical)</button>
                    <button type="button" id="set-theme-light-btn" class="auth-mode-btn" onclick="setThemeMode('light')">Light Mode (Daylight)</button>
                </div>
                <span class="form-helper">Updates portal surfaces and switches the 3D globe ocean, landmass, and label palette.</span>
            </div>

            <div class="form-group" style="border-top:1px solid var(--border-light); padding-top:14px;">
                <span class="form-label">3D Globe Overlay Layers</span>
                <label class="checkbox-row" style="margin-bottom:10px;">
                    <input type="checkbox" id="pref-auto-rotate" checked onchange="updatePreferenceFromModal()">
                    <span>Auto-Rotate 3D Globe when idle</span>
                </label>
                <label class="checkbox-row" style="margin-bottom:10px;">
                    <input type="checkbox" id="pref-country-labels" checked onchange="updatePreferenceFromModal()">
                    <span>Show Country &amp; Region Labels on Globe</span>
                </label>
                <label class="checkbox-row" style="margin-bottom:10px;">
                    <input type="checkbox" id="pref-news-pins" checked onchange="updatePreferenceFromModal()">
                    <span>Show Global &amp; Micronational News Pins on Globe</span>
                </label>
                <label class="checkbox-row" style="margin-bottom:0;">
                    <input type="checkbox" id="pref-graticule" checked onchange="updatePreferenceFromModal()">
                    <span>Show Latitude / Longitude Graticule Grid</span>
                </label>
            </div>

            <div class="form-group" style="border-top:1px solid var(--border-light); padding-top:14px;">
                <span class="form-label">Interface Density</span>
                <label class="checkbox-row" style="margin-bottom:0;">
                    <input type="checkbox" id="pref-compact-density" onchange="updatePreferenceFromModal()">
                    <span>Compact card &amp; list spacing</span>
                </label>
            </div>

            <div style="border-top:1px solid var(--border-light); padding-top:14px; display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;">
                <button type="button" class="btn btn-danger-outline btn-sm" onclick="resetPortalPreferences()">Reset Preferences</button>
                <button type="button" class="btn btn-primary btn-sm" onclick="closeSettingsModal()">Done</button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         4. GOOGLE SHEETS CONFIGURATION & CODE.GS MODAL (#sheets-modal)
         ===================================================================== -->
    <div id="sheets-modal" class="modal-backdrop hidden" role="dialog" aria-modal="true" aria-labelledby="sheets-modal-title">
        <div class="modal-card">
            <div class="card-header">
                <div>
                    <div class="card-kicker">Spreadsheet Integration</div>
                    <h2 id="sheets-modal-title" class="card-title">Google Sheets Webhook &amp; <span class="mono">Code.gs</span> Setup</h2>
                </div>
                <button type="button" id="close-sheets-modal-btn" class="btn btn-ghost btn-sm" onclick="closeSheetsModal()" aria-label="Close modal">&#10005;</button>
            </div>

            <div class="form-group">
                <label for="webhook-url-input" class="form-label">Apps Script Web App URL (<span class="mono">/exec</span>)</label>
                <input type="url" id="webhook-url-input" class="form-control mono" style="font-size:12px;" placeholder="https://script.google.com/macros/s/AKfycb.../exec">
                <span class="form-helper">Deploy your Google Apps Script as a Web App (Execute as: <strong>Me</strong>, Who has access: <strong>Anyone</strong>) and paste the URL above.</span>
            </div>

            <div class="btn-group" style="margin-bottom:16px;">
                <button type="button" id="save-webhook-btn" class="btn btn-primary btn-sm" onclick="saveWebhookUrl()">Save Webhook URL</button>
                <button type="button" id="test-webhook-btn" class="btn btn-secondary btn-sm" onclick="testWebhookConnection()">Send Test Ping</button>
                <button type="button" id="clear-webhook-btn" class="btn btn-ghost btn-sm" style="color:var(--status-red);" onclick="clearWebhookUrl()">Disconnect</button>
            </div>

            <div id="webhook-test-msg" class="hidden" style="padding:10px 12px; border-radius:var(--radius-md); font-size:12px; margin-bottom:16px;"></div>

            <div style="border-top:1px solid var(--border-light); padding-top:16px;">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                    <span class="form-label" style="margin:0;">Google Apps Script Receiver (<span class="mono">Code.gs</span>)</span>
                    <button type="button" id="copy-apps-script-btn" class="btn btn-secondary btn-sm" onclick="copyToClipboard(document.getElementById('apps-script-snippet').textContent, 'Apps Script Code.gs')">Copy Code.gs</button>
                </div>
                <pre id="apps-script-snippet" class="code-block">function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var data = JSON.parse(e.postData.contents);

  if (data.type === 'intelligence_report') {
    var repSheet = ss.getSheetByName('Intelligence_Reports') || ss.insertSheet('Intelligence_Reports');
    if (repSheet.getLastRow() === 0) {
      repSheet.appendRow(['Report_ID','Timestamp','Officer_Name','Rank_Role','Classification','OSIRIS_Layers','Subject','Summary','Full_Report']);
    }
    repSheet.appendRow([
      data.Report_ID, data.Timestamp, data.Officer_Name, data.Rank_Role,
      data.Classification, data.OSIRIS_Layers, data.Subject, data.Summary, data.Full_Report
    ]);
  } else {
    var logSheet = ss.getSheetByName('Access_Log') || ss.insertSheet('Access_Log');
    if (logSheet.getLastRow() === 0) {
      logSheet.appendRow(['Timestamp','Officer_Name','Rank_Role','Action']);
    }
    logSheet.appendRow([data.Timestamp, data.Officer_Name, data.Rank_Role, data.Action]);
  }

  return ContentService
    .createTextOutput(JSON.stringify({ status: 'ok' }))
    .setMimeType(ContentService.MimeType.JSON);
}</pre>
            </div>
        </div>
    </div>

    <script>
        /* =====================================================================
           1. SAFE STORAGE WRAPPER (LOCALSTORAGE + IN-MEMORY MAP FALLBACK)
           ===================================================================== */
        const fallbackMap = new Map();

        function safeGet(key) {
            try {
                if (window.localStorage) {
                    const v = window.localStorage.getItem(key);
                    if (v !== null) return v;
                }
            } catch (_) {}
            try {
                if (window.sessionStorage) {
                    const s = window.sessionStorage.getItem(key);
                    if (s !== null) return s;
                }
            } catch (_) {}
            return fallbackMap.has(key) ? fallbackMap.get(key) : null;
        }

        function safeSet(key, value) {
            const str = String(value);
            fallbackMap.set(key, str);
            try {
                if (window.localStorage) window.localStorage.setItem(key, str);
            } catch (_) {}
            try {
                if (window.sessionStorage) window.sessionStorage.setItem(key, str);
            } catch (_) {}
        }

        function safeRemove(key) {
            fallbackMap.delete(key);
            try {
                if (window.localStorage) window.localStorage.removeItem(key);
            } catch (_) {}
            try {
                if (window.sessionStorage) window.sessionStorage.removeItem(key);
            } catch (_) {}
        }

        /* =====================================================================
           2. ACTION READOUT, TOASTS, CLIPBOARD & UTC CLOCK
           ===================================================================== */
        function recordAction(label) {
            const readout = document.getElementById('action-readout');
            if (readout) {
                const ts = new Date().toISOString().slice(11, 19) + 'Z';
                readout.textContent = `ACTION [${ts}]: ${String(label || '').toUpperCase()}`;
            }
        }

        function notify(msg, variant = 'info') {
            const stack = document.getElementById('toast-stack');
            if (!stack) return;
            const el = document.createElement('div');
            el.className = `toast-item ${variant}`;
            el.textContent = msg;
            stack.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.25s ease';
                setTimeout(() => el.remove(), 260);
            }, 2800);
        }

        function copyToClipboard(text, label) {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.opacity = '0';
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                notify(`${label} copied to clipboard.`, 'success');
                recordAction(`COPIED ${label}`);
            } catch (_) {
                notify('Unable to copy automatically.', 'warn');
            }
            document.body.removeChild(ta);
        }

        function tickUtc() {
            const el = document.getElementById('utc-clock');
            if (el) el.textContent = new Date().toISOString().slice(11, 19) + 'Z';
        }
        setInterval(tickUtc, 1000);
        tickUtc();

        function escHtml(str) {
            return String(str || '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        /* =====================================================================
           3. STATE, ACCOUNTS, 5-OF-5 LOCKOUT & GOOGLE SHEETS SYNC
           ===================================================================== */
        const KEYS = {
            SESSION: 'mcia_clean_session_v1',
            WEBHOOK: 'mcia_clean_webhook_v1',
            REPORTS: 'mcia_clean_reports_v1',
            AUDIT: 'mcia_clean_audit_v1',
            ACCOUNTS: 'mcia_clean_accounts_v1',
            LOCKOUT: 'mcia_clean_lockout_v1',
            MICRONATIONS: 'mcia_micronations_v1',
            RESOURCES: 'mcia_resources_v1',
            PREFS: 'mcia_ui_prefs_v1',
            CUSTOM_NEWS: 'mcia_globe_custom_news_v1'
        };

        const DEFAULT_PREFS = {
            theme: 'dark',
            autoRotate: true,
            countryLabels: true,
            newsPins: true,
            graticule: true,
            compactDensity: false
        };

        let uiPrefs = Object.assign({}, DEFAULT_PREFS);
        try {
            const savedPrefs = JSON.parse(safeGet(KEYS.PREFS));
            if (savedPrefs && typeof savedPrefs === 'object') {
                uiPrefs = Object.assign({}, DEFAULT_PREFS, savedPrefs);
            }
        } catch (_) {}

        function applyUiPreferences(redraw = true) {
            const isLight = uiPrefs.theme === 'light';
            document.documentElement.setAttribute('data-theme', isLight ? 'light' : 'dark');
            document.documentElement.classList.toggle('compact-mode', Boolean(uiPrefs.compactDensity));

            document.querySelectorAll('.theme-toggle-btn').forEach(btn => {
                btn.textContent = isLight ? 'Theme: Light' : 'Theme: Dark';
            });

            const darkBtn = document.getElementById('set-theme-dark-btn');
            const lightBtn = document.getElementById('set-theme-light-btn');
            if (darkBtn && lightBtn) {
                darkBtn.classList.toggle('active', !isLight);
                lightBtn.classList.toggle('active', isLight);
            }

            const cbRot = document.getElementById('pref-auto-rotate');
            const cbLbl = document.getElementById('pref-country-labels');
            const cbNews = document.getElementById('pref-news-pins');
            const cbGrat = document.getElementById('pref-graticule');
            const cbComp = document.getElementById('pref-compact-density');
            if (cbRot) cbRot.checked = Boolean(uiPrefs.autoRotate);
            if (cbLbl) cbLbl.checked = Boolean(uiPrefs.countryLabels);
            if (cbNews) cbNews.checked = Boolean(uiPrefs.newsPins);
            if (cbGrat) cbGrat.checked = Boolean(uiPrefs.graticule);
            if (cbComp) cbComp.checked = Boolean(uiPrefs.compactDensity);

            globeAutoRotate = Boolean(uiPrefs.autoRotate);
            showGlobeLabels = Boolean(uiPrefs.countryLabels);
            showGlobeNews = Boolean(uiPrefs.newsPins);
            showGlobeGraticule = Boolean(uiPrefs.graticule);

            updateGlobeRotationButton();
            updateGlobeLabelsButton();
            updateGlobeNewsButton();

            if (redraw) {
                rebuildAllGlobeNodes();
                renderGlobeFeedList();
                drawGlobe();
            }
        }

        function saveUiPreferences() {
            safeSet(KEYS.PREFS, JSON.stringify(uiPrefs));
        }

        function setThemeMode(mode) {
            uiPrefs.theme = mode === 'light' ? 'light' : 'dark';
            saveUiPreferences();
            applyUiPreferences(true);
            recordAction(`SWITCHED THEME TO ${uiPrefs.theme.toUpperCase()}`);
        }

        function toggleThemeMode() {
            setThemeMode(uiPrefs.theme === 'light' ? 'dark' : 'light');
            notify(`Switched to ${uiPrefs.theme} mode.`, 'info');
        }

        function openSettingsModal() {
            if (!activeOfficer) return;
            applyUiPreferences(false);
            const modal = document.getElementById('settings-modal');
            if (modal) modal.classList.remove('hidden');
            recordAction('OPENED DISPLAY & GLOBE SETTINGS');
        }

        function closeSettingsModal() {
            const modal = document.getElementById('settings-modal');
            if (modal) modal.classList.add('hidden');
        }

        function updatePreferenceFromModal() {
            const cbRot = document.getElementById('pref-auto-rotate');
            const cbLbl = document.getElementById('pref-country-labels');
            const cbNews = document.getElementById('pref-news-pins');
            const cbGrat = document.getElementById('pref-graticule');
            const cbComp = document.getElementById('pref-compact-density');

            if (cbRot) uiPrefs.autoRotate = cbRot.checked;
            if (cbLbl) uiPrefs.countryLabels = cbLbl.checked;
            if (cbNews) uiPrefs.newsPins = cbNews.checked;
            if (cbGrat) uiPrefs.graticule = cbGrat.checked;
            if (cbComp) uiPrefs.compactDensity = cbComp.checked;

            saveUiPreferences();
            applyUiPreferences(true);
            recordAction('UPDATED DISPLAY & GLOBE SETTINGS');
        }

        function resetPortalPreferences() {
            uiPrefs = Object.assign({}, DEFAULT_PREFS);
            saveUiPreferences();
            applyUiPreferences(true);
            notify('Preferences reset to defaults.', 'info');
            recordAction('RESET PORTAL PREFERENCES');
        }
        const SEED_GLOBE_NEWS = [
            {
                id: 'news-beijing-diplomacy',
                title: 'Beijing Bilateral Summit & East Asia Trade Talks',
                category: 'Geopolitics & Diplomacy',
                lat: 39.9042,
                lon: 116.4074,
                severity: 'DIPLOMATIC',
                source: 'Beijing Wire • Dec 2026',
                updated: '2026-12-04T06:30:00Z',
                summary: 'High-level bilateral consultations in Beijing addressing regional trade corridors, industrial supply chains, and multilateral dialogue.',
                situation: 'Joint communiques issued following ministerial talks in Beijing.'
            },
            {
                id: 'news-kyiv-security',
                title: 'Kyiv & Eastern European Energy Grid Security Update',
                category: 'Security & Policy',
                lat: 50.4501,
                lon: 30.5234,
                severity: 'PRIORITY',
                source: 'Kyiv Dispatch • Dec 2026',
                updated: '2026-12-04T05:45:00Z',
                summary: 'Winter grid stabilization, cross-border interconnectors, and regional defense coordination updates across Eastern Europe.',
                situation: 'Regional grid operators maintaining reserve capacity.'
            },
            {
                id: 'news-brno-micro-euro',
                title: 'Micro Euro Summit 2026 — Brno Hosting Review',
                category: 'Micronation Summits & News',
                lat: 49.1951,
                lon: 16.6068,
                severity: 'SUMMIT',
                source: 'MicroWiki / Brno • 2026',
                updated: '2026-12-03T19:00:00Z',
                summary: 'European micronational delegates gather in Brno, Czechia for diplomatic accreditation, treaty signings, and cultural exchange.',
                situation: 'Participating delegations indexing bilateral recognition protocols.'
            },
            {
                id: 'news-microcon-na',
                title: 'MicroCon 27 North America Planning & Delegate Registry',
                category: 'Micronation Summits & News',
                lat: 34.0522,
                lon: -118.2437,
                severity: 'CONFERENCE',
                source: 'North American Micronational Desk',
                updated: '2026-12-03T16:20:00Z',
                summary: 'North American micronational leaders coordinate panel schedules, postal exhibitions, and inter-micronational charter proposals.',
                situation: 'Delegate registration and bilateral briefing tracks active.'
            },
            {
                id: 'news-caracas-policy',
                title: 'Caracas Regional Political & Energy Transition Watch',
                category: 'Geopolitics & Diplomacy',
                lat: 10.4806,
                lon: -66.9036,
                severity: 'MONITOR',
                source: 'Caracas Bureau • Dec 2026',
                updated: '2026-12-04T04:15:00Z',
                summary: 'Diplomatic and energy sector updates from Caracas covering regional exports and hemispheric negotiations.',
                situation: 'Monitoring diplomatic missions and Caribbean shipping lanes.'
            },
            {
                id: 'news-cairo-summit',
                title: 'Cairo Global South & Red Sea Transit Consultations',
                category: 'Geopolitics & Diplomacy',
                lat: 30.0444,
                lon: 31.2357,
                severity: 'DIPLOMATIC',
                source: 'Cairo Desk • Dec 2026',
                updated: '2026-12-04T03:50:00Z',
                summary: 'Multilateral talks in Cairo focusing on Suez Canal transit stability, regional mediation, and infrastructure financing.',
                situation: 'Suez maritime schedule operating under heightened coordination.'
            },
            {
                id: 'news-moscow-apac',
                title: 'Moscow & Asia-Pacific Cross-Border Visa & Transit Update',
                category: 'Security & Policy',
                lat: 55.7558,
                lon: 37.6173,
                severity: 'POLICY',
                source: 'Eurasia Monitor • Dec 2026',
                updated: '2026-12-04T02:10:00Z',
                summary: 'Updated cross-border transit and bilateral visa facilitation agreements between Moscow and Asia-Pacific partner states.',
                situation: 'Border customs checkpoints implementing updated electronic clearance.'
            },
            {
                id: 'news-asean-energy',
                title: 'Southeast Asia Subsea Grid & Maritime Energy Pact',
                category: 'Geopolitics & Diplomacy',
                lat: 1.3521,
                lon: 103.8198,
                severity: 'REGIONAL',
                source: 'Singapore / ASEAN Wire • Dec 2026',
                updated: '2026-12-03T22:40:00Z',
                summary: 'ASEAN energy ministers advance cross-border power grid interconnection and maritime LNG corridor protections.',
                situation: 'Technical working groups finalizing subsea cable routes.'
            },
            {
                id: 'news-friendship-summit',
                title: 'Friendship Nations Group 2026 Inter-Micronational Forum',
                category: 'Micronation Summits & News',
                lat: 51.5074,
                lon: -0.1278,
                severity: 'FORUM',
                source: 'Inter-Micronational Telecom & Press',
                updated: '2026-12-03T14:05:00Z',
                summary: 'Coalition of Commonwealth and European micronations reviews joint telecom standards, archival preservation, and mutual aid.',
                situation: 'Drafting shared archival indexing guidelines.'
            },
            {
                id: 'news-canberra-pacific',
                title: 'South Pacific Maritime Domain & Telecom Resilience',
                category: 'Security & Policy',
                lat: -35.2809,
                lon: 149.1300,
                severity: 'ADVISORY',
                source: 'Oceania Desk • Dec 2026',
                updated: '2026-12-03T20:15:00Z',
                summary: 'Regional fisheries monitoring and subsea fiber redundancy initiatives across South Pacific island states.',
                situation: 'Joint maritime patrol coordination active.'
            }
        ];

        let customGlobeNews = [];
        try {
            const savedCn = JSON.parse(safeGet(KEYS.CUSTOM_NEWS));
            if (Array.isArray(savedCn)) customGlobeNews = savedCn;
        } catch (_) {}

        function isNewsCategory(cat) {
            return cat === 'Geopolitics & Diplomacy' || cat === 'Micronation Summits & News' || cat === 'Security & Policy';
        }

        function rebuildAllGlobeNodes() {
            const baseEvents = SEED_GLOBE_EVENTS.slice();
            const mnNodes = micronations
                .filter(m => typeof m.lat === 'number' && !Number.isNaN(m.lat) && typeof m.lon === 'number' && !Number.isNaN(m.lon))
                .map(m => ({
                    id: `mn-node-${m.id}`,
                    title: `${m.name} (${m.status})`,
                    category: 'Micronation',
                    lat: Number(m.lat),
                    lon: Number(m.lon),
                    severity: m.status.toUpperCase(),
                    source: `Micronation Tracker (${m.founded || 'N/A'})`,
                    updated: m.location || 'Coordinates plotted',
                    summary: `${m.location || 'Specified coordinates'} — ${m.notes || 'Tracked micronation entry.'}`,
                    situation: `Status: ${m.status} | Founded: ${m.founded || 'N/A'} | Location: ${m.location || `${m.lat}, ${m.lon}`}`
                }));

            const newsNodes = showGlobeNews ? customGlobeNews.concat(SEED_GLOBE_NEWS) : [];
            globeEvents = baseEvents.concat(mnNodes, newsNodes);
        }

        function rebuildMicronationGlobeNodes() {
            rebuildAllGlobeNodes();
        }

        const PRIMARY_ADMIN_ACCOUNT = {
            id: 'MCIA-01',
            name: 'MCIA-01 Administrator',
            role: 'Senior Directorate Officer',
            serviceType: 'Active Duty MCIA Service',
            pin: 'MEROVANA-SEC-99',
            status: 'APPROVED',
            reference: 'MCIA-CMD-001',
            proof: 'Primary Merovanian Central Intelligence Agency command credential.',
            submittedAt: '2026-03-25T00:00:00Z',
            reviewedBy: 'SYSTEM'
        };
        const MAX_FAILED_ATTEMPTS = 5;

        const SEED_MICRONATIONS = [
            {
                id: 'mn-merovana',
                name: 'Republic of Merovana',
                status: 'Active',
                founded: '2026',
                location: 'Meriden, Connecticut, USA',
                lat: 41.5382,
                lon: -72.8071,
                notes: 'Sovereign constitutional micronation with 46 active proclamations and independent MCIA operations.'
            },
            {
                id: 'mn-molossia',
                name: 'Republic of Molossia',
                status: 'Active',
                founded: '1977',
                location: 'Dayton, Nevada, USA',
                lat: 39.2436,
                lon: -119.5397,
                notes: 'Notable North American micronation near Dayton, Nevada.'
            },
            {
                id: 'mn-sealand',
                name: 'Principality of Sealand',
                status: 'Active',
                founded: '1967',
                location: 'HM Fort Roughs, North Sea',
                lat: 51.8951,
                lon: 1.4805,
                notes: 'Offshore sea fort platform located in the North Sea off Suffolk.'
            },
            {
                id: 'mn-ladonia',
                name: 'Ladonia',
                status: 'Active',
                founded: '1996',
                location: 'Kullaberg, Skåne, Sweden',
                lat: 56.2886,
                lon: 12.5397,
                notes: 'Coastal micronation proclaimed in southern Sweden.'
            },
            {
                id: 'mn-liberland',
                name: 'Free Republic of Liberland',
                status: 'Active',
                founded: '2015',
                location: 'Gornja Siga, Danube River',
                lat: 45.7745,
                lon: 18.8712,
                notes: 'Danube riverfront micronational claim between Croatia and Serbia.'
            }
        ];

        const SEED_RESOURCES = [
            {
                id: 'res-microwiki-country',
                title: 'MicroWiki — Micronations by Country',
                category: 'Wikis & Lists',
                url: 'https://micronations.wiki/wiki/List_of_micronations_by_country',
                description: 'Comprehensive geographic directory indexing micronations by real-world country and region.'
            },
            {
                id: 'res-microwiki-main',
                title: 'MicroWiki — Main Encyclopedia',
                category: 'Wikis & Lists',
                url: 'https://micronations.wiki/wiki/Main_Page',
                description: 'Primary collaborative encyclopedia covering micronational history, treaties, summits, and governance.'
            },
            {
                id: 'res-wiki-list',
                title: 'Wikipedia — List of Micronations',
                category: 'Directories',
                url: 'https://en.wikipedia.org/wiki/List_of_micronations',
                description: 'Reference overview of well-documented historical and contemporary micronations.'
            },
            {
                id: 'res-merovana-archive',
                title: 'Republic of Merovana — Constitutional Archive',
                category: 'Archives',
                url: 'https://sites.google.com/view/merovana/home',
                description: 'Official Merovanian historical records and constitutional archive.'
            }
        ];

        let accounts = [];
        let reports = [];
        let auditLog = [];
        let micronations = [];
        let resources = [];
        let activeOfficer = null;
        let pendingAttachment = { name: '', size: 0, previewText: '' };
        let lockoutState = { failedAttempts: 0, locked: false, lockedAt: '', lastAttemptId: '' };

        function compactOfficerKey(raw) {
            return String(raw || '').trim().toUpperCase().replace(/[^A-Z0-9]/g, '');
        }

        function normalizeOfficerId(raw) {
            const compact = compactOfficerKey(raw);
            if (compact === 'MCIA01') return 'MCIA-01';
            return String(raw || '').trim().toUpperCase().replace(/[^A-Z0-9-]/g, '');
        }

        try {
            const parsedAcc = JSON.parse(safeGet(KEYS.ACCOUNTS));
            accounts = Array.isArray(parsedAcc) && parsedAcc.length > 0
                ? parsedAcc
                : [Object.assign({}, PRIMARY_ADMIN_ACCOUNT)];
        } catch (_) {
            accounts = [Object.assign({}, PRIMARY_ADMIN_ACCOUNT)];
        }

        const existingAdminIdx = accounts.findIndex(a => compactOfficerKey(a.id) === 'MCIA01');
        if (existingAdminIdx < 0) {
            accounts.unshift(Object.assign({}, PRIMARY_ADMIN_ACCOUNT));
        } else {
            accounts[existingAdminIdx].id = 'MCIA-01';
            if (!accounts[existingAdminIdx].pin) {
                accounts[existingAdminIdx].pin = PRIMARY_ADMIN_ACCOUNT.pin;
            }
            accounts[existingAdminIdx].status = 'APPROVED';
        }

        try {
            const r = JSON.parse(safeGet(KEYS.REPORTS));
            if (Array.isArray(r)) reports = r;
        } catch (_) {}

        try {
            const a = JSON.parse(safeGet(KEYS.AUDIT));
            if (Array.isArray(a)) auditLog = a;
        } catch (_) {}

        try {
            const mn = JSON.parse(safeGet(KEYS.MICRONATIONS));
            micronations = Array.isArray(mn) && mn.length > 0 ? mn : SEED_MICRONATIONS.slice();
        } catch (_) {
            micronations = SEED_MICRONATIONS.slice();
        }

        try {
            const rs = JSON.parse(safeGet(KEYS.RESOURCES));
            resources = Array.isArray(rs) && rs.length > 0 ? rs : SEED_RESOURCES.slice();
        } catch (_) {
            resources = SEED_RESOURCES.slice();
        }

        try {
            const l = JSON.parse(safeGet(KEYS.LOCKOUT));
            if (l && typeof l === 'object') {
                lockoutState = {
                    failedAttempts: Number(l.failedAttempts) || 0,
                    locked: Boolean(l.locked),
                    lockedAt: String(l.lockedAt || ''),
                    lastAttemptId: String(l.lastAttemptId || '')
                };
            }
        } catch (_) {}

        function isSoleAdmin(officer) {
            return Boolean(officer && compactOfficerKey(officer.id) === 'MCIA01');
        }

        function getWebhook() {
            return (safeGet(KEYS.WEBHOOK) || '').trim();
        }

        function saveState() {
            safeSet(KEYS.ACCOUNTS, JSON.stringify(accounts));
            safeSet(KEYS.REPORTS, JSON.stringify(reports));
            safeSet(KEYS.AUDIT, JSON.stringify(auditLog.slice(0, 120)));
            safeSet(KEYS.MICRONATIONS, JSON.stringify(micronations));
            safeSet(KEYS.RESOURCES, JSON.stringify(resources));
            safeSet(KEYS.LOCKOUT, JSON.stringify(lockoutState));
        }

        function refreshSyncIndicator() {
            const url = getWebhook();
            const dot = document.getElementById('hdr-sync-dot');
            const txt = document.getElementById('hdr-sync-text');
            const panelUrl = document.getElementById('audit-panel-webhook-url');
            const panelBadge = document.getElementById('audit-panel-webhook-status');

            if (panelUrl) {
                panelUrl.textContent = url || 'No webhook URL configured.';
            }

            if (!url) {
                if (dot) dot.style.backgroundColor = '#64748b';
                if (txt) {
                    txt.style.color = '#94a3b8';
                    txt.textContent = 'Not Configured';
                }
                if (panelBadge) {
                    panelBadge.className = 'badge badge-slate mono';
                    panelBadge.textContent = 'Not Configured';
                }
                return;
            }

            const failed = reports.filter(r => r.syncStatus === 'Failed').length + auditLog.filter(a => a.syncStatus === 'Failed').length;
            const pending = reports.filter(r => r.syncStatus === 'Pending').length + auditLog.filter(a => a.syncStatus === 'Pending').length;

            if (failed > 0) {
                if (dot) dot.style.backgroundColor = '#ef4444';
                if (txt) {
                    txt.style.color = '#fca5a5';
                    txt.textContent = `Failed (${failed})`;
                }
                if (panelBadge) {
                    panelBadge.className = 'badge badge-failed mono';
                    panelBadge.textContent = `Failed (${failed})`;
                }
            } else if (pending > 0) {
                if (dot) dot.style.backgroundColor = '#f59e0b';
                if (txt) {
                    txt.style.color = '#fcd34d';
                    txt.textContent = `Syncing (${pending})`;
                }
                if (panelBadge) {
                    panelBadge.className = 'badge badge-pending mono';
                    panelBadge.textContent = `Syncing (${pending})`;
                }
            } else {
                if (dot) dot.style.backgroundColor = '#10b981';
                if (txt) {
                    txt.style.color = '#6ee7b7';
                    txt.textContent = 'Connected';
                }
                if (panelBadge) {
                    panelBadge.className = 'badge badge-synced mono';
                    panelBadge.textContent = 'Connected';
                }
            }
        }

        async function postSheetPayload(payload) {
            const url = getWebhook();
            if (!url) return false;
            try {
                await fetch(url, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                    body: JSON.stringify(payload)
                });
                return true;
            } catch (_) {
                return false;
            }
        }

        function statusBadgeHtml(status) {
            if (status === 'Synced') return `<span class="badge badge-synced">&#9679; Synced</span>`;
            if (status === 'Pending') return `<span class="badge badge-pending">&#9676; Pending</span>`;
            return `<span class="badge badge-failed">&#10005; Failed</span>`;
        }

        /* =====================================================================
           4. SIGN-IN, LOCKOUT RESET, CREATE ACCOUNT & MCIA-01 CONSOLE
           ===================================================================== */
        function fillMcia01Credentials() {
            if (lockoutState.locked) return;
            const adminAcc = accounts.find(a => compactOfficerKey(a.id) === 'MCIA01') || PRIMARY_ADMIN_ACCOUNT;
            const idEl = document.getElementById('login-id');
            const passEl = document.getElementById('login-pass');
            if (idEl) idEl.value = 'MCIA-01';
            if (passEl) passEl.value = String(adminAcc.pin || PRIMARY_ADMIN_ACCOUNT.pin);
            recordAction('FILLED MCIA-01 CREDENTIALS');
        }

        function updateAttemptCounterUi() {
            const label = document.getElementById('attempt-counter-label');
            if (label) {
                label.textContent = `Failed attempts: ${Math.min(lockoutState.failedAttempts, MAX_FAILED_ATTEMPTS)} / ${MAX_FAILED_ATTEMPTS}`;
            }
        }

        function applyLockoutState() {
            updateAttemptCounterUi();
            const lockoutView = document.getElementById('lockout-view');
            const authCard = document.getElementById('auth-card');
            const tsEl = document.getElementById('lockout-timestamp');
            const idEl = document.getElementById('lockout-last-id');

            if (!lockoutState.locked) {
                if (lockoutView) lockoutView.classList.add('hidden');
                if (authCard) authCard.classList.remove('hidden');
                return;
            }

            if (authCard) authCard.classList.add('hidden');
            if (lockoutView) lockoutView.classList.remove('hidden');
            if (tsEl) tsEl.textContent = `LOCKED UTC: ${lockoutState.lockedAt || new Date().toISOString()}`;
            if (idEl) idEl.textContent = `LAST ATTEMPTED ID: ${lockoutState.lastAttemptId || 'UNKNOWN'}`;
            recordAction('PERMANENT_LOCKOUT_5_OF_5 ENFORCED');
        }

        function resetLockoutCounter() {
            lockoutState = { failedAttempts: 0, locked: false, lockedAt: '', lastAttemptId: '' };
            saveState();
            applyLockoutState();
            const errEl = document.getElementById('signin-error');
            if (errEl) errEl.classList.add('hidden');
            notify('Attempt counter reset.', 'info');
            recordAction('RESET LOCKOUT COUNTER');
        }

        function switchAuthMode(mode) {
            if (lockoutState.locked) return;
            const signinForm = document.getElementById('signin-form');
            const registerForm = document.getElementById('register-form');
            const signinTab = document.getElementById('mode-signin-btn');
            const registerTab = document.getElementById('mode-register-btn');

            if (mode === 'register') {
                signinForm.classList.add('hidden');
                registerForm.classList.remove('hidden');
                signinTab.classList.remove('active');
                registerTab.classList.add('active');
                recordAction('OPENED CREATE ACCOUNT FORM');
            } else {
                registerForm.classList.add('hidden');
                signinForm.classList.remove('hidden');
                registerTab.classList.remove('active');
                signinTab.classList.add('active');
                recordAction('OPENED SIGN-IN FORM');
            }
        }

        function handleProofFileSelect(event) {
            if (lockoutState.locked) return;
            const file = event.target.files && event.target.files[0];
            const label = document.getElementById('reg-file-label');
            if (!file) {
                pendingAttachment = { name: '', size: 0, previewText: '' };
                if (label) label.textContent = 'Text, document, or image verification file via FileReader.';
                return;
            }
            const kb = Math.max(1, Math.round(file.size / 1024));
            pendingAttachment = { name: file.name, size: file.size, previewText: '' };
            if (label) label.textContent = `Attached: ${file.name} (${kb} KB)`;
            recordAction(`ATTACHED PROOF FILE: ${file.name}`);

            if (typeof FileReader !== 'undefined') {
                const reader = new FileReader();
                reader.onload = function (e) {
                    const res = String(e.target && e.target.result ? e.target.result : '');
                    pendingAttachment.previewText = (file.type && file.type.startsWith('text/'))
                        ? res.slice(0, 300)
                        : `[${file.type || 'FILE'} // ${file.size} bytes]`;
                };
                try {
                    if (file.type && file.type.startsWith('text/')) reader.readAsText(file);
                    else reader.readAsDataURL(file);
                } catch (_) {}
            }
        }

        async function handleRegisterSubmit(event) {
            if (event) event.preventDefault();
            if (lockoutState.locked) return false;

            const errEl = document.getElementById('reg-error');
            const okEl = document.getElementById('reg-success');
            errEl.classList.add('hidden');
            okEl.classList.add('hidden');

            const name = (document.getElementById('reg-name').value || '').trim();
            const normId = normalizeOfficerId(document.getElementById('reg-handle').value);
            const role = document.getElementById('reg-division').value;
            const serviceType = document.getElementById('reg-service-type').value;
            const ref = (document.getElementById('reg-ref').value || '').trim();
            const proof = (document.getElementById('reg-proof').value || '').trim();
            const pass = (document.getElementById('reg-pass').value || '').trim();
            const passConfirm = (document.getElementById('reg-pass-confirm').value || '').trim();

            if (!name || !normId) {
                errEl.textContent = 'Enter Full Name and Officer ID / Handle.';
                errEl.classList.remove('hidden');
                return false;
            }
            if (compactOfficerKey(normId) === 'MCIA01') {
                errEl.textContent = 'ID MCIA-01 is reserved.';
                errEl.classList.remove('hidden');
                return false;
            }
            if (!ref) {
                errEl.textContent = 'Enter Credential / Order Reference ID.';
                errEl.classList.remove('hidden');
                return false;
            }
            if (!proof || proof.length < 10) {
                errEl.textContent = 'Enter Service Proof (at least 10 characters).';
                errEl.classList.remove('hidden');
                return false;
            }
            if (!pass || pass.length < 4) {
                errEl.textContent = 'Passcode must be at least 4 characters.';
                errEl.classList.remove('hidden');
                return false;
            }
            if (pass !== passConfirm) {
                errEl.textContent = 'Passcodes do not match.';
                errEl.classList.remove('hidden');
                return false;
            }

            const existingIdx = accounts.findIndex(a => compactOfficerKey(a.id) === compactOfficerKey(normId));
            const record = {
                id: normId,
                name,
                role,
                serviceType,
                pin: pass,
                status: 'PENDING_APPROVAL',
                reference: ref,
                proof,
                attachmentName: pendingAttachment.name || '',
                attachmentSummary: pendingAttachment.previewText || '',
                submittedAt: new Date().toISOString(),
                reviewedBy: ''
            };

            if (existingIdx >= 0) accounts[existingIdx] = record;
            else accounts.push(record);
            saveState();
            renderApprovalsQueue();

            document.getElementById('reg-name').value = '';
            document.getElementById('reg-handle').value = '';
            document.getElementById('reg-ref').value = '';
            document.getElementById('reg-proof').value = '';
            document.getElementById('reg-pass').value = '';
            document.getElementById('reg-pass-confirm').value = '';
            const fileInp = document.getElementById('reg-file');
            if (fileInp) fileInp.value = '';
            pendingAttachment = { name: '', size: 0, previewText: '' };
            document.getElementById('reg-file-label').textContent = 'Text, document, or image verification file via FileReader.';

            okEl.innerHTML = `Account <strong>${escHtml(name)}</strong> (<span class="mono">${escHtml(normId)}</span>) set to <span class="mono"><strong>PENDING_APPROVAL</strong></span>.`;
            okEl.classList.remove('hidden');
            notify(`Account ${normId} saved (PENDING_APPROVAL).`, 'success');
            recordAction(`CREATED ACCOUNT ${normId} [PENDING_APPROVAL]`);

            if (getWebhook()) {
                await postSheetPayload({
                    type: 'access_log',
                    Timestamp: record.submittedAt,
                    Officer_Name: `${normId} (${name})`,
                    Rank_Role: `${role} // ${serviceType}`,
                    Action: `ACCOUNT_REGISTERED_PENDING_APPROVAL [REF:${ref}]`
                });
            }
            return false;
        }

        function checkApplicationStatus() {
            if (lockoutState.locked) return;
            const q = compactOfficerKey(document.getElementById('status-lookup-input').value);
            const out = document.getElementById('status-lookup-result');
            if (!q) {
                out.textContent = 'Enter an Officer ID / Handle.';
                return;
            }
            const found = accounts.find(a => compactOfficerKey(a.id) === q);
            if (!found) {
                out.innerHTML = `No application found for <span class="mono">${escHtml(q)}</span>.`;
                recordAction(`STATUS LOOKUP: ${q} NOT FOUND`);
                return;
            }
            out.innerHTML = `<span class="mono"><strong>${escHtml(found.id)}</strong></span> (${escHtml(found.name)}) &mdash; <span class="mono"><strong>${escHtml(found.status)}</strong></span>${found.reviewedBy ? ` &bull; <span class="mono">${escHtml(found.reviewedBy)}</span>` : ''}.`;
            recordAction(`STATUS LOOKUP: ${found.id} -> ${found.status}`);
        }

        function showPortal(officer) {
            activeOfficer = officer;
            document.getElementById('hdr-officer-id').textContent = officer.id;
            document.getElementById('hdr-officer-name').textContent = officer.name;
            document.getElementById('hdr-officer-role').textContent = officer.role;
            document.getElementById('signin-view').style.display = 'none';
            document.getElementById('app-view').style.display = 'flex';
            renderApprovalsQueue();
            renderMicronations();
            renderResources();
            resizeGlobeCanvas();
        }

        function showSignIn() {
            activeOfficer = null;
            document.getElementById('signin-error').classList.add('hidden');
            document.getElementById('app-view').style.display = 'none';
            document.getElementById('signin-view').style.display = 'flex';
            applyLockoutState();
        }

        async function logAuditEvent(officerId, name, role, action) {
            const item = {
                id: 'aud_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
                timestamp: new Date().toISOString(),
                officerId: officerId,
                officerName: `${officerId} (${name})`,
                role: role,
                action: action,
                syncStatus: getWebhook() ? 'Pending' : 'Failed'
            };
            auditLog.unshift(item);
            saveState();
            renderAuditLog();
            refreshSyncIndicator();

            if (getWebhook()) {
                await syncAuditEntry(item.id, true);
            }
        }

        async function syncAuditEntry(id, silent = false) {
            const entry = auditLog.find(a => a.id === id);
            if (!entry) return;
            if (!getWebhook()) {
                if (!silent) notify('Configure a Google Sheets Webhook URL first.', 'warn');
                return;
            }
            entry.syncStatus = 'Pending';
            renderAuditLog();
            refreshSyncIndicator();

            const ok = await postSheetPayload({
                type: 'access_log',
                Timestamp: entry.timestamp,
                Officer_Name: entry.officerName,
                Rank_Role: entry.role,
                Action: entry.action
            });

            entry.syncStatus = ok ? 'Synced' : 'Failed';
            saveState();
            renderAuditLog();
            refreshSyncIndicator();
            if (!silent) notify(ok ? 'Audit entry synced.' : 'Sync failed.', ok ? 'success' : 'warn');
        }

        async function registerFailedSignInAttempt(attemptedId, reasonMsg) {
            lockoutState.failedAttempts = (Number(lockoutState.failedAttempts) || 0) + 1;
            lockoutState.lastAttemptId = attemptedId || 'UNKNOWN';
            updateAttemptCounterUi();

            const errEl = document.getElementById('signin-error');
            if (lockoutState.failedAttempts >= MAX_FAILED_ATTEMPTS) {
                lockoutState.locked = true;
                lockoutState.lockedAt = new Date().toISOString();
                saveState();
                applyLockoutState();
                await logAuditEvent(
                    attemptedId || 'UNKNOWN',
                    'Unauthenticated Terminal',
                    'Security Lockout',
                    'PERMANENT_LOCKOUT_5_OF_5'
                );
                return false;
            }

            saveState();
            const remaining = MAX_FAILED_ATTEMPTS - lockoutState.failedAttempts;
            if (errEl) {
                errEl.textContent = `${reasonMsg} (${lockoutState.failedAttempts}/${MAX_FAILED_ATTEMPTS}; ${remaining} remaining).`;
                errEl.classList.remove('hidden');
            }
            recordAction(`FAILED SIGN-IN ${lockoutState.failedAttempts}/${MAX_FAILED_ATTEMPTS}`);
            return false;
        }

        async function handleSignInSubmit(event) {
            if (event) event.preventDefault();
            if (lockoutState.locked) {
                applyLockoutState();
                return false;
            }

            const errEl = document.getElementById('signin-error');
            const rawInput = (document.getElementById('login-id').value || '').trim();
            const compactId = compactOfficerKey(rawInput);
            const normId = normalizeOfficerId(rawInput);
            const pass = (document.getElementById('login-pass').value || '').trim();
            const remember = document.getElementById('remember-session').checked;

            if (!compactId) {
                return await registerFailedSignInAttempt('EMPTY_ID', 'Officer ID / Handle is required');
            }
            if (!pass) {
                return await registerFailedSignInAttempt(normId || compactId, 'Passcode is required');
            }

            if (compactId === 'MCIA01') {
                const adminAcc = accounts.find(a => compactOfficerKey(a.id) === 'MCIA01') || PRIMARY_ADMIN_ACCOUNT;
                const validPin = String(adminAcc.pin || PRIMARY_ADMIN_ACCOUNT.pin).trim();
                if (pass !== validPin) {
                    return await registerFailedSignInAttempt('MCIA-01', 'Invalid credentials');
                }

                lockoutState.failedAttempts = 0;
                saveState();
                updateAttemptCounterUi();
                errEl.classList.add('hidden');

                const officer = {
                    id: 'MCIA-01',
                    name: adminAcc.name || 'MCIA-01 Administrator',
                    role: adminAcc.role || 'Senior Directorate Officer'
                };
                if (remember) safeSet(KEYS.SESSION, JSON.stringify(officer));
                else safeRemove(KEYS.SESSION);

                showPortal(officer);
                notify(`Signed in as ${officer.id}`, 'success');
                recordAction('SIGNED IN AS MCIA-01');
                await logAuditEvent(officer.id, officer.name, officer.role, 'SIGN_IN');
                return false;
            }

            const foundAcc = accounts.find(a => compactOfficerKey(a.id) === compactId);
            if (!foundAcc) {
                return await registerFailedSignInAttempt(normId || compactId, 'Account not found or invalid credentials');
            }
            if (foundAcc.status === 'PENDING_APPROVAL') {
                errEl.textContent = `Account ${foundAcc.id} is PENDING_APPROVAL.`;
                errEl.classList.remove('hidden');
                recordAction(`BLOCKED PENDING ACCOUNT ${foundAcc.id}`);
                return false;
            }
            if (foundAcc.status === 'REJECTED') {
                return await registerFailedSignInAttempt(foundAcc.id, `Account ${foundAcc.id} is REJECTED`);
            }
            if (pass !== String(foundAcc.pin || '').trim()) {
                return await registerFailedSignInAttempt(foundAcc.id, 'Invalid credentials');
            }

            lockoutState.failedAttempts = 0;
            saveState();
            updateAttemptCounterUi();
            errEl.classList.add('hidden');

            const officer = {
                id: foundAcc.id,
                name: foundAcc.name,
                role: foundAcc.role || 'Intelligence Analyst'
            };
            if (remember) safeSet(KEYS.SESSION, JSON.stringify(officer));
            else safeRemove(KEYS.SESSION);

            showPortal(officer);
            notify(`Signed in as ${officer.id}`, 'success');
            recordAction(`SIGNED IN AS ${officer.id}`);
            await logAuditEvent(officer.id, officer.name, officer.role, 'SIGN_IN');
            return false;
        }

        async function handleSignOut() {
            const prev = activeOfficer;
            safeRemove(KEYS.SESSION);
            showSignIn();
            notify('Signed out.', 'info');
            recordAction('SIGNED OUT');
            if (prev) {
                await logAuditEvent(prev.id, prev.name, prev.role, 'SIGN_OUT');
            }
        }

        function renderApprovalsQueue() {
            const restrictedCard = document.getElementById('approvals-restricted-card');
            const adminPanel = document.getElementById('approvals-admin-panel');
            const listContainer = document.getElementById('approvals-list-container');
            const countSpan = document.getElementById('approvals-count');
            const badgeSpan = document.getElementById('pending-approvals-badge');

            const pendingApplicants = accounts.filter(a => compactOfficerKey(a.id) !== 'MCIA01' && a.status === 'PENDING_APPROVAL');
            if (badgeSpan) badgeSpan.textContent = String(pendingApplicants.length);

            if (!isSoleAdmin(activeOfficer)) {
                if (restrictedCard) restrictedCard.classList.remove('hidden');
                if (adminPanel) adminPanel.classList.add('hidden');
                return;
            }

            if (restrictedCard) restrictedCard.classList.add('hidden');
            if (adminPanel) adminPanel.classList.remove('hidden');

            const applicants = accounts.filter(a => compactOfficerKey(a.id) !== 'MCIA01');
            if (countSpan) countSpan.textContent = String(applicants.length);

            if (!listContainer) return;
            if (applicants.length === 0) {
                listContainer.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-title">No accounts in queue</div>
                        <div class="empty-state-sub">Submitted registrations appear here.</div>
                    </div>
                `;
                return;
            }

            listContainer.innerHTML = applicants.map(acc => {
                let stBadge = `<span class="badge badge-pending mono">PENDING_APPROVAL</span>`;
                if (acc.status === 'APPROVED') stBadge = `<span class="badge badge-synced mono">APPROVED</span>`;
                if (acc.status === 'REJECTED') stBadge = `<span class="badge badge-failed mono">REJECTED</span>`;

                return `
                    <article class="report-item">
                        <div class="report-item-top">
                            <div>
                                <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
                                    <span class="badge badge-blue mono">${escHtml(acc.id)}</span>
                                    <span class="badge badge-slate">${escHtml(acc.role)}</span>
                                    ${acc.serviceType ? `<span class="badge badge-slate">${escHtml(acc.serviceType)}</span>` : ''}
                                    ${stBadge}
                                </div>
                                <h3 class="report-title">${escHtml(acc.name)}</h3>
                            </div>
                            <span class="mono" style="font-size:11px; color:var(--text-muted);">${escHtml(acc.submittedAt)}</span>
                        </div>

                        <div class="report-summary-box">
                            <strong>Ref:</strong> <span class="mono">${escHtml(acc.reference || 'N/A')}</span>
                            ${acc.attachmentName ? ` &bull; <strong>File:</strong> <span class="mono">${escHtml(acc.attachmentName)}</span>` : ''}
                        </div>

                        <div class="report-body">${escHtml(acc.proof)}</div>

                        <div class="report-footer">
                            <span class="mono" style="font-size:11px;">${acc.reviewedBy ? `Reviewed by ${escHtml(acc.reviewedBy)}` : 'Awaiting decision'}</span>
                            <div class="btn-group">
                                <button type="button" class="btn btn-success btn-sm" onclick="decideAccount('${escHtml(acc.id)}', 'APPROVED')">Approve</button>
                                <button type="button" class="btn btn-danger-outline btn-sm" onclick="decideAccount('${escHtml(acc.id)}', 'REJECTED')">Reject</button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        async function decideAccount(accountId, decision) {
            if (!isSoleAdmin(activeOfficer)) {
                notify('Restricted to MCIA-01.', 'warn');
                return;
            }
            const acc = accounts.find(a => compactOfficerKey(a.id) === compactOfficerKey(accountId));
            if (!acc) return;
            acc.status = decision;
            acc.reviewedBy = 'MCIA-01';
            saveState();
            renderApprovalsQueue();
            notify(`${acc.id} -> ${decision}`, decision === 'APPROVED' ? 'success' : 'warn');
            recordAction(`${decision} ACCOUNT ${acc.id}`);
            await logAuditEvent(activeOfficer.id, activeOfficer.name, activeOfficer.role, `ACCOUNT_${decision}_${acc.id}`);
        }

        async function rotateAdminPasscode() {
            if (!isSoleAdmin(activeOfficer)) {
                notify('Restricted to MCIA-01.', 'warn');
                return;
            }
            const p1 = (document.getElementById('admin-new-pass').value || '').trim();
            const p2 = (document.getElementById('admin-confirm-pass').value || '').trim();
            const st = document.getElementById('admin-rotate-status');

            if (p1.length < 6) {
                if (st) st.textContent = 'Minimum 6 characters required.';
                notify('Minimum 6 characters required.', 'warn');
                return;
            }
            if (p1 !== p2) {
                if (st) st.textContent = 'Passcodes do not match.';
                notify('Passcodes do not match.', 'warn');
                return;
            }

            const idx = accounts.findIndex(a => compactOfficerKey(a.id) === 'MCIA01');
            if (idx >= 0) accounts[idx].pin = p1;
            else accounts.unshift(Object.assign({}, PRIMARY_ADMIN_ACCOUNT, { pin: p1 }));
            saveState();

            document.getElementById('admin-new-pass').value = '';
            document.getElementById('admin-confirm-pass').value = '';
            if (st) st.textContent = `Rotated at ${new Date().toISOString().slice(11, 19)}Z`;
            notify('MCIA-01 passcode rotated.', 'success');
            recordAction('ROTATED MCIA-01 PASSCODE');
            await logAuditEvent(activeOfficer.id, activeOfficer.name, activeOfficer.role, 'ADMIN_PASSCODE_ROTATED');
        }

        /* =====================================================================
           5. TAB SWITCHING & GOOGLE SHEETS WEBHOOK MODAL
           ===================================================================== */
        function switchTab(panelId) {
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.toggle('active', btn.getAttribute('data-target') === panelId);
            });
            document.querySelectorAll('.tab-panel').forEach(panel => {
                panel.classList.toggle('hidden', panel.id !== panelId);
            });
            recordAction(`SWITCHED TO ${panelId.toUpperCase()}`);
            if (panelId === 'panel-ops') resizeGlobeCanvas();
            if (panelId === 'panel-approvals') renderApprovalsQueue();
            if (panelId === 'panel-micronations') {
                renderMicronations();
                renderResources();
            }
        }

        function openSheetsModal() {
            const modal = document.getElementById('sheets-modal');
            const inp = document.getElementById('webhook-url-input');
            const msg = document.getElementById('webhook-test-msg');
            if (inp) inp.value = getWebhook();
            if (msg) msg.classList.add('hidden');
            if (modal) modal.classList.remove('hidden');
            recordAction('OPENED GOOGLE SHEETS CONFIG MODAL');
        }

        function closeSheetsModal() {
            const modal = document.getElementById('sheets-modal');
            if (modal) modal.classList.add('hidden');
        }

        function saveWebhookUrl() {
            const inp = document.getElementById('webhook-url-input');
            const msg = document.getElementById('webhook-test-msg');
            const val = (inp.value || '').trim();
            if (val && !val.startsWith('https://')) {
                msg.textContent = 'Webhook URL must begin with https://';
                msg.style.backgroundColor = 'var(--status-red-bg)';
                msg.style.color = 'var(--status-red)';
                msg.classList.remove('hidden');
                return;
            }
            safeSet(KEYS.WEBHOOK, val);
            refreshSyncIndicator();
            msg.textContent = val ? 'Webhook URL saved.' : 'Webhook URL cleared.';
            msg.style.backgroundColor = 'var(--status-green-bg)';
            msg.style.color = 'var(--status-green)';
            msg.classList.remove('hidden');
            notify(val ? 'Google Sheets webhook saved.' : 'Webhook disconnected.', 'success');
            recordAction(val ? 'SAVED SHEETS WEBHOOK' : 'CLEARED SHEETS WEBHOOK');
        }

        function clearWebhookUrl() {
            safeRemove(KEYS.WEBHOOK);
            const inp = document.getElementById('webhook-url-input');
            if (inp) inp.value = '';
            refreshSyncIndicator();
            notify('Google Sheets webhook disconnected.', 'info');
            recordAction('DISCONNECTED SHEETS WEBHOOK');
        }

        async function testWebhookConnection() {
            const inp = document.getElementById('webhook-url-input');
            if (inp && inp.value.trim()) {
                safeSet(KEYS.WEBHOOK, inp.value.trim());
                refreshSyncIndicator();
            }
            const msg = document.getElementById('webhook-test-msg');
            const url = getWebhook();
            if (!url) {
                notify('Enter a Google Sheets Web App URL first.', 'warn');
                return;
            }
            const ok = await postSheetPayload({
                type: 'access_log',
                Timestamp: new Date().toISOString(),
                Officer_Name: activeOfficer ? `${activeOfficer.id} (${activeOfficer.name})` : 'MCIA-01',
                Rank_Role: activeOfficer ? activeOfficer.role : 'Senior Directorate Officer',
                Action: 'WEBHOOK_TEST_PING'
            });
            if (msg) {
                msg.textContent = ok ? 'Test payload dispatched to Google Sheets endpoint.' : 'Unable to reach webhook endpoint.';
                msg.style.backgroundColor = ok ? 'var(--status-green-bg)' : 'var(--status-red-bg)';
                msg.style.color = ok ? 'var(--status-green)' : 'var(--status-red)';
                msg.classList.remove('hidden');
            }
            notify(ok ? 'Webhook test ping sent.' : 'Webhook test failed.', ok ? 'success' : 'warn');
            recordAction('SENT WEBHOOK TEST PING');
        }

        /* =====================================================================
           6. OSIRIS 14-LAYER TERMINAL CONFIGURATOR
           ===================================================================== */
        const OSIRIS_BASE_URL = 'https://www.osirisai.live/';
        const OSIRIS_LAYERS = [
            { id: 'maritime', label: 'maritime', domain: 'Commercial Vessel AIS' },
            { id: 'satellites', label: 'satellites', domain: 'Orbital Tracking' },
            { id: 'cctv', label: 'cctv', domain: 'Public Camera Nodes' },
            { id: 'cctv_previews', label: 'cctv_previews', domain: 'Camera Thumbnails' },
            { id: 'live_news', label: 'live_news', domain: 'Live Broadcast Feeds' },
            { id: 'earthquakes', label: 'earthquakes', domain: 'Seismic Telemetry' },
            { id: 'global_incidents', label: 'global_incidents', domain: 'Global Event Feed' },
            { id: 'day_night', label: 'day_night', domain: 'Solar Terminator' },
            { id: 'cables', label: 'cables', domain: 'Submarine Fiber Trunks' },
            { id: 'sdk_sea', label: 'sdk_sea', domain: 'Maritime SDK Layer' },
            { id: 'sdk_air', label: 'sdk_air', domain: 'Aviation SDK Layer' },
            { id: 'sdk_naval', label: 'sdk_naval', domain: 'Naval SDK Layer' },
            { id: 'wind_controls', label: 'wind_controls', domain: 'Wind Vector Overlay' },
            { id: 'rain_controls', label: 'rain_controls', domain: 'Precipitation Overlay' }
        ];

        const OSIRIS_PRESETS = {
            full: OSIRIS_LAYERS.map(l => l.id),
            maritime: ['maritime', 'cables', 'sdk_sea', 'sdk_naval', 'day_night'],
            air: ['satellites', 'sdk_air', 'wind_controls', 'rain_controls', 'day_night'],
            incidents: ['global_incidents', 'live_news', 'earthquakes', 'cctv', 'cctv_previews'],
            clear: []
        };

        function buildLayersGrid() {
            const grid = document.getElementById('layers-grid');
            if (!grid) return;
            grid.innerHTML = OSIRIS_LAYERS.map((layer, idx) => `
                <label class="layer-item">
                    <input type="checkbox" class="osiris-layer-cb" value="${layer.id}" checked onchange="syncOsirisUrl()">
                    <div>
                        <span class="layer-code">${idx + 1}. ${layer.label}</span>
                        <span class="layer-domain">${layer.domain}</span>
                    </div>
                </label>
            `).join('');
            syncOsirisUrl();
        }

        function getSelectedOsirisLayers() {
            return Array.from(document.querySelectorAll('.osiris-layer-cb:checked')).map(cb => cb.value);
        }

        function buildOsirisUrl(layers) {
            if (!layers || layers.length === 0) return OSIRIS_BASE_URL;
            return `${OSIRIS_BASE_URL}?layers=${layers.join(',')}`;
        }

        function syncOsirisUrl() {
            const selected = getSelectedOsirisLayers();
            const url = buildOsirisUrl(selected);
            const out = document.getElementById('osiris-url-output');
            const badge = document.getElementById('active-layer-badge');
            const note = document.getElementById('layer-load-note');
            const openBtn = document.getElementById('open-custom-osiris-btn');
            const fbLink = document.getElementById('iframe-fallback-link');
            const iframe = document.getElementById('osiris-iframe');
            const previewWrap = document.getElementById('embedded-preview-wrap');

            if (out) out.value = url;
            if (badge) badge.textContent = `${selected.length} / ${OSIRIS_LAYERS.length} Layers Active`;
            if (note) note.textContent = selected.length === 0 ? 'Default base map' : `${selected.length} layer(s) in query`;
            if (openBtn) openBtn.href = url;
            if (fbLink) fbLink.href = url;
            if (iframe && previewWrap && !previewWrap.classList.contains('hidden')) {
                iframe.src = url;
            }
        }

        function applyOsirisPreset(presetKey, clickedBtn) {
            const targetLayers = OSIRIS_PRESETS[presetKey] || [];
            document.querySelectorAll('.osiris-layer-cb').forEach(cb => {
                cb.checked = targetLayers.includes(cb.value);
            });
            document.querySelectorAll('.preset-btn').forEach(btn => {
                if (btn.getAttribute('data-preset') !== 'clear') {
                    btn.classList.remove('btn-primary');
                    btn.classList.add('btn-secondary');
                }
            });
            if (clickedBtn && presetKey !== 'clear') {
                clickedBtn.classList.remove('btn-secondary');
                clickedBtn.classList.add('btn-primary');
            }
            syncOsirisUrl();
            notify(`Preset "${presetKey}" (${targetLayers.length} layers)`, 'info');
            recordAction(`APPLIED OSIRIS PRESET ${presetKey.toUpperCase()}`);
        }

        function copyOsirisUrl() {
            const out = document.getElementById('osiris-url-output');
            if (out) copyToClipboard(out.value, 'OSIRIS Layer URL');
        }

        function toggleOsirisPreview() {
            const wrap = document.getElementById('embedded-preview-wrap');
            const iframe = document.getElementById('osiris-iframe');
            const out = document.getElementById('osiris-url-output');
            if (!wrap || !iframe) return;
            const willShow = wrap.classList.contains('hidden');
            wrap.classList.toggle('hidden', !willShow);
            if (willShow && out) iframe.src = out.value;
            recordAction(willShow ? 'OPENED OSIRIS EMBEDDED VIEWPORT' : 'CLOSED OSIRIS EMBEDDED VIEWPORT');
        }

        /* =====================================================================
           7. SOLID OPAQUE 3D EARTH GLOBE (TOPOJSON + OFFLINE BORDERS, LABELS,
              RIGHT-HANDED PROJECTION & NON-MIRRORING focusGlobeOn(lat, lon))
           ===================================================================== */
        const OFFLINE_WORLD_COUNTRIES = [
            {
                name: 'Canada', labelLat: 56.5, labelLon: -106.0,
                rings: [[[-141, 69.6], [-136, 69.2], [-128, 70.5], [-115, 73.2], [-96, 71.8], [-82, 68.5], [-78, 62.5], [-79, 54.6], [-72, 51.2], [-64, 50.2], [-55.5, 51.4], [-52.6, 47.5], [-60.5, 45.8], [-66.8, 44.8], [-71.5, 45.0], [-79.0, 43.2], [-83.0, 45.8], [-89.5, 48.0], [-95.2, 49.0], [-110.0, 49.0], [-123.0, 49.0], [-125.0, 49.8], [-133.5, 55.0], [-139.0, 60.0], [-141.0, 60.3]]]
            },
            {
                name: 'United States', labelLat: 39.5, labelLon: -98.5,
                rings: [
                    [[-124.7, 48.4], [-124.2, 42.0], [-122.4, 37.8], [-117.1, 32.5], [-111.0, 31.3], [-106.5, 31.8], [-103.0, 29.0], [-97.1, 26.0], [-93.8, 29.7], [-89.2, 29.1], [-84.0, 30.1], [-82.7, 27.7], [-80.1, 25.2], [-81.3, 28.0], [-81.0, 31.0], [-75.5, 35.2], [-76.0, 39.2], [-74.0, 40.5], [-70.0, 41.7], [-67.0, 45.1], [-71.5, 45.0], [-79.0, 43.2], [-83.0, 45.8], [-89.5, 48.0], [-95.2, 49.0], [-110.0, 49.0], [-123.0, 49.0]],
                    [[-168.0, 65.6], [-162.0, 68.5], [-156.5, 71.3], [-141.0, 69.6], [-141.0, 60.3], [-152.0, 59.5], [-160.5, 55.2], [-165.5, 54.6], [-166.5, 60.5]]
                ]
            },
            {
                name: 'Mexico', labelLat: 23.6, labelLon: -102.5,
                rings: [[[-117.1, 32.5], [-114.7, 31.8], [-111.0, 31.3], [-106.5, 31.8], [-103.0, 29.0], [-97.1, 26.0], [-96.1, 19.2], [-92.2, 18.4], [-90.4, 21.3], [-87.0, 21.2], [-88.3, 17.8], [-92.2, 14.7], [-95.0, 16.0], [-105.3, 20.6], [-109.5, 23.0], [-114.2, 27.5], [-116.8, 31.8]]]
            },
            {
                name: 'Central America', labelLat: 13.5, labelLon: -86.5,
                rings: [[[-92.2, 14.7], [-88.3, 17.8], [-86.0, 15.8], [-83.2, 15.0], [-83.5, 11.0], [-82.6, 8.3], [-77.8, 7.6], [-79.6, 9.0], [-83.0, 9.8], [-86.8, 12.2], [-89.5, 13.3]]]
            },
            {
                name: 'Greenland', labelLat: 72.0, labelLon: -42.0,
                rings: [[[-70.0, 77.5], [-52.0, 82.2], [-22.0, 81.5], [-19.5, 71.0], [-43.0, 60.0], [-51.5, 64.2], [-56.0, 68.5]]]
            },
            {
                name: 'Brazil', labelLat: -10.5, labelLon: -53.0,
                rings: [[[-73.5, 1.5], [-60.5, 5.2], [-51.5, 2.2], [-49.5, -0.5], [-44.2, -2.5], [-35.0, -5.8], [-38.5, -13.0], [-40.5, -20.5], [-48.5, -26.5], [-53.5, -33.6], [-57.6, -30.2], [-58.0, -22.2], [-65.0, -17.0], [-70.5, -10.8], [-73.8, -7.2]]]
            },
            {
                name: 'Argentina', labelLat: -36.5, labelLon: -64.5,
                rings: [[[-65.0, -22.2], [-58.0, -22.2], [-57.6, -27.4], [-54.5, -25.6], [-57.8, -34.5], [-62.0, -39.0], [-65.5, -43.5], [-68.5, -54.8], [-72.0, -51.6], [-73.2, -46.0], [-71.5, -37.0], [-70.0, -31.5], [-66.5, -25.0]]]
            },
            {
                name: 'Chile & Peru', labelLat: -18.0, labelLon: -72.0,
                rings: [
                    [[-79.8, 1.2], [-77.5, 7.5], [-71.6, 12.1], [-61.8, 10.5], [-51.5, 2.2], [-60.5, 5.2], [-73.5, 1.5], [-73.8, -7.2], [-70.5, -10.8], [-65.0, -17.0], [-70.2, -18.3], [-75.5, -14.5], [-81.2, -4.6]],
                    [[-71.5, -37.0], [-73.2, -46.0], [-72.0, -51.6], [-74.2, -52.5], [-72.8, -41.5]]
                ]
            },
            {
                name: 'Iceland', labelLat: 64.9, labelLon: -18.5,
                rings: [[[-24.2, 64.8], [-22.0, 66.2], [-16.5, 66.4], [-13.6, 65.1], [-16.0, 63.5], [-21.8, 63.9]]]
            },
            {
                name: 'United Kingdom', labelLat: 54.0, labelLon: -2.5,
                rings: [[[-5.8, 50.1], [-5.2, 51.8], [-3.1, 53.3], [-5.8, 55.2], [-5.0, 58.5], [-2.0, 57.6], [1.7, 52.6], [1.2, 51.1], [-1.5, 50.7]]]
            },
            {
                name: 'France', labelLat: 46.6, labelLon: 2.3,
                rings: [[[-4.7, 48.4], [-1.7, 48.6], [1.8, 51.0], [4.2, 50.3], [7.6, 49.0], [7.5, 47.6], [6.8, 45.9], [7.4, 43.8], [3.1, 42.5], [-1.7, 43.4], [-1.3, 46.2], [-4.5, 47.8]]]
            },
            {
                name: 'Germany', labelLat: 51.1, labelLon: 10.4,
                rings: [[[6.1, 51.4], [6.8, 53.5], [8.6, 53.8], [9.4, 54.8], [11.5, 54.2], [14.2, 53.9], [15.0, 51.0], [12.9, 48.6], [9.7, 47.5], [7.6, 47.6], [7.6, 49.0], [6.1, 49.5]]]
            },
            {
                name: 'Spain', labelLat: 40.3, labelLon: -3.7,
                rings: [[[-9.3, 43.0], [-7.5, 43.7], [-1.8, 43.4], [3.2, 42.4], [0.5, 40.6], [-0.5, 38.5], [-5.4, 36.1], [-7.4, 37.2], [-8.8, 42.0]]]
            },
            {
                name: 'Italy', labelLat: 42.8, labelLon: 12.6,
                rings: [[[7.3, 45.8], [10.5, 46.6], [13.7, 45.7], [12.3, 44.5], [14.2, 42.2], [18.4, 40.1], [16.2, 38.0], [15.6, 40.1], [13.9, 41.2], [11.1, 42.7], [9.6, 44.2], [7.5, 44.2]]]
            },
            {
                name: 'Nordics', labelLat: 62.5, labelLon: 13.5,
                rings: [[[5.2, 59.0], [10.8, 59.0], [12.5, 56.0], [16.5, 56.5], [18.0, 60.5], [22.5, 65.5], [29.5, 70.2], [20.5, 69.6], [14.5, 67.5], [9.0, 63.0], [5.5, 60.5]]]
            },
            {
                name: 'Finland', labelLat: 62.8, labelLon: 26.0,
                rings: [[[21.0, 60.5], [25.0, 60.1], [29.5, 61.5], [30.5, 66.0], [28.5, 69.8], [24.0, 66.5], [22.0, 63.5]]]
            },
            {
                name: 'Central & Eastern Europe', labelLat: 49.5, labelLon: 22.0,
                rings: [[[12.3, 44.5], [13.7, 45.7], [15.0, 51.0], [14.2, 53.9], [21.0, 55.5], [24.5, 59.5], [29.8, 60.2], [32.0, 55.0], [38.0, 47.2], [29.5, 45.2], [28.8, 41.2], [23.8, 37.8], [21.5, 36.8], [19.5, 40.5], [16.5, 43.5]]]
            },
            {
                name: 'Russia', labelLat: 61.5, labelLon: 96.0,
                rings: [
                    [[28.0, 60.2], [32.0, 55.0], [38.0, 47.2], [47.5, 46.2], [53.0, 52.0], [60.5, 55.5], [60.5, 68.5], [73.0, 72.5], [105.0, 77.5], [140.0, 72.5], [169.0, 66.2], [162.5, 59.5], [156.5, 51.5], [142.0, 53.5], [135.5, 44.0], [131.0, 42.8], [122.0, 53.2], [105.0, 51.5], [88.0, 51.0], [72.0, 54.0], [56.0, 53.5], [40.0, 52.0], [30.0, 59.8]]
                ]
            },
            {
                name: 'Middle East', labelLat: 26.5, labelLon: 45.5,
                rings: [[[26.5, 36.5], [35.8, 36.2], [44.5, 39.8], [49.5, 37.5], [56.5, 27.1], [61.5, 25.2], [59.5, 22.3], [55.2, 17.0], [43.5, 12.6], [42.2, 16.5], [35.0, 28.0], [32.3, 31.2], [35.5, 33.8]]]
            },
            {
                name: 'Egypt', labelLat: 26.8, labelLon: 30.8,
                rings: [[[25.0, 31.6], [32.3, 31.2], [34.5, 29.5], [33.5, 27.5], [36.8, 22.0], [25.0, 22.0]]]
            },
            {
                name: 'West Africa', labelLat: 9.1, labelLon: 4.5,
                rings: [[[2.7, 6.4], [4.5, 4.3], [8.5, 4.6], [14.2, 11.5], [13.2, 13.6], [8.0, 13.1], [3.5, 11.8]]]
            },
            {
                name: 'Southern Africa', labelLat: -26.5, labelLon: 24.5,
                rings: [[[16.5, -28.6], [18.4, -34.4], [25.6, -34.0], [32.8, -26.8], [31.2, -22.4], [20.0, -22.0], [16.5, -24.7]]]
            },
            {
                name: 'Madagascar', labelLat: -19.0, labelLon: 46.7,
                rings: [[[44.2, -12.3], [49.8, -15.2], [48.2, -25.1], [43.8, -24.5], [43.5, -17.5]]]
            },
            {
                name: 'Africa', labelLat: 7.5, labelLon: 21.0,
                rings: [[[-17.5, 14.7], [-17.0, 21.0], [-13.0, 28.0], [-5.8, 35.8], [10.2, 37.2], [11.5, 33.2], [25.0, 31.6], [25.0, 22.0], [36.8, 22.0], [43.5, 12.6], [51.3, 11.8], [41.5, -1.5], [40.2, -11.5], [35.2, -23.5], [32.8, -26.8], [20.0, -22.0], [16.5, -24.7], [12.0, -6.0], [9.4, 4.5], [2.7, 6.4], [-7.6, 4.4], [-13.7, 9.0]]]
            },
            {
                name: 'India', labelLat: 21.5, labelLon: 78.5,
                rings: [[[68.2, 23.6], [72.6, 20.5], [74.5, 15.0], [77.6, 8.1], [80.3, 13.1], [87.5, 21.8], [89.8, 22.0], [88.5, 26.8], [80.0, 30.2], [75.0, 34.5], [73.0, 33.5], [70.5, 29.5], [69.0, 24.5]]]
            },
            {
                name: 'China', labelLat: 35.5, labelLon: 104.0,
                rings: [[[73.5, 39.5], [80.0, 42.5], [87.5, 48.8], [97.0, 50.0], [118.0, 50.2], [124.5, 53.3], [134.5, 48.0], [129.8, 42.2], [122.0, 39.8], [121.8, 31.2], [118.5, 24.5], [108.2, 21.5], [106.5, 22.8], [98.0, 24.0], [97.5, 28.0], [88.5, 27.5], [79.0, 33.0], [74.5, 36.5]]]
            },
            {
                name: 'Southeast Asia', labelLat: 14.5, labelLon: 102.0,
                rings: [[[97.5, 16.5], [98.5, 10.0], [100.5, 5.5], [103.8, 1.3], [102.2, 6.2], [100.5, 13.5], [105.8, 10.2], [109.2, 12.2], [107.5, 16.5], [105.8, 20.8], [102.0, 22.2], [97.8, 21.0]]]
            },
            {
                name: 'Indonesia', labelLat: -2.2, labelLon: 114.0,
                rings: [
                    [[95.5, 5.5], [105.8, -5.8], [104.5, -2.5], [99.0, 1.5]],
                    [[106.5, -6.8], [114.5, -8.5], [114.2, -7.5], [107.0, -6.2]],
                    [[109.0, 1.8], [117.8, 4.2], [117.0, -3.5], [110.0, -2.8]]
                ]
            },
            {
                name: 'Japan', labelLat: 36.2, labelLon: 138.2,
                rings: [[[130.5, 31.4], [133.5, 33.4], [136.8, 34.6], [140.8, 35.5], [141.6, 39.5], [140.2, 41.4], [139.8, 38.0], [136.5, 36.8], [132.0, 35.4]]]
            },
            {
                name: 'Australia', labelLat: -25.5, labelLon: 134.0,
                rings: [[[114.1, -21.9], [122.2, -18.2], [130.8, -12.3], [136.5, -14.8], [141.8, -11.0], [145.8, -16.5], [150.8, -24.5], [153.5, -28.8], [150.1, -37.5], [143.5, -38.6], [137.5, -34.8], [129.0, -32.2], [115.0, -34.2], [113.5, -26.0]]]
            },
            {
                name: 'New Zealand', labelLat: -42.5, labelLon: 172.5,
                rings: [
                    [[173.0, -35.0], [178.3, -37.6], [174.8, -41.5], [172.8, -40.6]],
                    [[166.5, -46.2], [170.5, -46.5], [173.8, -42.0], [171.2, -43.5], [167.2, -45.2]]
                ]
            },
            {
                name: 'Antarctica', labelLat: -82.0, labelLon: 20.0,
                rings: [[[-180.0, -75.0], [-120.0, -74.5], [-60.0, -68.0], [-30.0, -76.0], [20.0, -70.5], [75.0, -68.5], [135.0, -66.5], [180.0, -72.0], [180.0, -90.0], [-180.0, -90.0]]]
            }
        ];

        const SEED_GLOBE_EVENTS = [
            {
                id: 'evt-merovana-hq',
                title: 'Merovana Directorate & Analysis Node',
                category: 'Security',
                lat: 41.5382,
                lon: -72.8071,
                severity: 'HIGH',
                source: 'MCIA Telemetry',
                updated: '2026-12-03T18:00:00Z',
                summary: 'Merovanian intelligence coordination node tracking 46 active proclamations.',
                situation: 'Telemetry nominal; proclamation ledger synchronized.'
            },
            {
                id: 'evt-strait-hormuz',
                title: 'Strait of Hormuz Maritime AIS Cluster',
                category: 'Maritime',
                lat: 26.5667,
                lon: 56.25,
                severity: 'ELEVATED',
                source: 'OSIRIS maritime + sdk_naval',
                updated: '2026-12-03T17:42:00Z',
                summary: 'Tanker and maritime patrol corridor monitoring transponder broadcasts.',
                situation: 'Surface traffic operating in split lanes.'
            },
            {
                id: 'evt-baltic-cables',
                title: 'Baltic Subsea Fiber Cable Corridor',
                category: 'Maritime',
                lat: 59.3293,
                lon: 17.85,
                severity: 'ELEVATED',
                source: 'OSIRIS cables + maritime',
                updated: '2026-12-03T17:15:00Z',
                summary: 'Undersea communications trunk surveillance near northern European lanes.',
                situation: 'No cable fault telemetry reported.'
            },
            {
                id: 'evt-ring-of-fire',
                title: 'Pacific Ring of Fire Seismic Array',
                category: 'Seismic',
                lat: 35.6762,
                lon: 139.6503,
                severity: 'MODERATE',
                source: 'OSIRIS earthquakes + live_news',
                updated: '2026-12-03T16:50:00Z',
                summary: 'Automated seismic and coastal monitoring cluster.',
                situation: 'Coastal tide gauges show normal baseline.'
            },
            {
                id: 'evt-suez-redsea',
                title: 'Red Sea & Bab el-Mandeb Transit Watch',
                category: 'Security',
                lat: 15.2,
                lon: 42.1,
                severity: 'HIGH',
                source: 'OSIRIS global_incidents + sdk_sea',
                updated: '2026-12-03T16:10:00Z',
                summary: 'Maritime security alert tracking commercial rerouting.',
                situation: 'Elevated lookout posture through southern Red Sea approaches.'
            },
            {
                id: 'evt-panama-transit',
                title: 'Panama Canal & Caribbean Approach',
                category: 'Maritime',
                lat: 9.08,
                lon: -79.68,
                severity: 'MODERATE',
                source: 'OSIRIS maritime + wind_controls',
                updated: '2026-12-03T15:35:00Z',
                summary: 'Canal lock queue monitoring and maritime transit flow.',
                situation: 'Transit scheduling steady.'
            }
        ];

        let globeEvents = SEED_GLOBE_EVENTS.slice();
        let worldRegions = OFFLINE_WORLD_COUNTRIES.slice();
        let selectedGlobeEventId = SEED_GLOBE_EVENTS[0].id;
        let globeRotLat = 0.45;
        let globeRotLon = 1.25;
        let globeZoom = 1.0;
        let globeAutoRotate = Boolean(uiPrefs.autoRotate);
        let showGlobeLabels = Boolean(uiPrefs.countryLabels);
        let showGlobeNews = Boolean(uiPrefs.newsPins);
        let showGlobeGraticule = Boolean(uiPrefs.graticule);
        let isDraggingGlobe = false;
        let dragMovedDistance = 0;
        let lastPointerX = 0;
        let lastPointerY = 0;
        let projectedGlobeNodes = [];
        let projectedCountryLabels = [];

        function rebuildMicronationGlobeNodes() {
            rebuildAllGlobeNodes();
        }

        function decodeTopoJson(topo) {
            if (!topo || !topo.objects || !topo.arcs) return null;
            const scale = (topo.transform && topo.transform.scale) || [1, 1];
            const translate = (topo.transform && topo.transform.translate) || [0, 0];

            const decodedArcs = topo.arcs.map(arc => {
                let x = 0, y = 0;
                return arc.map(pt => {
                    x += pt[0];
                    y += pt[1];
                    return [x * scale[0] + translate[0], y * scale[1] + translate[1]];
                });
            });

            function stitchArc(arcIndex) {
                const rev = arcIndex < 0;
                const idx = rev ? ~arcIndex : arcIndex;
                const coords = (decodedArcs[idx] || []).slice();
                if (rev) coords.reverse();
                return coords;
            }

            function ringFromArcs(arcList) {
                const out = [];
                (arcList || []).forEach(aIdx => {
                    const seg = stitchArc(aIdx);
                    seg.forEach((pt, i) => {
                        if (out.length > 0 && i === 0) return;
                        out.push(pt);
                    });
                });
                return out;
            }

            const objKey = Object.keys(topo.objects)[0];
            const obj = topo.objects[objKey];
            if (!obj || !Array.isArray(obj.geometries)) return null;

            const regions = [];
            obj.geometries.forEach(geom => {
                const name = (geom.properties && (geom.properties.name || geom.properties.NAME)) || 'Territory';
                const rings = [];
                if (geom.type === 'Polygon') {
                    (geom.arcs || []).forEach(aList => {
                        const r = ringFromArcs(aList);
                        if (r.length >= 3) rings.push(r);
                    });
                } else if (geom.type === 'MultiPolygon') {
                    (geom.arcs || []).forEach(poly => {
                        (poly || []).forEach(aList => {
                            const r = ringFromArcs(aList);
                            if (r.length >= 3) rings.push(r);
                        });
                    });
                }
                if (rings.length > 0) {
                    let sumLat = 0, sumLon = 0, count = 0;
                    rings[0].forEach(pt => {
                        if (Math.abs(pt[1]) <= 85) {
                            sumLon += pt[0];
                            sumLat += pt[1];
                            count++;
                        }
                    });
                    regions.push({
                        name,
                        labelLat: count > 0 ? sumLat / count : 0,
                        labelLon: count > 0 ? sumLon / count : 0,
                        rings
                    });
                }
            });
            return regions.length > 20 ? regions : null;
        }

        async function loadWorldAtlasBorders() {
            const urls = [
                'https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json',
                'https://unpkg.com/world-atlas@2/countries-110m.json'
            ];
            for (const u of urls) {
                try {
                    const ctrl = new AbortController();
                    const tid = setTimeout(() => ctrl.abort(), 3500);
                    const res = await fetch(u, { signal: ctrl.signal });
                    clearTimeout(tid);
                    if (!res.ok) continue;
                    const topo = await res.json();
                    const parsed = decodeTopoJson(topo);
                    if (parsed) {
                        worldRegions = parsed;
                        drawGlobe();
                        return;
                    }
                } catch (_) {}
            }
        }

        /* Right-handed spherical coordinates: +Y North Pole, +Z front toward viewer, +X right */
        function latLonToUnitSphere(latDeg, lonDeg) {
            const phi = (latDeg * Math.PI) / 180;
            const lam = (lonDeg * Math.PI) / 180;
            const cosPhi = Math.cos(phi);
            return {
                x: cosPhi * Math.sin(lam),
                y: Math.sin(phi),
                z: cosPhi * Math.cos(lam)
            };
        }

        function rotateSpherePoint(pt, rotLat, rotLon) {
            const cosLon = Math.cos(rotLon);
            const sinLon = Math.sin(rotLon);
            const x1 = pt.x * cosLon + pt.z * sinLon;
            const z1 = -pt.x * sinLon + pt.z * cosLon;
            const y1 = pt.y;

            const cosLat = Math.cos(rotLat);
            const sinLat = Math.sin(rotLat);
            return {
                x: x1,
                y: y1 * cosLat - z1 * sinLat,
                z: y1 * sinLat + z1 * cosLat
            };
        }

        /* 3D Y-up to HTML5 Canvas Y-down: screenX = cx + x * r, screenY = cy - y * r */
        function projectRotatedPoint(rp, cx, cy, r) {
            return {
                screenX: cx + rp.x * r,
                screenY: cy - rp.y * r,
                z: rp.z
            };
        }

        /* Exact focus angles so (lat, lon) rotates to face the viewer (+Z) without East/West mirroring */
        function focusGlobeOn(latDeg, lonDeg) {
            globeAutoRotate = false;
            updateGlobeRotationButton();
            const lam = (Number(lonDeg) * Math.PI) / 180;
            const phi = (Number(latDeg) * Math.PI) / 180;
            globeRotLon = -lam;
            globeRotLat = phi;
            drawGlobe();
        }

        function resizeGlobeCanvas() {
            const canvas = document.getElementById('globe-canvas');
            if (!canvas) return;
            const rect = canvas.getBoundingClientRect();
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            const w = Math.max(280, Math.round(rect.width || canvas.parentElement.clientWidth || 600));
            const h = Math.max(360, Math.round(rect.height || 470));
            if (canvas.width !== Math.round(w * dpr) || canvas.height !== Math.round(h * dpr)) {
                canvas.width = Math.round(w * dpr);
                canvas.height = Math.round(h * dpr);
            }
            drawGlobe();
        }

        function categoryColor(cat) {
            if (cat === 'Maritime') return '#38bdf8';
            if (cat === 'Seismic') return '#f59e0b';
            if (cat === 'Micronation') return '#10b981';
            if (isNewsCategory(cat)) return '#fb7185';
            return '#ef4444';
        }

        function drawGlobe() {
            const canvas = document.getElementById('globe-canvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            const width = canvas.width / dpr;
            const height = canvas.height / dpr;
            if (width <= 0 || height <= 0) return;

            const isLight = uiPrefs.theme === 'light';

            ctx.save();
            ctx.scale(dpr, dpr);
            ctx.clearRect(0, 0, width, height);

            const cx = width * 0.5;
            const cy = height * 0.5;
            const baseRadius = Math.min(width, height) * 0.41;
            const radius = Math.max(90, Math.min(baseRadius * globeZoom, Math.min(width, height) * 0.48));

            // 1. Solid Opaque Ocean Sphere (blocks all far-side geometry)
            const oceanGrad = ctx.createRadialGradient(
                cx - radius * 0.32,
                cy - radius * 0.32,
                radius * 0.08,
                cx,
                cy,
                radius
            );
            if (isLight) {
                oceanGrad.addColorStop(0, '#3b82f6');
                oceanGrad.addColorStop(0.58, '#1d4ed8');
                oceanGrad.addColorStop(1, '#1e3a8a');
            } else {
                oceanGrad.addColorStop(0, '#1e40af');
                oceanGrad.addColorStop(0.55, '#0f294a');
                oceanGrad.addColorStop(1, '#061124');
            }

            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.fillStyle = oceanGrad;
            ctx.fill();

            // Clip to front hemisphere
            ctx.save();
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.clip();

            // 2. Latitude & Longitude Graticule Lines
            if (showGlobeGraticule) {
                ctx.strokeStyle = isLight ? 'rgba(255, 255, 255, 0.24)' : 'rgba(148, 163, 184, 0.14)';
                ctx.lineWidth = 0.8;
                for (let lat = -60; lat <= 60; lat += 30) {
                    ctx.beginPath();
                    let started = false;
                    for (let lon = -180; lon <= 180; lon += 6) {
                        const rp = rotateSpherePoint(latLonToUnitSphere(lat, lon), globeRotLat, globeRotLon);
                        if (rp.z >= 0) {
                            const p = projectRotatedPoint(rp, cx, cy, radius);
                            if (!started) { ctx.moveTo(p.screenX, p.screenY); started = true; }
                            else ctx.lineTo(p.screenX, p.screenY);
                        } else {
                            started = false;
                        }
                    }
                    ctx.stroke();
                }
                for (let lon = -180; lon < 180; lon += 30) {
                    ctx.beginPath();
                    let started = false;
                    for (let lat = -85; lat <= 85; lat += 6) {
                        const rp = rotateSpherePoint(latLonToUnitSphere(lat, lon), globeRotLat, globeRotLon);
                        if (rp.z >= 0) {
                            const p = projectRotatedPoint(rp, cx, cy, radius);
                            if (!started) { ctx.moveTo(p.screenX, p.screenY); started = true; }
                            else ctx.lineTo(p.screenX, p.screenY);
                        } else {
                            started = false;
                        }
                    }
                    ctx.stroke();
                }
            }

            // 3. Opaque Country & Continent Polygons with Borders (Backface-Culled by z >= 0)
            ctx.fillStyle = isLight ? '#40916c' : '#2d6a4f';
            ctx.strokeStyle = isLight ? '#d8f3dc' : '#95d5b2';
            ctx.lineWidth = 1.1;

            projectedCountryLabels = [];
            worldRegions.forEach(region => {
                (region.rings || []).forEach(ring => {
                    if (!ring || ring.length < 3) return;
                    ctx.beginPath();
                    let inFront = false;
                    let anyFront = false;
                    for (let i = 0; i < ring.length; i++) {
                        const lon = ring[i][0];
                        const lat = ring[i][1];
                        const rp = rotateSpherePoint(latLonToUnitSphere(lat, lon), globeRotLat, globeRotLon);
                        const p = projectRotatedPoint(rp, cx, cy, radius);
                        if (rp.z >= 0) {
                            anyFront = true;
                            if (!inFront) {
                                ctx.moveTo(p.screenX, p.screenY);
                                inFront = true;
                            } else {
                                ctx.lineTo(p.screenX, p.screenY);
                            }
                        } else {
                            inFront = false;
                        }
                    }
                    if (anyFront) {
                        ctx.closePath();
                        ctx.fill();
                        ctx.stroke();
                    }
                });

                if (showGlobeLabels && region.name && typeof region.labelLat === 'number' && typeof region.labelLon === 'number') {
                    const lrp = rotateSpherePoint(latLonToUnitSphere(region.labelLat, region.labelLon), globeRotLat, globeRotLon);
                    if (lrp.z > 0.14) {
                        const lp = projectRotatedPoint(lrp, cx, cy, radius);
                        projectedCountryLabels.push({
                            name: region.name,
                            x: lp.screenX,
                            y: lp.screenY,
                            z: lrp.z
                        });
                    }
                }
            });

            // 4. Country / Region Labels
            if (showGlobeLabels && projectedCountryLabels.length > 0) {
                ctx.font = '600 10px -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                projectedCountryLabels.forEach(lbl => {
                    const alpha = Math.min(0.95, Math.max(0.35, (lbl.z - 0.14) * 1.35));
                    ctx.fillStyle = `rgba(248, 250, 252, ${alpha.toFixed(2)})`;
                    ctx.strokeStyle = isLight ? `rgba(15, 23, 42, ${alpha.toFixed(2)})` : `rgba(9, 13, 22, ${alpha.toFixed(2)})`;
                    ctx.lineWidth = 2.6;
                    ctx.strokeText(lbl.name, lbl.x, lbl.y);
                    ctx.fillText(lbl.name, lbl.x, lbl.y);
                });
            }

            // 5. Spherical Edge Shading & Rim
            const rimGrad = ctx.createRadialGradient(cx, cy, radius * 0.72, cx, cy, radius);
            rimGrad.addColorStop(0, 'rgba(2, 6, 23, 0)');
            rimGrad.addColorStop(1, isLight ? 'rgba(15, 23, 42, 0.34)' : 'rgba(2, 6, 23, 0.68)');
            ctx.fillStyle = rimGrad;
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.fill();

            ctx.restore();

            ctx.strokeStyle = isLight ? 'rgba(30, 58, 138, 0.45)' : 'rgba(147, 197, 253, 0.35)';
            ctx.lineWidth = 1.6;
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.stroke();

            // 6. Front-Hemisphere Event, News & Micronation Markers
            projectedGlobeNodes = [];
            const visibleNodes = [];

            globeEvents.forEach(ev => {
                const rp = rotateSpherePoint(latLonToUnitSphere(ev.lat, ev.lon), globeRotLat, globeRotLon);
                if (rp.z >= -0.05) {
                    const p = projectRotatedPoint(rp, cx, cy, radius);
                    visibleNodes.push({ ev, x: p.screenX, y: p.screenY, z: rp.z });
                }
            });

            visibleNodes.sort((a, b) => a.z - b.z);

            visibleNodes.forEach(node => {
                const isSelected = node.ev.id === selectedGlobeEventId;
                const isNews = isNewsCategory(node.ev.category);
                const col = categoryColor(node.ev.category);
                const dotR = isSelected ? 7.5 : (isNews ? 6.2 : 5.5);

                ctx.beginPath();
                ctx.arc(node.x, node.y, dotR + (isSelected ? 5.5 : 3.5), 0, Math.PI * 2);
                ctx.fillStyle = isSelected
                    ? 'rgba(255, 255, 255, 0.32)'
                    : (isNews ? 'rgba(251, 113, 133, 0.24)' : 'rgba(255, 255, 255, 0.14)');
                ctx.fill();

                ctx.beginPath();
                ctx.arc(node.x, node.y, dotR, 0, Math.PI * 2);
                ctx.fillStyle = col;
                ctx.fill();
                ctx.lineWidth = isSelected ? 2.5 : 1.5;
                ctx.strokeStyle = '#ffffff';
                ctx.stroke();

                if (isNews && (isSelected || (globeZoom >= 1.15 && node.z > 0.38))) {
                    const shortHeadline = node.ev.title.length > 28 ? node.ev.title.slice(0, 26) + '…' : node.ev.title;
                    ctx.font = '600 10px -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif';
                    const tw = ctx.measureText(shortHeadline).width;
                    const tagX = node.x + 10;
                    const tagY = node.y - 10;
                    ctx.fillStyle = 'rgba(15, 23, 42, 0.9)';
                    ctx.strokeStyle = 'rgba(251, 113, 133, 0.65)';
                    ctx.lineWidth = 1;
                    ctx.beginPath();
                    ctx.rect(tagX, tagY - 9, tw + 10, 18);
                    ctx.fill();
                    ctx.stroke();
                    ctx.fillStyle = '#f8fafc';
                    ctx.textAlign = 'left';
                    ctx.textBaseline = 'middle';
                    ctx.fillText(shortHeadline, tagX + 5, tagY);
                }

                projectedGlobeNodes.push({ id: node.ev.id, x: node.x, y: node.y, r: dotR + 6, ev: node.ev });
            });

            ctx.restore();

            const coordHud = document.getElementById('globe-coord-hud');
            const countHud = document.getElementById('globe-count-hud');
            if (coordHud) {
                const latDeg = ((globeRotLat * 180) / Math.PI).toFixed(1);
                const lonDeg = (((-globeRotLon * 180) / Math.PI)).toFixed(1);
                coordHud.textContent = `CAM ${latDeg}° / ${lonDeg}° • ZOOM ${globeZoom.toFixed(2)}x`;
            }
            if (countHud) {
                countHud.textContent = `${globeEvents.length} GLOBAL NODES`;
            }
        }

        function animateGlobeLoop() {
            if (globeAutoRotate && !isDraggingGlobe) {
                globeRotLon += 0.0035;
                drawGlobe();
            }
            requestAnimationFrame(animateGlobeLoop);
        }

        function updateGlobeRotationButton() {
            const btn = document.getElementById('globe-rot-btn');
            if (!btn) return;
            btn.textContent = `Auto-Rotate: ${globeAutoRotate ? 'ON' : 'OFF'}`;
            btn.classList.toggle('btn-primary', globeAutoRotate);
            btn.classList.toggle('btn-secondary', !globeAutoRotate);
        }

        function toggleGlobeRotation() {
            globeAutoRotate = !globeAutoRotate;
            uiPrefs.autoRotate = globeAutoRotate;
            saveUiPreferences();
            updateGlobeRotationButton();
            recordAction(`GLOBE AUTO-ROTATE ${globeAutoRotate ? 'ON' : 'OFF'}`);
        }

        function updateGlobeLabelsButton() {
            const btn = document.getElementById('globe-labels-btn');
            if (!btn) return;
            btn.textContent = `Country Labels: ${showGlobeLabels ? 'ON' : 'OFF'}`;
        }

        function toggleGlobeLabels() {
            showGlobeLabels = !showGlobeLabels;
            uiPrefs.countryLabels = showGlobeLabels;
            saveUiPreferences();
            updateGlobeLabelsButton();
            drawGlobe();
            recordAction(`GLOBE COUNTRY LABELS ${showGlobeLabels ? 'ON' : 'OFF'}`);
        }

        function updateGlobeNewsButton() {
            const btn = document.getElementById('globe-news-btn');
            if (!btn) return;
            btn.textContent = `News Overlays: ${showGlobeNews ? 'ON' : 'OFF'}`;
            btn.classList.toggle('btn-primary', showGlobeNews);
            btn.classList.toggle('btn-secondary', !showGlobeNews);
        }

        function toggleGlobeNewsOverlay() {
            showGlobeNews = !showGlobeNews;
            uiPrefs.newsPins = showGlobeNews;
            saveUiPreferences();
            updateGlobeNewsButton();
            rebuildAllGlobeNodes();
            renderGlobeFeedList();
            drawGlobe();
            notify(`Globe news overlays ${showGlobeNews ? 'enabled' : 'hidden'}.`, 'info');
            recordAction(`GLOBE NEWS OVERLAYS ${showGlobeNews ? 'ON' : 'OFF'}`);
        }

        function addCustomGlobeNews() {
            const headline = (document.getElementById('gn-headline').value || '').trim();
            const category = document.getElementById('gn-category').value;
            const source = (document.getElementById('gn-source').value || '').trim() || 'Field Dispatch';
            const lat = Number(document.getElementById('gn-lat').value);
            const lon = Number(document.getElementById('gn-lon').value);
            const summary = (document.getElementById('gn-summary').value || '').trim() || headline;

            if (!headline || Number.isNaN(lat) || Number.isNaN(lon) || lat < -90 || lat > 90 || lon < -180 || lon > 180) {
                notify('Enter a headline and valid Latitude (-90..90) / Longitude (-180..180).', 'warn');
                return;
            }

            const item = {
                id: 'news-custom-' + Date.now(),
                title: headline,
                category,
                lat,
                lon,
                severity: 'PINNED',
                source,
                updated: new Date().toISOString().slice(0, 16) + 'Z',
                summary,
                situation: `Pinned bulletin (${category}) from ${source} at ${lat.toFixed(2)}°, ${lon.toFixed(2)}°.`
            };

            customGlobeNews.unshift(item);
            safeSet(KEYS.CUSTOM_NEWS, JSON.stringify(customGlobeNews));
            showGlobeNews = true;
            uiPrefs.newsPins = true;
            saveUiPreferences();
            updateGlobeNewsButton();
            rebuildAllGlobeNodes();
            selectGlobeEvent(item.id, true);

            document.getElementById('gn-headline').value = '';
            document.getElementById('gn-source').value = '';
            document.getElementById('gn-lat').value = '';
            document.getElementById('gn-lon').value = '';
            document.getElementById('gn-summary').value = '';

            notify('News dispatch plotted on 3D globe.', 'success');
            recordAction(`PLOTTED GLOBE NEWS: ${headline}`);
        }

        function updateGlobeLabelsButton() {
            const btn = document.getElementById('globe-labels-btn');
            if (!btn) return;
            btn.textContent = `Country Labels: ${showGlobeLabels ? 'ON' : 'OFF'}`;
        }

        function toggleGlobeLabels() {
            showGlobeLabels = !showGlobeLabels;
            updateGlobeLabelsButton();
            drawGlobe();
            recordAction(`GLOBE COUNTRY LABELS ${showGlobeLabels ? 'ON' : 'OFF'}`);
        }

        function zoomGlobe(factor) {
            globeZoom = Math.max(0.7, Math.min(2.2, globeZoom * factor));
            drawGlobe();
            recordAction(`GLOBE ZOOM ${globeZoom.toFixed(2)}x`);
        }

        function resetGlobeView() {
            globeRotLat = 0.45;
            globeRotLon = 1.25;
            globeZoom = 1.0;
            globeAutoRotate = true;
            updateGlobeRotationButton();
            drawGlobe();
            recordAction('RESET 3D GLOBE VIEW');
        }

        function selectGlobeEvent(eventId, focusCamera = false) {
            const ev = globeEvents.find(e => e.id === eventId);
            if (!ev) return;
            selectedGlobeEventId = ev.id;

            if (focusCamera && typeof ev.lat === 'number' && typeof ev.lon === 'number') {
                focusGlobeOn(ev.lat, ev.lon);
            } else {
                drawGlobe();
            }

            const titleEl = document.getElementById('inspector-title');
            const metaEl = document.getElementById('inspector-meta');
            const sumEl = document.getElementById('inspector-summary');
            const sitEl = document.getElementById('inspector-situation');
            const badgeEl = document.getElementById('inspector-badge');

            if (titleEl) titleEl.textContent = ev.title;
            if (metaEl) metaEl.textContent = `${ev.lat.toFixed(2)}°, ${ev.lon.toFixed(2)}° • ${ev.source} • ${ev.updated}`;
            if (sumEl) sumEl.textContent = ev.summary;
            if (sitEl) sitEl.textContent = ev.situation;
            if (badgeEl) badgeEl.textContent = `${ev.category.toUpperCase()} // ${ev.severity}`;

            const cCat = document.getElementById('callout-category');
            const cCoords = document.getElementById('callout-coords');
            const cTitle = document.getElementById('callout-title');
            const cDetail = document.getElementById('callout-detail');
            if (cCat) cCat.textContent = `${ev.category.toUpperCase()} // ${ev.severity}`;
            if (cCoords) cCoords.textContent = `${ev.lat.toFixed(1)}°, ${ev.lon.toFixed(1)}°`;
            if (cTitle) cTitle.textContent = ev.title;
            if (cDetail) cDetail.textContent = ev.summary;

            renderGlobeFeedList();
            recordAction(`SELECTED GLOBE NODE: ${ev.title}`);
        }

        function citeSelectedGlobeEvent() {
            const ev = globeEvents.find(e => e.id === selectedGlobeEventId) || globeEvents[0];
            if (!ev) return;
            switchTab('panel-reports');
            const subj = document.getElementById('rep-subject');
            const layer = document.getElementById('rep-layer');
            const sum = document.getElementById('rep-summary');
            const assess = document.getElementById('rep-assessment');

            if (subj) subj.value = `${ev.title} (${ev.lat.toFixed(2)}°, ${ev.lon.toFixed(2)}°)`;
            if (layer) layer.value = ev.category === 'Maritime' ? 'maritime' : (ev.category === 'Seismic' ? 'earthquakes' : 'global_incidents');
            if (sum) sum.value = ev.summary;
            if (assess) {
                assess.value = `Location/Node: ${ev.title}\nCategory: ${ev.category} (${ev.severity})\nCoordinates: ${ev.lat.toFixed(4)}°, ${ev.lon.toFixed(4)}°\nSource: ${ev.source}\n\nSummary:\n${ev.summary}\n\nDetails:\n${ev.situation}`;
            }
            notify('Node cited into report form.', 'success');
            recordAction(`CITED NODE IN REPORT: ${ev.title}`);
        }

        function renderGlobeFeedList() {
            const feedEl = document.getElementById('globe-event-feed');
            const countEl = document.getElementById('globe-feed-count');
            const filterEl = document.getElementById('globe-category-filter');
            if (!feedEl) return;

            const cat = filterEl ? filterEl.value : 'ALL';
            const list = cat === 'ALL'
                ? globeEvents
                : (cat === 'NEWS_ALL'
                    ? globeEvents.filter(e => isNewsCategory(e.category))
                    : globeEvents.filter(e => e.category === cat));
            if (countEl) countEl.textContent = String(list.length);

            feedEl.innerHTML = list.map(ev => {
                const isSel = ev.id === selectedGlobeEventId;
                return `
                    <button type="button" class="event-row-item ${isSel ? 'selected' : ''}" onclick="selectGlobeEvent('${escHtml(ev.id)}', true)">
                        <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                            <strong style="font-size:13px; color:var(--text-primary);">${escHtml(ev.title)}</strong>
                            <span class="badge badge-slate mono">${escHtml(ev.category)}</span>
                        </div>
                        <div class="mono" style="font-size:11px; color:var(--text-muted); margin-top:3px;">${ev.lat.toFixed(2)}°, ${ev.lon.toFixed(2)}° &bull; ${escHtml(ev.severity)}</div>
                    </button>
                `;
            }).join('');
        }

        async function refreshGlobeTelemetry(showToast = false) {
            rebuildAllGlobeNodes();
            try {
                const ctrl = new AbortController();
                const tid = setTimeout(() => ctrl.abort(), 3500);
                const res = await fetch('https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_day.geojson', { signal: ctrl.signal });
                clearTimeout(tid);
                if (res.ok) {
                    const geo = await res.json();
                    const quakes = (geo.features || []).slice(0, 6).map((f, idx) => {
                        const coords = (f.geometry && f.geometry.coordinates) || [0, 0, 10];
                        const mag = f.properties && f.properties.mag ? f.properties.mag : 4.5;
                        const place = (f.properties && f.properties.place) || `Seismic Event #${idx + 1}`;
                        return {
                            id: 'usgs-' + (f.id || idx),
                            title: `M${Number(mag).toFixed(1)} — ${place}`,
                            category: 'Seismic',
                            lat: Number(coords[1]) || 0,
                            lon: Number(coords[0]) || 0,
                            severity: mag >= 5.5 ? 'HIGH' : 'MODERATE',
                            source: 'USGS GeoJSON',
                            updated: new Date((f.properties && f.properties.time) || Date.now()).toISOString().slice(0, 16) + 'Z',
                            summary: `Magnitude ${Number(mag).toFixed(1)} seismic event at depth ${Math.round(Number(coords[2]) || 10)} km.`,
                            situation: 'Automated USGS seismic telemetry feed.'
                        };
                    });
                    if (quakes.length > 0) {
                        globeEvents = globeEvents.filter(e => !e.id.startsWith('usgs-')).concat(quakes);
                    }
                }
            } catch (_) {}

            drawGlobe();
            renderGlobeFeedList();
            if (showToast) {
                notify(`Globe synced (${globeEvents.length} nodes).`, 'success');
                recordAction('SYNCED 3D GLOBE TELEMETRY');
            }
        }

        function initGlobeInteractions() {
            const canvas = document.getElementById('globe-canvas');
            const tooltip = document.getElementById('globe-tooltip');
            if (!canvas) return;

            canvas.addEventListener('pointerdown', (e) => {
                isDraggingGlobe = true;
                dragMovedDistance = 0;
                lastPointerX = e.clientX;
                lastPointerY = e.clientY;
                globeAutoRotate = false;
                updateGlobeRotationButton();
                canvas.classList.add('dragging');
            });

            window.addEventListener('pointermove', (e) => {
                if (isDraggingGlobe) {
                    const dx = e.clientX - lastPointerX;
                    const dy = e.clientY - lastPointerY;
                    dragMovedDistance += Math.hypot(dx, dy);
                    lastPointerX = e.clientX;
                    lastPointerY = e.clientY;
                    globeRotLon += dx * 0.0065;
                    globeRotLat = Math.max(-1.25, Math.min(1.25, globeRotLat + dy * 0.0065));
                    drawGlobe();
                    if (tooltip) tooltip.classList.add('hidden');
                    return;
                }

                const rect = canvas.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const y = e.clientY - rect.top;
                const hit = projectedGlobeNodes.find(n => Math.hypot(n.x - x, n.y - y) <= n.r + 3);
                if (hit && tooltip) {
                    tooltip.innerHTML = `<div style="font-weight:700; margin-bottom:2px;">${escHtml(hit.ev.title)}</div><div class="mono" style="font-size:11px; color:#93c5fd;">${escHtml(hit.ev.category)} &bull; ${hit.ev.lat.toFixed(2)}°, ${hit.ev.lon.toFixed(2)}°</div>`;
                    tooltip.style.left = `${e.clientX + 14}px`;
                    tooltip.style.top = `${e.clientY + 14}px`;
                    tooltip.classList.remove('hidden');
                } else if (tooltip) {
                    tooltip.classList.add('hidden');
                }
            });

            window.addEventListener('pointerup', (e) => {
                if (!isDraggingGlobe) return;
                isDraggingGlobe = false;
                canvas.classList.remove('dragging');
                if (dragMovedDistance < 6) {
                    const rect = canvas.getBoundingClientRect();
                    const x = e.clientX - rect.left;
                    const y = e.clientY - rect.top;
                    const hit = projectedGlobeNodes.find(n => Math.hypot(n.x - x, n.y - y) <= n.r + 5);
                    if (hit) selectGlobeEvent(hit.id, false);
                }
            });

            canvas.addEventListener('wheel', (e) => {
                e.preventDefault();
                zoomGlobe(e.deltaY < 0 ? 1.1 : 0.9);
            }, { passive: false });

            window.addEventListener('resize', resizeGlobeCanvas);
        }

        /* =====================================================================
           8. MICRONATION TRACKER & RESOURCE DIRECTORY
           ===================================================================== */
        let activeResourceCategory = 'ALL';

        function addMicronationEntry() {
            const errEl = document.getElementById('mn-form-error');
            if (errEl) errEl.classList.add('hidden');

            const name = (document.getElementById('mn-name').value || '').trim();
            const status = document.getElementById('mn-status').value;
            const founded = (document.getElementById('mn-founded').value || '').trim();
            const location = (document.getElementById('mn-location').value || '').trim();
            const latRaw = (document.getElementById('mn-lat').value || '').trim();
            const lonRaw = (document.getElementById('mn-lon').value || '').trim();
            const notes = (document.getElementById('mn-notes').value || '').trim();

            if (!name) {
                if (errEl) {
                    errEl.textContent = 'Enter a micronation name.';
                    errEl.classList.remove('hidden');
                }
                return;
            }

            let lat = null;
            let lon = null;
            if (latRaw !== '' || lonRaw !== '') {
                lat = Number(latRaw);
                lon = Number(lonRaw);
                if (Number.isNaN(lat) || Number.isNaN(lon) || lat < -90 || lat > 90 || lon < -180 || lon > 180) {
                    if (errEl) {
                        errEl.textContent = 'Latitude must be -90..90 and Longitude -180..180.';
                        errEl.classList.remove('hidden');
                    }
                    return;
                }
            }

            const entry = {
                id: 'mn_' + Date.now() + '_' + Math.random().toString(36).slice(2, 5),
                name,
                status,
                founded,
                location,
                lat,
                lon,
                notes
            };

            micronations.unshift(entry);
            saveState();
            rebuildMicronationGlobeNodes();
            renderMicronations();
            renderGlobeFeedList();
            drawGlobe();

            document.getElementById('mn-name').value = '';
            document.getElementById('mn-founded').value = '';
            document.getElementById('mn-location').value = '';
            document.getElementById('mn-lat').value = '';
            document.getElementById('mn-lon').value = '';
            document.getElementById('mn-notes').value = '';

            notify(`Tracked ${name}.`, 'success');
            recordAction(`TRACKED MICRONATION: ${name}`);
        }

        function plotMicronationOnGlobe(mnId) {
            const mn = micronations.find(m => m.id === mnId);
            if (!mn || typeof mn.lat !== 'number' || typeof mn.lon !== 'number') {
                notify('No valid coordinates set for this entry.', 'warn');
                return;
            }
            rebuildMicronationGlobeNodes();
            switchTab('panel-ops');
            selectGlobeEvent(`mn-node-${mn.id}`, true);
            notify(`Plotted ${mn.name} (${mn.lat.toFixed(2)}°, ${mn.lon.toFixed(2)}°).`, 'success');
            recordAction(`PLOTTED MICRONATION ON GLOBE: ${mn.name}`);
        }

        function citeMicronationInReport(mnId) {
            const mn = micronations.find(m => m.id === mnId);
            if (!mn) return;
            switchTab('panel-reports');
            document.getElementById('rep-subject').value = `Micronation Profile: ${mn.name}`;
            document.getElementById('rep-layer').value = 'External / Non-OSIRIS';
            document.getElementById('rep-summary').value = `${mn.name} — Status: ${mn.status}, Founded: ${mn.founded || 'N/A'}, Location: ${mn.location || 'N/A'}.`;
            document.getElementById('rep-assessment').value = `Name: ${mn.name}\nStatus: ${mn.status}\nFounded: ${mn.founded || 'N/A'}\nLocation: ${mn.location || 'N/A'}\nCoordinates: ${typeof mn.lat === 'number' && typeof mn.lon === 'number' ? `${mn.lat}, ${mn.lon}` : 'Unset'}\n\nNotes:\n${mn.notes || 'None'}`;
            notify(`Loaded ${mn.name} into report form.`, 'success');
        }

        function deleteMicronation(mnId) {
            micronations = micronations.filter(m => m.id !== mnId);
            saveState();
            rebuildMicronationGlobeNodes();
            renderMicronations();
            renderGlobeFeedList();
            drawGlobe();
            notify('Removed micronation entry.', 'info');
        }

        function renderMicronations() {
            const listEl = document.getElementById('micronations-list');
            const totalEl = document.getElementById('mn-total-count');
            if (!listEl) return;

            const q = ((document.getElementById('mn-search-input') && document.getElementById('mn-search-input').value) || '').trim().toLowerCase();
            const st = (document.getElementById('mn-status-filter') && document.getElementById('mn-status-filter').value) || 'ALL';

            const filtered = micronations.filter(m => {
                if (st !== 'ALL' && m.status !== st) return false;
                if (!q) return true;
                return `${m.name} ${m.location} ${m.notes} ${m.founded}`.toLowerCase().includes(q);
            });

            if (totalEl) totalEl.textContent = String(filtered.length);

            if (filtered.length === 0) {
                listEl.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-title">No matching micronations</div>
                        <div class="empty-state-sub">Add a micronation on the left or adjust filters.</div>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = filtered.map(m => {
                const hasCoords = typeof m.lat === 'number' && !Number.isNaN(m.lat) && typeof m.lon === 'number' && !Number.isNaN(m.lon);
                return `
                    <article class="report-item">
                        <div class="report-item-top">
                            <div>
                                <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
                                    <span class="badge badge-blue mono">${escHtml(m.status)}</span>
                                    ${m.founded ? `<span class="badge badge-slate mono">Founded ${escHtml(m.founded)}</span>` : ''}
                                    ${hasCoords ? `<span class="badge badge-synced mono">${m.lat.toFixed(2)}°, ${m.lon.toFixed(2)}°</span>` : ''}
                                </div>
                                <h3 class="report-title">${escHtml(m.name)}</h3>
                            </div>
                            <span class="mono" style="font-size:11px; color:var(--text-muted);">${escHtml(m.location || 'Location unset')}</span>
                        </div>
                        ${m.notes ? `<div class="report-body">${escHtml(m.notes)}</div>` : ''}
                        <div class="report-footer">
                            <span class="mono" style="font-size:11px;">${hasCoords ? 'Plottable on 3D Globe' : 'No coordinates'}</span>
                            <div class="btn-group">
                                ${hasCoords ? `<button type="button" class="btn btn-primary btn-sm" onclick="plotMicronationOnGlobe('${escHtml(m.id)}')">Plot on Globe</button>` : ''}
                                <button type="button" class="btn btn-secondary btn-sm" onclick="citeMicronationInReport('${escHtml(m.id)}')">Cite in Report</button>
                                <button type="button" class="btn btn-ghost btn-sm" style="color:var(--status-red);" onclick="deleteMicronation('${escHtml(m.id)}')">Remove</button>
                            </div>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function setResourceCategory(cat, btnEl) {
            activeResourceCategory = cat;
            document.querySelectorAll('.res-filter-btn').forEach(b => {
                b.classList.remove('btn-primary');
                b.classList.add('btn-secondary');
            });
            if (btnEl) {
                btnEl.classList.remove('btn-secondary');
                btnEl.classList.add('btn-primary');
            }
            renderResources();
        }

        function renderResources() {
            const container = document.getElementById('resources-list');
            if (!container) return;
            const list = activeResourceCategory === 'ALL'
                ? resources
                : resources.filter(r => r.category === activeResourceCategory);

            container.innerHTML = list.map(r => `
                <div class="portal-launch-card">
                    <div>
                        <span class="badge badge-blue">${escHtml(r.category)}</span>
                        <div style="font-weight:700; font-size:14px; margin-top:6px;">${escHtml(r.title)}</div>
                        <p style="font-size:12px; color:var(--text-secondary); margin-top:4px;">${escHtml(r.description)}</p>
                    </div>
                    <div class="btn-group">
                        <a href="${escHtml(r.url)}" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm">Open &#8599;</a>
                        <button type="button" class="btn btn-ghost btn-sm" onclick="copyToClipboard('${escHtml(r.url)}', 'Resource URL')">Copy Link</button>
                    </div>
                </div>
            `).join('');
        }

        function addCustomResource() {
            const title = (document.getElementById('res-title-input').value || '').trim();
            const category = document.getElementById('res-cat-input').value;
            const url = (document.getElementById('res-url-input').value || '').trim();
            const description = (document.getElementById('res-desc-input').value || '').trim() || 'Custom research resource.';

            if (!title || !url || !/^https?:\/\//i.test(url)) {
                notify('Enter a valid title and http(s) URL.', 'warn');
                return;
            }

            resources.unshift({
                id: 'res_' + Date.now(),
                title,
                category,
                url,
                description
            });
            saveState();
            renderResources();

            document.getElementById('res-title-input').value = '';
            document.getElementById('res-url-input').value = '';
            document.getElementById('res-desc-input').value = '';
            notify('Resource added.', 'success');
        }

        /* =====================================================================
           9. EXTERNAL INTEL WIRE (LIVE + FALLBACK)
           ===================================================================== */
        const WIRE_SOURCES = [
            { id: 'cisa', agency: 'DHS / CISA', short: 'CISA Advisories', url: 'https://www.cisa.gov/cybersecurity-advisories/all.xml', badgeClass: 'badge-agency-dhs' },
            { id: 'dhs_news', agency: 'DHS / CISA', short: 'DHS Press Releases', url: 'https://www.dhs.gov/news-releases/feed', badgeClass: 'badge-agency-dhs' },
            { id: 'fbi', agency: 'FBI', short: 'FBI Press Releases', url: 'https://www.fbi.gov/feeds/fbi-in-the-news/RSS.xml', badgeClass: 'badge-agency-fbi' },
            { id: 'fbi_cases', agency: 'FBI', short: 'FBI Cases & Alerts', url: 'https://www.fbi.gov/feeds/fbi-in-the-news/cases/RSS.xml', badgeClass: 'badge-agency-fbi' },
            { id: 'cia', agency: 'CIA', short: 'CIA News & Stories', url: 'https://www.cia.gov/stories/feed/', badgeClass: 'badge-agency-cia' },
            { id: 'odni', agency: 'NSA / ODNI', short: 'ODNI Releases', url: 'https://www.dni.gov/index.php/newsroom/press-releases?format=feed&type=rss', badgeClass: 'badge-agency-ic' },
            { id: 'nsa', agency: 'NSA / ODNI', short: 'NSA Advisories', url: 'https://www.nsa.gov/Press-Room/Press-Releases-Statements/rss/', badgeClass: 'badge-agency-ic' },
            { id: 'state', agency: 'STATE / UN', short: 'State Dept. Releases', url: 'https://www.state.gov/rss-feed/press-releases/feed/', badgeClass: 'badge-agency-ic' }
        ];

        const FALLBACK_WIRE_ITEMS = [
            {
                id: 'fb-cisa-1',
                agency: 'DHS / CISA',
                badgeClass: 'badge-agency-dhs',
                sourceName: 'CISA Cybersecurity Advisories',
                title: 'Known Exploited Vulnerabilities Catalog & Edge Appliance Hardening',
                summary: 'CISA advisory guidance on patching actively exploited edge and perimeter infrastructure vulnerabilities.',
                pubDate: '2026-12-03T12:00:00Z',
                link: 'https://www.cisa.gov/news-events/cybersecurity-advisories'
            },
            {
                id: 'fb-fbi-1',
                agency: 'FBI',
                badgeClass: 'badge-agency-fbi',
                sourceName: 'FBI National Press Releases',
                title: 'Federal Cyber & Transnational Disruption Advisory',
                summary: 'Public bulletin detailing coordinated law enforcement and infrastructure defense actions.',
                pubDate: '2026-12-03T10:30:00Z',
                link: 'https://www.fbi.gov/news/press-releases'
            },
            {
                id: 'fb-cia-1',
                agency: 'CIA',
                badgeClass: 'badge-agency-cia',
                sourceName: 'CIA Newsroom',
                title: 'Open-Source Analytic Dispatch & Archival Release Notice',
                summary: 'Public release covering global geopolitical developments and declassified historical collections.',
                pubDate: '2026-12-02T18:15:00Z',
                link: 'https://www.cia.gov/stories/view-all/'
            },
            {
                id: 'fb-dhs-1',
                agency: 'DHS / CISA',
                badgeClass: 'badge-agency-dhs',
                sourceName: 'DHS Press Releases',
                title: 'Homeland Security & Border Infrastructure Coordination Update',
                summary: 'Department of Homeland Security bulletin on port/transit coordination, resilience grants, and protective advisories.',
                pubDate: '2026-12-03T14:20:00Z',
                link: 'https://www.dhs.gov/news-releases'
            },
            {
                id: 'fb-odni-1',
                agency: 'NSA / ODNI',
                badgeClass: 'badge-agency-ic',
                sourceName: 'ODNI & NSA Releases',
                title: 'Joint Cybersecurity & Signals Hardening Guidance',
                summary: 'Joint intelligence community advisory on network telemetry monitoring, memory safety, and supply-chain resilience.',
                pubDate: '2026-12-03T09:10:00Z',
                link: 'https://www.dni.gov/index.php/newsroom/press-releases'
            }
        ];

        let wireItems = FALLBACK_WIRE_ITEMS.slice();
        let wireSourceHealth = {};
        let activeWireAgency = 'ALL';

        function setWireAgencyFilter(agency, clickedBtn) {
            activeWireAgency = agency;
            document.querySelectorAll('.wire-filter-btn').forEach(btn => {
                btn.classList.remove('btn-primary');
                btn.classList.add('btn-secondary');
            });
            if (clickedBtn) {
                clickedBtn.classList.remove('btn-secondary');
                clickedBtn.classList.add('btn-primary');
            }
            renderWireItems();
        }

        function renderWireStrip() {
            const stripGrid = document.getElementById('wire-strip-grid');
            if (!stripGrid) return;
            const topThree = wireItems.slice(0, 3);
            if (topThree.length === 0) {
                stripGrid.innerHTML = `<div class="wire-mini-card"><span class="mono" style="font-size:11px; color:var(--text-muted);">No bulletins available.</span></div>`;
                return;
            }
            stripGrid.innerHTML = topThree.map(item => `
                <div class="wire-mini-card">
                    <div>
                        <div style="display:flex; justify-content:space-between; align-items:center; gap:6px; margin-bottom:6px;">
                            <span class="badge ${item.badgeClass}">${escHtml(item.agency)}</span>
                            <span class="mono" style="font-size:10px; color:var(--text-muted);">${escHtml(String(item.pubDate).slice(0, 10))}</span>
                        </div>
                        <div class="wire-mini-title">${escHtml(item.title)}</div>
                    </div>
                    <div class="btn-group">
                        <button type="button" class="btn btn-primary btn-sm" style="padding:4px 9px; font-size:11px;" onclick="citeWireItemInReport('${escHtml(item.id)}')">Push to Report</button>
                        <a href="${escHtml(item.link)}" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm" style="padding:4px 9px; font-size:11px;">Source &#8599;</a>
                    </div>
                </div>
            `).join('');
        }

        function renderWireItems() {
            const container = document.getElementById('wire-items-container');
            const healthRow = document.getElementById('wire-health-row');
            if (!container) return;

            if (healthRow) {
                healthRow.innerHTML = WIRE_SOURCES.map(src => {
                    const h = wireSourceHealth[src.id];
                    const label = h ? `${src.short}: ${h.status} (${h.count})` : `${src.short}: Ready`;
                    const cls = h && h.status === 'Live' ? 'badge-synced' : 'badge-slate';
                    return `<span class="badge ${cls} mono">${escHtml(label)}</span>`;
                }).join('');
            }

            const q = ((document.getElementById('wire-search-input') && document.getElementById('wire-search-input').value) || '').trim().toLowerCase();
            const filtered = wireItems.filter(item => {
                if (activeWireAgency !== 'ALL' && item.agency !== activeWireAgency) return false;
                if (!q) return true;
                return `${item.agency} ${item.sourceName} ${item.title} ${item.summary}`.toLowerCase().includes(q);
            });

            renderWireStrip();

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="card">
                        <div class="empty-state">
                            <div class="empty-state-title">No matching wire bulletins</div>
                            <div class="empty-state-sub">Adjust source filter or search text.</div>
                        </div>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(item => `
                <article class="report-item">
                    <div class="report-item-top">
                        <div>
                            <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
                                <span class="badge ${item.badgeClass}">${escHtml(item.agency)}</span>
                                <span class="badge badge-slate">${escHtml(item.sourceName)}</span>
                            </div>
                            <h3 class="report-title">${escHtml(item.title)}</h3>
                        </div>
                        <span class="mono" style="font-size:11px; color:var(--text-muted);">${escHtml(String(item.pubDate).slice(0, 16))}</span>
                    </div>
                    <div class="report-body">${escHtml(item.summary)}</div>
                    <div class="report-footer">
                        <a href="${escHtml(item.link)}" target="_blank" rel="noopener noreferrer" class="mono" style="font-size:11px;">Open Source &#8599;</a>
                        <div class="btn-group">
                            <button type="button" class="btn btn-primary btn-sm" onclick="citeWireItemInReport('${escHtml(item.id)}')">Push to Report</button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function citeWireItemInReport(wireId) {
            const item = wireItems.find(w => w.id === wireId);
            if (!item) return;
            switchTab('panel-reports');
            document.getElementById('rep-subject').value = `[${item.agency}] ${item.title}`;
            document.getElementById('rep-layer').value = 'External / Non-OSIRIS';
            document.getElementById('rep-summary').value = item.summary;
            document.getElementById('rep-assessment').value = `Source: ${item.agency} — ${item.sourceName}\nPublished: ${item.pubDate}\nReference URL: ${item.link}\n\nBulletin Summary:\n${item.summary}`;
            notify('Bulletin loaded into report form.', 'success');
        }

        async function fetchSingleWireSource(src) {
            const ctrl = new AbortController();
            const tid = setTimeout(() => ctrl.abort(), 4500);
            try {
                const proxyUrl = `https://api.rss2json.com/v1/api.json?rss_url=${encodeURIComponent(src.url)}`;
                const res = await fetch(proxyUrl, { signal: ctrl.signal });
                if (res.ok) {
                    const data = await res.json();
                    if (data.status === 'ok' && Array.isArray(data.items) && data.items.length > 0) {
                        clearTimeout(tid);
                        const parsed = data.items.slice(0, 5).map((it, idx) => ({
                            id: `${src.id}-${idx}-${Date.now()}`,
                            agency: src.agency,
                            badgeClass: src.badgeClass,
                            sourceName: src.short,
                            title: (it.title || 'Bulletin').replace(/<[^>]*>/g, '').trim(),
                            summary: (it.description || it.content || '').replace(/<[^>]*>/g, ' ').replace(/\s+/g, ' ').trim().slice(0, 260) || 'Official agency dispatch.',
                            pubDate: it.pubDate || new Date().toISOString(),
                            link: it.link || src.url
                        }));
                        wireSourceHealth[src.id] = { status: 'Live', count: parsed.length };
                        return parsed;
                    }
                }

                // Fallback direct XML fetch if rss2json does not return items
                const xmlRes = await fetch(src.url, { signal: ctrl.signal });
                clearTimeout(tid);
                if (!xmlRes.ok) throw new Error('HTTP ' + xmlRes.status);
                const xmlText = await xmlRes.text();
                const doc = new DOMParser().parseFromString(xmlText, 'application/xml');
                const entries = Array.from(doc.querySelectorAll('item, entry')).slice(0, 5);
                if (entries.length === 0) throw new Error('Empty XML');

                const parsed = entries.map((el, idx) => {
                    const title = (el.querySelector('title')?.textContent || 'Bulletin').replace(/<[^>]*>/g, '').trim();
                    const rawDesc = el.querySelector('description, summary, content')?.textContent || '';
                    const summary = rawDesc.replace(/<[^>]*>/g, ' ').replace(/\s+/g, ' ').trim().slice(0, 260) || 'Official agency dispatch.';
                    const pubDate = (el.querySelector('pubDate, published, updated')?.textContent || new Date().toISOString()).trim();
                    const linkEl = el.querySelector('link');
                    const link = (linkEl?.getAttribute('href') || linkEl?.textContent || src.url).trim();
                    return {
                        id: `${src.id}-xml-${idx}-${Date.now()}`,
                        agency: src.agency,
                        badgeClass: src.badgeClass,
                        sourceName: src.short,
                        title,
                        summary,
                        pubDate,
                        link
                    };
                });
                wireSourceHealth[src.id] = { status: 'Live', count: parsed.length };
                return parsed;
            } catch (_) {
                clearTimeout(tid);
                wireSourceHealth[src.id] = { status: 'Fallback', count: 0 };
                return [];
            }
        }

        async function loadAllWireFeeds(showToast = false) {
            const stampEl = document.getElementById('wire-last-updated');
            const results = await Promise.all(WIRE_SOURCES.map(fetchSingleWireSource));
            const combined = results.flat();
            wireItems = combined.length > 0 ? combined.concat(FALLBACK_WIRE_ITEMS) : FALLBACK_WIRE_ITEMS.slice();
            if (stampEl) stampEl.textContent = `Updated ${new Date().toISOString().slice(11, 19)}Z (${combined.length} live items)`;
            renderWireItems();
            if (showToast) {
                notify(`External Intel Wire refreshed (${combined.length} live bulletins).`, 'success');
                recordAction('REFRESHED EXTERNAL INTEL WIRE');
            }
        }

        /* =====================================================================
           10. INTELLIGENCE REPORTS & BRIEFINGS
           ===================================================================== */
        async function handleReportSubmit() {
            const errEl = document.getElementById('rep-form-error');
            if (errEl) errEl.classList.add('hidden');

            const subject = (document.getElementById('rep-subject').value || '').trim();
            const classification = document.getElementById('rep-class').value;
            const osirisLayer = document.getElementById('rep-layer').value;
            const summary = (document.getElementById('rep-summary').value || '').trim();
            const assessment = (document.getElementById('rep-assessment').value || '').trim();

            if (!subject || !summary || !assessment) {
                if (errEl) {
                    errEl.textContent = 'Complete Subject, Executive Summary, and Detailed Assessment.';
                    errEl.classList.remove('hidden');
                }
                return;
            }

            const report = {
                id: 'RPT-' + new Date().toISOString().slice(0, 10).replace(/-/g, '') + '-' + Math.random().toString(36).slice(2, 6).toUpperCase(),
                timestamp: new Date().toISOString(),
                officerId: activeOfficer ? activeOfficer.id : 'MCIA-01',
                officerName: activeOfficer ? `${activeOfficer.id} (${activeOfficer.name})` : 'MCIA-01',
                role: activeOfficer ? activeOfficer.role : 'Senior Directorate Officer',
                classification,
                osirisLayer,
                subject,
                summary,
                assessment,
                syncStatus: getWebhook() ? 'Pending' : 'Failed'
            };

            reports.unshift(report);
            saveState();
            renderReports();
            refreshSyncIndicator();

            document.getElementById('rep-subject').value = '';
            document.getElementById('rep-summary').value = '';
            document.getElementById('rep-assessment').value = '';

            notify(`Report ${report.id} saved.`, 'success');
            recordAction(`FILED REPORT ${report.id}`);

            if (getWebhook()) {
                await syncSingleReport(report.id, true);
            }
        }

        async function syncSingleReport(reportId, silent = false) {
            const rpt = reports.find(r => r.id === reportId);
            if (!rpt) return;
            if (!getWebhook()) {
                if (!silent) notify('Configure a Google Sheets Webhook URL first.', 'warn');
                return;
            }
            rpt.syncStatus = 'Pending';
            renderReports();
            refreshSyncIndicator();

            const ok = await postSheetPayload({
                type: 'intelligence_report',
                Report_ID: rpt.id,
                Timestamp: rpt.timestamp,
                Officer_Name: rpt.officerName,
                Rank_Role: rpt.role,
                Classification: rpt.classification,
                OSIRIS_Layers: rpt.osirisLayer,
                Subject: rpt.subject,
                Summary: rpt.summary,
                Full_Report: rpt.assessment
            });

            rpt.syncStatus = ok ? 'Synced' : 'Failed';
            saveState();
            renderReports();
            refreshSyncIndicator();
            if (!silent) notify(ok ? `Synced ${rpt.id}.` : `Sync failed for ${rpt.id}.`, ok ? 'success' : 'warn');
        }

        async function syncAllPendingReports() {
            const pending = reports.filter(r => r.syncStatus !== 'Synced');
            if (pending.length === 0) {
                notify('All reports already synced.', 'info');
                return;
            }
            for (const r of pending) {
                await syncSingleReport(r.id, true);
            }
            notify(`Processed ${pending.length} report(s).`, 'success');
        }

        function deleteReport(reportId) {
            reports = reports.filter(r => r.id !== reportId);
            saveState();
            renderReports();
            refreshSyncIndicator();
            notify(`Deleted ${reportId}.`, 'info');
        }

        function renderReports() {
            const container = document.getElementById('reports-container');
            const totalEl = document.getElementById('reports-total');
            const pendEl = document.getElementById('reports-pending-count');
            if (!container) return;

            const q = ((document.getElementById('report-filter-search') && document.getElementById('report-filter-search').value) || '').trim().toLowerCase();
            const cls = (document.getElementById('report-filter-class') && document.getElementById('report-filter-class').value) || 'ALL';

            if (pendEl) pendEl.textContent = String(reports.filter(r => r.syncStatus !== 'Synced').length);

            const filtered = reports.filter(r => {
                if (cls !== 'ALL' && r.classification !== cls) return false;
                if (!q) return true;
                return `${r.id} ${r.subject} ${r.summary} ${r.assessment} ${r.officerName} ${r.osirisLayer}`.toLowerCase().includes(q);
            });

            if (totalEl) totalEl.textContent = String(filtered.length);

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-title">No intelligence reports</div>
                        <div class="empty-state-sub">File a report on the left or cite a node/bulletin.</div>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(r => `
                <article class="report-item">
                    <div class="report-item-top">
                        <div>
                            <div style="display:flex; flex-wrap:wrap; gap:6px; align-items:center;">
                                <span class="badge badge-blue mono">${escHtml(r.id)}</span>
                                <span class="badge badge-slate mono">${escHtml(r.classification)}</span>
                                <span class="badge badge-slate mono">${escHtml(r.osirisLayer)}</span>
                                ${statusBadgeHtml(r.syncStatus)}
                            </div>
                            <h3 class="report-title">${escHtml(r.subject)}</h3>
                        </div>
                        <span class="mono" style="font-size:11px; color:var(--text-muted);">${escHtml(r.timestamp)}</span>
                    </div>
                    <div class="report-summary-box"><strong>Summary:</strong> ${escHtml(r.summary)}</div>
                    <div class="report-body">${escHtml(r.assessment)}</div>
                    <div class="report-footer">
                        <span class="mono" style="font-size:11px;">${escHtml(r.officerName)} &bull; ${escHtml(r.role)}</span>
                        <div class="btn-group">
                            <button type="button" class="btn btn-secondary btn-sm" onclick="syncSingleReport('${escHtml(r.id)}')">Sync</button>
                            <button type="button" class="btn btn-ghost btn-sm" style="color:var(--status-red);" onclick="deleteReport('${escHtml(r.id)}')">Delete</button>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function downloadFile(filename, content, mime) {
            const blob = new Blob([content], { type: mime });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function exportReportsMarkdown() {
            const md = reports.map(r => `# ${r.id}: ${r.subject}\n- **Timestamp:** ${r.timestamp}\n- **Officer:** ${r.officerName} (${r.role})\n- **Classification:** ${r.classification}\n- **OSIRIS Layer:** ${r.osirisLayer}\n\n## Executive Summary\n${r.summary}\n\n## Assessment\n${r.assessment}\n`).join('\n---\n\n');
            downloadFile(`mcia-reports-${new Date().toISOString().slice(0, 10)}.md`, md || '# MCIA Reports\n', 'text/markdown;charset=utf-8');
        }

        function exportReportsJson() {
            downloadFile(`mcia-reports-${new Date().toISOString().slice(0, 10)}.json`, JSON.stringify(reports, null, 2), 'application/json');
        }

        /* =====================================================================
           11. ACCESS AUDIT LOG
           ===================================================================== */
        function renderAuditLog() {
            const tbody = document.getElementById('audit-tbody');
            const totalEl = document.getElementById('audit-total');
            if (!tbody) return;
            if (totalEl) totalEl.textContent = String(auditLog.length);

            if (auditLog.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; padding:24px; color:var(--text-muted);">No audit entries recorded yet.</td></tr>`;
                return;
            }

            tbody.innerHTML = auditLog.map(entry => `
                <tr>
                    <td class="mono" style="font-size:12px; white-space:nowrap;">${escHtml(entry.timestamp)}</td>
                    <td style="font-weight:600; color:var(--text-primary);">${escHtml(entry.officerName)}</td>
                    <td class="mono" style="font-size:12px;">${escHtml(entry.role)}</td>
                    <td><span class="badge badge-slate mono">${escHtml(entry.action)}</span></td>
                    <td>
                        <div style="display:flex; align-items:center; gap:6px;">
                            ${statusBadgeHtml(entry.syncStatus)}
                            ${entry.syncStatus !== 'Synced' ? `<button type="button" class="btn btn-ghost btn-sm" style="padding:2px 6px; font-size:11px;" onclick="syncAuditEntry('${escHtml(entry.id)}')">Retry</button>` : ''}
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        async function syncAllPendingAudit() {
            const pending = auditLog.filter(a => a.syncStatus !== 'Synced');
            if (pending.length === 0) {
                notify('All audit entries synced.', 'info');
                return;
            }
            for (const a of pending) {
                await syncAuditEntry(a.id, true);
            }
            notify(`Retried ${pending.length} audit entry(ies).`, 'success');
        }

        function exportAuditCsv() {
            const header = ['Timestamp_UTC', 'Officer', 'Rank_Role', 'Action', 'Sync_Status'];
            const rows = auditLog.map(a => [a.timestamp, a.officerName, a.role, a.action, a.syncStatus].map(v => `"${String(v || '').replace(/"/g, '""')}"`).join(','));
            downloadFile(`mcia-access-log-${new Date().toISOString().slice(0, 10)}.csv`, [header.join(','), ...rows].join('\n'), 'text/csv;charset=utf-8');
        }

        /* =====================================================================
           12. INITIALIZATION & PASSCODE TOGGLE LISTENERS
           ===================================================================== */
        document.addEventListener('DOMContentLoaded', () => {
            const toggleLoginBtn = document.getElementById('toggle-pass-btn');
            const loginPassInput = document.getElementById('login-pass');
            if (toggleLoginBtn && loginPassInput) {
                toggleLoginBtn.addEventListener('click', () => {
                    if (lockoutState.locked) return;
                    const reveal = loginPassInput.type === 'password';
                    loginPassInput.type = reveal ? 'text' : 'password';
                    toggleLoginBtn.textContent = reveal ? 'Hide' : 'Show';
                    toggleLoginBtn.setAttribute('aria-pressed', reveal ? 'true' : 'false');
                    recordAction(reveal ? 'PASSCODE SHOWN' : 'PASSCODE HIDDEN');
                });
            }

            const toggleRegBtn = document.getElementById('toggle-reg-pass-btn');
            const regPassInput = document.getElementById('reg-pass');
            const regPassConfirm = document.getElementById('reg-pass-confirm');
            if (toggleRegBtn && regPassInput) {
                toggleRegBtn.addEventListener('click', () => {
                    if (lockoutState.locked) return;
                    const reveal = regPassInput.type === 'password';
                    regPassInput.type = reveal ? 'text' : 'password';
                    if (regPassConfirm) regPassConfirm.type = reveal ? 'text' : 'password';
                    toggleRegBtn.textContent = reveal ? 'Hide' : 'Show';
                    toggleRegBtn.setAttribute('aria-pressed', reveal ? 'true' : 'false');
                });
            }

            buildLayersGrid();
            applyUiPreferences(false);
            rebuildAllGlobeNodes();
            renderReports();
            renderAuditLog();
            renderApprovalsQueue();
            renderMicronations();
            renderResources();
            refreshSyncIndicator();
            initGlobeInteractions();
            updateGlobeLabelsButton();
            updateGlobeNewsButton();
            selectGlobeEvent(selectedGlobeEventId, false);
            renderGlobeFeedList();
            drawGlobe();
            loadWorldAtlasBorders();
            refreshGlobeTelemetry(false);
            loadAllWireFeeds(false);
            applyLockoutState();

            if (!lockoutState.locked) {
                try {
                    const saved = JSON.parse(safeGet(KEYS.SESSION));
                    if (saved && saved.id && saved.name) {
                        showPortal(saved);
                        return;
                    }
                } catch (_) {}
                showSignIn();
            }
        });

        requestAnimationFrame(animateGlobeLoop);
    </script>
</body>
</html>
