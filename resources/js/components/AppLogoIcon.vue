<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

defineOptions({
    inheritAttrs: false
});

interface Props {
    className?: HTMLAttributes['class'];
    width: number,
    height: number
}

defineProps<Props>();
</script>

<template>
    <img
        alt="Logo"
        :width="width"
        :height="height"
        src="https://portfoliocollection.com/wp-content/uploads/2022/03/Untitled_design_35_-removebg-preview.png"
        :class="className"
    />
</template>
