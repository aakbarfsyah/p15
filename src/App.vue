<script setup>
import { ref, onMounted } from "vue";

const characters = ref([]);
const loading = ref(true);
const error = ref(null);

// Menggunakan data lokal shinobi agar aman dari error jaringan / failed to fetch
const fetchCharacters = async () => {
  loading.value = true;
  try {
    // Simulasi jeda loading agar terasa seperti fetch API sungguhan
    await new Promise((resolve) => setTimeout(resolve, 800));

    characters.value = [
      {
        id: 1,
        name: "Naruto Uzumaki",
        jutsu: ["Rasengan", "Shadow Clone Technique", "Sage Mode"],
        uniqueTraits: ["Jinchuriki", "Hokage Ketujuh"],
        description:
          "Ninja dari Desa Konohagakure yang bercita-cita menjadi Hokage dan membawa kedamaian bagi dunia shinobi.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/d/d6/Naruto_Part_I.png",
        ],
      },
      {
        id: 2,
        name: "Sasuke Uchiha",
        jutsu: ["Chidori", "Amaterasu", "Susanoo"],
        uniqueTraits: ["Klan Uchiha", "Sharinggan", "Rinnegan"],
        description:
          "Seorang jenius dari Klan Uchiha yang mendedikasikan hidupnya untuk melindungi Konoha dari bayang-bayang.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/2/21/Sasuke_Part_1.png",
        ],
      },
      {
        id: 3,
        name: "Kakashi Hatake",
        jutsu: ["Lightning Blade", "Kamui", "Thousand Years of Death"],
        uniqueTraits: ["Ninja Peniru", "Hokage Keenam"],
        description:
          "Kapten Tim 7 yang terkenal dengan Sharingan di mata kirinya serta keahliannya meniru ribuan jursu.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/2/27/Kakashi_Hatake.png",
        ],
      },
      {
        id: 4,
        name: "Sakura Haruno",
        jutsu: ["Cherry Blossom Impact", "Mitotic Regeneration"],
        uniqueTraits: ["Medical Ninja", "Kunoichi Hebat"],
        description:
          "Ninja medis tercerdas dari Tim 7 yang memiliki kekuatan fisik luar biasa berkat kontrol chakra yang sempurna.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/6/64/Sakura_Part_1.png",
        ],
      },
      {
        id: 5,
        name: "Hinata Hyuga",
        jutsu: ["Gentle Fist", "Eight Trigrams Sixty-Four Palms"],
        uniqueTraits: ["Klan Hyuga", "Byakugan"],
        description:
          "Kunoichi dari Klan Hyuga yang memiliki mata Byakugan dan tekad kuat untuk tidak pernah menarik kata-katanya.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/9/97/Hinata_Part_I.png",
        ],
      },
      {
        id: 6,
        name: "Shikamaru Nara",
        jutsu: ["Shadow Imitation Technique", "Shadow Strangle"],
        uniqueTraits: ["Genius Tactician", "Klan Nara"],
        description:
          "Ninja dengan IQ tinggi yang selalu mengandalkan strategi jenius dalam menghadapi berbagai situasi pertempuran.",
        images: [
          "https://static.wikia.nocookie.net/naruto/images/5/54/Shikamaru_Nara.png",
        ],
      },
    ];
  } catch (err) {
    error.value = "Gagal memuat data karakter.";
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchCharacters();
});
</script>

<template>
  <div class="naruto-container">
    <!-- Header -->
    <header class="header">
      <div class="header-content">
        <h1>Naruto Characterpedia</h1>
        <p>Temukan Ninja Favoritmu dari Dunia Shinobi!</p>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div v-if="loading" class="status-message">
        <div class="spinner"></div>
        <p>Sedang mengumpulkan data dari Konoha...</p>
      </div>

      <div v-else-if="error" class="status-message error">
        <p>{{ error }}</p>
      </div>

      <div v-else class="grid-container">
        <div v-for="char in characters" :key="char.id" class="card">
          <div class="card-image-container">
            <img
              :src="char.images[0]"
              :alt="char.name"
              class="character-image"
            />
          </div>
          <div class="card-details">
            <h3>{{ char.name }}</h3>
            <p class="affiliation">{{ char.jutsu[0] }}</p>
            <div class="tags">
              <span
                v-for="(tag, index) in char.uniqueTraits"
                :key="index"
                class="tag"
              >
                {{ tag }}
              </span>
            </div>
            <p class="description">{{ char.description }}</p>
            <button class="detail-btn">Lihat Detail</button>
          </div>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <p>&copy; 2026 - Proyek Shinobi - Didukung oleh Vue 3</p>
    </footer>
  </div>
</template>

<style>
:root {
  --konoha-orange: #ff7e5f;
  --konoha-dark-orange: #e66f55;
  --naruto-bg: #f5f0e6;
  --text-dark: #333;
  --shinobi-grey: #9ca3af;
}

body {
  font-family: "Poppins", sans-serif;
  margin: 0;
  background-color: var(--naruto-bg);
  color: var(--text-dark);
}

.naruto-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  background: linear-gradient(135deg, var(--konoha-orange) 0%, #ff9966 100%);
  color: white;
  padding: 30px 20px;
  text-align: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  border-bottom: 5px solid #b95038;
}

.header-content {
  max-width: 900px;
  margin: 0 auto;
}

.header h1 {
  font-size: 2.5rem;
  margin: 0 0 10px 0;
  text-transform: uppercase;
  font-weight: 900;
  text-shadow: 2px 2px #b95038;
}

.main-content {
  flex: 1;
  padding: 40px 20px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 30px;
}

.card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
  border: 2px solid #e5e7eb;
}

.card:hover {
  transform: translateY(-8px);
  border-color: var(--konoha-orange);
}

.card-image-container {
  height: 220px;
  background-color: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.character-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  padding: 10px;
  background: #fff;
}

.card-details {
  padding: 20px;
}

.card-details h3 {
  margin: 0 0 5px 0;
  font-size: 1.4rem;
  color: var(--text-dark);
}

.affiliation {
  color: var(--konoha-dark-orange);
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 10px;
}

.tags {
  margin-bottom: 15px;
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.tag {
  background-color: #edf2f7;
  color: #4a5568;
  padding: 3px 8px;
  border-radius: 9999px;
  font-size: 0.7rem;
  font-weight: 500;
}

.description {
  font-size: 0.9rem;
  color: #6b7280;
  margin-bottom: 20px;
  line-height: 1.5;
}

.detail-btn {
  width: 100%;
  background-color: var(--konoha-orange);
  color: white;
  border: none;
  padding: 10px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.detail-btn:hover {
  background-color: var(--konoha-dark-orange);
}

.footer {
  background-color: #1f2937;
  color: var(--shinobi-grey);
  text-align: center;
  padding: 20px;
  font-size: 0.9rem;
}

.status-message {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 300px;
  color: var(--shinobi-grey);
}

.spinner {
  border: 4px solid #f3f3f3;
  border-top: 4px solid var(--konoha-orange);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
  margin-bottom: 15px;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}
</style>
