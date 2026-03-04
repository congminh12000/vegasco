<script setup lang="ts">
import type { ButtonProps, CarouselItem, CarouselProps } from '@nuxt/ui'

const attrs = useAttrs()

const props = withDefaults(defineProps<{
  items?: CarouselProps<CarouselItem>['items']
  arrows?: boolean
  dots?: boolean
  orientation?: CarouselProps<CarouselItem>['orientation']
  prev?: Omit<ButtonProps, 'to' | 'href' | 'target'>
  prevIcon?: CarouselProps<CarouselItem>['prevIcon']
  next?: Omit<ButtonProps, 'to' | 'href' | 'target'>
  nextIcon?: CarouselProps<CarouselItem>['nextIcon']
  autoplay?: CarouselProps<CarouselItem>['autoplay']
  autoScroll?: CarouselProps<CarouselItem>['autoScroll']
  autoHeight?: CarouselProps<CarouselItem>['autoHeight']
  classNames?: CarouselProps<CarouselItem>['classNames']
  fade?: CarouselProps<CarouselItem>['fade']
  wheelGestures?: CarouselProps<CarouselItem>['wheelGestures']
  align?: CarouselProps<CarouselItem>['align']
  containScroll?: CarouselProps<CarouselItem>['containScroll']
  slidesToScroll?: CarouselProps<CarouselItem>['slidesToScroll']
  dragFree?: CarouselProps<CarouselItem>['dragFree']
  loop?: CarouselProps<CarouselItem>['loop']
}>(), {
  arrows: false,
  dots: false,
  orientation: 'horizontal',
  dragFree: false,
  loop: false
})
</script>

<template>
  <UCarousel
    v-bind="attrs"
    :items="props.items"
    :arrows="props.arrows"
    :dots="props.dots"
    :orientation="props.orientation"
    :prev="props.prev"
    :prev-icon="props.prevIcon"
    :next="props.next"
    :next-icon="props.nextIcon"
    :autoplay="props.autoplay"
    :auto-scroll="props.autoScroll"
    :auto-height="props.autoHeight"
    :class-names="props.classNames"
    :fade="props.fade"
    :wheel-gestures="props.wheelGestures"
    :align="props.align"
    :contain-scroll="props.containScroll"
    :slides-to-scroll="props.slidesToScroll"
    :drag-free="props.dragFree"
    :loop="props.loop"
  >
    <template v-if="$slots.default" #default="slotProps">
      <slot v-bind="slotProps" />
    </template>
  </UCarousel>
</template>
