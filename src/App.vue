<script setup>
import { RouterView } from "vue-router";
import { IonApp, IonRouterOutlet } from '@ionic/vue';
</script>

<template>
  <!-- <ion-app> -->
    <RouterView />
    <notifications :classes="['notify', 'vue-notification']" />
  <!-- </ion-app> -->
</template>
<style>

.notify {
  font-size: 20px !important;
  font-weight: bold;
}

.ion-page {
  display: block;
  position: relative !important;
}
</style>
