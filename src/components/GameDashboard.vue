<template>
    <div class="az-dashboard">
        <div class="az-dashboard__level">
            Level: {{ level }}
        </div>

        <div
            v-if="paused"
            class="az-dashboard__paused"
        >
            Paused
        </div>

        <div
            v-else
            class="az-dashboard__time"
        >
            Time left: {{ timeLeft }}s
        </div>
    </div>
</template>

<script lang="ts" setup>
const props = defineProps<{
    level: number
    timeLeft: number
    paused: boolean
}>()
</script>

<style lang="scss" scoped>
.az-dashboard {
    width: 100%;
    height: 24px;
    padding: 0 8px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: $color-grey-200;
    font-size: 13px;
    font-weight: 400;
    color: $color-grey-400;

    &__level {
        width: 120px;
        text-align: left;
    }

    &__paused {
        font-weight: 700;
        text-align: center;
        text-transform: uppercase;
    }

    &__time {
        width: 120px;
        text-align: right;
    }
}
</style>