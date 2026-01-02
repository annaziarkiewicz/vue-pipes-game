<template>
    <div
        class="az-pipe"
        :class="{
            'az-pipe--start': isStart,
            'az-pipe--end': isEnd,
            'az-pipe--locked': isLocked
        }"
    >
        <img
            class="az-pipe__image"
            :src="imageSrc"
            :alt="type"
            :style="imageStyle"
            @click="handleClick"
        />
    </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'
import straight from '@/assets/straight.png'
import straightWater from '@/assets/straight-water.png'
import curve from '@/assets/curve.png'
import curveWater from '@/assets/curve-water.png'
import tee from '@/assets/tee.png'
import teeWater from '@/assets/tee-water.png'
import cross from '@/assets/cross.png'
import crossWater from '@/assets/cross-water.png'
import faucet from '@/assets/faucet.png'
import faucetWater from '@/assets/faucet-water.png'
import tap from '@/assets/tap.png'
import tapWater from '@/assets/tap-water.png'

type PipeType = 'straight' | 'curve' | 'tee' | 'cross' | 'start' | 'end'

const props = defineProps<{
    type: PipeType
    water: boolean
    rotation: number
}>()

const emit = defineEmits<{
    (e: 'rotate'): void
}>()

const isStart = computed((): boolean => props.type === 'start')
const isEnd = computed((): boolean => props.type === 'end')

const isLocked = computed(
    (): boolean =>
        props.type === 'start' ||
        props.type === 'end' ||
        props.type === 'cross'
)

const imageMap: Record<string, string> = {
    straight,
    'straight-water': straightWater,
    curve,
    'curve-water': curveWater,
    tee,
    'tee-water': teeWater,
    cross,
    'cross-water': crossWater,
    faucet,
    'faucet-water': faucetWater,
    tap,
    'tap-water': tapWater
}

const imageSrc = computed((): string => {
    if (props.type === 'start') {
        return imageMap[`faucet${props.water ? '-water' : ''}`]
    }

    if (props.type === 'end') {
        return imageMap[`tap${props.water ? '-water' : ''}`]
    }

    return imageMap[`${props.type}${props.water ? '-water' : ''}`]
})

const imageStyle = computed(() => ({
    transform: isLocked.value
        ? 'rotate(0deg)'
        : `rotate(${props.rotation}deg)`
}))

const handleClick = (): void => {
    if (isLocked.value) return
    emit('rotate')
}
</script>

<style lang="scss" scoped>
.az-pipe {
    position: relative;
    width: 96px;
    height: 96px;
    display: flex;
    align-items: center;
    justify-content: center;

    &__image {
        width: 100%;
        height: 100%;
        user-select: none;
        cursor: pointer;
        transition: transform 0.25s ease;
    }

    &--locked {
        .az-pipe__image {
            cursor: default;
        }
    }
}
</style>
