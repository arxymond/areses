<script setup>
import AppLayout from '@/Layouts/AppLayout.vue';

defineOptions({
    layout: AppLayout
});

defineProps({
    stats: Object
});
</script>

<template>
    <div>
        <h1>Dashboard</h1>
        <div class="row">
            <div class="col-md-4">
                <div class="card">
                    <div class="card-body">
                        <h5 class="card-title">Total Feeds</h5>
                        <p class="card-text display-4">{{ stats?.totalFeeds || 0 }}</p>
                    </div>
                </div>
            </div>
            <div class="col-md-4">
                <div class="card">
                    <div class="card-body">
                        <h5 class="card-title">Unread Posts</h5>
                        <p class="card-text display-4">{{ stats?.unreadPosts || 0 }}</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
