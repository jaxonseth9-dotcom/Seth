<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Will you be my Valentine?</title>
<style>
  :root {
    --bg: #0f172a;
    --card: #0b1220;
    --accent: #ff4d6d;
    --muted: #aeb8d6;
  }

  html,body{
    height:100%;
    margin:0;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background: radial-gradient(circle at 10% 10%, rgba(255,77,109,0.05), transparent 10%),
                radial-gradient(circle at 90% 90%, rgba(255,77,109,0.03), transparent 10%),
                var(--bg);
    color: #e6eef8;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
  }

  .stage {
    min-height:100%;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:32px;
    box-sizing:border-box;
  }

  .card {
    width:100%;
    max-width:760px;
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.00));
    border-radius:18px;
    padding:36px;
    box-shadow: 0 10px 30px rgba(2,6,23,0.65), inset 0 1px 0 rgba(255,255,255,0.02);
    text-align:center;
    position:relative;
    overflow:hidden;
  }

  .title {
    font-size:34px;
    margin: 2px 0 12px;
    font-weight:700;
    letter-spacing:-0.4px;
  }

  .subtitle {
    color:var(--muted);
    margin-bottom:18px;
    font-size:15px;
  }

  .gif {
    margin:18px auto;
    width:160px;
    height:160px;
    border-radius:12px;
    overflow:hidden;
    display:flex;
    align-items:center;
    justify-content:center;
    background:linear-gradient(135deg, rgba(255,77,109,0.06), rgba(0,0,0,0.1));
  }

  .gif img { width:100%; height:100%; object-fit:cover; }

  .buttons {
    display:flex;
    gap:16px;
    justify-content:center;
    margin-top:22px;
    flex-wrap:wrap;
  }

  .btn {
    font-weight:700;
    border:0;
    padding:12px 22px;
    border-radius:999px;
    cursor:pointer;
    font-size:16px;
    min-width:110px;
    transition:transform 220ms cubic-bezier(.2,.9,.3,1), box-shadow 160ms;
    box-shadow: 0 6px 18px rgba(2,6,23,0.6);
  }

  .btn:active { transform:translateY(2px) scale(.995); }

  .yes {
    background:linear-gradient(90deg, #ff6b84, #ff3f67);
    color:white;
    text-shadow: 0 2px 8px rgba(0,0,0,0.25);
  }

  .no {
    background:transparent;
    color:var(--muted);
    border:1px solid rgba(255,255,255,0.06);
  }

  /* small hearts confetti */
  .heart {
    position:absolute;
    width:18px;
    height:18px;
    transform:rotate(45deg);
    background:var(--accent);
    border-radius:4px 4px 0 0;
    pointer-events:none;
    opacity:0;
  }
  .heart:before,
  .heart:after{
    content:'';
    position:absolute;
    width:18px;
    height:18px;
    background:var(--accent);
    border-radius:50%;
    top:-9px;
    left:0;
  }
  .heart:after { left:-9px; top:0; }

  .result {
    margin-top:18px;
    font-size:18px;
    color:#ffdbe2;
    display:none;
  }

  /* responsive */
  @media (max-width:520px){
    .title{font-size:24px}
    .gif{width:120px;height:120px}
    .btn{min-width:86px;padding:10px 14px}
  }
</style>
</head>
<body>
  <div class="stage">
    <div class="card" id="card">
      <div class="title">Will you be my Girlfriend?</div>
      <div class="subtitle">Choose carefully — one answer is kinda irresistible 💌</div>

      <div class="gif" title="valentine">
        <!-- Replace the src below with any gif/animation you prefer -->
        <img src="https://tenor.com/en-GB/view/%C4%91%E1%BB%A3i-gif-1190855501096419537" />
      </div>

      <div class="buttons">
        <button class="btn yes" id="yesBtn">❤️ YES</button>
        <button class="btn no" id="noBtn">NO</button>
      </div>

      <div class="result" id="result"></div>
    </div>
  </div>

<script>
(function(){
  const noBtn = document.getElementById('noBtn');
  const yesBtn = document.getElementById('yesBtn');
  const card = document.getElementById('card');
  const result = document.getElementById('result');
  
