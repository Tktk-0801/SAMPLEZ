<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>8音サンプラー</title>
<style>
  :root{--gap:12px;}
  body{font-family:sans-serif;margin:0;padding:20px;background:#111;color:#fff;background-size:cover;background-position:center;}
  .top { display:flex; gap:20px; align-items:center; margin-bottom:18px; }
  .controls { max-width:700px; width:100%; }
  .files { display:grid; grid-template-columns: 1fr 1fr; gap:8px; margin-bottom:12px; }
  .files label{display:flex;flex-direction:column;font-size:14px;background:rgba(255,255,255,0.03);padding:8px;border-radius:6px;}
  #buttons { display:grid; grid-template-columns: repeat(4, 1fr); gap:12px; max-width:900px; margin-top:10px; }
  .sample-button { height:80px; border-radius:10px; border:1px solid rgba(255,255,255,0.06); background:#222; color:#fff; font-size:16px; cursor:pointer; display:flex; align-items:center; justify-content:center; text-align:center; padding:6px; user-select:none; background-size:cover; background-position:center; }
  .sample-button.disabled { opacity:0.45; cursor:default; }
  .small { font-size:13px; color:#ddd; }
  .row { margin-bottom:12px; }
  .flex { display:flex; gap:10px; align-items:center; }
  input[type="file"] { background:transparent; color:#fff; }
</style>
</head>
<body>
  <h2>8音サンプラー</h2>

  <div class="top">
    <div class="controls">
      <div class="row">
        <label class="small">背景画像: <input type="file" id="bgUpload" accept="image/*"></label>
      </div>
      <div class="row">
        <label class="small">ボタン背景画像（全ボタン共通）: <input type="file" id="btnBgUpload" accept="image/*"></label>
      </div>

      <div class="files" id="fileGrid">
        <!-- 8個のファイル選択 -->
        <label><span>音1</span><input class="file-input" id="file0" type="file" accept="audio/*"></label>
        <label><span>音2</span><input class="file-input" id="file1" type="file" accept="audio/*"></label>
        <label><span>音3</span><input class="file-input" id="file2" type="file" accept="audio/*"></label>
        <label><span>音4</span><input class="file-input" id="file3" type="file" accept="audio/*"></label>
        <label><span>音5</span><input class="file-input" id="file4" type="file" accept="audio/*"></label>
        <label><span>音6</span><input class="file-input" id="file5" type="file" accept="audio/*"></label>
        <label><span>音7</span><input class="file-input" id="file6" type="file" accept="audio/*"></label>
        <label><span>音8</span><input class="file-input" id="file7" type="file" accept="audio/*"></label>
      </div>

      <div class="row small">Tip: iOSでは最初に画面をタッチしてAudioContextを有効化してください。</div>
    </div>
  </div>

  <div id="buttons">
    <button class="sample-button disabled" data-index="0">音1</button>
    <button class="sample-button disabled" data-index="1">音2</button>
    <button class="sample-button disabled" data-index="2">音3</button>
    <button class="sample-button disabled" data-index="3">音4</button>
    <button class="sample-button disabled" data-index="4">音5</button>
    <button class="sample-button disabled" data-index="5">音6</button>
    <button class="sample-button disabled" data-index="6">音7</button>
    <button class="sample-button disabled" data-index="7">音8</button>
  </div>

<script>
/* --- オーディオ・サンプラー本体 --- */
const audioContext = new (window.AudioContext || window.webkitAudioContext)();
const samples = new Array(8).fill(null);       // AudioBuffer
const currentSources = new Array(8).fill(null); // 現在再生しているソース（停止用）

// ファイルロード関数
async function loadSampleFromFile(idx, file) {
  try {
    const arrayBuffer = await file.arrayBuffer();
    const audioBuffer = await audioContext.decodeAudioData(arrayBuffer);
    samples[idx] = audioBuffer;
    const btn = document.querySelector(`.sample-button[data-index="${idx}"]`);
    btn.classList.remove('disabled');
    btn.textContent = `音${idx+1}`;
    console.log(`Loaded sample ${idx} (${file.name})`);
  } catch (err) {
    console.error('Load/Decode error', err);
    alert('ファイルの読み込みに失敗しました: ' + (file.name||''));
  }
}

// 再生: 前の音を停止してから再生
function playSample(idx) {
  if (!samples[idx]) { alert(`音${idx+1}がロードされてません`); return; }
  // 前のソース停止
  if (currentSources[idx]) {
    try { currentSources[idx].stop(0); } catch(e) {}
    currentSources[idx] = null;
  }
  const src = audioContext.createBufferSource();
  src.buffer = samples[idx];
  src.connect(audioContext.destination);
  src.start(0);
  currentSources[idx] = src;
  src.onended = () => { if (currentSources[idx] === src) currentSources[idx] = null; };
}

/* --- UI リスナ --- */
document.querySelectorAll('.file-input').forEach((input, i) => {
  input.addEventListener('change', (e) => {
    const f = e.target.files[0];
    if (!f) return;
    loadSampleFromFile(i, f);
  });
});

// ボタン押しで再生
document.querySelectorAll('.sample-button').forEach(btn => {
  btn.addEventListener('click', () => {
    const idx = parseInt(btn.dataset.index);
    // iOS/ブラウザの制限でAudioContextをresumeする必要がある
    if (audioContext.state === 'suspended') audioContext.resume();
    playSample(idx);
  });
});

// 背景画像アップロード
document.getElementById('bgUpload').addEventListener('change', (e) => {
  const f = e.target.files[0]; if (!f) return;
  const r = new FileReader();
  r.onload = () => { document.body.style.backgroundImage = `url(${r.result})`; };
  r.readAsDataURL(f);
});

// ボタン背景一括アップロード
document.getElementById('btnBgUpload').addEventListener('change', (e) => {
  const f = e.target.files[0]; if (!f) return;
  const r = new FileReader();
  r.onload = () => {
    document.querySelectorAll('.sample-button').forEach(b => {
      b.style.backgroundImage = `url(${r.result})`;
      b.style.backgroundSize = 'cover';
      b.style.backgroundPosition = 'center';
    });
  };
  r.readAsDataURL(f);
});

/* --- Web MIDI 受信: ノート60..67 を 0..7 に割当 --- */
function setupMIDI() {
  if (!navigator.requestMIDIAccess) {
    console.warn('ブラウザがWeb MIDI APIに対応していません。');
    return;
  }
  navigator.requestMIDIAccess()
  .then(midiAccess => {
    console.log('MIDI ready');
    // 入力が追加される場合に対応
    midiAccess.onstatechange = (ev) => {
      console.log('MIDI statechange', ev.port.name, ev.port.state);
    };
    // 既存入力を登録
    for (let input of midiAccess.inputs.values()) {
      console.log('MIDI INPUT found:', input.name);
      input.onmidimessage = (event) => {
        const [status, note, velocity] = event.data;
        // Note On (0x9x) with velocity>0
        if ((status & 0xf0) === 0x90 && velocity > 0) {
          const idx = note - 60;
          if (idx >= 0 && idx < 8) {
            // resume もここで試みる（ユーザー未操作時の保険）
            if (audioContext.state === 'suspended') audioContext.resume();
            playSample(idx);
          }
        }
      };
    }
  })
  .catch(err => {
    console.error('MIDI access failed', err);
  });
}

/* iOS対策: 最初のユーザー操作で AudioContext resume と MIDIセットアップ */
function enableOnFirstTouch() {
  function once() {
    if (audioContext.state === 'suspended') {
      audioContext.resume().then(() => console.log('AudioContext resumed'));
    }
    setupMIDI();
    document.body.removeEventListener('touchstart', once);
  }
  document.body.addEventListener('touchstart', once, { once: true });
}
// デスクトップだとクリックしてもいい
document.body.addEventListener('click', () => {
  if (audioContext.state === 'suspended') audioContext.resume();
  // 安全のためクリックでもMIDIセット
  setupMIDI();
}, { once: true });

// iOS向け
enableOnFirstTouch();
</script>
</body>
</html>

