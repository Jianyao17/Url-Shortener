<script setup lang="ts">
defineOptions({
  name: 'UiBox',
});

interface Props {
  as?: keyof HTMLElementTagNameMap
}

withDefaults(
  defineProps<Props>(), 
  {
    as: 'div',
  });
</script>

<template>
  <component :is="as">
    <slot />
  </component>
</template>
