<template>
    <section class="az-game">
        <GameDashboard
            :level="level"
            :timeLeft="timeLeft"
            :paused="paused || winFreeze"
        />

        <GameBoard
            :key="boardKey"
            :level="level"
            :paused="paused || winFreeze"
            @win="onBoardWin"
        />

        <GameScreen
            v-if="showOverlay"
            :level="level"
            :timeLeft="timeLeft"
            :levelLost="levelLost"
            :isWin="isWinScreen"
            :buttonText="overlayButtonText"
            @startGame="startGame"
            @nextLevel="startNextLevel"
        />
    </section>
</template>

<script lang="ts" setup>
import { ref, onBeforeUnmount } from 'vue'
import GameBoard from '@/components/GameBoard.vue'
import GameDashboard from '@/components/GameDashboard.vue'
import GameScreen from '@/components/GameScreen.vue'

const levelTime = 30
const winFreezeTime = 1000

const level = ref(1)
const boardKey = ref(0)

const timeLeft = ref(levelTime)

const paused = ref(false)
const winFreeze = ref(false)

const levelLost = ref(false)
const isWinScreen = ref(false)

const showOverlay = ref(true)
const overlayButtonText = ref('Play')

const timerId = ref<ReturnType<typeof setInterval> | null>(null)

const clearTimer = (): void => {
    if (timerId.value) {
        clearInterval(timerId.value)
        timerId.value = null
    }
}

const startTimer = (): void => {
    clearTimer()

    timerId.value = setInterval(() => {
        if (paused.value || winFreeze.value) return

        timeLeft.value--

        if (timeLeft.value <= 0) {
            clearTimer()
            levelLost.value = true
            isWinScreen.value = false
            showOverlay.value = true
            overlayButtonText.value = 'Start Over'
        }
    }, 1000)
}

const onBoardWin = (): void => {
    if (winFreeze.value) return

    winFreeze.value = true
    isWinScreen.value = true
    clearTimer()

    setTimeout(() => {
        showOverlay.value = true
        overlayButtonText.value = 'Play'
    }, winFreezeTime)
}

const startGame = (): void => {
    level.value = 1
    boardKey.value++

    levelLost.value = false
    isWinScreen.value = false

    paused.value = false
    winFreeze.value = false

    timeLeft.value = levelTime
    showOverlay.value = false

    startTimer()
}

const startNextLevel = (): void => {
    level.value++
    boardKey.value++

    levelLost.value = false
    isWinScreen.value = false

    paused.value = false
    winFreeze.value = false

    timeLeft.value = levelTime
    showOverlay.value = false

    startTimer()
}

const handleKeydown = (event: KeyboardEvent): void => {
    if (event.code === 'Space' && !winFreeze.value) {
        paused.value = !paused.value
    }
}

window.addEventListener('keydown', handleKeydown)

onBeforeUnmount(() => {
    clearTimer()
    window.removeEventListener('keydown', handleKeydown)
})
</script>

<style lang="scss" scoped>
.az-game {
    position: relative;
    margin: 32px 0;
}
</style>