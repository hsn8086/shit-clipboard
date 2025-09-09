<template>
  <v-card class="mx-auto pa-4" max-width="1000">
    <v-card-title class="text-h6">Useless "Cloud Clipboard"</v-card-title>
    <v-textarea
      v-model="inp"
      label="Your message"
      placeholder="Type something..."
      rows="2"
      auto-grow
      outlined
      class="mb-4"
    />
    <div class="d-flex align-center mb-4" style="gap: 12px">
      <v-btn @click="gen" color="primary">Generate</v-btn>
    </div>
    <v-card-text v-if="value" @click="copy" style="cursor: pointer">
      <div class="mb-2">URL:</div>
      <v-sheet
        color="grey-lighten-4"
        rounded
        class="pa-2"
        style="word-break: break-all"
      >
        {{ value }}
      </v-sheet>
    </v-card-text>
  </v-card>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { strToU8, compressSync, decompressSync } from "fflate";
import { useRoute } from "vue-router";

const route = useRoute();

const value = ref<string | null>(null);
const inp = ref("");

function base64UrlToBase64(s: string) {
  s = s.replace(/-/g, "+").replace(/_/g, "/");
  while (s.length % 4) s += "=";
  return s;
}
function b64ToU8(b64: string) {
  const bin = atob(b64);
  const len = bin.length;
  const u8 = new Uint8Array(len);
  for (let i = 0; i < len; i++) u8[i] = bin.charCodeAt(i);
  return u8;
}
function u8ToB64(u8: Uint8Array) {
  let bin = "";
  for (let i = 0; i < u8.length; i++) bin += String.fromCharCode(u8[i]);
  return btoa(bin);
}

// url?d=<data>
if (route.query.d && typeof route.query.d === "string") {
  try {
    const b64 = base64UrlToBase64(route.query.d);
    const rst = decompressSync(b64ToU8(b64));
    inp.value = new TextDecoder().decode(rst);
  } catch (e) {
    console.error("Failed to decode/query param d:", e);
  }
}

function gen() {
  const input = strToU8(inp.value);
  const compressed = compressSync(input, { level: 9 });
  const host = "https://shit-clipboard.zh314.xyz"
  const url = `${host}/?d=${encodeURIComponent(
    u8ToB64(compressed)
      .replace(/\+/g, "-")
      .replace(/\//g, "_")
      .replace(/=+$/, "")
  )}`;
  value.value = url;
}

function copy() {
  if (value.value) {
    navigator.clipboard.writeText(value.value);
  }
}
</script>
