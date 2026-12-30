<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إلى جواهر ❤️ | عالمنا الصغير</title>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Amiri:ital,wght@0,700;1,700&display=swap" rel="stylesheet">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    :root {
      --pink-1: #fff0f5;
      --pink-2: #ffd6e7;
      --pink-3: #ff85b3;
      --pink-4: #ff4d8d;
      --rose: #d81b60;
      --text: #5a2a3e;
      --card: rgba(255, 255, 255, 0.85);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Cairo', sans-serif;
      background: linear-gradient(135deg, #ffe6f0 0%, #fff5f9 45%, #ffd9ec 100%);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* قلوب طائرة في الخلفية */
    .hearts-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .floating-heart {
      position: absolute;
      bottom: -40px;
      color: #ff6fa5;
      opacity: 0.45;
      animation: floatUp linear infinite;
      user-select: none;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.8) rotate(0deg); opacity: 0; }
      15% { opacity: 0.55; }
      85% { opacity: 0.5; }
      100% { transform: translateY(-110vh) scale(1.25) rotate(25deg); opacity: 0; }
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 900px;
      margin: 0 auto;
      padding: 32px 18px 60px;
    }

    header {
      text-align: center;
      padding: 36px 20px 28px;
      background: var(--card);
      backdrop-filter: blur(10px);
      border-radius: 28px;
      box-shadow: 0 12px 35px rgba(255, 77, 141, 0.16);
      border: 2px solid #fff;
      margin-bottom: 26px;
    }

    .badge {
      display: inline-block;
      background: #ffe0ec;
      color: var(--rose);
      padding: 6px 16px;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 14px;
    }

    h1 {
      font-family: 'Amiri', serif;
      font-size: clamp(2.2rem, 5vw, 3.2rem);
      color: var(--rose);
      margin-bottom: 10px;
      line-height: 1.3;
    }

    .subtitle {
      font-size: 1.05rem;
      color: #7d4058;
      max-width: 580px;
      margin: 0 auto;
      line-height: 1.8;
    }

    .section-card {
      background: var(--card);
      backdrop-filter: blur(10px);
      border-radius: 26px;
      padding: 28px 22px;
      margin-bottom: 24px;
      box-shadow: 0 10px 30px rgba(255, 77, 141, 0.13);
      border: 2px solid #fff;
      text-align: center;
    }

    .section-title {
      font-size: 1.45rem;
      font-weight: 800;
      color: var(--rose);
      margin-bottom: 18px;
    }

    /* رسالة الظرف */
    .envelope-wrap {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .btn {
      background: linear-gradient(135deg, #ff5c97, #e91e63);
      color: #fff;
      border: none;
      padding: 12px 26px;
      border-radius: 999px;
      font-family: 'Cairo', sans-serif;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(233, 30, 99, 0.3);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 24px rgba(233, 30, 99, 0.38);
    }

    .btn-outline {
      background: #fff;
      color: var(--rose);
      border: 2px solid #ffb3d0;
      box-shadow: none;
    }

    .letter-box {
      display: none;
      max-width: 650px;
      background: #fff9fb;
      border: 2px dashed #ff99c2;
      border-radius: 20px;
      padding: 22px;
      line-height: 2;
      font-size: 1.05rem;
      color: #622b42;
      animation: fadeIn 0.5s ease;
    }

    .letter-box.show {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* بطاقات أسباب الحب */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
    }

    .reason-card {
      background: #fff;
      border: 2px solid #ffd6e7;
      border-radius: 20px;
      padding: 20px 14px;
      cursor: pointer;
      transition: all 0.25s ease;
      min-height: 118px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .reason-card:hover {
      transform: translateY(-4px);
      border-color: var(--pink-3);
      box-shadow: 0 8px 20px rgba(255, 105, 165, 0.18);
    }

    .reason-card .front {
      font-size: 1rem;
      font-weight: 700;
      color: var(--rose);
    }

    .reason-card .back {
      display: none;
      font-size: 0.96rem;
      color: var(--text);
      line-height: 1.65;
    }

    .reason-card.flipped {
      background: linear-gradient(135deg, #fff0f6, #ffe3ee);
      border-color: #ff85b3;
    }

    .reason-card.flipped .front { display: none; }
    .reason-card.flipped .back { display: block; }

    /* مقياس الحب */
    .meter-wrap {
      max-width: 480px;
      margin: 0 auto 14px;
    }

    .meter-bar {
      width: 100%;
      height: 24px;
      background: #ffe0ec;
      border-radius: 999px;
      overflow: hidden;
      margin: 12px 0;
    }

    .meter-fill {
      height: 100%;
      width: 10%;
      background: linear-gradient(90deg, #ff7eb3, #ff2f7d);
      border-radius: 999px;
      transition: width 0.45s cubic-bezier(.22,1,.36,1);
    }

    .meter-text {
      font-weight: 800;
      color: var(--rose);
      font-size: 1.1rem;
    }

    /* باركود القلب */
    .qr-heart-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }

    .heart-frame {
      position: relative;
      width: 250px;
      height: 230px;
      background: linear-gradient(135deg, #ff4d8d, #ff85b3);
      display: flex;
      align-items: center;
      justify-content: center;
      clip-path: path('M125 220 C125 220 15 150 15 72 C15 30 48 5 82 5 C103 5 117 17 125 32 C133 17 147 5 168 5 C202 5 235 30 235 72 C235 150 125 220 125 220 Z');
      box-shadow: 0 15px 30px rgba(255, 77, 141, 0.35);
      margin: 6px auto;
    }

    .qr-inner {
      background: #fff;
      padding: 10px;
      border-radius: 16px;
      transform: translateY(-8px);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .qr-inner img, .qr-inner canvas {
      width: 120px !important;
      height: 120px !important;
      display: block;
    }

    .qr-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      width: 100%;
      max-width: 520px;
    }

    .qr-controls input {
      flex: 1;
      min-width: 220px;
      padding: 11px 16px;
      border-radius: 999px;
      border: 2px solid #ffb3d0;
      font-family: 'Cairo', sans-serif;
      font-size: 0.95rem;
      outline: none;
      color: var(--text);
      direction: ltr;
      text-align: center;
    }

    footer {
      text-align: center;
      margin-top: 10px;
      font-size: 0.95rem;
      color: #8c4b65;
      font-weight: 600;
    }
  </style>
</head>
<body>
  <div class="hearts-bg" id="heartsBg"></div>

  <div class="container
