<script setup lang="ts">
import { Link, usePage } from '@inertiajs/vue3'
import { Bus, Map, MapPinned, Search } from '@lucide/vue'
import { computed } from 'vue'
import AppHead from '@/components/AppHead.vue'
import Container from '@/components/Container.vue'
import SelectColorModeButton from '@/components/SelectColorModeButton.vue'
import { route } from '@/utils/route'

const props = withDefaults(defineProps<{
    title: string,
    description?: string,
}>(), {
    description: 'Conoce qué camión te lleva a tu destino en Cancún: rutas, horarios y tarifas.',
})

const page = usePage()

const navLinks = [
    { label: 'Buscar', name: 'transit.home', href: route('transit.home'), icon: Search },
    { label: 'Rutas', name: 'transit.routes', href: route('transit.routes'), icon: Map },
    { label: 'Mapa', name: 'transit.map', href: route('transit.map'), icon: MapPinned },
]

const currentRouteName = computed(() => page.props.currentRouteName as string | undefined)

function isActive(name: string): boolean {
    return currentRouteName.value === name
}
</script>

<template>
    <AppHead
        :title="props.title"
        :description="props.description"
    />

    <div class="min-h-screen flex flex-col">
        <nav class="dynamic-bg shadow-sm">
            <Container>
                <div class="flex items-center justify-between h-[var(--header-height,4rem)]">
                    <Link
                        :href="route('welcome')"
                        class="flex items-center gap-2 font-semibold text-lg shrink-0"
                    >
                        <Bus class="size-6 text-primary" />
                        <span>CunGo</span>
                    </Link>

                    <div class="flex items-center gap-1">
                        <!-- Desktop links -->
                        <Link
                            v-for="link in navLinks"
                            :key="link.href"
                            :href="link.href"
                            class="hidden md:inline-flex"
                        >
                            <Button
                                :label="link.label"
                                :text="!isActive(link.name)"
                                :severity="isActive(link.name) ? 'primary' : 'secondary'"
                                size="small"
                            >
                                <template #icon>
                                    <component
                                        :is="link.icon"
                                        class="size-4"
                                    />
                                </template>
                            </Button>
                        </Link>
                        <SelectColorModeButton />
                    </div>
                </div>
            </Container>
        </nav>

        <main class="flex-1 pb-20 md:pb-0">
            <Container vertical>
                <slot />
            </Container>
        </main>

        <!-- Mobile bottom navigation -->
        <nav class="dynamic-bg md:hidden fixed inset-x-0 bottom-0 z-50 border-t border-surface-200 dark:border-surface-700 pb-[env(safe-area-inset-bottom)]">
            <div class="grid grid-cols-3">
                <Link
                    v-for="link in navLinks"
                    :key="link.href"
                    :href="link.href"
                    class="flex flex-col items-center justify-center gap-0.5 py-2.5 text-xs"
                    :class="isActive(link.name) ? 'text-primary font-medium' : 'text-muted-color'"
                >
                    <component
                        :is="link.icon"
                        class="size-5"
                    />
                    {{ link.label }}
                </Link>
            </div>
        </nav>
    </div>
</template>
