<template>
    <AppLayout :breadcrumbs="breadcrumbs">
        <Head title="User List"/>
        <div>

        </div>
    </AppLayout>
</template>

<script lang="ts" setup>
import AppLayout from '@/layouts/AppLayout.vue';
import { type BreadcrumbItem } from '@/types';
import {Head} from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title:'User List',
        href:'/user'
    }
];

</script>

<style lang="scss" scoped>

</style>
