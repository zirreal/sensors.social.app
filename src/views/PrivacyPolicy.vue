<template>
   <ion-header :translucent="true">
    <ion-toolbar class="ion-padding-top ion-padding-bottom">
      <Header/>
    </ion-toolbar>
  </ion-header>
  <ion-content class="privacy-policy-content">
    <section class="container-pagetext privacy-policy">
      <h1>{{ $t("privacypolicy.title") }}</h1>

      <p class="privacy-policy__descr">
        {{ $t("privacypolicy.description") }}
      </p>

      <div class="privacy-policy__wrapper">
        <h2 class="privacy-policy__subtitle">{{ $t("privacypolicy.subtitle1") }}</h2>
        <p class="privacy-policy__descr">{{ $t("privacypolicy.text1") }}</p>
        <ul>
          <li>{{ $t("privacypolicy.listitem1") }}</li>
          <li>{{ $t("privacypolicy.listitem2") }}</li>
          <li>{{ $t("privacypolicy.listitem3") }}</li>
          <li>{{ $t("privacypolicy.listitem4") }}</li>
        </ul>
      </div>

      <div class="privacy-policy__wrapper">
        <h2 class="privacy-policy__subtitle">{{ $t("privacypolicy.subtitle2") }}</h2>
        <p class="privacy-policy__descr">{{ $t("privacypolicy.text2") }}</p>

        <ul>
          <li>
            <b>{{ $t("privacypolicy.listitem5bold") }}</b> {{ $t("privacypolicy.listitem5") }}
          </li>
          <li>
            <b>{{ $t("privacypolicy.listitem6bold") }}</b> {{ $t("privacypolicy.listitem6text1") }}
            <a target="_blank" href="https://matomo.org/faq/general/faq_18254/">{{
              $t("privacypolicy.listitem6link1")
            }}</a>
            {{ $t("privacypolicy.listitem6text2") }}
            <a
              target="_blank"
              href="https://matomo.org/privacy-policy/#:~:text=usage%20data%20in-,Matomo%20Analytics,-for%20statistical%20purposes"
              >{{ $t("privacypolicy.listitem6link2") }}</a
            >
            {{ $t("privacypolicy.listitem6text3") }}
          </li>
          <li>
            <b>{{ $t("privacypolicy.listitem7bold") }}</b> {{ $t("privacypolicy.listitem7") }}
          </li>
        </ul>
      </div>


      <div class="privacy-policy__wrapper">
        <h2 class="privacy-policy__subtitle">{{ $t("privacypolicy.subtitle3") }}</h2>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text3") }}
        </p>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text4") }}
        </p>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text5") }}
        </p>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text6") }}
        </p>
      </div>

      <div class="privacy-policy__wrapper">
        <h2 class="privacy-policy__subtitle">{{ $t("privacypolicy.subtitle4") }}</h2>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text7") }}
        </p>
        <p class="privacy-police__descr">
          {{ $t("privacypolicy.text8") }}
        </p>
      </div>
    </section>
  </ion-content>
</template>

<script setup>
import { IonContent, IonHeader, IonTitle, IonToolbar } from '@ionic/vue';
import Header from "../components/header/Header.vue";
import OptOutForm from "../components/matomo/OptOutForm.vue";
</script>

<style scoped>

header {
  width: 99vw;
  top: 0;
  padding: 1rem;
}

.ion-padding-bottom  {
  /* ios */
  --ion-padding: 40px;
}

.privacy-policy {
  padding-top: var(--gap);
}

.privacy-policy-content {
  height: 100vh;
}

.privacy-policy ul {
  padding-left: 20px;
  list-style: disc;
}

.privacy-policy__wrapper:not(:last-of-type) {
  margin-bottom: 3rem;
}

@media (prefers-color-scheme: dark) {
  .privacy-policy {
    background: var(--color-dark);
    color: var(--color-light);
  }
}

.privacy-policy  {
  overflow-y: auto !important;
}

@media screen and (max-width: 520px) {
  .ion-padding-bottom  {
    /* ios */
    --ion-padding: 30px;
  }
}
</style>
