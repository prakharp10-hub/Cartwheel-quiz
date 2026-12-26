# Cartwheel-quiz
 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cart Wheel Quiz – Sing a Song!</title>
  <style>
    :root {
      --bg1: #1e0533;
      --bg2: #5b107a;
      --bg3: #ff2e88;
      --accent: #ffd93d;
      --panel-bg: rgba(20, 8, 38, 0.85);
      --text: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      color: var(--text);
      background: linear-gradient(135deg, var(--bg1), var(--bg2), var(--bg3));
      background-size: 300% 300%;
      animation: bgShift 14s ease infinite;
      overflow-x: hidden;
      display: flex;
      flex-direction: column;
    }

    @keyframes bgShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 20px;
      background: rgba(0, 0, 0, 0.25);
      backdrop-filter: blur(8px);
      gap: 10px;
      flex-wrap: wrap;
    }

    header h1 {
      font-size: clamp(1.2rem, 3vw, 1.8rem);
      font-weight: 800;
      letter-spacing: 0.5px;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
    }

    header h1 span {
      color: var(--accent);
    }

    .top-controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 9px 14px;
      font-size: 0.9rem;
      font-weight: 700;
      transition: transform 0.15s ease, filter 0.15s ease;
    }

    button:active {
      transform: scale(0.95);
    }

    .btn-accent {
      background: var(--accent);
      color: #1e0533;
      box-shadow: 0 4px 14px rgba(255, 217, 61, 0.4);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.25);
    }

    .btn-secondary:hover, .btn-accent:hover {
      filter: brightness(1.1);
    }

    .btn-danger {
      background: #ff4757;
      color: #fff;
    }

    main {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 28px;
      padding: 20px;
      flex-wrap: wrap;
    }

    .wheel-stage {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      flex: 1 1 360px;
      max-width: 620px;
    }

    .wheel-wrapper {
      position: relative;
      width: min(86vw, 540px);
      height: min(86vw, 540px);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    canvas#wheelCanvas {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      box-shadow: 0 0 0 10px rgba(255, 255, 255, 0.15), 0 18px 50px rgba(0, 0, 0, 0.55);
    }

    .pointer {
      position: absolute;
      top: -14px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 18px solid transparent;
      border-right: 18px solid transparent;
      border-top: 36px solid var(--accent);
      filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.5));
      z-index: 10;
      transform-origin: top center;
    }

    .spin-center-btn {
      position: absolute;
      width: 22%;
      height: 22%;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #ffe66d, #ff9f1c);
      color: #1e0533;
      font-size: clamp(0.95rem, 2.5vw, 1.35rem);
      font-weight: 900;
      letter-spacing: 1px;
      border: 5px solid #fff;
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.5);
      z-index: 8;
    }

    .spin-center-btn:disabled {
      opacity: 0.75;
      cursor: not-allowed
      
