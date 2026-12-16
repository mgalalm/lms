<script setup lang="ts">
/**
 * "About" section plus an animated stats strip.
 *
 * Content, top to bottom:
 * - A two-column row (stacks to one column below `lg`): left is a stat
 *   callout card ("6+ Years Running Tutoring Programs"); right is an "About
 *   Us" eyebrow, the heading "Welcome to the Online Learning Center" (with
 *   an underline accent beneath "Online"), a descriptive paragraph, and a
 *   3-item checklist (Live 1:1 sessions over Zoom / Certified, quiz-verified
 *   teachers / Real progress & attendance tracking).
 * - Below that, a responsive 4-up stat strip (27+ Certified Teachers, 145+
 *   Active Students, 10k Sessions Completed, 214+ Courses Taught) whose
 *   numbers count up from 0 once the strip scrolls into view.
 *
 * The count-up behavior (IntersectionObserver + requestAnimationFrame) is
 * unchanged from the original implementation.
 */
import { Check } from 'lucide-vue-next';
import { onMounted, ref } from 'vue';

const stats = [
    { value: 27, suffix: '+', label: 'Certified Teachers' },
    { value: 145, suffix: '+', label: 'Active Students' },
    { value: 10, suffix: 'k', label: 'Sessions Completed' },
    { value: 214, suffix: '+', label: 'Courses Taught' },
];

const checklist = ['Live 1:1 sessions over Zoom', 'Certified, quiz-verified teachers', 'Real progress & attendance tracking'];

const displayed = ref(stats.map(() => 0));
const counterRoot = ref<HTMLElement | null>(null);

function animateCounters(): void {
    stats.forEach((stat, index) => {
        const duration = 1200;
        const start = performance.now();

        function tick(now: number): void {
            const progress = Math.min((now - start) / duration, 1);
            displayed.value[index] = Math.round(stat.value * progress);

            if (progress < 1) {
                requestAnimationFrame(tick);
            }
        }

        requestAnimationFrame(tick);
    });
}

onMounted(() => {
    if (!counterRoot.value) {
        return;
    }

    const observer = new IntersectionObserver(
        (entries) => {
            if (entries[0].isIntersecting) {
                animateCounters();
                observer.disconnect();
            }
        },
        { threshold: 0.3 },
    );

    observer.observe(counterRoot.value);
});
</script>

<template>
    <section>
        <div class="mx-auto flex max-w-7xl flex-col gap-16 px-6 lg:px-8">
            <div class="grid grid-cols-1 items-center gap-10 lg:grid-cols-2">
                <div data-aos="fade-up">
                    <div class="flex flex-col gap-2 rounded-xl border border-border bg-card p-8 text-center shadow-sm">
                        <p class="text-5xl font-bold text-primary">6+</p>
                        <p class="text-sm font-bold uppercase text-foreground">Years Running Tutoring Programs</p>
                    </div>
                </div>

                <div class="flex flex-col items-start gap-5" data-aos="fade-up">
                    <span class="inline-flex items-center rounded-full bg-primary/10 px-4 py-1 text-sm font-semibold text-primary"
                        >About Us</span
                    >
                    <h3 class="text-3xl font-bold leading-tight text-foreground md:text-4xl">
                        Welcome to the
                        <span class="relative">
                            <span class="absolute inset-x-0 bottom-1 h-2 bg-primary/30"></span>
                            <span class="relative">Online</span>
                        </span>
                        Learning Center
                    </h3>
                    <p class="border-l-2 border-primary pl-4 text-sm leading-relaxed text-muted-foreground md:text-base">
                        Every teacher on GenAcademy completes and passes the same certification quiz as students before they're allowed to teach a
                        course — so you always know who's on the other side of the camera.
                    </p>
                    <ul class="space-y-4">
                        <li v-for="point in checklist" :key="point" class="flex items-center gap-3">
                            <span class="flex size-7 shrink-0 items-center justify-center rounded-full bg-primary/10 text-primary">
                                <Check class="size-4" />
                            </span>
                            <p class="text-sm font-medium text-foreground md:text-base">{{ point }}</p>
                        </li>
                    </ul>
                </div>
            </div>

            <div ref="counterRoot" class="grid grid-cols-2 gap-8 border-t border-border pt-10 sm:grid-cols-4">
                <div v-for="(stat, index) in stats" :key="stat.label" class="flex flex-col gap-2" data-aos="fade-up">
                    <p class="text-3xl font-bold leading-none text-foreground sm:text-4xl">{{ displayed[index] }}{{ stat.suffix }}</p>
                    <p class="text-xs font-medium uppercase tracking-wide text-muted-foreground">{{ stat.label }}</p>
                </div>
            </div>
        </div>
    </section>
</template>
