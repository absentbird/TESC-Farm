<template>
  <v-col v-if="item" class="d-flex flex-column" cols="12" sm="4" md="3" lg="2">
    <a
      class="card-button"
      href="select"
      @click.prevent="$emit('select', item.ID)"
    >
      <v-card
        class="item-card d-flex flex-column text-center"
        :class="{ selected: item.focus }"
        variant="tonal"
      >
        <v-card-item>
          <v-card-title>{{ item.name }}</v-card-title>
          <v-card-subtitle v-if="item.working">
            {{ item.working }}
            {{ item.working > 1 ? "People" : "Person" }} working
          </v-card-subtitle>
        </v-card-item>
        <v-card-text>
          <p v-if="item.start">{{ timeworking }}</p>
          {{ item.description }}
        </v-card-text>
      </v-card>
    </a>
  </v-col>
</template>

<script setup lang="ts">
import type { Item } from "@/types/apibinds";

const props = defineProps({
  item: {
    type: Object as PropType<Item | Area>,
    required: true,
  },
});
const emit = defineEmits<{
  (e: "select", id: number): void;
}>();

const item: Ref<Item> = ref(props.item);

const timeworking = ref(0);

watch(props, () => {
  item.value = props.item;
});

let timer: ReturnType<typeof setInterval> | null = null;

onMounted(() => {
  timer = setInterval(() => {
    let start = new Date(props.item.start);
    timeworking.value = new Date(Date.now() - start)
      .toISOString()
      .slice(11, 19);
  }, 1000);
});

onUnmounted(() => {
  if (timer) {
    clearInterval(timer);
  }
});
</script>
