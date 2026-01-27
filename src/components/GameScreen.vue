<template>
    <div class="az-game-screen">
        <div
            class="az-game-screen__box"
            :class="{
                'az-game-screen__box--dead': levelLost,
                'az-game-screen__box--next': isWin
            }"
        >
            <template v-if="!isWin && !levelLost">
                <div class="az-game-screen__heading">
                    Vue.js Pipes game
                </div>

                <div class="az-game-screen__subtitle">
                    This is a classic pipe puzzle game where you connect pipes to water the plants.
                    Rotate the pieces, create a continuous flow, and solve each level before time runs out.
                </div>
            </template>

            <template v-else-if="isWin">
                <div class="az-game-screen__heading">
                    Level {{ level + 1 }}
                </div>

                <div class="az-game-screen__subtitle">
                    Ready for the next challenge?
                </div>
            </template>

            <template v-else>
                <div class="az-game-screen__heading">
                    Time's up!
                </div>

                <div class="az-game-screen__subtitle">
                    Plants are dead!
                </div>
            </template>

            <div class="az-game-screen__action">
                <button
                    :class="buttonClass"
                    @click="handleClick"
                >
                    {{ buttonText }}
                </button>
            </div>
        </div>
    </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'

const props = defineProps<{
    level: number
    timeLeft: number
    levelLost: boolean
    isWin: boolean
    buttonText: string
}>()

const emit = defineEmits<{
    (e: 'startGame'): void
    (e: 'nextLevel'): void
}>()

const buttonClass = computed(
    (): string =>
        props.levelLost
            ? 'az-game-screen__button az-game-screen__button--rose'
            : 'az-game-screen__button az-game-screen__button--mint'
)

const handleClick = (): void => {
    if (props.levelLost) {
        emit('startGame')
        return
    }

    if (props.isWin) {
        emit('nextLevel')
        return
    }

    emit('startGame')
}
</script>

<style lang="scss" scoped>
.az-game-screen {
    position: absolute;
    top: 0;
    left: 0;
    z-index: 1;
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    background: rgba(175, 175, 168, 0.5);

    &__box {
        position: relative;
        width: 480px;
        height: 320px;
        padding: 0 84px;
        margin-top: 24px;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        gap: 12px;
        background: $color-milk-200;
        box-shadow: 0 0 24px $color-grey-400;
        border-radius: 24px;

        &:before,
        &:after {
            content: '';
            position: absolute;
            pointer-events: none;
            background-repeat: no-repeat;
            background-size: contain;
        }

        &:before {
            bottom: 0;
            left: -111px;
            width: 215px;
            height: 311px;
            background-image: url('@/assets/calathea-before.png');
        }

        &:after {
            bottom: 0;
            right: -100px;
            width: 208px;
            height: 312px;
            background-image: url('@/assets/calathea-after.png');
        }

        &--dead {
            &:before {
                background-image: url('@/assets/calathea-thirsty-before.png');
            }

            &:after {
                background-image: url('@/assets/calathea-thirsty-after.png');
            }
        }

        &--dead,
        &--next {
            .az-game-screen__heading {
                text-transform: uppercase;
            }
        }
    }

    &__heading {
        font-size: 32px;
        font-weight: 700;
        line-height: 1;
        color: $color-milk-500;
        text-align: center;
    }

    &__subtitle {
        padding: 0 12px;
        font-size: 13px;
        font-weight: 200;
        line-height: 1.25rem;
        color: $color-grey-400;
        text-align: center;
    }

    &__action {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 12px;
    }

    &__button {
        width: 100%;
        padding: 16px;
        border-radius: 12px;
        font-size: 18px;
        font-weight: 500;
        text-transform: uppercase;
        transition: 0.5s;

        &--rose {
            background: $color-rose-200;

            &:hover {
                background: $color-rose-300;
            }
        }

        &--mint {
            background: $color-mint-300;

            &:hover {
                background: $color-mint-400;
            }
        }
    }
}
</style>