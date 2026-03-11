<template>
  <div class="card-grid">
    <div
      v-for="card in cards"
      :key="card.id"
      class="flip-container"
      :class="{ flipped: card.flipped }"
      @click="card.flipped = !card.flipped"
    >
      <div class="flipper">
        <Card class="card-face card-front">
          <template #title>{{ card.title }}</template>
          <template #content>Click to reveal</template>
        </Card>
        <Card class="card-face card-back">
          <template #title>Back</template>
          <template #content>{{ card.description }}</template>
        </Card>
      </div>
    </div>
  </div>
</template>

<script>
import Card from 'primevue/card'

export default {
  components: { Card },
  data() {
    return {
      cards: [
        { id: 1, title: 'Matching Game', description: '4',   flipped: false },
        { id: 2, title: 'Matching Game', description: '1', flipped: false },
        { id: 3, title: 'Matching Game', description: '2',        flipped: false },
        { id: 4, title: 'Matching Game', description: '1',      flipped: false },
        { id: 5, title: 'Matching Game', description: '3',        flipped: false },
        { id: 6, title: 'Matching Game', description: '2',       flipped: false },
        { id: 7, title: 'Matching Game', description: '4',       flipped: false },
        { id: 8, title: 'Matching Game', description: '3',     flipped: false },
      ]
    }
  }
}
</script>

<style scoped>
.card-grid {
  display: grid;
  grid-template-columns: repeat(4, 200px);
  gap: 30px;
  justify-content: center;
  margin-top: 60px;
}

.flip-container {
  perspective: 1000px;
  width: 200px;
  height: 250px;
  cursor: pointer;
}

.flipper {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flip-container.flipped .flipper {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card-front {
  background: #42b883;
  color: white;
}

.card-back {
  background: #35495e;
  color: white;
  transform: rotateY(180deg);
}

.card-front :deep(.p-card-content) {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.65);
}

.card-back :deep(.p-card-content) {
  font-size: 13px;
  color: #42b883;
}
</style>