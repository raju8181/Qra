# Qra
batch sticker scanner 
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <title>Batch Extractor & QR Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body { font-family: sans-serif; padding: 20px; line-height: 1.6; }
    .container { max-width: 600px; margin: auto; }
    textarea { width: 100%; height: 100px; margin-top: 10px; }
    #qrcode { margin-top: 20px; }
    .btn-group { margin: 10px 0; }
  </style>
</head>
<body>
  <div class="container">
    <h2>Batch Number Extractor</h2>
    <div class="btn-group">
      <label>गैलरी से चुनें: </label>
      <input type="file" id="galleryInput" accept="image/*">
    </div>
    <div class="btn-group">
      <label>या कैमरा से खींचें: </label>
      <input type="file" id="cameraInput" accept="image/*" capture="environment">
    </div>
    <div id="status" style="margin-top: 10px; color: blue;"></div>
    <h3>Result:</h3>
    <textarea id="output" readonly></textarea>
    <div id="qrcode"></div>
  </div>

  <script>
    document.getElementById('galleryInput').addEventListener('change', handleFile);
    document.getElementById('cameraInput').addEventListener('change', handleFile);

    async function handleFile(e) {
      const file = e.target.files[0];
      if (!file) return;

      const status = document.getElementById('status');
      status.innerText = "Processing... please wait.";
      
      const img = new Image();
      img.src = URL.createObjectURL(file);
      await img.decode();

      const canvas = document.createElement('canvas');
      canvas.width = img.width;
      canvas.height = img.height;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0);

      try {
        const { data: { text } } = await Tesseract.recognize(canvas, 'eng');
        const batches = extractBatches(text);
        const result = batches.join('|');
        
        document.getElementById('output').value = result;
        status.innerText = "Done!";

        const qrDiv = document.getElementById('qrcode');
        qrDiv.innerHTML = '';
        if (result) {
          new QRCode(qrDiv, result);
        } else {
          status.innerText = "No batches found.";
        }
      } catch (err) {
        status.innerText = "Error: " + err.message;
      }
    }

    function extractBatches(text) {
      const cleaned = text.toUpperCase().replace(/[^A-Z0-9\s]/g, ' ');
      const tokens = cleaned.split(/\s+/).filter(Boolean);
      const results = [];

      for (let i = 0; i < tokens.length; i++) {
        const curr = tokens[i];
        const next = tokens[i+1] || '';
        
        if (/^[A-Z][A-Z0-9]{2}\d{7}$/.test(curr)) {
          results.push(curr);
        } else if (/^[A-Z][A-Z0-9]{5}$/.test(curr) && /^\d{4}$/.test(next)) {
          results.push(curr + next);
          i++; 
        }
      }
      const filtered = results.filter(b => !b.startsWith('G000'));
      return [...new Set(filtered)];
    }
  </script>
</body>
</html>

