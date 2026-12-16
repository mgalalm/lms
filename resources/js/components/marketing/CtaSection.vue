<script setup lang="ts">
/**
 * Closing call-to-action band. Centered content: "Get Started" eyebrow,
 * heading "Ready to bring your tutoring center online?" (with "online"
 * underlined), a supporting paragraph, and a "Get Started" button.
 * Solid primary-colored background, full width.
 */
import { Button } from '@/components/ui/button';
import { Link } from '@inertiajs/vue3';
import { ArrowRight } from 'lucide-vue-next';
</script>

<template>
    <section class="bg-primary py-16 sm:py-20">
        <div class="mx-auto flex max-w-3xl flex-col items-center gap-6 px-6 text-center lg:px-8">
            <span class="inline-flex items-center rounded-full bg-primary-foreground/10 px-4 py-1 text-sm font-semibold text-primary-foreground"
                >Get Started</span
            >
            <h3 class="text-3xl font-bold leading-tight text-primary-foreground sm:text-4xl">
                Ready to bring your tutoring center
                <span class="underline decoration-primary-foreground/40 decoration-4 underline-offset-4">online</span>?
            </h3>
            <p class="text-base font-medium text-primary-foreground/80 sm:text-lg">
                Create an account to schedule sessions, track certification, and manage your teachers and students in one place.
            </p>
            <Button size="lg" variant="secondary" as-child>
                <Link :href="route('register')">
                    Get Started
                    <ArrowRight class="size-4" />
                </Link>
            </Button>
        </div>
    </section>
</template>
