<script setup lang="ts">
/**
 * "Why Us" section, id="why-us".
 *
 * Content: a two-column row (stacks to one column below `lg`). Left column
 * has the "Why GenAcademy" eyebrow, the heading "Everything a Tutoring
 * Center Needs", a supporting paragraph, and a "Get Started" button. Right
 * column is a 2x2 (1 column below `sm`) grid of feature cards — icon,
 * title, description — for: Live Zoom Sessions, Certified Teachers,
 * Gamified Learning, Progress Insights.
 */
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card';
import { Link } from '@inertiajs/vue3';
import { Award, LineChart, Trophy, Video } from 'lucide-vue-next';

const features = [
    {
        icon: Video,
        title: 'Live Zoom Sessions',
        description: 'Every session runs on Zoom, one click away — no separate app to install for teachers or students.',
    },
    {
        icon: Award,
        title: 'Certified Teachers',
        description: "Teachers pass the same course quiz as students before they're allowed to teach it — a real certification gate.",
    },
    {
        icon: Trophy,
        title: 'Gamified Learning',
        description: 'Points, badges, and leaderboards keep students motivated between sessions.',
    },
    {
        icon: LineChart,
        title: 'Progress Insights',
        description: 'Attendance, performance scores, and flags — a real scorecard for every teacher and student.',
    },
];
</script>

<template>
    <section id="why-us" class="bg-muted/40 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
            <div class="grid grid-cols-1 items-center gap-10 lg:grid-cols-2">
                <div class="flex flex-col items-start gap-5" data-aos="fade-up">
                    <span class="inline-flex items-center rounded-full bg-primary/10 px-4 py-1 text-sm font-semibold text-primary"
                        >Why GenAcademy</span
                    >
                    <h3 class="text-3xl font-bold leading-tight text-foreground md:text-4xl">Everything a Tutoring Center Needs</h3>
                    <p class="text-sm text-muted-foreground md:text-base">
                        From scheduling and Zoom delivery to payroll and HR requests — one platform for teachers, students, and admins.
                    </p>
                    <Button as-child>
                        <Link :href="route('register')">Get Started</Link>
                    </Button>
                </div>

                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                    <Card
                        v-for="feature in features"
                        :key="feature.title"
                        data-aos="fade-up"
                        class="group transition-colors hover:border-primary/50 hover:bg-primary"
                    >
                        <CardHeader>
                            <component :is="feature.icon" class="size-8 text-primary group-hover:text-primary-foreground" />
                            <CardTitle class="text-lg group-hover:text-primary-foreground">{{ feature.title }}</CardTitle>
                        </CardHeader>
                        <CardContent>
                            <CardDescription class="group-hover:text-primary-foreground/80">{{ feature.description }}</CardDescription>
                        </CardContent>
                    </Card>
                </div>
            </div>
        </div>
    </section>
</template>
