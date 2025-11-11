<script setup>
import { Link } from '@inertiajs/vue3';
import Logo from "@/Components/logo.vue";
import Sidebar from "@/Components/Sidebar.vue";
</script>

<template>
    <header class="py-2 mb-3 border-bottom">
        <div class="container-fluid d-grid gap-3 align-items-center" style="grid-template-columns: 1fr 2fr;">
            <div class="dropdown">
                <logo />
            </div>
            <div class="d-flex align-items-center">
                <form class="w-100 me-3" role="search">
                    <input type="search" class="form-control" placeholder="Search..." aria-label="Search">
                </form>
                <div class="flex-shrink-0 dropdown">
                    <a href="#" class="d-block link-body-emphasis text-decoration-none dropdown-toggle" data-bs-toggle="dropdown" aria-expanded="false">
                        <img src="https://github.com/mdo.png" alt="mdo" width="32" height="32" class="rounded-circle">
                    </a>
                    <ul class="dropdown-menu text-small shadow">
                        <li>
                            <Link class="nav-link" href="/settings">Settings</Link>
                        </li>
                        <li>
                            <Link class="nav-link" href="/profile">Profile</Link>
                        </li>
                        <li>
                            <hr class="dropdown-divider">
                        </li>
                        <li>
                            <a class="dropdown-item" href="#">Sign out</a>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </header>
    <div class="container-fluid pb-3">
        <div class="d-grid gap-3" style="grid-template-columns: 1fr 4fr;">
            <div class="bg-body-tertiary border rounded-3">
                <Sidebar />
            </div>
            <div class="bg-body-tertiary border rounded-3">
                <slot />
            </div>
        </div>
    </div>
</template>

<style scoped>
.sidebar {
    position: fixed;
    top: 56px;
    bottom: 0;
    left: 0;
    z-index: 100;
    padding: 0;
    box-shadow: inset -1px 0 0 rgba(0, 0, 0, .1);
}

.sidebar .nav-link {
    font-weight: 500;
    color: #333;
}

.sidebar .nav-link:hover {
    color: #007bff;
}

main {
    padding-top: 20px;
}
</style>
