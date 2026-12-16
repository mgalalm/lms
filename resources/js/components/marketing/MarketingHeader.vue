<script setup lang="ts">
/**
 * Marketing site header.
 *
 * Content, top to bottom:
 * - A slim contact bar — support email, a location line, and social links —
 *   shown only from `lg` upward.
 * - A sticky nav bar: the GenAcademy wordmark (light/dark variant) on the
 *   left; centered nav links (Home, Why Us, Pricing when `showPricing` is
 *   true, Testimonials) visible from `lg` upward; and on the right a
 *   light/dark theme toggle plus either a "Dashboard" link (signed in) or
 *   "Login" + "Get Started" links (signed out).
 * - Below `lg`, the nav links and auth links move into a slide-out sheet
 *   opened from a hamburger button, with the same theme toggle repeated
 *   at the bottom of the sheet.
 */
import wordmark from '@/assets/branding/gen-academy-primary.svg';
import wordmarkDark from '@/assets/branding/gen-academy-primary-dark.svg';
import { Button } from '@/components/ui/button';
import { Sheet, SheetContent, SheetHeader, SheetTitle, SheetTrigger } from '@/components/ui/sheet';
import { useAppearance } from '@/composables/useAppearance';
import type { SharedData } from '@/types';
import { Link, usePage } from '@inertiajs/vue3';
import { Facebook, Instagram, Mail, MapPin, Menu, Moon, Sun, Twitter, Youtube } from 'lucide-vue-next';
import { computed, ref } from 'vue';

const props = withDefaults(defineProps<{ showPricing?: boolean }>(), { showPricing: false });

const page = usePage<SharedData>();
const { appearance, updateAppearance } = useAppearance();

const mobileMenuOpen = ref(false);

function toggleTheme(): void {
    updateAppearance(appearance.value === 'dark' ? 'light' : 'dark');
}

const navLinks = computed(() => {
    const links = [
        { label: 'Home', href: '/' },
        { label: 'Why Us', href: '#why-us' },
    ];

    if (props.showPricing) {
        links.push({ label: 'Pricing', href: '#pricing' });
    }

    links.push({ label: 'Testimonials', href: '#testimonials' });

    return links;
});

const socialLinks = [
    { icon: Facebook, label: 'Facebook', href: 'https://www.facebook.com/GenAcademyEU' },
    { icon: Twitter, label: 'Twitter', href: '#' },
    { icon: Instagram, label: 'Instagram', href: '#' },
    { icon: Youtube, label: 'YouTube', href: '#' },
];
</script>

<template>
    <header>
        <div class="hidden bg-neutral-950 text-neutral-300 lg:block">
            <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-2 text-xs lg:px-8">
                <p class="flex items-center gap-1.5">
                    <Mail class="size-3.5" />
                    support@genacademy.eu
                </p>
                <div class="flex items-center gap-6">
                    <p class="flex items-center gap-1.5">
                        <MapPin class="size-3.5" />
                        GenAcademy, Online Tutoring
                    </p>
                    <ul class="flex items-center gap-3">
                        <li v-for="social in socialLinks" :key="social.label">
                            <a :href="social.href" target="_blank" rel="noopener noreferrer" class="hover:text-primary">
                                <span class="sr-only">{{ social.label }}</span>
                                <component :is="social.icon" class="size-3.5" />
                            </a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>

        <div class="sticky top-0 z-50 border-b border-border bg-background/95 backdrop-blur">
            <nav class="mx-auto flex max-w-7xl items-center justify-between gap-4 px-6 py-3 lg:px-8">
                <Link href="/" class="shrink-0">
                    <img :src="wordmark" alt="Gen Academy" class="h-10 w-auto max-w-none dark:hidden" />
                    <img :src="wordmarkDark" alt="Gen Academy" class="hidden h-10 w-auto max-w-none dark:block" />
                </Link>

                <ul class="hidden items-center gap-8 lg:flex">
                    <li v-for="link in navLinks" :key="link.label">
                        <a :href="link.href" class="text-sm font-semibold text-foreground hover:text-primary">
                            {{ link.label }}
                        </a>
                    </li>
                </ul>

                <div class="hidden items-center gap-3 lg:flex">
                    <Button variant="ghost" size="icon" :aria-label="appearance === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'" @click="toggleTheme">
                        <Sun v-if="appearance === 'dark'" class="size-4" />
                        <Moon v-else class="size-4" />
                    </Button>

                    <Button v-if="page.props.auth.user" as-child>
                        <Link :href="route('dashboard')">Dashboard</Link>
                    </Button>
                    <template v-else>
                        <Button variant="ghost" as-child>
                            <Link :href="route('login')">Login</Link>
                        </Button>
                        <Button as-child>
                            <Link :href="route('register')">Get Started</Link>
                        </Button>
                    </template>
                </div>

                <Sheet v-model:open="mobileMenuOpen">
                    <SheetTrigger as-child class="lg:hidden">
                        <Button variant="ghost" size="icon" aria-label="Toggle menu">
                            <Menu class="size-5" />
                        </Button>
                    </SheetTrigger>
                    <SheetContent side="right" class="flex w-[280px] flex-col gap-6">
                        <SheetHeader class="text-left">
                            <SheetTitle>
                                <img :src="wordmark" alt="Gen Academy" class="h-8 w-auto max-w-none dark:hidden" />
                                <img :src="wordmarkDark" alt="Gen Academy" class="hidden h-8 w-auto max-w-none dark:block" />
                            </SheetTitle>
                        </SheetHeader>

                        <ul class="flex flex-col gap-4">
                            <li v-for="link in navLinks" :key="link.label">
                                <a :href="link.href" class="block text-sm font-semibold text-foreground" @click="mobileMenuOpen = false">
                                    {{ link.label }}
                                </a>
                            </li>
                        </ul>

                        <div class="flex flex-col gap-3">
                            <Button v-if="page.props.auth.user" as-child>
                                <Link :href="route('dashboard')">Dashboard</Link>
                            </Button>
                            <template v-else>
                                <Button variant="outline" as-child>
                                    <Link :href="route('login')">Login</Link>
                                </Button>
                                <Button as-child>
                                    <Link :href="route('register')">Get Started</Link>
                                </Button>
                            </template>

                            <Button variant="ghost" class="justify-start" @click="toggleTheme">
                                <Sun v-if="appearance === 'dark'" class="size-4" />
                                <Moon v-else class="size-4" />
                                {{ appearance === 'dark' ? 'Light mode' : 'Dark mode' }}
                            </Button>
                        </div>
                    </SheetContent>
                </Sheet>
            </nav>
        </div>
    </header>
</template>
