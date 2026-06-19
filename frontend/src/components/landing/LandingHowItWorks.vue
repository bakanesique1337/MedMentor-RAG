<script setup lang="ts">
const COPY = {
    eyebrow: 'Процесс',
    titleLead: 'Четыре шага',
    titleAccent: 'от жалобы до диагноза',
    subtitle: 'Полный клинический цикл в одной сессии.',
} as const

interface Step {
    n: string
    title: string
    description: string
}

const STEPS: readonly Step[] = [
    {n: '01', title: 'Выбор задачи', description: 'Выберите задачу по специальности и уровню сложности.'},
    {n: '02', title: 'Диалог', description: 'Задавайте вопросы пациенту, собирайте анамнез.'},
    {n: '03', title: 'Диагноз', description: 'Сформулируйте диагноз с обоснованием.'},
    {n: '04', title: 'Разбор', description: 'Получите детальный ревью хода и оценку.'},
] as const
</script>

<template>
    <section
        id="how"
        class="relative overflow-hidden bg-(--color-ink) py-48 text-dark-ink"
    >
        <div
            class="pointer-events-none absolute -right-48 -top-48 h-160 w-160 rounded-full"
            style="background: radial-gradient(circle, rgb(13 115 119 / 25%), transparent 70%);"
            aria-hidden="true"
        />
        <div class="relative mx-auto w-full max-w-496 px-[3.2rem]">
            <div class="mb-[4.8rem]">
                <p class="mb-8 text-eyebrow text-(--color-mint)">{{ COPY.eyebrow }}</p>
                <h2 class="font-serif text-[5.6rem] font-medium leading-[1.03] tracking-[-0.03em] text-white">
                    {{ COPY.titleLead }}
                    <em class="italic text-(--color-mint)">{{ COPY.titleAccent }}</em>
                </h2>
                <p class="mt-[1.8rem] max-w-208 text-[1.65rem] leading-[1.55] text-[rgb(234_244_243/0.65)]">
                    {{ COPY.subtitle }}
                </p>
            </div>

            <div class="relative mt-[4.8rem] grid gap-[3.2rem] md:grid-cols-2 lg:grid-cols-4">
                <div
                    class="pointer-events-none absolute hidden h-[0.1rem] bg-[rgb(159_198_194/0.25)] lg:block"
                    style="top: 3rem; right: calc((100% - 9.6rem) / 8); left: calc((100% - 9.6rem) / 8);"
                    aria-hidden="true"
                />
                <div
                    v-for="step in STEPS"
                    :key="step.n"
                    class="relative flex flex-col items-center pt-28 text-center"
                >
                    <div
                        class="absolute left-1/2 top-[1.6rem] flex size-[2.8rem] -translate-x-1/2 items-center justify-center rounded-full border-[0.15rem] border-(--color-mint) bg-(--color-ink) font-mono text-[1rem] font-semibold tracking-[0.04em] text-(--color-mint)"
                    >
                        {{ step.n }}
                    </div>
                    <h4 class="mb-4 font-serif text-[2.4rem] font-medium leading-[1.15] tracking-[-0.02em] text-white">
                        {{ step.title }}
                    </h4>
                    <p class="text-[1.4rem] leading-[1.55] text-[rgb(234_244_243/0.65)]">
                        {{ step.description }}
                    </p>
                </div>
            </div>
        </div>
    </section>
</template>
