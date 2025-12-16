<script lang="ts" setup>
import { gsap } from 'gsap'
import { Draggable } from 'gsap/Draggable'
// File name '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/Draggable.d.ts' differs from already included file name '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/draggable.d.ts' only in casing.
// The file is in the program because:
// Referenced via 'draggable.d.ts' from file '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/index.d.ts'
// Imported via 'gsap/Draggable' from file '/Users/.../issues/nuxt-gsap-test/app/app.vue' with packageId 'gsap/types/Draggable.d.ts@3.14.2'ts-plugin(1149)
// index.d.ts(15, 22): File is included via reference here.
import { Observer } from 'gsap/Observer'
// File name '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/Observer.d.ts' differs from already included file name '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/observer.d.ts' only in casing.
// The file is in the program because:
// Referenced via 'observer.d.ts' from file '/Users/.../issues/nuxt-gsap-test/node_modules/gsap/types/index.d.ts'
// Imported via 'gsap/Observer' from file '/Users/.../issues/nuxt-gsap-test/app/app.vue' with packageId 'gsap/types/Observer.d.ts@3.14.2'ts-plugin(1149)
// index.d.ts(27, 22): File is included via reference here.
  
gsap.registerPlugin(Draggable, Observer)
</script>

<template>
  <div>
    <NuxtRouteAnnouncer />
    <NuxtWelcome />
  </div>
</template>
