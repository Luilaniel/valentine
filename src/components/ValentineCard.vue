<template>
  <div class="valentine-card">
    <div class="heart-grid">
      <div v-for="(row, rIdx) in heartMatrix" :key="'row-'+rIdx" class="row">
        <div
            v-for="(cell, cIdx) in row"
            :key="'cell-'+cIdx"
            :class="['pixel', { 'filled': cell === 1 }]"
            :style="{
              backgroundColor: cell === 1 ? `hsl(${330 + rIdx * 5}, 100%, 70%)` : 'transparent',
              animationDelay: (rIdx * 0.1) + 's'
            }"
        ></div>
      </div>
    </div>

    <div class="text-container">
      <h1 :key="questionText" class="question">{{ questionText }}</h1>
    </div>

    <div class="buttons" v-if="!isAccepted">
      <button @click="sayYes" class="btn yes">Yes!</button>
      <button
          @mouseover="moveButton"
          :style="noButtonStyle"
          class="btn no"
      >
        No
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import confetti from 'https://cdn.skypack.dev/canvas-confetti';

const heartMatrix = [
  [0, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0],
  [0, 1, 1, 1, 1, 0, 1, 1, 1, 1, 0],
  [1, 1, 0, 0, 1, 1, 1, 0, 0, 1, 1],
  [1, 1, 0, 0, 0, 1, 0, 0, 0, 1, 1],
  [1, 1, 0, 0, 0, 0, 0, 0, 0, 1, 1],
  [0, 1, 1, 0, 0, 0, 0, 0, 1, 1, 0],
  [0, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0],
  [0, 0, 0, 1, 1, 0, 1, 1, 0, 0, 0],
  [0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0],
  [0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0],
];

const questionText = ref("Will you be my Valentine?");
const isAccepted = ref(false);
const isMoved = ref(false);
const btnX = ref(0);
const btnY = ref(0);

const noButtonStyle = computed(() => {
  if (!isMoved.value) return {};
  return {
    position: 'fixed',
    left: `${btnX.value}px`,
    top: `${btnY.value}px`,
    zIndex: 1000
  };
});

const sayYes = () => {
  isAccepted.value = true;
  questionText.value = "I love you! ❤";

  const heartShape = confetti.shapeFromPath({
    path: 'M167 430c-75 0-107-77-107-119 0-111 111-151 188-243 77 92 188 132 188 243 0 42-32 119-107 119-38 0-63-18-81-39-18 21-43 39-81 39z'
  });

  const duration = 3 * 1000;
  const end = Date.now() + duration;

  (function frame() {
    confetti({
      particleCount: 3,
      angle: 60,
      spread: 55,
      origin: { x: 0, y: 0.8 },
      colors: ['#ff69b4', '#ffffff'],
      shapes: [heartShape]
    });
    confetti({
      particleCount: 3,
      angle: 120,
      spread: 55,
      origin: { x: 1, y: 0.8 },
      colors: ['#ff1493', '#ffffff'],
      shapes: [heartShape]
    });

    if (Date.now() < end) {
      requestAnimationFrame(frame);
    }
  }());
};

const moveButton = () => {
  isMoved.value = true;
  btnX.value = Math.random() * (window.innerWidth - 100);
  btnY.value = Math.random() * (window.innerHeight - 50);
};
</script>

<style scoped>
:global(body), :global(html) {
  margin: 0;
  padding: 0;
  width: 100vw;
  height: 100%;
  overflow: hidden;
  background-color: black;
}

.valentine-card {
  background-color: #000;
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin: 0;
  overflow: hidden;
  color: #fff;
  font-family: 'Courier New', Courier, monospace;
}

.heart-grid {
  display: flex;
  flex-direction: column;
  gap: 4px;
  animation: heartbeat 1.5s infinite ease-in-out;
  margin-bottom: 20px;
}

.row {
  display: flex;
  gap: 4px;
}

.pixel {
  width: 15px;
  height: 15px;
  background-color: transparent;
}

.pixel.filled {
  background-color: #ff69b4;
  box-shadow: 0 0 10px #ff69b4;
  border-radius: 2px;
  opacity: 0;
  animation: fadeIn 0.5s forwards;
}

.text-container {
  min-height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.question {
  font-size: 2rem;
  color: #ff69b4;
  text-shadow: 0 0 10px #ff69b4;
  white-space: nowrap;
  overflow: hidden;
  border-right: 3px solid #ff69b4;
  margin: 0;
  animation:
      typing 2s steps(25, end),
      blink 0.5s step-end infinite;
}

.buttons {
  margin-top: 40px;
  display: flex;
  gap: 30px;
  height: 50px;
  align-items: center;
}

.btn {
  padding: 12px 30px;
  font-size: 1.2rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-family: inherit;
  font-weight: bold;
  transition: transform 0.2s, background-color 0.3s;
}

.yes {
  background-color: #ff69b4;
  color: white;
  box-shadow: 0 0 15px #ff69b4;
}

.yes:hover {
  transform: scale(1.1);
  background-color: #ff1493;
}

.no {
  background-color: #333;
  color: #999;
}

@keyframes typing {
  from { width: 0 }
  to { width: 100% }
}

@keyframes blink {
  from, to { border-color: transparent }
  50% { border-color: #ff69b4 }
}

@keyframes fadeIn {
  to { opacity: 1; }
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

@media (max-width: 600px) {
  .pixel { width: 10px; height: 10px; }
  .question { font-size: 1.2rem; }
}
</style>