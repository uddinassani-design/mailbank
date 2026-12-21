<!DOCTYPE html>
<html lang="id" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="description" content="MailHub — Web pribadi untuk menyimpan daftar banyak email dan menerima pesan masuk dalam satu kotak masuk terpadu." />
  <title>MailHub — Kotak Masuk & Brankas Email Pribadi</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%232563EB'/%3E%3Cpath d='M7 11.5L16 17.5L25 11.5M8.5 9.5H23.5C24.6 9.5 25.5 10.4 25.5 11.5V20.5C25.5 21.6 24.6 22.5 23.5 22.5H8.5C7.4 22.5 6.5 21.6 6.5 20.5V11.5C6.5 10.4 7.4 9.5 8.5 9.5Z' stroke='white' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' fill='none'/%3E%3C/svg%3E" />
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: #ffffff;
      --surface-2: #f1f5f9;
      --surface-3: #e2e8f0;
      --border: #e2e8f0;
      --border-strong: #cbd5e1;
      --text: #0f172a;
      --text-secondary: #334155;
      --text-muted: #64748b;
      --accent: #2563eb;
      --accent-hover: #1d4ed8;
      --accent-soft: #eff6ff;
      --accent-text: #1d4ed8;
      --success: #059669;
      --success-soft: #ecfdf5;
      --warn: #d97706;
      --warn-soft: #fffbeb;
      --danger: #dc2626;
      --danger-soft: #fef2f2;
      --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.08);
      --shadow-lg: 0 16px 40px rgba(15, 23, 42, 0.14);
      --radius: 12px;
      --radius-sm: 8px;
      --radius-lg: 16px;
      --sidebar-w: 256px;
      --topbar-h: 60px;
      --bottom-nav-h: 64px;
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, "Helvetica Neue", Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
    }

    html[data-theme="dark"] {
      --bg: #090e1a;
      --surface: #111827;
      --surface-2: #1a2335;
      --surface-3: #243046;
      --border: #1e293b;
      --border-strong: #334155;
      --text: #f1f5f9;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --accent: #3b82f6;
      --accent-hover: #60a5fa;
      --accent-soft: rgba(59, 130, 246, 0.14);
      --accent-text: #60a5fa;
      --success: #34d399;
      --success-soft: rgba(16, 185, 129, 0.14);
      --warn: #fbbf24;
      --warn-soft: rgba(245, 158, 11, 0.14);
      --danger: #f87171;
      --danger-soft: rgba(239, 68, 68, 0.14);
      --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.25);
      --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.35);
      --shadow-lg: 0 16px 40px rgba(0, 0, 0, 0.5);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      font-size: 14px;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: transparent;
    }

    svg {
      display: block;
      flex-shrink: 0;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }
    a:hover { text-decoration: underline; }

    /* Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--border-strong); border-radius: 99px; }
    ::-webkit-scrollbar-thumb:hover { background: var(--text-muted); }

    /* App Shell */
    .app-shell {
      display: flex;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
    }

    /* Sidebar */
    .sidebar {
      width: var(--sidebar-w);
      background: var(--surface);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      flex-shrink: 0;
      z-index: 30;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 18px 18px 14px;
    }
    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--accent);
      color: #fff;
      display: grid;
      place-items: center;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }
    .brand-text h1 {
      font-size: 16px;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.2;
    }
    .brand-text span {
      font-size: 11px;
      color: var(--text-muted);
      display: block;
    }

    .status-pill-wrap {
      padding: 0 14px 12px;
    }
    .status-pill {
      display: flex;
      align-items: center;
      gap: 7px;
      font-size: 12px;
      padding: 6px 10px;
      border-radius: 99px;
      background: var(--surface-2);
      color: var(--text-secondary);
      border: 1px solid var(--border);
      width: 100%;
    }
    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--warn);
      flex-shrink: 0;
    }
    .status-dot.online { background: var(--success); }
    .status-pill span {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
      text-align: left;
    }

    .sidebar-nav {
      padding: 4px 10px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }
    .nav-btn {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 9px 12px;
      border-radius: var(--radius-sm);
      color: var(--text-secondary);
      font-weight: 500;
      font-size: 13.5px;
      transition: background 0.15s, color 0.15s;
      width: 100%;
      text-align: left;
    }
    .nav-btn:hover {
      background: var(--surface-2);
      color: var(--text);
    }
    .nav-btn.active {
      background: var(--accent-soft);
      color: var(--accent-text);
      font-weight: 600;
    }
    .nav-badge {
      margin-left: auto;
      font-size: 11px;
      font-weight: 600;
      padding: 1px 7px;
      border-radius: 99px;
      background: var(--surface-2);
      color: var(--text-muted);
    }
    .nav-btn.active .nav-badge {
      background: var(--accent);
      color: #fff;
    }

    .sidebar-section {
      padding: 14px 10px 6px;
      flex: 1;
      overflow-y: auto;
    }
    .sidebar-section-title {
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      padding: 0 10px 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .quick-filter-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 6px 10px;
      border-radius: 7px;
      width: 100%;
      text-align: left;
      font-size: 12.5px;
      color: var(--text-secondary);
      transition: background 0.12s;
    }
    .quick-filter-btn:hover { background: var(--surface-2); color: var(--text); }
    .quick-filter-btn.active { background: var(--surface-2); color: var(--accent-text); font-weight: 600; }
    .quick-filter-btn .qf-email {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
    }
    .quick-filter-btn .qf-count {
      font-size: 11px;
      color: var(--text-muted);
      font-weight: 600;
    }
    .qf-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--border-strong);
      flex-shrink: 0;
    }
    .qf-dot.active { background: var(--success); }

    .sidebar-footer {
      border-top: 1px solid var(--border);
      padding: 10px;
      display: flex;
      gap: 6px;
    }
    .icon-action-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text-secondary);
      font-size: 12.5px;
      font-weight: 500;
      transition: background 0.15s, border-color 0.15s, color 0.15s;
    }
    .icon-action-btn:hover {
      background: var(--surface-2);
      border-color: var(--border-strong);
      color: var(--text);
    }
    .sidebar-footer .icon-action-btn {
      flex: 1;
    }

    /* Main */
    .main-area {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
      height: 100%;
    }

    /* Mobile Header */
    .mobile-header {
      display: none;
      align-items: center;
      justify-content: space-between;
      height: 56px;
      padding: 0 14px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      flex-shrink: 0;
    }
    .mobile-header-left {
      display: flex;
      align-items: center;
      gap: 9px;
      font-weight: 700;
      font-size: 15px;
    }
    .mobile-header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    /* Views */
    .view {
      display: none;
      flex: 1;
      min-height: 0;
      flex-direction: column;
    }
    .view.active {
      display: flex;
    }

    /* Topbar inside view */
    .view-header {
      padding: 16px 24px;
      border-bottom: 1px solid var(--border);
      background: var(--surface);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      flex-shrink: 0;
    }
    .view-title h2 {
      font-size: 18px;
      font-weight: 700;
      letter-spacing: -0.02em;
    }
    .view-title p {
      font-size: 12.5px;
      color: var(--text-muted);
    }
    .view-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      font-weight: 500;
      transition: all 0.15s ease;
      white-space: nowrap;
      border: 1px solid transparent;
    }
    .btn-primary {
      background: var(--accent);
      color: #fff;
    }
    .btn-primary:hover { background: var(--accent-hover); }
    .btn-secondary {
      background: var(--surface);
      color: var(--text);
      border-color: var(--border-strong);
    }
    .btn-secondary:hover { background: var(--surface-2); }
    .btn-ghost {
      color: var(--text-secondary);
      padding: 7px 10px;
    }
    .btn-ghost:hover { background: var(--surface-2); color: var(--text); }
    .btn-danger {
      background: var(--danger-soft);
      color: var(--danger);
      border-color: transparent;
    }
    .btn-danger:hover {
      background: var(--danger);
      color: #fff;
    }
    .btn-success {
      background: var(--success-soft);
      color: var(--success);
    }
    .btn-sm {
      padding: 5px 10px;
      font-size: 12px;
      border-radius: 6px;
    }
    .btn-icon {
      padding: 7px;
      border-radius: 8px;
      color: var(--text-secondary);
    }
    .btn-icon:hover { background: var(--surface-2); color: var(--text); }

    /* Inputs */
    .input, .textarea, .select {
      width: 100%;
      padding: 8px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background: var(--surface);
      color: var(--text);
      font-size: 13.5px;
      outline: none;
      transition: border-color 0.15s, box-shadow 0.15s;
    }
    .input:focus, .textarea:focus, .select:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }
    .textarea {
      resize: vertical;
      min-height: 92px;
      line-height: 1.5;
    }
    .mono { font-family: var(--mono); }

    .search-box {
      position: relative;
      display: flex;
      align-items: center;
      flex: 1;
      min-width: 180px;
    }
    .search-box svg {
      position: absolute;
      left: 11px;
      color: var(--text-muted);
      pointer-events: none;
    }
    .search-box .input {
      padding-left: 34px;
      background: var(--surface-2);
      border-color: transparent;
    }
    .search-box .input:focus {
      background: var(--surface);
      border-color: var(--accent);
    }

    /* Demo Banner */
    .demo-banner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 20px;
      background: var(--warn-soft);
      color: var(--warn);
      border-bottom: 1px solid var(--border);
      font-size: 12.5px;
      flex-shrink: 0;
    }
    .demo-banner span {
      color: var(--text-secondary);
    }
    .demo-banner strong {
      color: var(--warn);
    }

    /* Inbox Split Layout */
    .inbox-layout {
      display: flex;
      flex: 1;
      min-height: 0;
      overflow: hidden;
    }
    .inbox-list-pane {
      width: 390px;
      flex-shrink: 0;
      background: var(--surface);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      min-height: 0;
    }
    .inbox-toolbar {
      padding: 12px 14px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .inbox-toolbar-row {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .filter-chips {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 2px;
      scrollbar-width: none;
    }
    .filter-chips::-webkit-scrollbar { display: none; }
    .chip {
      padding: 4px 10px;
      border-radius: 99px;
      font-size: 12px;
      font-weight: 500;
      background: var(--surface-2);
      color: var(--text-secondary);
      white-space: nowrap;
      border: 1px solid transparent;
      transition: all 0.12s;
    }
    .chip:hover { color: var(--text); border-color: var(--border-strong); }
    .chip.active {
      background: var(--accent-soft);
      color: var(--accent-text);
      border-color: rgba(37, 99, 235, 0.25);
      font-weight: 600;
    }

    .active-filter-bar {
      display: none;
      align-items: center;
      justify-content: space-between;
      padding: 7px 14px;
      background: var(--accent-soft);
      color: var(--accent-text);
      font-size: 12px;
      border-bottom: 1px solid var(--border);
    }
    .active-filter-bar.show { display: flex; }

    .msg-list {
      flex: 1;
      overflow-y: auto;
    }
    .msg-item {
      padding: 13px 16px;
      border-bottom: 1px solid var(--border);
      cursor: pointer;
      transition: background 0.12s;
      position: relative;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .msg-item:hover { background: var(--surface-2); }
    .msg-item.selected {
      background: var(--accent-soft);
    }
    .msg-item.unread::before {
      content: "";
      position: absolute;
      left: 6px;
      top: 20px;
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--accent);
    }
    .msg-item-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .msg-from {
      font-size: 13px;
      color: var(--text);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
    }
    .msg-item.unread .msg-from { font-weight: 700; }
    .msg-time {
      font-size: 11px;
      color: var(--text-muted);
      white-space: nowrap;
    }
    .msg-subject {
      font-size: 13px;
      color: var(--text-secondary);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .msg-item.unread .msg-subject {
      color: var(--text);
      font-weight: 600;
    }
    .msg-snippet {
      font-size: 12px;
      color: var(--text-muted);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .msg-meta-row {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-top: 3px;
      flex-wrap: wrap;
    }
    .to-badge {
      font-size: 11px;
      padding: 1px 7px;
      border-radius: 5px;
      background: var(--surface-2);
      color: var(--text-secondary);
      border: 1px solid var(--border);
      max-width: 190px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .otp-badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 700;
      font-family: var(--mono);
      padding: 1px 7px;
      border-radius: 5px;
      background: var(--success-soft);
      color: var(--success);
      border: 1px solid rgba(5, 150, 105, 0.25);
      cursor: pointer;
    }
    .otp-badge:hover {
      filter: brightness(0.95);
    }
    .star-inline {
      color: var(--warn);
      margin-left: auto;
    }

    /* Reader Pane */
    .reader-pane {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
      background: var(--bg);
      overflow: hidden;
    }
    .reader-empty {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 32px;
      color: var(--text-muted);
      gap: 10px;
    }
    .reader-empty-icon {
      width: 56px;
      height: 56px;
      border-radius: 16px;
      background: var(--surface);
      border: 1px solid var(--border);
      display: grid;
      place-items: center;
      color: var(--text-muted);
      margin-bottom: 4px;
    }
    .reader-content {
      display: none;
      flex-direction: column;
      height: 100%;
      overflow: hidden;
    }
    .reader-content.show { display: flex; }

    .reader-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 20px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      gap: 8px;
      flex-shrink: 0;
    }
    .reader-back-btn { display: none; }
    .reader-scroll {
      flex: 1;
      overflow-y: auto;
      padding: 20px 24px 36px;
    }
    .reader-card {
      max-width: 820px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow-sm);
    }
    .reader-head {
      padding: 20px 24px;
      border-bottom: 1px solid var(--border);
    }
    .reader-subject {
      font-size: 19px;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 12px;
      word-break: break-word;
    }
    .reader-meta-grid {
      display: grid;
      grid-template-columns: auto 1fr;
      gap: 5px 12px;
      font-size: 13px;
      color: var(--text-secondary);
      align-items: center;
    }
    .reader-meta-label {
      color: var(--text-muted);
      font-size: 12px;
    }
    .reader-meta-val {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      word-break: break-all;
    }

    .otp-callout {
      margin: 16px 24px 0;
      padding: 12px 16px;
      border-radius: var(--radius-sm);
      background: var(--success-soft);
      border: 1px solid rgba(5, 150, 105, 0.25);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }
    .otp-callout-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .otp-callout-code {
      font-family: var(--mono);
      font-size: 22px;
      font-weight: 800;
      letter-spacing: 0.14em;
      color: var(--success);
    }
    .reader-mode-bar {
      padding: 10px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--surface-2);
      border-bottom: 1px<!DOCTYPE html>
<html lang="id" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="description" content="MailHub — Web pribadi untuk menyimpan daftar banyak email dan menerima pesan masuk dalam satu kotak masuk terpadu." />
  <title>MailHub — Kotak Masuk & Brankas Email Pribadi</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%232563EB'/%3E%3Cpath d='M7 11.5L16 17.5L25 11.5M8.5 9.5H23.5C24.6 9.5 25.5 10.4 25.5 11.5V20.5C25.5 21.6 24.6 22.5 23.5 22.5H8.5C7.4 22.5 6.5 21.6 6.5 20.5V11.5C6.5 10.4 7.4 9.5 8.5 9.5Z' stroke='white' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' fill='none'/%3E%3C/svg%3E" />
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: #ffffff;
      --surface-2: #f1f5f9;
      --surface-3: #e2e8f0;
      --border: #e2e8f0;
      --border-strong: #cbd5e1;
      --text: #0f172a;
      --text-secondary: #334155;
      --text-muted: #64748b;
      --accent: #2563eb;
      --accent-hover: #1d4ed8;
      --accent-soft: #eff6ff;
      --accent-text: #1d4ed8;
      --success: #059669;
      --success-soft: #ecfdf5;
      --warn: #d97706;
      --warn-soft: #fffbeb;
      --danger: #dc2626;
      --danger-soft: #fef2f2;
      --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.08);
      --shadow-lg: 0 16px 40px rgba(15, 23, 42, 0.14);
      --radius: 12px;
      --radius-sm: 8px;
      --radius-lg: 16px;
      --sidebar-w: 256px;
      --topbar-h: 60px;
      --bottom-nav-h: 64px;
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, "Helvetica Neue", Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
    }

    html[data-theme="dark"] {
      --bg: #090e1a;
      --surface: #111827;
      --surface-2: #1a2335;
      --surface-3: #243046;
      --border: #1e293b;
      --border-strong: #334155;
      --text: #f1f5f9;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --accent: #3b82f6;
      --accent-hover: #60a5fa;
      --accent-soft: rgba(59, 130, 246, 0.14);
      --accent-text: #60a5fa;
      --success: #34d399;
      --success-soft: rgba(16, 185, 129, 0.14);
      --warn: #fbbf24;
      --warn-soft: rgba(245, 158, 11, 0.14);
      --danger: #f87171;
      --danger-soft: rgba(239, 68, 68, 0.14);
      --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.25);
      --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.35);
      --shadow-lg: 0 16px 40px rgba(0, 0, 0, 0.5);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      font-size: 14px;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: transparent;
    }

    svg {
      display: block;
      flex-shrink: 0;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }
    a:hover { text-decoration: underline; }

    /* Scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--border-strong); border-radius: 99px; }
    ::-webkit-scrollbar-thumb:hover { background: var(--text-muted); }

    /* App Shell */
    .app-shell {
      display: flex;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
    }

    /* Sidebar */
    .sidebar {
      width: var(--sidebar-w);
      background: var(--surface);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      flex-shrink: 0;
      z-index: 30;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 18px 18px 14px;
    }
    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--accent);
      color: #fff;
      display: grid;
      place-items: center;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }
    .brand-text h1 {
      font-size: 16px;
      font-weight: 700;
      letter-spacing: -0.02em;
      line-height: 1.2;
    }
    .brand-text span {
      font-size: 11px;
      color: var(--text-muted);
      display: block;
    }

    .status-pill-wrap {
      padding: 0 14px 12px;
    }
    .status-pill {
      display: flex;
      align-items: center;
      gap: 7px;
      font-size: 12px;
      padding: 6px 10px;
      border-radius: 99px;
      background: var(--surface-2);
      color: var(--text-secondary);
      border: 1px solid var(--border);
      width: 100%;
    }
    .status-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--warn);
      flex-shrink: 0;
    }
    .status-dot.online { background: var(--success); }
    .status-pill span {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
      text-align: left;
    }

    .sidebar-nav {
      padding: 4px 10px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }
    .nav-btn {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 9px 12px;
      border-radius: var(--radius-sm);
      color: var(--text-secondary);
      font-weight: 500;
      font-size: 13.5px;
      transition: background 0.15s, color 0.15s;
      width: 100%;
      text-align: left;
    }
    .nav-btn:hover {
      background: var(--surface-2);
      color: var(--text);
    }
    .nav-btn.active {
      background: var(--accent-soft);
      color: var(--accent-text);
      font-weight: 600;
    }
    .nav-badge {
      margin-left: auto;
      font-size: 11px;
      font-weight: 600;
      padding: 1px 7px;
      border-radius: 99px;
      background: var(--surface-2);
      color: var(--text-muted);
    }
    .nav-btn.active .nav-badge {
      background: var(--accent);
      color: #fff;
    }

    .sidebar-section {
      padding: 14px 10px 6px;
      flex: 1;
      overflow-y: auto;
    }
    .sidebar-section-title {
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      padding: 0 10px 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .quick-filter-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 6px 10px;
      border-radius: 7px;
      width: 100%;
      text-align: left;
      font-size: 12.5px;
      color: var(--text-secondary);
      transition: background 0.12s;
    }
    .quick-filter-btn:hover { background: var(--surface-2); color: var(--text); }
    .quick-filter-btn.active { background: var(--surface-2); color: var(--accent-text); font-weight: 600; }
    .quick-filter-btn .qf-email {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
    }
    .quick-filter-btn .qf-count {
      font-size: 11px;
      color: var(--text-muted);
      font-weight: 600;
    }
    .qf-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--border-strong);
      flex-shrink: 0;
    }
    .qf-dot.active { background: var(--success); }

    .sidebar-footer {
      border-top: 1px solid var(--border);
      padding: 10px;
      display: flex;
      gap: 6px;
    }
    .icon-action-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text-secondary);
      font-size: 12.5px;
      font-weight: 500;
      transition: background 0.15s, border-color 0.15s, color 0.15s;
    }
    .icon-action-btn:hover {
      background: var(--surface-2);
      border-color: var(--border-strong);
      color: var(--text);
    }
    .sidebar-footer .icon-action-btn {
      flex: 1;
    }

    /* Main */
    .main-area {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
      height: 100%;
    }

    /* Mobile Header */
    .mobile-header {
      display: none;
      align-items: center;
      justify-content: space-between;
      height: 56px;
      padding: 0 14px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      flex-shrink: 0;
    }
    .mobile-header-left {
      display: flex;
      align-items: center;
      gap: 9px;
      font-weight: 700;
      font-size: 15px;
    }
    .mobile-header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    /* Views */
    .view {
      display: none;
      flex: 1;
      min-height: 0;
      flex-direction: column;
    }
    .view.active {
      display: flex;
    }

    /* Topbar inside view */
    .view-header {
      padding: 16px 24px;
      border-bottom: 1px solid var(--border);
      background: var(--surface);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      flex-shrink: 0;
    }
    .view-title h2 {
      font-size: 18px;
      font-weight: 700;
      letter-spacing: -0.02em;
    }
    .view-title p {
      font-size: 12.5px;
      color: var(--text-muted);
    }
    .view-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      font-weight: 500;
      transition: all 0.15s ease;
      white-space: nowrap;
      border: 1px solid transparent;
    }
    .btn-primary {
      background: var(--accent);
      color: #fff;
    }
    .btn-primary:hover { background: var(--accent-hover); }
    .btn-secondary {
      background: var(--surface);
      color: var(--text);
      border-color: var(--border-strong);
    }
    .btn-secondary:hover { background: var(--surface-2); }
    .btn-ghost {
      color: var(--text-secondary);
      padding: 7px 10px;
    }
    .btn-ghost:hover { background: var(--surface-2); color: var(--text); }
    .btn-danger {
      background: var(--danger-soft);
      color: var(--danger);
      border-color: transparent;
    }
    .btn-danger:hover {
      background: var(--danger);
      color: #fff;
    }
    .btn-success {
      background: var(--success-soft);
      color: var(--success);
    }
    .btn-sm {
      padding: 5px 10px;
      font-size: 12px;
      border-radius: 6px;
    }
    .btn-icon {
      padding: 7px;
      border-radius: 8px;
      color: var(--text-secondary);
    }
    .btn-icon:hover { background: var(--surface-2); color: var(--text); }

    /* Inputs */
    .input, .textarea, .select {
      width: 100%;
      padding: 8px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background: var(--surface);
      color: var(--text);
      font-size: 13.5px;
      outline: none;
      transition: border-color 0.15s, box-shadow 0.15s;
    }
    .input:focus, .textarea:focus, .select:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }
    .textarea {
      resize: vertical;
      min-height: 92px;
      line-height: 1.5;
    }
    .mono { font-family: var(--mono); }

    .search-box {
      position: relative;
      display: flex;
      align-items: center;
      flex: 1;
      min-width: 180px;
    }
    .search-box svg {
      position: absolute;
      left: 11px;
      color: var(--text-muted);
      pointer-events: none;
    }
    .search-box .input {
      padding-left: 34px;
      background: var(--surface-2);
      border-color: transparent;
    }
    .search-box .input:focus {
      background: var(--surface);
      border-color: var(--accent);
    }

    /* Demo Banner */
    .demo-banner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 8px 20px;
      background: var(--warn-soft);
      color: var(--warn);
      border-bottom: 1px solid var(--border);
      font-size: 12.5px;
      flex-shrink: 0;
    }
    .demo-banner span {
      color: var(--text-secondary);
    }
    .demo-banner strong {
      color: var(--warn);
    }

    /* Inbox Split Layout */
    .inbox-layout {
      display: flex;
      flex: 1;
      min-height: 0;
      overflow: hidden;
    }
    .inbox-list-pane {
      width: 390px;
      flex-shrink: 0;
      background: var(--surface);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      min-height: 0;
    }
    .inbox-toolbar {
      padding: 12px 14px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .inbox-toolbar-row {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .filter-chips {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 2px;
      scrollbar-width: none;
    }
    .filter-chips::-webkit-scrollbar { display: none; }
    .chip {
      padding: 4px 10px;
      border-radius: 99px;
      font-size: 12px;
      font-weight: 500;
      background: var(--surface-2);
      color: var(--text-secondary);
      white-space: nowrap;
      border: 1px solid transparent;
      transition: all 0.12s;
    }
    .chip:hover { color: var(--text); border-color: var(--border-strong); }
    .chip.active {
      background: var(--accent-soft);
      color: var(--accent-text);
      border-color: rgba(37, 99, 235, 0.25);
      font-weight: 600;
    }

    .active-filter-bar {
      display: none;
      align-items: center;
      justify-content: space-between;
      padding: 7px 14px;
      background: var(--accent-soft);
      color: var(--accent-text);
      font-size: 12px;
      border-bottom: 1px solid var(--border);
    }
    .active-filter-bar.show { display: flex; }

    .msg-list {
      flex: 1;
      overflow-y: auto;
    }
    .msg-item {
      padding: 13px 16px;
      border-bottom: 1px solid var(--border);
      cursor: pointer;
      transition: background 0.12s;
      position: relative;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .msg-item:hover { background: var(--surface-2); }
    .msg-item.selected {
      background: var(--accent-soft);
    }
    .msg-item.unread::before {
      content: "";
      position: absolute;
      left: 6px;
      top: 20px;
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--accent);
    }
    .msg-item-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .msg-from {
      font-size: 13px;
      color: var(--text);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      flex: 1;
    }
    .msg-item.unread .msg-from { font-weight: 700; }
    .msg-time {
      font-size: 11px;
      color: var(--text-muted);
      white-space: nowrap;
    }
    .msg-subject {
      font-size: 13px;
      color: var(--text-secondary);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .msg-item.unread .msg-subject {
      color: var(--text);
      font-weight: 600;
    }
    .msg-snippet {
      font-size: 12px;
      color: var(--text-muted);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .msg-meta-row {
      display: flex;
      align-items: center;
      gap: 6px;
      margin-top: 3px;
      flex-wrap: wrap;
    }
    .to-badge {
      font-size: 11px;
      padding: 1px 7px;
      border-radius: 5px;
      background: var(--surface-2);
      color: var(--text-secondary);
      border: 1px solid var(--border);
      max-width: 190px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .otp-badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 700;
      font-family: var(--mono);
      padding: 1px 7px;
      border-radius: 5px;
      background: var(--success-soft);
      color: var(--success);
      border: 1px solid rgba(5, 150, 105, 0.25);
      cursor: pointer;
    }
    .otp-badge:hover {
      filter: brightness(0.95);
    }
    .star-inline {
      color: var(--warn);
      margin-left: auto;
    }

    /* Reader Pane */
    .reader-pane {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
      background: var(--bg);
      overflow: hidden;
    }
    .reader-empty {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 32px;
      color: var(--text-muted);
      gap: 10px;
    }
    .reader-empty-icon {
      width: 56px;
      height: 56px;
      border-radius: 16px;
      background: var(--surface);
      border: 1px solid var(--border);
      display: grid;
      place-items: center;
      color: var(--text-muted);
      margin-bottom: 4px;
    }
    .reader-content {
      display: none;
      flex-direction: column;
      height: 100%;
      overflow: hidden;
    }
    .reader-content.show { display: flex; }

    .reader-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 20px;
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      gap: 8px;
      flex-shrink: 0;
    }
    .reader-back-btn { display: none; }
    .reader-scroll {
      flex: 1;
      overflow-y: auto;
      padding: 20px 24px 36px;
    }
    .reader-card {
      max-width: 820px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow-sm);
    }
    .reader-head {
      padding: 20px 24px;
      border-bottom: 1px solid var(--border);
    }
    .reader-subject {
      font-size: 19px;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 12px;
      word-break: break-word;
    }
    .reader-meta-grid {
      display: grid;
      grid-template-columns: auto 1fr;
      gap: 5px 12px;
      font-size: 13px;
      color: var(--text-secondary);
      align-items: center;
    }
    .reader-meta-label {
      color: var(--text-muted);
      font-size: 12px;
    }
    .reader-meta-val {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      word-break: break-all;
    }

    .otp-callout {
      margin: 16px 24px 0;
      padding: 12px 16px;
      border-radius: var(--radius-sm);
      background: var(--success-soft);
      border: 1px solid rgba(5, 150, 105, 0.25);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }
    .otp-callout-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .otp-callout-code {
      font-family: var(--mono);
      font-size: 22px;
      font-weight: 800;
      letter-spacing: 0.14em;
      color: var(--success);
    }
    .reader-mode-bar {
      padding: 10px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--surface-2);
      border-bottom: 1px
