<script setup lang="ts">
/**
 * Testimonials section, id="testimonials".
 *
 * Content: a two-column row (stacks to one column below `lg`; left column
 * takes 1/3 width from `lg`). Left column: "Testimonials" eyebrow, heading
 * "What They Say About Us", supporting paragraph. Right column (2/3 width
 * from `lg`): a carousel (1 slide on narrow screens, 2 from `md`) of
 * testimonial cards — quote icon, quote text, and a footer with an
 * avatar-initial circle, name, and role — with prev/next controls.
 */
import { Card, CardContent, CardFooter } from '@/components/ui/card';
import { Quote } from 'lucide-vue-next';
import { Navigation } from 'swiper/modules';
import { Swiper, SwiperSlide } from 'swiper/vue';

import 'swiper/css';
import 'swiper/css/navigation';

const testimonials = [
    {
        quote: 'My daughter looks forward to her sessions every week. The teacher always shows up prepared and the progress reports actually mean something.',
        name: 'Sarah M.',
        role: 'Parent',
    },
    {
        quote: "Being certified before I could teach a course made me a better teacher — I'd already sat through the exact quiz my students take.",
        name: 'Ahmed K.',
        role: 'Teacher',
    },
    {
        quote: 'Scheduling, payroll, and HR requests used to be three different tools. Now our whole team runs on one dashboard.',
        name: 'Lina R.',
        role: 'Operations Lead',
    },
];
</script>

<template>
    <section id="testimonials" class="bg-muted/40 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
            <div class="grid grid-cols-1 gap-10 lg:grid-cols-3">
                <div class="flex flex-col items-start gap-4 lg:col-span-1" data-aos="fade-up">
                    <span class="inline-flex items-center rounded-full bg-primary/10 px-4 py-1 text-sm font-semibold text-primary"
                        >Testimonials</span
                    >
                    <h3 class="text-3xl font-bold leading-tight text-foreground md:text-4xl">What They Say About Us</h3>
                    <p class="text-sm text-muted-foreground md:text-base">
                        Real feedback from the parents, teachers, and admins who use GenAcademy every day.
                    </p>
                </div>

                <div class="lg:col-span-2" data-aos="fade-up">
                    <Swiper
                        class="testimonial-swiper !pb-10"
                        :modules="[Navigation]"
                        :navigation="true"
                        :space-between="24"
                        :slides-per-view="1"
                        :breakpoints="{ 768: { slidesPerView: 2 } }"
                    >
                        <SwiperSlide v-for="testimonial in testimonials" :key="testimonial.name">
                            <Card class="h-full">
                                <CardContent class="flex flex-col gap-4 pt-6">
                                    <div class="flex size-12 items-center justify-center rounded-lg bg-primary text-primary-foreground">
                                        <Quote class="size-6" />
                                    </div>
                                    <p class="text-sm text-muted-foreground md:text-base">&ldquo;{{ testimonial.quote }}&rdquo;</p>
                                </CardContent>
                                <CardFooter class="flex items-center gap-4">
                                    <div class="flex size-12 shrink-0 items-center justify-center rounded-full bg-primary/10 text-lg font-semibold text-primary">
                                        {{ testimonial.name.charAt(0) }}
                                    </div>
                                    <div>
                                        <p class="font-semibold text-foreground">{{ testimonial.name }}</p>
                                        <p class="text-sm text-muted-foreground">{{ testimonial.role }}</p>
                                    </div>
                                </CardFooter>
                            </Card>
                        </SwiperSlide>
                    </Swiper>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
.testimonial-swiper {
    --swiper-theme-color: hsl(var(--primary));
    --swiper-navigation-size: 16px;
}

.testimonial-swiper :deep(.swiper-button-prev),
.testimonial-swiper :deep(.swiper-button-next) {
    top: auto;
    bottom: 0;
    width: 40px;
    height: 40px;
    background: hsl(var(--background));
    border-radius: 9999px;
    box-shadow: 0 4px 12px rgb(0 0 0 / 0.1);
}

.testimonial-swiper :deep(.swiper-button-prev) {
    left: auto;
    right: 56px;
}

.testimonial-swiper :deep(.swiper-button-next) {
    right: 0;
}
</style>
