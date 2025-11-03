<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Learn with Sahil</title>

  <style>
    /* Basic page */
    body{font-family:Arial, sans-serif; margin:0; background:#f7f7f8; color:#222;}
    .wrap{max-width:780px; margin:60px auto; text-align:center; padding:20px;}
    h1{font-size:34px; margin:12px 0 6px;}
    p{color:#555; font-size:18px;}

    /* Button */
    .btn{
      display:inline-block;
      background:#0b63d6; color:#fff; border:none; padding:12px 22px;
      border-radius:10px; font-size:16px; cursor:pointer; box-shadow:0 6px 18px rgba(11,99,214,0.2);
      transition:transform .12s, box-shadow .12s;
    }
    .btn:active{transform:translateY(2px); box-shadow:0 4px 12px rgba(11,99,214,0.15);}

    /* Overlay + Modal */
    .overlay{
      position:fixed; inset:0; background:rgba(0,0,0,0.4); display:none;
      align-items:center; justify-content:center; z-index:1000;
      opacity:0; transition:opacity .25s ease;
    }
    .overlay.show{display:flex; opacity:1;}

    .modal{
      background:#fff; width:92%; max-width:520px; border-radius:14px; padding:20px 20px 16px;
      box-shadow:0 18px 40px rgba(0,0,0,0.18); transform:translateY(24px) scale(.98);
      transition:transform .28s cubic-bezier(.2,.9,.2,1), opacity .25s;
      opacity:0;
    }
    .overlay.show .modal{transform:translateY(0) scale(1); opacity:1;}

    .modal h2{margin:0 0 8px; font-size:22px;}
    .modal p{color:#444; margin:0 0 14px;}

    .modal .actions{display:flex; gap:10px; justify-content:center; margin-top:10px;}
    .secondary{background:#eef3ff; color:#0b63d6; border-radius:8px; padding:10px 14px; border:none; cursor:pointer;}
    .primary{background:#0b63d6; color:#fff; border-radius:8px; padding:10px 14px; border:none; cursor:pointer;}

    .close-x{position:absolute; right:14px; top:12px; font-size:18px; color:#888; cursor:pointer;}

    /* small screen tweaks */
    @media (max-width:420px){
      h1{font-size:26px;}
      .modal{padding:16px;}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>Welcome to Learn with Sahil</h1>
    <p>This is my first educational website. Click the button below.</p>

    <button class="btn" id="openBtn">Click Me</button>
  </div>

  <!-- Modal overlay -->
  <div class="overlay" id="overlay">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div style="position:relative;">
        <span class="close-x" id="closeX">&times;</span>
        <h2 id="modalTitle">नमस्ते — जल्दी नोट्स देखें</h2>
        <p>यहाँ पर छोटा संदेश दिखाई देता है। आप नोट्स पेज पर जा सकते हैं या बाद में याद दिलाने के लिए बंद कर सकते हैं।</p>

        <div class="actions">
          <button class="secondary" id="laterBtn">बाद में दिखाओ</button>
          <button class="primary" id="openNotesBtn">Notes खोलो</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Elements
    const openBtn = document.getElementById('openBtn');
    const overlay = document.getElementById('overlay');
    const closeX = document.getElementById('closeX');
    const laterBtn = document.getElementById('laterBtn');
    const openNotesBtn = document.getElementById('openNotesBtn');

    // show modal
    function showModal(){
      overlay.classList.add('show');
    }
    // hide modal
    function hideModal(){
      overlay.classList.remove('show');
      // optional: set a flag in localStorage to not show for a while
      // localStorage.setItem('sahilModalSeen', Date.now());
    }

    openBtn.addEventListener('click', showModal);
    closeX.addEventListener('click', hideModal);
    laterBtn.addEventListener('click', hideModal);

    // open notes.html (if exists) or fallback to alert
    openNotesBtn.addEventListener('click', function(){
      // try navigate to notes.html
      window.location.href = 'notes.html';
    });

    // close when click outside modal box
    overlay.addEventListener('click', function(e){
      if(e.target === overlay) hideModal();
    });

    // optional: auto-show modal after 3 seconds (uncomment to use)
    // setTimeout(showModal, 3000);
  </script>
</body>
</html>
