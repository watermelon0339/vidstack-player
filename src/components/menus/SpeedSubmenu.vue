<script setup lang="ts">
import MenuRadio from './MenuRadio.vue';
import Submenu from './Submenu.vue';
</script>

<template>
  <Submenu label="播放速度">
    <template #icon>
      <media-icon class="h-5 w-5" type="playback-speed-circle" />
    </template>
    <template #content>
      <media-speed-radio-group
        class="w-full flex flex-col"
        :rates="[1, 1.25, 1.5, 1.75]"
        normal-label="正常"
      >
        <template>
          <MenuRadio />
        </template>
      </media-speed-radio-group>
    </template>
  </Submenu>
</template>
