<script setup lang="ts">
/**
 * Marketing site footer. Always rendered in a fixed dark palette,
 * independent of the light/dark theme toggle (matching the original
 * design intent of an always-dark footer band).
 *
 * Content, top to bottom:
 * - A three-column row (stacks to one column below `md`): brand column
 *   (dark wordmark + one-line description), "Quick Links" column (Why Us,
 *   Testimonials anchors), "Account" column (Login, Get Started links).
 * - A bottom bar: small wordmark, a copyright line with the current year,
 *   and a row of circular social icon links.
 */
import wordmarkDark from '@/assets/branding/gen-academy-primary-dark.svg';
import { Link } from '@inertiajs/vue3';
import { Facebook, Instagram, Linkedin, Twitter } from 'lucide-vue-next';

const socialLinks = [
    { icon: Facebook, label: 'Facebook', href: 'https://www.facebook.com/GenAcademyEU' },
    { icon: Twitter, label: 'Twitter', href: '#' },
    { icon: Linkedin, label: 'LinkedIn', href: '#' },
    { icon: Instagram, label: 'Instagram', href: '#' },
];

const quickLinks = [
    { label: 'Why Us', href: '#why-us' },
    { label: 'Testimonials', href: '#testimonials' },
];
</script>

<template>
    <footer class="bg-neutral-950 text-neutral-400">
        <div class="mx-auto flex max-w-7xl flex-col gap-12 px-6 py-16 lg:px-8">
            <div class="grid grid-cols-1 gap-10 md:grid-cols-12">
                <div class="flex flex-col gap-4 md:col-span-5">
                    <img :src="wordmarkDark" alt="Gen Academy" class="h-8 w-auto max-w-none" />
                    <p class="text-sm leading-relaxed">
                        A live-tutoring platform for teachers, students, and admins — Zoom sessions, certification, payroll, and HR requests in one
                        place.
                    </p>
                </div>

                <div class="flex flex-col gap-4 md:col-span-3">
                    <h4 class="text-sm font-semibold text-white">Quick Links</h4>
                    <ul class="flex flex-col gap-3">
                        <li v-for="link in quickLinks" :key="link.label">
                            <a :href="link.href" class="text-sm hover:text-white">{{ link.label }}</a>
                        </li>
                    </ul>
                </div>

                <div class="flex flex-col gap-4 md:col-span-4">
                    <h4 class="text-sm font-semibold text-white">Account</h4>
                    <ul class="flex flex-col gap-3">
                        <li>
                            <Link :href="route('login')" class="text-sm hover:text-white">Login</Link>
                        </li>
                        <li>
                            <Link :href="route('register')" class="text-sm hover:text-white">Get Started</Link>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="flex flex-col items-center gap-6 border-t border-white/10 pt-8 lg:flex-row lg:justify-between">
                <Link href="/">
                    <img :src="wordmarkDark" alt="Gen Academy" class="h-6 w-auto max-w-none" />
                </Link>

                <p class="text-sm text-neutral-500">
                    Copyright &copy; <span class="text-primary">{{ new Date().getFullYear() }}</span> GenAcademy. All Rights Reserved.
                </p>

                <ul class="flex items-center gap-3">
                    <li v-for="social in socialLinks" :key="social.label">
                        <a
                            :href="social.href"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="flex size-9 items-center justify-center rounded-full bg-white/10 hover:bg-primary hover:text-white"
                        >
                            <span class="sr-only">{{ social.label }}</span>
                            <component :is="social.icon" class="size-4" />
                        </a>
                    </li>
                </ul>
            </div>
        </div>
    </footer>
</template>
