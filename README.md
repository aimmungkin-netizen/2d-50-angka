<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <title>Mesin Prediksi 2 Digit - Pola A–T (50 angka) - FIXED</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body { font-family: Arial, sans-serif; margin: 18px; background: #f9f9f9; color:#222; }
    h2{margin-top:0}
    textarea { width: 100%; height: 140px; margin-bottom: 10px; padding:8px; font-family: monospace; box-sizing:border-box; }
    .buttons { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:10px; }
    button { padding:8px 10px; border-radius:6px; border:1px solid #cfcfcf; background:white; cursor:pointer; }
    button:hover{background:#f0f0f0}
    .result-box { width:100%; min-height:80px; background:#fff; border:1px solid #ddd; padding:8px; margin-top:8px; white-space:pre-wrap; overflow:auto; font-family: monospace; }
    table{width:100%;border-collapse:collapse;margin-top:8px;font-size:13px}
    th,td{border:1px solid #ddd;padding:6px;text-align:center}
    th{background:#f0f0f0}
    .hit{background: #e7f7e7; color: #0a8a0a; font-weight:700}
    .miss{background: #fff0f0; color: #b10b0b; font-weight:700}
    .meta{margin-top:6px;font-size:13px;color:#444}
  </style>
</head>
<body>
  <h2>Mesin Prediksi 2 Digit - Pola A–T (50 angka) — FIXED</h2>

  <textarea id="historyBox" placeholder="Masukkan histori angka 4 digit, pisahkan spasi, koma, atau baris baru (contoh: 1234, 5678, 0001)..."></textarea>

  <div class="buttons" id="patternButtons">
    <!-- 20 tombol pola -->
    <button onclick="predict('A')">A</button>
    <button onclick="predict('B')">B</button>
    <button onclick="predict('C')">C</button>
    <button onclick="predict('D')">D</button>
    <button onclick="predict('E')">E</button>
    <button onclick="predict('F')">F</button>
    <button onclick="predict('G')">G</button>
    <button onclick="predict('H')">H</button>
    <button onclick="predict('I')">I</button>
    <button onclick="predict('J')">J</button>
    <button onclick="predict('K')">K</button>
    <button onclick="predict('L')">L</button>
    <button onclick="predict('M')">M</button>
    <button onclick="predict('N')">N</button>
    <button onclick="predict('O')">O</button>
    <button onclick="predict('P')">P</button>
    <button onclick="predict('Q')">Q</button>
    <button onclick="predict('R')">R</button>
    <button onclick="predict('S')">S</button>
    <button onclick="predict('T')">T</button>

    <button onclick="showCombo()">Kombinasi</button>
    <button onclick="resetAll()">Reset</button>
  </div>

  <h3>Hasil Prediksi (50 angka)</h3>
  <div id="resultGlobal" class="result-box"></div>
  <div class="meta" id="globalMeta"></div>
  <button onclick="copyResult('resultGlobal')">Salin Hasil</button>

  <h3>Akurasi & Tabel Pengujian (100 histori terakhir — per pola aktif)</h3>
  <div id="accuracyBox" class="result-box">(Akurasi akan tampil setelah Anda klik tombol pola)</div>
  <div id="testTableBox" class="result-box"></div>

  <h3>2 Pola Terbaik (Kombinasi)</h3>
  <div id="comboBox" class="result-box"></div>
  <button onclick="copyResult('comboBox')">Salin Kombinasi</button>

<script>
/* ---------- Util & Helpers ---------- */
function $(id){ return document.getElementById(id); }

function resetAll(){
  $('historyBox').value = '';
  $('resultGlobal').textContent = '';
  $('globalMeta').textContent = '';
  $('comboBox').textContent = '';
  $('accuracyBox').textContent = '(Akurasi akan tampil setelah Anda klik tombol pola)';
  $('testTableBox').textContent = '';
}

function cleanInput(raw){
  if(!raw) return [];
  return raw.split(/[^0-9]+/).map(s => s.trim()).filter(s => /^[0-9]{4}$/.test(s));
}
function to2DFrom3Str(s3){ return s3.slice(-2).padStart(2,'0'); }
function to2DFrom4Str(s4){ return s4.slice(-2).padStart(2,'0'); }
function valid2D(s){ return /^[0-9]{2}$/.test(s); }

/* ---------- Filters (aturan) ---------- */
function applyFilters(preds, numbers){
  // preds: array of 'DD' strings
  if(!numbers || numbers.length === 0) return preds;

  let out = preds.slice();

  // 1) tidak boleh sama dengan 10 histori terakhir
  const last10 = numbers.slice(-10).map(n => n.slice(-2));
  out = out.filter(p => !last10.includes(p));

  // 2) jika histori terakhir angka kembar → hapus prediksi kembar
  const last = numbers[numbers.length - 1].slice(-2);
  if(last[0] === last[1]) {
    out = out.filter(p => p[0] !== p[1]);
  }

  // 3) jika 2 histori terakhir punya angka sama di posisi tertentu → buang prediksi dengan posisi sama
  const lastTwo = numbers.slice(-2).map(n => n.slice(-2));
  if(lastTwo.length === 2) {
    const [a,b] = lastTwo;
    const samePos = [];
    if(a[0] === b[0]) samePos.push(0);
    if(a[1] === b[1]) samePos.push(1);
    if(samePos.length > 0) {
      out = out.filter(p => !samePos.some(pos => p[pos] === a[pos]));
    }
  }

  return out;
}

/* ---------- Prediksi utama (50 angka) ---------- */
function generatePredictions2D(numbers, pola){
  // numbers: array of '1234' strings
  const results3 = [];
  for(const num of numbers){
    const d = num.split('').map(x => parseInt(x,10));
    let r3 = 0;
    switch(pola){
      case 'A': r3 = (d[0]+d[1]+d[2]+d[3]) % 1000; break;
      case 'B': r3 = (d[0]*d[1] + d[2]*d[3]) % 1000; break;
      case 'C': r3 = (Math.abs(d[0]-d[3])*10 + (d[1]+d[2])) % 1000; break;
      case 'D': r3 = ((d[0]+d[2])*(d[1]+d[3])) % 1000; break;
      case 'E': r3 = (d[3]*11 + d[2]*7 + d[0]) % 1000; break;
      case 'F': r3 = (d[0]*2 + d[1]*3 + d[2]*4 + d[3]) % 1000; break;
      case 'G': r3 = (d[0] + d[1]*2 + d[2]*3 + d[3]*4) % 1000; break;
      case 'H': r3 = (d[0]*d[3] + d[1] + d[2]) % 1000; break;
      case 'I': r3 = (d[0]*4 + d[1]*2 + d[2] + d[3]*3) % 1000; break;
      case 'J': r3 = (Math.abs(d[0]-d[1])*10 + Math.abs(d[2]-d[3])) % 1000; break;
      case 'K': r3 = (d[0] + d[1] + d[2]*2 + d[3]*3) % 1000; break;
      case 'L': r3 = (d[3] + d[2]*2 + d[1]*3 + d[0]*4) % 1000; break;
      case 'M': r3 = (d[0] + d[2]*5 + d[1]*4 + d[3]) % 1000; break;
      case 'N': r3 = ((9-d[0])*10 + (9-d[3])) % 1000; break;
      case 'O': r3 = (d[0] + d[2] - d[1] + d[3] + 100) % 1000; break;
      case 'P': r3 = (d[1] - d[0] + d[2] - d[3] + 40) % 1000; break;
      case 'Q': r3 = (d[0]*1 + d[1]*2 + d[2]*3 + d[3]*4) % 1000; break;
      case 'R': r3 = ((9 - d[0]) + (d[3] + 1)) % 1000; break;
      case 'S': r3 = (d[0] + d[3] + d[1] + d[2]) % 1000; break;
      case 'T': r3 = (d[0]*d[1] + d[2] + d[3]) % 1000; break;
      default: r3 = 0;
    }
    results3.push(String(r3).padStart(3,'0'));
  }

  // map ke 2-digit dan unikkan
  let preds = [...new Set(results3.map(s3 => to2DFrom3Str(s3)).filter(valid2D))];

  // jika tidak ada prediksi sama sekali (mis. numbers kosong atau semua difilter) -> seed dengan last2 unik dari numbers
  if(preds.length === 0 && numbers.length > 0){
    preds = [...new Set(numbers.map(n => n.slice(-2)))].slice(0,5);
  }

  // Terapkan filter aturan
  preds = applyFilters(preds, numbers);

  // Pastikan selalu menghasilkan 50 angka — cara deterministic tapi aman
  const offset = ((pola.charCodeAt(0) - 65) + 1) % 100; // 1..20
  let seedNums = preds.length > 0 ? preds.map(x => parseInt(x,10)) : (numbers.length > 0 ? [...new Set(numbers.map(n=>parseInt(n.slice(-2),10)))] : [0]);

  // jika seedNums kosong, gunakan 0
  if(seedNums.length === 0) seedNums = [0];

  let i = 0;
  // iterate sampai mencapai 50 atau sampai batas (safety)
  while(preds.length < 50 && i < 1000){
    const seedIdx = i % seedNums.length;
    const base = seedNums[seedIdx];
    const candNum = (base + offset * (Math.floor(i / seedNums.length) + 1)) % 100;
    const cand = String(candNum).padStart(2,'0');
    if(!preds.includes(cand)) preds.push(cand);
    i++;
  }

  return preds.slice(0,50);
}

/* ---------- Akurasi (menggunakan up to 100 histori terakhir) ---------- */
function calculateAccuracy2D(numbers, pola){
  if(!numbers || numbers.length < 2) {
    return { summary: "Histori terlalu sedikit.", tableHtml: "" };
  }

  // gunakan maksimal 100 histori terakhir
  const startIdx = Math.max(0, numbers.length - 100);
  let hits = 0, misses = 0;
  const rows = [];

  // untuk setiap posisi k dari startIdx .. numbers.length-2 -> gunakan subset numbers[0..k] untuk prediksi next (k+1)
  for(let k = startIdx; k < numbers.length - 1; k++){
    const subset = numbers.slice(0, k + 1); // include index k
    const next = numbers[k + 1];
    const nextLast2 = to2DFrom4Str(next);
    const preds = generatePredictions2D(subset, pola);
    const isHit = preds.includes(nextLast2);
    if(isHit){
      hits++;
      rows.push(`<tr><td>${nextLast2}</td><td class="hit">Hit</td></tr>`);
    } else {
      misses++;
      rows.push(`<tr><td>${nextLast2}</td><td class="miss">Miss</td></tr>`);
    }
  }

  const total = hits + misses;
  const acc = total > 0 ? ((hits / total) * 100).toFixed(2) : "0.00";
  const summary = `Global: Hit ${hits}, Miss ${misses}, Akurasi ${acc}% (pola ${pola})`;
  const tableHtml = `<table><tr><th>Next (last2)</th><th>Result</th></tr>${rows.join('')}</table>`;
  return { summary, tableHtml, hits, misses };
}

/* ---------- Evaluate patterns (return ranking) ---------- */
function evaluatePatterns(numbers){
  const patterns = 'ABCDEFGHIJKLMNOPQRST'.split('');
  const results = [];
  for(const p of patterns){
    const stats = calculateAccuracy2D(numbers, p);
    results.push({ pola: p, hits: stats.hits || 0, misses: stats.misses || 0, acc: ( (stats.hits || 0) + (stats.misses || 0) ) > 0 ? ((stats.hits || 0) / ((stats.hits || 0)+(stats.misses || 0)) * 100) : 0 });
  }
  // sort by acc desc, tie-break by pola
  results.sort((a,b) => (b.acc - a.acc) || a.pola.localeCompare(b.pola));
  return results;
}

/* ---------- UI Actions ---------- */
function predict(pola){
  const raw = $('historyBox').value.trim();
  if(!raw) return alert('Masukkan histori terlebih dahulu.');
  const numbers = cleanInput(raw);
  if(numbers.length === 0) return alert('Tidak ada histori 4-digit valid.');

  const preds = generatePredictions2D(numbers, pola);
  $('resultGlobal').textContent = preds.join('*');
  $('globalMeta').textContent = `Jumlah kandidat: ${preds.length} (pola ${pola})`;

  const acc = calculateAccuracy2D(numbers, pola);
  $('accuracyBox').textContent = acc.summary;
  $('testTableBox').innerHTML = acc.tableHtml;
  $('comboBox').textContent = '';
}

function showCombo(){
  const raw = $('historyBox').value.trim();
  if(!raw) return alert('Masukkan histori terlebih dahulu.');
  const numbers = cleanInput(raw);
  if(numbers.length < 2) return alert('Histori minimal 2 data.');

  const ranked = evaluatePatterns(numbers);
  const top2 = ranked.slice(0,2);
  if(top2.length < 2) return alert('Tidak cukup pola untuk kombinasi.');

  const preds1 = generatePredictions2D(numbers, top2[0].pola);
  const preds2 = generatePredictions2D(numbers, top2[1].pola);

  let combined = [...new Set([...preds1, ...preds2])];
  combined = applyFilters(combined, numbers); // filter juga berlaku di kombinasi

  // fill sampai 50 with safe deterministic candidates
  const seedNums = combined.length > 0 ? combined.map(x => parseInt(x,10)) : (numbers.length>0 ? [...new Set(numbers.map(n=>parseInt(n.slice(-2),10)))] : [0]);
  let i = 0;
  while(combined.length < 50 && i < 1000){
    const base = seedNums[i % seedNums.length] || 0;
    const candNum = (base + 7 * (Math.floor(i / seedNums.length) + 1)) % 100;
    const cand = String(candNum).padStart(2,'0');
    if(!combined.includes(cand)) combined.push(cand);
    i++;
  }

  const info = `Pola: ${top2[0].pola} + ${top2[1].pola}\nTotal angka: ${combined.length}\n${combined.join('*')}`;
  $('comboBox').textContent = info;
}

/* ---------- Copy helper ---------- */
function copyResult(id){
  const text = $(id).textContent.trim();
  if(!text) return alert('Tidak ada yang disalin.');
  navigator.clipboard.writeText(text).then(() => alert('Hasil disalin ke clipboard.'), () => alert('Gagal menyalin ke clipboard.'));
}

/* ---------- Safety: ensure page-ready ---------- */
document.addEventListener('DOMContentLoaded', function(){
  // nothing special needed, but keep for safety
});
</script>
</body>
</html>
