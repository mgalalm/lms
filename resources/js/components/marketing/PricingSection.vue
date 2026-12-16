<script setup lang="ts">
/**
 * Pricing section, id="pricing".
 *
 * Content: a centered heading block ("Pricing" eyebrow, "Session Packages"
 * heading, supporting paragraph) followed by a responsive grid (1 column
 * below `md`, 2 from `md`, 3 from `lg`) of pricing cards built from the
 * `packages` prop — package name, formatted price, session count, an
 * optional description, and a "Get Started" link.
 */
import { Button } from '@/components/ui/button';
import { Card, CardContent, CardFooter, CardHeader, CardTitle } from '@/components/ui/card';
import type { SessionPackage } from '@/types';
import { Link } from '@inertiajs/vue3';
import { ArrowRight } from 'lucide-vue-next';

defineProps<{
    packages: SessionPackage[];
}>();

function formatPrice(price: number, currency: string): string {
    return price.toLocaleString(undefined, { style: 'currency', currency: currency.toUpperCase(), maximumFractionDigits: 0 });
}
</script>

<template>
    <section id="pricing" class="py-16 sm:py-20">
        <div class="mx-auto flex max-w-7xl flex-col gap-12 px-6 lg:px-8">
            <div class="mx-auto flex max-w-2xl flex-col items-center gap-4 text-center" data-aos="fade-up">
                <span class="inline-flex items-center rounded-full bg-primary/10 px-4 py-1 text-sm font-semibold text-primary">Pricing</span>
                <h3 class="text-3xl font-bold leading-tight text-foreground md:text-4xl">Session Packages</h3>
                <p class="text-sm text-muted-foreground md:text-base">
                    Buy a bundle of live tutoring sessions and use them whenever you're ready to book.
                </p>
            </div>

            <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
                <Card
                    v-for="pkg in packages"
                    :key="pkg.id"
                    data-aos="fade-up"
                    class="group flex flex-col transition-colors hover:border-primary/50 hover:bg-primary hover:text-primary-foreground"
                >
                    <CardHeader>
                        <CardTitle class="text-xl">{{ pkg.name }}</CardTitle>
                        <p class="text-4xl font-bold text-primary group-hover:text-primary-foreground">
                            {{ formatPrice(pkg.price, pkg.currency) }}
                        </p>
                    </CardHeader>
                    <CardContent class="flex-1 space-y-2">
                        <p class="text-sm text-muted-foreground group-hover:text-primary-foreground/80">{{ pkg.session_count }} sessions</p>
                        <p v-if="pkg.description" class="text-sm text-muted-foreground group-hover:text-primary-foreground/80">
                            {{ pkg.description }}
                        </p>
                    </CardContent>
                    <CardFooter>
                        <Button variant="outline" as-child class="w-fit group-hover:border-primary-foreground group-hover:text-primary-foreground">
                            <Link :href="route('register')">
                                Get Started
                                <ArrowRight class="size-4" />
                            </Link>
                        </Button>
                    </CardFooter>
                </Card>
            </div>
        </div>
    </section>
</template>
