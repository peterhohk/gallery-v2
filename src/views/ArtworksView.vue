<script setup lang="ts">
import ArtworkButton from "@/components/ArtworkButton.vue";
import ArtworkLightbox from "@/components/ArtworkLightbox.vue";
import { Artwork, type ArtworkCategory } from "@/models/artwork";
import type { CharacterId } from "@/models/character";
import { RiFilterLine } from "@remixicon/vue";
import { computed, onDeactivated, ref } from "vue";

type FilterOptions = {
  isFeaturedOnly: boolean,
  includeCharacterIds: CharacterId[],
  excludeCharacterIds: CharacterId[],
  category: ArtworkCategory | "all" | "outfit-all" | "outfit-scw-all",
};
const artworks = Artwork.list;

const filters = ref<FilterOptions>({
  isFeaturedOnly: false,
  includeCharacterIds: [],
  excludeCharacterIds: [],
  category: "all",
});
const filteredArtworks = computed<Artwork[]>(() => {
  return artworks.filter((artwork) => shouldIncludeArtwork(artwork));
});
const shouldShowResultCount = computed<boolean>(() => {
  return filteredArtworks.value.length !== artworks.length && filteredArtworks.value.length !== 0;
});
const isLightboxActive = ref<boolean>(false);
const lightboxArtworkIndex = ref<number>(0);

function shouldIncludeArtwork(artwork: Artwork): boolean {
  if (filters.value.isFeaturedOnly && !artwork.isFeatured) {
    return false;
  }
  if (!filters.value.includeCharacterIds.every((characterId) => artwork.characters.includes(characterId))) {
    return false;
  }
  if (filters.value.excludeCharacterIds.some((characterId) => artwork.characters.includes(characterId))) {
    return false;
  }
  if (filters.value.category !== "all") {
    if (filters.value.category === "outfit-all") {
      if (!artwork.category.startsWith("outfit")) {
        return false;
      }
    } else if (filters.value.category === "outfit-scw-all") {
      if (!artwork.category.startsWith("outfit-scw")) {
        return false;
      }
    } else {
      if (artwork.category !== filters.value.category) {
        return false;
      }
    }
  }
  return true;
}
function resetFilters(): void {
  filters.value.isFeaturedOnly = false;
  filters.value.includeCharacterIds = [];
  filters.value.excludeCharacterIds = [];
  filters.value.category = "all";
}
function openLightbox(index: number): void {
  isLightboxActive.value = true;
  lightboxArtworkIndex.value = index;
}
function closeLightbox(): void {
  isLightboxActive.value = false;
}
function goToPrevSlide(): void {
  if (lightboxArtworkIndex.value === 0) {
    lightboxArtworkIndex.value = filteredArtworks.value.length - 1;
  } else {
    lightboxArtworkIndex.value = lightboxArtworkIndex.value - 1;
  }
}
function goToNextSlide(): void {
  if (lightboxArtworkIndex.value === filteredArtworks.value.length - 1) {
    lightboxArtworkIndex.value = 0;
  } else {
    lightboxArtworkIndex.value = lightboxArtworkIndex.value + 1;
  }
}

onDeactivated(() => {
  closeLightbox();
});
</script>

<template>
  <section>
    <h2>Artwork Catalogue</h2>
    <form class="artwork-filter">
      <h3 class="artwork-filter__heading"><RiFilterLine /> Filters</h3>
      <dl class="artwork-filter__body">
        <dt class="artwork-filter__label">Featured:</dt>
        <dd>
          <label><input type="checkbox" v-model="filters.isFeaturedOnly"> Show featured artworks only</label>
        </dd>
        <dt class="artwork-filter__label">Include:</dt>
        <dd>
          <ul class="artwork-filter__inline-list">
            <li><label><input type="checkbox" v-model="filters.includeCharacterIds" value="ada"> Ada</label></li>
            <li><label><input type="checkbox" v-model="filters.includeCharacterIds" value="bella"> Bella</label></li>
            <li><label><input type="checkbox" v-model="filters.includeCharacterIds" value="celia"> Celia</label></li>
            <li><label><input type="checkbox" v-model="filters.includeCharacterIds" value="davina"> Davina</label></li>
          </ul>
        </dd>
        <dt class="artwork-filter__label">Exclude:</dt>
        <dd>
          <ul class="artwork-filter__inline-list">
            <li><label><input type="checkbox" v-model="filters.excludeCharacterIds" value="ada"> Ada</label></li>
            <li><label><input type="checkbox" v-model="filters.excludeCharacterIds" value="bella"> Bella</label></li>
            <li><label><input type="checkbox" v-model="filters.excludeCharacterIds" value="celia"> Celia</label></li>
            <li><label><input type="checkbox" v-model="filters.excludeCharacterIds" value="davina"> Davina</label></li>
          </ul>
        </dd>
        <dt class="artwork-filter__label" aria-hidden="true">Category:</dt>
        <dd>
          <label>
            <span class="sr-only">Category</span>
            <select class="artwork-filter__select" v-model="filters.category">
              <option value="all">All</option>
              <optgroup label="Outfit Designs">
                <option value="outfit-all">Outfit Design - All</option>
                <option value="outfit-vu">Uniform</option>
                <option value="outfit-scw-all">Seasonal Casual Wear - All</option>
                <option value="outfit-scw-spring">Spring Casual Wear</option>
                <option value="outfit-scw-summer">Summer Casual Wear</option>
                <option value="outfit-scw-autumn">Autumn Casual Wear</option>
                <option value="outfit-scw-winter">Winter Casual Wear</option>
                <option value="outfit-tcw">Themed Casual Wear</option>
                <option value="outfit-s">Swimsuit</option>
                <option value="outfit-u">Underwear</option>
                <option value="outfit-v">Variety</option>
              </optgroup>
              <optgroup label="Other">
                <option value="mod">Design Modification</option>
                <option value="chibi">Chibi Batch</option>
                <option value="pocky">Pocky Day</option>
                <option value="un">Uncategorised</option>
              </optgroup>
            </select>
          </label>
        </dd>
      </dl>
      <hr>
      <div class="artwork-filter__bottom-row">
        <span
          v-show="shouldShowResultCount"
          class="artwork-filter__result-count-text"
        >
          Showing {{ filteredArtworks.length }} result{{ filteredArtworks.length === 1 ? "" : "s" }}
        </span>
        <button
          type="button"
          class="artwork-filter__reset-button"
          @click="resetFilters"
        >
          Reset
        </button>
      </div>
    </form>
    <div class="artwork-catalogue">
      <span
        v-if="filteredArtworks.length === 0"
        class="artwork-catalogue__empty-message"
      >
        No artwork found.
      </span>
      <ArtworkButton
        v-else
        v-for="artwork in artworks"
        :key="artwork.id"
        v-show="shouldIncludeArtwork(artwork)"
        :artwork="artwork"
        @view="openLightbox(filteredArtworks.indexOf(artwork))"
      />
    </div>
    <ArtworkLightbox
      :is-lightbox-active="isLightboxActive"
      :lightbox-artwork-index="lightboxArtworkIndex"
      :lightbox-artworks="filteredArtworks"
      @close="closeLightbox"
      @prev="goToPrevSlide"
      @next="goToNextSlide"
    />
  </section>
</template>

<style scoped>
.artwork-filter {
  position: relative;
  width: fit-content;
  margin-top: 1.5rem;
  margin-inline: auto;
  padding: 1rem 0.75rem 0.5rem;
  border: 0.0625rem dashed;
  border-radius: 1rem;
  background-color: var(--green-200);
}
.artwork-filter__heading {
  position: absolute;
  top: -0.75rem;
  left: 0.75rem;
  padding: 0.125em 0.5em;
  border-radius: 1em;
  background-color: var(--green-700);
  color: var(--green-200);
  font-size: 1rem;
}
.artwork-filter__body {
  display: grid;
  justify-items: start;
  gap: 0.125rem 1rem;
}
.artwork-filter__label {
  font-weight: bold;
}
.artwork-filter__inline-list {
  display: flex;
  gap: 0.5em;
  padding: 0;
  margin: 0;
  list-style-type: none;
}
.artwork-filter__select {
  display: block;
  height: 1.25rem;
}
.artwork-filter__bottom-row {
  display: flex;
}
.artwork-filter__result-count-text {
  padding-inline: 0.5rem;
  font-size: 0.875rem;
}
.artwork-filter__reset-button {
  margin-left: auto;
  padding-inline: 0.5rem;
  border-radius: 0.25rem;
  font-size: 0.875rem;
  transition: background-color 0.4s, color 0.4s;
}
.artwork-filter__reset-button:is(:hover, :focus-visible) {
  background-color: var(--blue-600);
  color: var(--blue-200);
}
.artwork-catalogue {
  display: grid;
  grid-template-columns: repeat(auto-fit, 9rem);
  justify-content: center;
  gap: 0.25rem;
  margin-top: 1rem;
}
.artwork-catalogue__empty-message {
  grid-column: 1 / -1;
  margin-block: 1rem;
  font-weight: bold;
  text-align: center;
}
@media (min-width: 36rem) {
  .artwork-filter__body {
    grid-template-columns: repeat(2, auto);
  }
}
</style>
