<script setup lang="ts">
const COPY = {
    sectionEyebrow: 'Возможности',
    sectionTitleLead: 'Тренажёр, приближенный',
    sectionTitleAccent: 'к клинике',
    chatStep: '01 / 03',
    chatTitle: 'Живой диалог с пациентом',
    chatDescription: 'Собирайте анамнез как в реальной клинике. Модель симулирует речь, эмоции и реакцию на ваши вопросы — от уклончивых ответов тревожного больного до ясной картины острого состояния.',
    ragStep: '02 / 03',
    ragTitle: 'RAG по клиническим гайдлайнам',
    ragDescription: 'Каждый ход модели подкреплён цитатами из актуальных российских рекомендаций: Минздрав РФ, РКО, РОАСЛ.',
    reviewStep: '03 / 03',
    reviewTitle: 'Разбор диагностики после кейса',
    reviewDescription: 'Модель сравнивает ваш диагноз с эталоном и раскладывает итоговую оценку по критериям: полнота анамнеза, логика рассуждения, коммуникация, точность формулировки.',
    reviewPanelLabel: 'Разбор вашей диагностики',
    reviewScoreValue: '83',
    reviewScoreOutOf: '/ 100',
    reviewYourAnswerLabel: 'Ваш ответ',
    reviewReferenceLabel: 'Эталон',
    reviewDiagnosis: 'ОКС без подъёма ST',
    reviewQuote: '«Уверенная диагностическая логика. Зона роста — стратификация риска по шкале GRACE.»',
} as const

interface ChatMessage {
    who: 'student' | 'patient'
    text: string
}

const CHAT_MESSAGES: readonly ChatMessage[] = [
    {who: 'student', text: 'Опишите характер боли.'},
    {who: 'patient', text: 'Сжимающая, будто обруч. В груди по центру.'},
    {who: 'student', text: 'Куда отдаёт?'},
    {who: 'patient', text: 'В левую руку и челюсть. Уже третий час…'},
] as const

interface RagCite {
    source: string
    section: string
    highlight: string
}

const RAG_CITES: readonly RagCite[] = [
    {
        source: 'Клинические рекомендации Минздрава РФ',
        section: 'ОКС без подъёма ST · 2023',
        highlight: 'ЭКГ в 12 отведениях в\u00A0течение 10\u00A0минут от первого медконтакта',
    },
    {
        source: 'РКО · Российское кардиологическое общество',
        section: 'Ведение ОКС · раздел 6.3',
        highlight: 'Высокочувствительный тропонин I как маркер некроза',
    },
    {
        source: 'Приказ Минздрава РФ',
        section: '№ 203н · критерии качества',
        highlight: 'Стратификация риска по GRACE в\u00A0первые часы',
    },
] as const

interface Criterion {
    key: string
    value: number
}

const CRITERIA: readonly Criterion[] = [
    {key: 'Сбор анамнеза', value: 85},
    {key: 'Логика рассуждения', value: 80},
    {key: 'Коммуникация', value: 76},
    {key: 'Точность диагноза', value: 90},
] as const
</script>

<template>
    <section
        id="features"
        class="bg-surface-base py-48"
    >
        <div class="mx-auto w-full max-w-496 px-[3.2rem]">
            <div class="mb-[4.8rem]">
                <p class="mb-8 text-eyebrow text-brand">{{ COPY.sectionEyebrow }}</p>
                <h2 class="font-serif text-[5.6rem] font-medium leading-[1.03] tracking-[-0.03em] text-text-primary">
                    {{ COPY.sectionTitleLead }}
                    <em class="italic text-brand">{{ COPY.sectionTitleAccent }}</em>
                </h2>
            </div>

            <div class="flex flex-col gap-[2.4rem]">
                <!-- 01 Chat -->
                <article
                    class="grid gap-[4.8rem] rounded-[2rem] border border-(--color-line) bg-white p-16 lg:grid-cols-[minmax(0,1fr)_minmax(0,1.2fr)]"
                >
                    <div>
                        <div class="mb-[1.4rem] text-eyebrow text-brand">{{ COPY.chatStep }}</div>
                        <h3 class="mb-[1.6rem] font-serif text-[4rem] font-medium leading-[1.08] tracking-[-0.025em] text-text-primary">
                            {{ COPY.chatTitle }}
                        </h3>
                        <p class="max-w-3xl text-[1.55rem] leading-[1.6] text-text-secondary">
                            {{ COPY.chatDescription }}
                        </p>
                    </div>
                    <div
                        class="flex flex-col gap-4 rounded-lg border border-[rgb(13_115_119/0.15)] bg-(--color-cream-warm) p-8"
                    >
                        <div
                            v-for="(m, i) in CHAT_MESSAGES"
                            :key="i"
                            class="flex"
                            :class="m.who === 'student' ? 'justify-end' : 'justify-start'"
                        >
                            <div
                                class="max-w-[78%] px-[1.4rem] py-4 text-[1.35rem] leading-[1.45]"
                                :class="m.who === 'student'
                                    ? 'rounded-[1.4rem_1.4rem_0.2rem_1.4rem] bg-(--color-ink) text-dark-ink'
                                    : 'rounded-[1.4rem_1.4rem_1.4rem_0.2rem] border border-(--color-line) bg-white text-text-primary'"
                            >
                                {{ m.text }}
                            </div>
                        </div>
                    </div>
                </article>

                <!-- 02 RAG -->
                <article
                    class="grid gap-[4.8rem] rounded-[2rem] border border-(--color-line) bg-white p-16 lg:grid-cols-[minmax(0,1.2fr)_minmax(0,1fr)]"
                >
                    <div class="flex flex-col gap-4 lg:order-2">
                        <div
                            v-for="(c, i) in RAG_CITES"
                            :key="i"
                            class="flex items-center gap-[1.4rem] rounded-[1rem] border border-(--color-line) border-l-[0.3rem] border-l-brand bg-white px-[1.8rem] py-[1.6rem]"
                        >
                            <div class="min-w-0 flex-1">
                                <div class="mb-[0.6rem] text-eyebrow-sm text-brand">
                                    {{ c.source }}
                                </div>
                                <div class="mb-[0.4rem] text-[1.3rem] font-medium leading-[1.4] text-text-primary">
                                    <span v-html="c.highlight"/>
                                </div>
                                <div class="text-[1.15rem] text-text-tertiary">
                                    {{ c.section }}
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:order-1">
                        <div class="mb-[1.4rem] text-eyebrow text-brand">{{ COPY.ragStep }}</div>
                        <h3 class="mb-[1.6rem] font-serif text-[4rem] font-medium leading-[1.08] tracking-[-0.025em] text-text-primary">
                            {{ COPY.ragTitle }}
                        </h3>
                        <p class="max-w-3xl text-[1.55rem] leading-[1.6] text-text-secondary">
                            {{ COPY.ragDescription }}
                        </p>
                    </div>
                </article>

                <!-- 03 Review -->
                <article
                    class="grid gap-[4.8rem] rounded-[2rem] border border-(--color-line) bg-white p-16 lg:grid-cols-[minmax(0,1fr)_minmax(0,1.2fr)]"
                >
                    <div>
                        <div class="mb-[1.4rem] text-eyebrow text-brand">{{ COPY.reviewStep }}</div>
                        <h3 class="mb-[1.6rem] font-serif text-[4rem] font-medium leading-[1.08] tracking-[-0.025em] text-text-primary">
                            {{ COPY.reviewTitle }}
                        </h3>
                        <p class="max-w-3xl text-[1.55rem] leading-[1.6] text-text-secondary">
                            {{ COPY.reviewDescription }}
                        </p>
                    </div>
                    <div class="rounded-lg border border-(--color-line) bg-white p-[1.8rem]">
                        <div class="flex items-center justify-between border-b border-(--color-line) pb-[1.4rem]">
                            <p class="text-eyebrow text-text-tertiary">{{ COPY.reviewPanelLabel }}</p>
                            <div class="flex items-baseline gap-[0.3rem]">
                                <span class="font-serif text-[3rem] font-medium leading-none text-brand">{{
                                    COPY.reviewScoreValue
                                }}</span>
                                <span class="text-[1.1rem] text-text-tertiary">{{ COPY.reviewScoreOutOf }}</span>
                            </div>
                        </div>

                        <div class="my-[1.4rem] grid grid-cols-2 gap-[0.8rem]">
                            <div class="rounded-[0.8rem] border border-(--color-line) bg-surface-base px-[1.2rem] py-4">
                                <p class="mb-2 text-eyebrow-sm text-text-tertiary">{{ COPY.reviewYourAnswerLabel }}</p>
                                <p class="text-[1.2rem] font-medium leading-[1.35] text-text-primary">
                                    {{ COPY.reviewDiagnosis }}
                                </p>
                            </div>
                            <div
                                class="rounded-[0.8rem] border border-[rgb(13_115_119/0.2)] bg-brand-faint px-[1.2rem] py-4"
                            >
                                <p class="mb-2 text-eyebrow-sm text-brand">{{ COPY.reviewReferenceLabel }}</p>
                                <p class="text-[1.2rem] font-medium leading-[1.35] text-text-primary">
                                    {{ COPY.reviewDiagnosis }}
                                </p>
                            </div>
                        </div>

                        <div class="flex flex-col gap-[0.8rem]">
                            <div
                                v-for="c in CRITERIA"
                                :key="c.key"
                                class="grid grid-cols-[1fr_7rem_4rem] items-center gap-4"
                            >
                                <div class="text-[1.25rem] font-medium text-text-primary">
                                    {{ c.key }}
                                </div>
                                <div class="h-[0.4rem] overflow-hidden rounded-[0.2rem] bg-[rgb(10_31_31/0.06)]">
                                    <div
                                        class="h-full"
                                        :class="c.value >= 85 ? 'bg-brand' : c.value >= 75 ? 'bg-brand' : 'bg-(--color-amber)'"
                                        :style="{ width: `${c.value}%` }"
                                    />
                                </div>
                                <div class="text-right font-mono text-[1.15rem] text-text-secondary">
                                    {{ c.value }}
                                </div>
                            </div>
                        </div>

                        <div
                            class="mt-[1.4rem] rounded-[0.8rem] border border-[rgb(13_115_119/0.2)] px-[1.2rem] py-4"
                            style="background: linear-gradient(135deg, #e8f2f1 0%, #d5e9e8 100%);"
                        >
                            <p class="font-serif text-[1.25rem] italic leading-[1.45] text-text-primary">
                                {{ COPY.reviewQuote }}
                            </p>
                        </div>
                    </div>
                </article>
            </div>
        </div>
    </section>
</template>
