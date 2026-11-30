<template>
  <q-page padding>
    <div>
      <h1>Naslov na KvizPage</h1>
      <q-btn classic>BUTUN!</q-btn>

      <div class="q-pa-md q-gutter-sm">
        <q-banner rounded class="bg-purple-8 text-white">
          We can't find your saved recipes until you sign in.

          <template #action>
            <q-btn flat color="white" label="Continue as a Guest" />
            <q-btn flat color="white" label="Sign in" />
          </template>
        </q-banner>
      </div>

    </div>


  </q-page>
</template>

<script setup>
//
</script>
