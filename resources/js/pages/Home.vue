<script setup lang="ts">
import { Link } from '@inertiajs/vue3'
import { Clock, Map, MapPinned, Route as RouteIcon, Search } from '@lucide/vue'
import TransitLayout from '@/layouts/TransitLayout.vue'
import { route } from '@/utils/route'

const features = [
    {
        icon: Search,
        title: '¿Qué camión tomo?',
        description: 'Dinos tu origen y destino y te decimos qué unidad tomar, dónde subir y dónde bajar.',
    },
    {
        icon: Clock,
        title: 'Horarios y tarifas',
        description: 'Consulta cada cuánto pasa el camión, su horario de servicio y cuánto cuesta el pasaje.',
    },
    {
        icon: MapPinned,
        title: 'Rutas en el mapa',
        description: 'Visualiza el recorrido completo y todas las paradas dibujadas sobre el mapa.',
    },
]

const tiers = [
    { name: 'Comunidad', status: 'Disponible', description: 'Unidades, horarios, rutas y tarifas.', active: true },
    { name: 'Plus', status: 'Próximamente', description: 'GPS en tiempo real y tiempo de llegada.', active: false },
    { name: 'Operadores', status: 'Próximamente', description: 'Herramientas para líneas de camión.', active: false },
]
</script>

<template>
    <TransitLayout title="Inicio">
        <div class="space-y-12 md:space-y-16">
            <!-- Hero -->
            <section class="max-w-2xl mx-auto text-center space-y-6 pt-4 md:pt-10">
                <span class="inline-flex items-center gap-1.5 rounded-full bg-primary/10 text-primary px-3 py-1 text-sm font-medium">
                    <RouteIcon class="size-4" />
                    Transporte de Cancún
                </span>

                <h1 class="text-3xl md:text-5xl font-bold tracking-tight">
                    Muévete por Cancún con confianza
                </h1>

                <p class="text-lg text-muted-color">
                    Conoce qué camión te lleva a tu destino, con sus horarios, rutas y tarifas.
                    La información es poder, y aquí es para ti y tu gente.
                </p>

                <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
                    <Link :href="route('transit.home')">
                        <Button
                            label="Buscar viaje"
                            size="large"
                        >
                            <template #icon>
                                <Search class="size-5 mr-2" />
                            </template>
                        </Button>
                    </Link>
                    <Link :href="route('transit.routes')">
                        <Button
                            label="Ver rutas"
                            size="large"
                            severity="secondary"
                            outlined
                        >
                            <template #icon>
                                <Map class="size-5 mr-2" />
                            </template>
                        </Button>
                    </Link>
                    <Link :href="route('transit.map')">
                        <Button
                            label="Explorar mapa"
                            size="large"
                            severity="secondary"
                            text
                        >
                            <template #icon>
                                <MapPinned class="size-5 mr-2" />
                            </template>
                        </Button>
                    </Link>
                </div>
            </section>

            <!-- Features -->
            <section class="grid gap-4 md:grid-cols-3">
                <Card
                    v-for="feature in features"
                    :key="feature.title"
                >
                    <template #content>
                        <div class="space-y-2">
                            <span class="inline-flex items-center justify-center size-10 rounded-lg bg-primary/10 text-primary">
                                <component
                                    :is="feature.icon"
                                    class="size-5"
                                />
                            </span>
                            <h3 class="font-semibold">
                                {{ feature.title }}
                            </h3>
                            <p class="text-sm text-muted-color">
                                {{ feature.description }}
                            </p>
                        </div>
                    </template>
                </Card>
            </section>

            <!-- Tiers -->
            <section class="space-y-4">
                <h2 class="text-xl font-bold text-center">
                    Crece con la comunidad
                </h2>
                <div class="grid gap-4 md:grid-cols-3">
                    <Card
                        v-for="tier in tiers"
                        :key="tier.name"
                        :pt:root:class="tier.active ? 'border border-primary' : ''"
                    >
                        <template #content>
                            <div class="space-y-1">
                                <div class="flex items-center justify-between gap-2">
                                    <h3 class="font-semibold">
                                        {{ tier.name }}
                                    </h3>
                                    <Tag
                                        :value="tier.status"
                                        :severity="tier.active ? 'success' : 'secondary'"
                                    />
                                </div>
                                <p class="text-sm text-muted-color">
                                    {{ tier.description }}
                                </p>
                            </div>
                        </template>
                    </Card>
                </div>
            </section>
        </div>
    </TransitLayout>
</template>
