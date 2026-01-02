<template>
    <div class="az-board">
        <GameTile
            v-for="(tile, index) in tiles"
            :key="index"
            :type="tile.type"
            :water="tile.hasWater"
            :rotation="tile.rotation"
            @rotate="() => rotateTile(index)"
        />
    </div>
</template>

<script lang="ts" setup>
import { reactive, watch } from 'vue'
import GameTile from '@/components/GameTile.vue'

type PipeType = 'straight' | 'curve' | 'tee' | 'cross' | 'start' | 'end'

interface Tile {
    type: PipeType
    rotation: number
    hasWater: boolean
    locked: boolean
}

interface Connections {
    top: boolean
    right: boolean
    bottom: boolean
    left: boolean
}

const props = defineProps<{
    level: number
    paused: boolean
}>()

const emit = defineEmits<{
    (e: 'win'): void
}>()

const cols = 10
const rows = 6
const maxCrossPipes = 3

const tiles = reactive<Tile[]>([])
const crossPositions: { x: number; y: number }[] = []

const pipeConnections: Record<PipeType, Connections> = {
    straight: { top: false, right: true, bottom: false, left: true },
    curve: { top: true, right: true, bottom: false, left: false },
    tee: { top: true, right: true, bottom: false, left: true },
    cross: { top: true, right: true, bottom: true, left: true },
    start: { top: false, right: true, bottom: false, left: false },
    end: { top: false, right: false, bottom: false, left: true }
}

const rotateConnections = (c: Connections, r: number): Connections => {
    const n = r % 360
    if (n === 90) return { top: c.left, right: c.top, bottom: c.right, left: c.bottom }
    if (n === 180) return { top: c.bottom, right: c.left, bottom: c.top, left: c.right }
    if (n === 270) return { top: c.right, right: c.bottom, bottom: c.left, left: c.top }
    return c
}

const getTileConnections = (tile: Tile): Connections =>
    tile.locked
        ? pipeConnections[tile.type]
        : rotateConnections(pipeConnections[tile.type], tile.rotation)

const randomRotation = (type: PipeType): number => {
    if (type === 'straight') return Math.random() < 0.5 ? 0 : 90
    if (type === 'curve' || type === 'tee') return [0, 90, 180, 270][Math.floor(Math.random() * 4)]
    return 0
}

const isValidCrossPosition = (x: number, y: number, startRow: number): boolean => {
    if (
        x === 0 ||
        y === 0 ||
        x === cols - 1 ||
        y === rows - 1
    ) return false

    if (x === 1 && y === startRow) return false

    for (const c of crossPositions) {
        const dx = Math.abs(c.x - x)
        const dy = Math.abs(c.y - y)
        if (Math.max(dx, dy) <= 1) return false
        if (dx + dy <= 2) return false
    }

    return true
}

const breakStartConnection = (): void => {
    const startIndex = tiles.findIndex(t => t.type === 'start')
    if (startIndex === -1) return

    const rightIndex = startIndex + 1
    const tile = tiles[rightIndex]
    if (!tile || tile.locked) return

    let attempts = 0
    while (getTileConnections(tile).left && attempts < 10) {
        tile.rotation = randomRotation(tile.type)
        attempts++
    }
}

const generateBoard = (): void => {
    tiles.length = 0
    crossPositions.length = 0

    const startRow = Math.floor(Math.random() * rows)
    const endRow = Math.floor(Math.random() * rows)

    for (let y = 0; y < rows; y++) {
        for (let x = 0; x < cols; x++) {
            let type: PipeType
            let locked = false

            if (x === 0 && y === startRow) {
                type = 'start'
                locked = true
            } else if (x === cols - 1 && y === endRow) {
                type = 'end'
                locked = true
            } else {
                let available: PipeType[] = ['straight', 'curve', 'tee', 'cross']

                if (crossPositions.length >= maxCrossPipes) {
                    available = available.filter(p => p !== 'cross')
                }

                if (!isValidCrossPosition(x, y, startRow)) {
                    available = available.filter(p => p !== 'cross')
                }

                type = available[Math.floor(Math.random() * available.length)]

                if (type === 'cross') {
                    crossPositions.push({ x, y })
                    locked = true
                }
            }

            tiles.push({
                type,
                rotation: randomRotation(type),
                hasWater: false,
                locked
            })
        }
    }

    breakStartConnection()
    updateWaterFlow()
}

const updateWaterFlow = (): void => {
    tiles.forEach(t => (t.hasWater = false))

    const startIndex = tiles.findIndex(t => t.type === 'start')
    if (startIndex === -1) return

    const queue: number[] = []
    const startTile = tiles[startIndex]
    const rightIndex = startIndex + 1

    if (
        getTileConnections(startTile).right &&
        getTileConnections(tiles[rightIndex]).left
    ) {
        startTile.hasWater = true
        tiles[rightIndex].hasWater = true
        queue.push(rightIndex)
    }

    while (queue.length) {
        const index = queue.shift() as number
        const tile = tiles[index]
        const connections = getTileConnections(tile)

        const neighbors = [
            { dir: 'top', index: index - cols, opposite: 'bottom' },
            { dir: 'right', index: index + 1, opposite: 'left' },
            { dir: 'bottom', index: index + cols, opposite: 'top' },
            { dir: 'left', index: index - 1, opposite: 'right' }
        ] as const

        for (const n of neighbors) {
            if (n.index < 0 || n.index >= tiles.length) continue
            if (n.dir === 'right' && index % cols === cols - 1) continue
            if (n.dir === 'left' && index % cols === 0) continue

            const neighbor = tiles[n.index]

            if (
                connections[n.dir] &&
                getTileConnections(neighbor)[n.opposite] &&
                !neighbor.hasWater
            ) {
                neighbor.hasWater = true
                queue.push(n.index)
                if (neighbor.type === 'end') emit('win')
            }
        }
    }
}

const rotateTile = (index: number): void => {
    if (props.paused) return
    const tile = tiles[index]
    if (tile.locked) return
    tile.rotation += 90
    updateWaterFlow()
}

watch(
    () => props.level,
    () => generateBoard(),
    { immediate: true }
)
</script>

<style lang="scss" scoped>
.az-board {
    display: grid;
    grid-template-columns: repeat(10, 96px);
    grid-template-rows: repeat(6, 96px);
    background: $color-milk-200;
}
</style>
