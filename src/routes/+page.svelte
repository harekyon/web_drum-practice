<script>
  import { onMount, onDestroy } from "svelte";

  let bpm = 120;
  let isPlaying = false;
  let currentBeat = 1;
  let beatsPerMeasure = 4;
  let intervalId = null;
  let audioContext = null;
  let elapsedTime = 0;
  let timeIntervalId = null;
  let automatorCount = 0;
  let accentBeats = new Set([1]); // デフォルトで1拍目にアクセント

  // オーディオコンテキストの初期化
  onMount(() => {
    if (typeof window !== "undefined") {
      audioContext = new (window.AudioContext || window.webkitAudioContext)();
    }
  });

  onDestroy(() => {
    stop();
    if (audioContext) {
      audioContext.close();
    }
  });

  // メトロノーム音を生成
  function playClick(isAccent = false) {
    if (!audioContext) return;

    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();

    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);

    // アクセント拍は高い音、通常拍は低い音
    oscillator.frequency.setValueAtTime(isAccent ? 1000 : 800, audioContext.currentTime);
    oscillator.type = "sine";

    // 音量設定
    gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);

    oscillator.start(audioContext.currentTime);
    oscillator.stop(audioContext.currentTime + 0.1);
  }

  // メトロノーム開始
  function start() {
    if (isPlaying) return;

    // オーディオコンテキストの再開（ユーザーインタラクション後に必要）
    if (audioContext && audioContext.state === "suspended") {
      audioContext.resume();
    }

    isPlaying = true;
    currentBeat = 1;
    automatorCount = 0;

    // 即座に最初の拍を再生（アクセント設定に従う）
    playClick(accentBeats.has(1));

    const interval = (60 / bpm) * 1000; // BPMからミリ秒間隔を計算

    intervalId = setInterval(() => {
      currentBeat++;
      if (currentBeat > beatsPerMeasure) {
        currentBeat = 1;
        automatorCount++;
      }

      // アクセント拍をチェック
      playClick(accentBeats.has(currentBeat));
    }, interval);

    // タイマー開始
    timeIntervalId = setInterval(() => {
      elapsedTime++;
    }, 1000);
  }

  // メトロノーム停止
  function stop() {
    isPlaying = false;
    currentBeat = 1;
    if (intervalId) {
      clearInterval(intervalId);
      intervalId = null;
    }
    if (timeIntervalId) {
      clearInterval(timeIntervalId);
      timeIntervalId = null;
    }
  }

  // BPM変更時にメトロノームを再起動
  function handleBpmChange() {
    if (isPlaying) {
      stop();
      setTimeout(() => start(), 50);
    }
  }

  // BPM調整ボタン
  function decreaseBpm() {
    if (bpm > 40) {
      bpm -= 1;
      handleBpmChange();
    }
  }

  function increaseBpm() {
    if (bpm < 200) {
      bpm += 1;
      handleBpmChange();
    }
  }

  // タップテンポ機能
  let lastTapTime = 0;
  let tapTimes = [];

  function tapTempo() {
    const now = Date.now();

    if (lastTapTime && now - lastTapTime < 3000) {
      tapTimes.push(now - lastTapTime);

      if (tapTimes.length > 1) {
        // 直近の8回のタップから平均BPMを計算
        const recentTaps = tapTimes.slice(-8);
        const averageInterval = recentTaps.reduce((a, b) => a + b) / recentTaps.length;
        const newBpm = Math.round(60000 / averageInterval);

        if (newBpm >= 40 && newBpm <= 200) {
          bpm = newBpm;
          handleBpmChange();
        }
      }
    } else {
      tapTimes = [];
    }

    lastTapTime = now;
  }

  // テンポの名前を取得
  function getTempoName(bpm) {
    if (bpm < 60) return "Largo";
    if (bpm < 66) return "Larghetto";
    if (bpm < 76) return "Adagio";
    if (bpm < 108) return "Andante";
    if (bpm < 120) return "Moderato";
    if (bpm < 168) return "Allegro";
    if (bpm < 200) return "Presto";
    return "Prestissimo";
  }

  // 経過時間をフォーマット
  function formatTime(seconds) {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins}:${secs.toString().padStart(2, "0")}`;
  }

  // ビートライトクリックでアクセントを切り替え
  function toggleAccent(beatNumber) {
    if (accentBeats.has(beatNumber)) {
      accentBeats.delete(beatNumber);
    } else {
      accentBeats.add(beatNumber);
    }
    // Svelteの反応性のためにSetを再作成
    accentBeats = new Set(accentBeats);
  }

  // 拍子変更時にアクセント設定を調整
  function adjustAccentsForTimeSignature(newBeatsPerMeasure) {
    // 現在の小節数を超えるアクセント拍を削除
    const validAccents = Array.from(accentBeats).filter((beat) => beat <= newBeatsPerMeasure);
    accentBeats = new Set(validAccents);

    // アクセントが全くない場合は1拍目にアクセントを追加
    if (accentBeats.size === 0) {
      accentBeats.add(1);
    }
  }

  // 拍子変更を監視
  $: if (beatsPerMeasure) {
    adjustAccentsForTimeSignature(beatsPerMeasure);
  }

  // 拍数を増やす
  function increaseBeat() {
    if (beatsPerMeasure < 16) {
      beatsPerMeasure += 1;
    }
  }

  // 拍数を減らす
  function decreaseBeat() {
    if (beatsPerMeasure > 2) {
      beatsPerMeasure -= 1;
    }
  }

  // 拍子を切り替え（従来機能も残す）
  function cycleTimeSignature() {
    const signatures = [2, 3, 4, 5, 6, 7, 8];
    const currentIndex = signatures.indexOf(beatsPerMeasure);
    if (currentIndex === -1) {
      // 現在の拍数が定義済みリストにない場合は4拍に戻す
      beatsPerMeasure = 4;
    } else {
      const nextIndex = (currentIndex + 1) % signatures.length;
      beatsPerMeasure = signatures[nextIndex];
    }
  }

  // 人気のリズムパターンを設定
  function setRhythmPattern(pattern) {
    switch (pattern) {
      case "rock": // ロック系 4/4 1,3拍目アクセント
        beatsPerMeasure = 4;
        accentBeats = new Set([1, 3]);
        break;
      case "waltz": // ワルツ 3/4 1拍目のみ
        beatsPerMeasure = 3;
        accentBeats = new Set([1]);
        break;
      case "progressive": // プログレッシブ 7/8
        beatsPerMeasure = 7;
        accentBeats = new Set([1, 4]);
        break;
      case "fusion": // フュージョン 4/4 2,4拍目アクセント
        beatsPerMeasure = 4;
        accentBeats = new Set([2, 4]);
        break;
      case "latin": // ラテン 4/4 1,2.5,4拍目風
        beatsPerMeasure = 4;
        accentBeats = new Set([1, 4]);
        break;
    }
  }
</script>

<div class="metronome-container">
  <h1 class="title">TEMPO</h1>

  <!-- Beat Lights -->
  <div class="beat-lights-container">
    <button class="beat-control-btn" on:click={decreaseBeat} disabled={beatsPerMeasure <= 2} title="拍数を減らす">
      −
    </button>

    <div class="beat-lights">
      {#each Array(beatsPerMeasure) as _, i}
        <div
          class="beat-light"
          class:compact={beatsPerMeasure > 8}
          class:active={isPlaying && currentBeat === i + 1}
          class:accent={accentBeats.has(i + 1)}
          on:click={() => toggleAccent(i + 1)}
          on:keydown={(e) => e.key === "Enter" && toggleAccent(i + 1)}
          role="button"
          tabindex="0"
          title="クリックでアクセント切り替え (拍 {i + 1})"
        ></div>
      {/each}
    </div>

    <button class="beat-control-btn" on:click={increaseBeat} disabled={beatsPerMeasure >= 16} title="拍数を増やす">
      +
    </button>
  </div>

  <!-- Top Controls -->
  <div class="controls-top">
    <div class="control-section">
      <div>AUTOMATOR</div>
      <div class="control-value">+{automatorCount}/{Math.ceil(automatorCount * 1.5)}</div>
    </div>
    <div class="control-section">
      <div>TRACKER</div>
      <div class="control-value">{formatTime(elapsedTime)} ⏱</div>
    </div>
    <button class="tap-tempo" on:click={tapTempo}>TAP</button>
  </div>

  <!-- Rhythm Patterns (Quick Select) -->
  <div class="rhythm-patterns">
    <button class="pattern-btn" on:click={() => setRhythmPattern("rock")} title="ロック: 4/4 (1,3拍アクセント)"
      >🎸</button
    >
    <button class="pattern-btn" on:click={() => setRhythmPattern("waltz")} title="ワルツ: 3/4">💃</button>
    <button class="pattern-btn" on:click={() => setRhythmPattern("progressive")} title="プログレッシブ: 7/8">🎵</button>
    <button class="pattern-btn" on:click={() => setRhythmPattern("fusion")} title="フュージョン: 4/4 (2,4拍アクセント)"
      >🎺</button
    >
    <button class="pattern-btn" on:click={() => setRhythmPattern("latin")} title="ラテン: 4/4">🌶</button>
  </div>

  <!-- BPM Display -->
  <div class="bpm-display">
    ♩ = {bpm}<span class="bpm-unit">BPM</span>
  </div>

  <!-- Tempo Label -->
  <div class="tempo-label">{getTempoName(bpm)}</div>

  <!-- BPM Controls -->
  <div class="bpm-controls">
    <button class="bpm-btn" on:click={decreaseBpm}>−</button>

    <!-- Main Control Button -->
    <div class="main-control">
      <button class="main-button" class:playing={isPlaying} on:click={isPlaying ? stop : start}>
        <div class="icon">
          {#if isPlaying}
            ✱
          {:else}
            ▶
          {/if}
        </div>
      </button>
    </div>

    <button class="bpm-btn" on:click={increaseBpm}>+</button>
  </div>

  <!-- Bottom Controls -->
  <div class="bottom-controls">
    <button class="time-signature" on:click={cycleTimeSignature} title="クリックで拍子変更">
      {beatsPerMeasure}/4
    </button>
    <div style="font-size: 1.5rem;">♩</div>
    <button class="stop-button" on:click={stop} title="停止">
      <div class="stop-icon"></div>
    </button>
  </div>
</div>
