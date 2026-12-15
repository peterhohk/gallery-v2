<script setup lang="ts">
import { Artwork } from "@/models/artwork";
import { howLongAgo, preloadImage } from "@/util";
import { RiArrowLeftSLine, RiArrowRightSLine, RiCalendarLine, RiCloseLine, RiExpandDiagonalLine, RiFileInfoLine, RiHashtag, RiHistoryLine } from "@remixicon/vue";
import { computed, onMounted, ref, useTemplateRef, watch } from "vue";

const { isLightboxActive, lightboxArtworkIndex, lightboxArtworks } = defineProps<{
  isLightboxActive: boolean,
  lightboxArtworkIndex: number,
  lightboxArtworks: Artwork[],
}>();
const emit = defineEmits<{
  (e: "close"): void,
  (e: "prev"): void,
  (e: "next"): void,
}>();

const artworks = Artwork.list;
const lightboxDialogElement = useTemplateRef("lightbox");

const lightboxArtwork = computed<Artwork | undefined>(() => {
  return lightboxArtworks[lightboxArtworkIndex];
});
const prevArtworkIndex = computed<number>(() => {
  return lightboxArtworkIndex === 0 ? lightboxArtworks.length - 1 : lightboxArtworkIndex - 1;
});
const prevArtwork = computed<Artwork | undefined>(() => {
  return lightboxArtworks[prevArtworkIndex.value];
});
const nextArtworkIndex = computed<number>(() => {
  return lightboxArtworkIndex === lightboxArtworks.length - 1 ? 0 : lightboxArtworkIndex + 1;
});
const nextArtwork = computed<Artwork | undefined>(() => {
  return lightboxArtworks[nextArtworkIndex.value];
});
const isInfoExpanded = ref<boolean>(false);

function preloadImages(): void {
  if (lightboxArtwork.value !== undefined) {
    preloadImage(lightboxArtwork.value.imageSrc.full);
  }
  if (prevArtwork.value !== undefined) {
    preloadImage(prevArtwork.value.imageSrc.full);
  }
  if (nextArtwork.value !== undefined) {
    preloadImage(nextArtwork.value.imageSrc.full);
  }
}
function toggleInfoExpanded(): void {
  isInfoExpanded.value = !isInfoExpanded.value;
}
function openOriginal(): void {
  if (lightboxArtwork.value !== undefined) {
    window.open(lightboxArtwork.value.imageSrc.full);
  }
}
function handleMousedown(event: MouseEvent): void {
  if (event.button !== 0) return;
  const eventTarget = event.target as HTMLElement;
  if (eventTarget.matches(".lightbox__content, .lightbox__artwork-figure")) {
    emit("close");
  }
}
function handleKeydown(event: KeyboardEvent): void {
  if (isLightboxActive) {
    switch (event.key) {
      case "ArrowLeft":
        emit("prev");
        break;
      case "ArrowRight":
        emit("next");
        break;
      case "i":
      case "I":
        toggleInfoExpanded();
        break;
      case "o":
      case "O":
        openOriginal();
        break;
      case "Escape":
        emit("close");
        break;
    }
  }
}

watch(() => isLightboxActive, (isLightboxActiveNew) => {
  if (isLightboxActiveNew) {
    lightboxDialogElement.value?.showModal();
    preloadImages();
  } else {
    lightboxDialogElement.value?.close();
  }
});
watch(() => lightboxArtworkIndex, () => {
  preloadImages();
});

onMounted(() => {
  document.addEventListener("keydown", handleKeydown);
});
</script>

<template>
  <dialog
    ref="lightbox"
    class="lightbox modal-fade-both"
    @mousedown="handleMousedown"
    @close="emit('close')"
  >
    <div class="lightbox__content">
      <figure
        v-for="artwork in artworks"
        :key="artwork.id"
        v-show="artwork === lightboxArtwork"
        class="lightbox__artwork-figure"
      >
        <img
          :src="artwork.imageSrc.full"
          :alt="artwork.title"
          loading="lazy"
          class="lightbox__artwork-image"
        >
        <figcaption
          class="lightbox__artwork-info"
          :class="{ 'lightbox__artwork-info--expanded': isInfoExpanded }"
        >
          <h3 class="lightbox__artwork-title">{{ artwork.title }}</h3>
          <p v-if="artwork.isFeatured">
            <img src="@/assets/img/feature-badge.svg" alt="" class="lightbox__artwork-info-feature-badge">
            Featured artwork
          </p>
          <p><RiHashtag /> {{ artwork.orderNumber }}/{{ artworks.length }}</p>
          <p><RiCalendarLine /> {{ artwork.date }}</p>
          <p><RiHistoryLine /> {{ howLongAgo(new Date(artwork.date)) }}</p>
          <hr>
          <p>{{ artwork.caption }}</p>
        </figcaption>
      </figure>
      <div v-if="lightboxArtworks.length > 1" class="lightbox__button-wrapper lightbox__button-wrapper--prev">
        <button
          type="button"
          class="lightbox__button round-button"
          aria-label="Newer artwork"
          @click="emit('prev')"
        >
          <RiArrowLeftSLine />
        </button>
        <span class="lightbox__button-label lightbox__button-label--prev" aria-hidden="true">
          Newer Artwork <kbd>Left</kbd>
        </span>
      </div>
      <div v-if="lightboxArtworks.length > 1" class="lightbox__button-wrapper lightbox__button-wrapper--next">
        <button
          type="button"
          class="lightbox__button round-button"
          aria-label="Older artwork"
          @click="emit('next')"
        >
          <RiArrowRightSLine />
        </button>
        <span class="lightbox__button-label lightbox__button-label--next" aria-hidden="true">
          Older Artwork <kbd>Right</kbd>
        </span>
      </div>
      <div class="lightbox__button-wrapper lightbox__button-wrapper--info">
        <button
          type="button"
          class="lightbox__button round-button"
          aria-label="Artwork info"
          @click="toggleInfoExpanded"
        >
          <RiFileInfoLine />
        </button>
        <span class="lightbox__button-label lightbox__button-label--info" aria-hidden="true">
          Artwork Info <kbd>I</kbd>
        </span>
      </div>
      <div class="lightbox__button-wrapper lightbox__button-wrapper--orig">
        <button
          type="button"
          class="lightbox__button round-button"
          aria-label="Open original"
          @click="openOriginal"
        >
          <RiExpandDiagonalLine />
        </button>
        <span class="lightbox__button-label lightbox__button-label--orig" aria-hidden="true">
          Open Original <kbd>O</kbd>
        </span>
      </div>
      <div class="lightbox__button-wrapper lightbox__button-wrapper--close">
        <button
          type="button"
          class="lightbox__button round-button"
          aria-label="Close lightbox"
          @click="emit('close')"
        >
          <RiCloseLine />
        </button>
        <span class="lightbox__button-label lightbox__button-label--close" aria-hidden="true">
          Close Lightbox <kbd>Esc</kbd>
        </span>
      </div>
    </div>
  </dialog>
</template>

<style scoped>
.lightbox {
  width: 100%;
  height: 100%;
  background-color: hsl(0 0% 0% / 80%);
}
.lightbox__content {
  display: grid;
  grid-template-areas:
    ".    .      close"
    "prev figure next"
    "info .      orig";
  grid-template-columns: 3rem minmax(0, 1fr) 3rem;
  grid-template-rows: 3rem minmax(0, 1fr) 3rem;
  place-items: center;
  width: 100%;
  height: 100%;
}
.lightbox__artwork-figure {
  grid-area: figure;
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
}
.lightbox__artwork-info {
  position: absolute;
  bottom: -0.125rem;
  left: -0.125rem;
  width: min(32rem, calc(100% + 0.25rem));
  padding: 1rem 1rem 2rem 1rem;
  border-radius: 2rem 2rem 2rem 0;
  background-color: alpha(from var(--green-200) / 90%);
  box-shadow: var(--bshadow);
  visibility: hidden;
  scale: 0;
  transform-origin: bottom left;
  transition: visibility 0.4s, scale 0.4s;
}
.lightbox__artwork-info::after {
  content: "";
  position: absolute;
  bottom: -0.5rem;
  left: -0.5rem;
  display: block;
  width: 1rem;
  height: 1rem;
  background-color: inherit;
  clip-path: polygon(50% 0%, 50% 50%, 100% 50%, 12.5% 87.5%);
}
.lightbox__artwork-info--expanded {
  visibility: visible;
  scale: none;
}
.lightbox__artwork-title {
  width: fit-content;
  padding: 0.25em 0.5em;
  border-radius: 1em;
  background-color: var(--green-700);
  color: var(--green-200);
  font-size: 1.25rem;
  font-weight: normal;
  line-height: 1;
}
.lightbox__artwork-info-feature-badge {
  display: inline;
  width: 1em;
  vertical-align: middle;
}
.lightbox__button-wrapper {
  position: relative;
}
.lightbox__button-wrapper--prev {
  grid-area: prev;
}
.lightbox__button-wrapper--next {
  grid-area: next;
}
.lightbox__button-wrapper--info {
  grid-area: info;
}
.lightbox__button-wrapper--orig {
  grid-area: orig;
}
.lightbox__button-wrapper--close {
  grid-area: close;
}
.lightbox__button {
  font-size: 2.5rem;
  opacity: 0.3;
  box-shadow: var(--bshadow);
  transition: background-color 0.4s, color 0.4s, opacity 0.4s;
}
.lightbox__button:is(:hover, :focus-visible) {
  opacity: 1;
}
.lightbox__button-label {
  position: absolute;
  inset: 0 auto;
  margin: auto;
  width: max-content;
  height: fit-content;
  padding: 0.5em 1em;
  border-radius: 1000em;
  background-color: var(--green-600);
  color: var(--green-200);
  box-shadow: var(--bshadow);
  pointer-events: none;
  visibility: hidden;
  opacity: 0;
  transition: visibility 0.4s, opacity 0.4s;
}
.lightbox__button-label--prev,
.lightbox__button-label--info {
  left: calc(100% + 0.25rem);
}
.lightbox__button-label--next,
.lightbox__button-label--orig,
.lightbox__button-label--close {
  right: calc(100% + 0.25rem);
}
.lightbox__button:is(:hover, :focus-visible) + .lightbox__button-label {
  visibility: visible;
  opacity: 1;
}
</style>
