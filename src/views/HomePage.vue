<!--Nama : Raihan Akbar-->
<!--Prodi : Sistem Infornasi-->


<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tugas 3 Crypto</ion-title>
        <ion-buttons class="tombol" slot="end">
          <ion-button class="teks" @click="load">
            Refresh
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content ref="isiData">
      <ion-card v-for="coin in coins" :key="coin.id">
        <ion-card-content>
          <div class="bagianKategori">
            <strong class="rank">
              Rank
            </strong>
            <strong class="nama">
              {{ coin.name }}
            </strong>
            <strong class="usd">
              USD
            </strong>
          </div>

          <div class="bagianData">
            <span class="rank">
              {{ coin.rank }}
            </span>
            <span class="nama">
              {{ coin.symbol }}
            </span>
            <span class="usd">
              {{ coin.price_usd }}
            </span>
          </div>
        </ion-card-content>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { 
  IonButton,
  IonButtons,
  IonCard,
  IonCardContent,
  IonContent, 
  IonHeader, 
  IonPage, 
  IonTitle, 
  IonToolbar }
   from '@ionic/vue';

   interface Coin {
    id: string
    rank: string
    name: string
    symbol: string
    price_usd: string
   }

   import { ref, onMounted, nextTick } from 'vue';
   import axios from 'axios'

   const coins = ref<Coin[]>([])

   const isiData = ref()

   const load = async () => {
    try {
      const response = await axios.get(
        'https://api.coinlore.net/api/tickers/'
      )
      coins.value = response.data.data
      await nextTick()

      isiData.value?.$el.scrollToTop(500)
    }

    catch(error) {
      console.log(error)
    }
   }

   onMounted(() => {
    load()
   })
</script>

<style scoped>


.bagianKategori,
.bagianData {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.tesk {
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
}

.bagianKategori {
  font-weight: bold;
  padding-bottom: 8px;
  color: rgb(255, 255, 255);
}

.bagianData {
  color: rgb(255, 255, 255);
  padding-top: 8px;
  font-size: 30px;
}

.rank {
  width: 20%;
  text-align: left;
}

.nama {
  width: 50%;
  text-align: left;
  padding-left: 30px;
}

.usd {
  width: 30%;
  text-align: right;
  color: rgb(13, 200, 0);
}

.usd:hover {
  color: aliceblue;
}

.tombol {
  color: rgb(255, 255, 255);
  padding: 5px;
  margin: 10px;
  border-radius: 10px;
  border: solid rgb(255, 255, 255) 2px;
  background-color: rgb(41, 40, 40);
}

.tombol:hover {
  background-color: rgb(13, 200, 0);
}

</style>
