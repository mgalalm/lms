<script setup lang="ts">
/**
 * Marketing page hero. Single centered column (the original had a second
 * column reserved for third-party template imagery that was already
 * removed; there is no remaining content for it, so this is a one-column
 * layout rather than an empty grid half):
 * - Eyebrow label "Education Solution".
 * - H1 "Live Tutoring, Trusted by 1000+ Families".
 * - Supporting paragraph.
 * - Two CTAs: a primary "Get Started" button (links to registration) and a
 *   "Find out more" link (anchors to the #why-us section) with a trailing
 *   arrow icon.
 * Rendered on a rounded, primary-colored panel. Text and controls stay
 * centered at every width; the CTA row wraps on narrow screens.
 */
import { Button } from '@/components/ui/button';
import { Link } from '@inertiajs/vue3';
import { ArrowRight } from 'lucide-vue-next';
</script>

<template>
    <section>
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
            <div class="overflow-hidden rounded-2xl bg-primary px-6 py-16 text-center sm:py-20 lg:py-24">
                <div class="mx-auto flex max-w-2xl flex-col items-center gap-6">
                    <h3 class="text-sm font-semibold tracking-widest text-primary-foreground/70 uppercase">Education Solution</h3>
                    <h1 class="text-3xl font-bold leading-tight text-primary-foreground sm:text-5xl">
                        Live Tutoring, <br class="hidden sm:block" />
                        Trusted by 1000+ Families
                    </h1>
                    <p class="text-base font-medium text-primary-foreground/80 sm:text-lg">
                        Certified teachers, live Zoom sessions, and real progress tracking — everything a modern tutoring center needs, in one
                        place.
                    </p>

                    <div class="flex flex-wrap items-center justify-center gap-4">
                        <Button size="lg" variant="secondary" as-child>
                            <Link :href="route('register')">Get Started</Link>
                        </Button>
                        <a
                            href="#why-us"
                            class="inline-flex items-center gap-1.5 text-sm font-semibold text-primary-foreground hover:text-primary-foreground/80"
                        >
                            Find out more
                            <ArrowRight class="size-4" />
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>
