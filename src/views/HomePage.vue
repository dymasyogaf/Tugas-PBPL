<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>Prakiraan Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      <div v-if="loading" class="loading-container">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Memuat data cuaca...</p>
      </div>

      <div v-else-if="error" class="error-container">
        <ion-icon :icon="alertCircleOutline" class="error-icon"></ion-icon>
        <p class="error-message">Gagal memuat data cuaca. Silakan coba lagi.</p>
        <ion-button @click="fetchWeatherData" fill="outline" color="primary">
          Coba Lagi
        </ion-button>
      </div>

      <div v-else>
        <h2 class="subtitle">10 Data Prakiraan Cuaca Pertama</h2>

        <table class="weather-table">
          <thead>
            <tr>
              <th>Waktu Pengukuran (Time)</th>
              <th>Suhu (Temperature)</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in weatherData" :key="index">
              <td class="time-value">{{ formatDateTime(item.time) }}</td>
              <td class="temp-value">{{ item.temperature }}°C</td>
            </tr>
          </tbody>
        </table>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup>
  import { ref, onMounted } from 'vue';
  import axios from 'axios';
  import {
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonSpinner,
    IonButton,
    IonIcon
  } from '@ionic/vue';
  import { alertCircleOutline } from 'ionicons/icons';

  // State reaktif
  const weatherData = ref([]);
  const loading = ref(true);
  const error = ref(false);

  // URL API dari soal tugas
  const apiUrl = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';

  // Fungsi untuk mengambil data dari API
  const fetchWeatherData = async () => {
    loading.value = true;
    error.value = false;
    try {
      const response = await axios.get(apiUrl);
      const times = response.data.hourly.time;
      const temperatures = response.data.hourly.temperature_2m;

      // Ambil 10 data pertama menggunakan fungsi .slice(0, 10)
      const limitedTimes = times.slice(0, 10);
      const limitedTemps = temperatures.slice(0, 10);

      // Gabungkan array time dan temperature menjadi array of object agar mudah di-loop di tabel
      weatherData.value = limitedTimes.map((time, index) => {
        return {
          time: time,
          temperature: limitedTemps[index]
        };
      });
    } catch (err) {
      console.error("Gagal mengambil data cuaca:", err);
      error.value = true;
    } finally {
      loading.value = false;
    }
  };

  // Format tampilan waktu dari ISO string menjadi format lokal yang mudah dibaca
  const formatDateTime = (isoString) => {
    const date = new Date(isoString);
    return date.toLocaleString('id-ID', {
      day: '2-digit',
      month: 'short',
      hour: '2-digit',
      minute: '2-digit'
    }) + ' WIB';
  };

  // Jalankan fungsi fetch ketika komponen dipasang (mounted)
  onMounted(() => {
    fetchWeatherData();
  });
</script>

<style scoped>
  /* Styling Loading Container */
  .loading-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 200px;
  }

  .loading-container p {
    margin-top: 10px;
    color: #666;
    font-size: 1rem;
  }

  /* Styling Error Container */
  .error-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 200px;
    text-align: center;
  }

  .error-icon {
    font-size: 48px;
    color: #e74c3c;
    margin-bottom: 12px;
  }

  .error-message {
    color: #e74c3c;
    font-size: 1.1rem;
    font-weight: 500;
    margin-bottom: 16px;
  }

  /* Styling Judul Konten */
  .subtitle {
    font-size: 1.3rem;
    font-weight: 700;
    color: #ffffff;
    background-color: var(--ion-color-primary);
    margin-bottom: 16px;
    padding: 10px 16px;
    border-radius: 6px;
  }

  /* Styling Tabel agar bersih dan responsif */
  .weather-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
    background-color: #ffffff;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
    overflow: hidden;
  }

  .weather-table th,
  .weather-table td {
    padding: 14px 16px;
    text-align: left;
    font-size: 0.95rem;
  }

  .weather-table th {
    background-color: var(--ion-color-primary);
    color: #ffffff;
    font-weight: 600;
    font-size: 0.95rem;
    letter-spacing: 0.3px;
  }

  .weather-table tr {
    border-bottom: 1px solid #e0e0e0;
  }

  .weather-table tr:last-child {
    border-bottom: none;
  }

  .weather-table tr:nth-child(even) {
    background-color: #f5f7fa;
  }

  .weather-table tr:hover {
    background-color: #eef2f7;
  }

  .time-value {
    color: #000000;
    font-weight: 500;
  }

  .temp-value {
    font-weight: bold;
    color: #e74c3c;
    font-size: 1rem;
  }
</style>