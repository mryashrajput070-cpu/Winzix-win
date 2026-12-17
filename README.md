<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Winzix - Gaming Platform</title>
  <style>
    :root {
      --bg-dark: #1f1638;
      --bg-card: #2c204d;
      --purple: #9b4dca;
      --purple-grad: linear-gradient(135deg, #7c3aed, #4f46e5);
      --text-main: #ffffff;
      --text-muted: #a78bfa;
      --accent-green: #10b981;
      --accent-red: #ef4444;
      --border: rgba(255, 255, 255, 0.1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      padding-bottom: 80px;
    }

    /* Header */
    header {
      background: var(--bg-card);
      padding: 1rem;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .title {
      font-size: 1.5rem;
      font-weight: bold;
      color: var(--purple);
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn {
      background: var(--purple-grad);
      color: white;
      border: none;
      padding: 0.5rem 1rem;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
    }

    .container {
      padding: 1rem;
      max-width: 600px;
      margin: 0 auto;
    }

    /* Dynamic Banner */
    .banner-container {
      position: relative;
      width: 100%;
      height: 150px;
      border-radius: 12px;
      overflow: hidden;
      margin-bottom: 1rem;
    }

    .banner {
      width: 100%;
      height: 100%;
      background: linear-gradient(45deg, #311b92, #5c6bc0);
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 1.25rem;
      font-weight: bold;
      cursor: pointer;
    }

    /* Nav Grid */
    .nav-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .nav-item {
      background: var(--bg-card);
      padding: 1rem;
      border-radius: 12px;
      text-align: center;
      cursor: pointer;
      border: 1px solid var(--border);
      font-size: 0.85rem;
    }

    .section-title {
      margin: 1.5rem 0 1rem;
      font-size: 1.25rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    /* Games Grid */
    .game-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 1rem;
    }

    .game-card {
      background: var(--bg-card);
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border);
      cursor: pointer;
      position: relative;
    }

    .game-image {
      width: 100%;
      height: 120px;
      background: #4a148c;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 1rem;
    }

    .like-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      background: rgba(0,0,0,0.5);
      border: none;
      color: white;
      padding: 5px;
      border-radius: 50%;
      cursor: pointer;
    }

    .game-title {
      padding: 0.75rem;
      text-align: center;
      font-weight: bold;
    }

    /* Bottom Nav */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 600px;
      background: var(--bg-card);
      display: flex;
      justify-content: space-around;
      padding: 1rem;
      border-top: 1px solid var(--border);
    }

    .tab {
      color: var(--text-muted);
      font-size: 0.85rem;
      text-align: center;
      cursor: pointer;
    }

    .tab.active {
      color: var(--text-main);
      font-weight: bold;
    }

    /* Modal / Pop
