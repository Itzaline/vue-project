<template>
  <p>Wanna see a magic trick?</p>
  <button type="button" @click="itDoesntMatter()" >Yes</button>
  <button type="button" @click="itDoesntMatter()" >No</button>
  <p>{{ ans }}</p>

  <div class = "stack">
    <img class = "overlay" v-if="showImg" :src="boomGif" alt="взрыв" />
    <img class = "bg" v-if="showImg2" :src="dvarfGif" alt="Хоба" />
  </div>
  <br> </br>

  <p>Введите данные персонажа:</p>
  <input type ="name" v-model="name" placeholder="Имя"></input>
  <input type ="type" v-model="type" placeholder="Тип"></input>
  <input type ="rank" v-model="rank" placeholder="Ранг"></input>
  <input type ="fraction" v-model="fraction" placeholder="Фракция"></input>

  <button @click="saveData()"> Добавить </button>
  
</template>

<script>
import boomGif from '@/assets/boom.gif';
import dvarfGif from '@/assets/6stf.gif';

export default {
  data() {
    return {
      ans: '',
      showImg: false,
      showImg2: false,
      boomGif,
      dvarfGif,

      zzzChars: [],
      name: '',
      type: '',
      rank: '',
      fraction: ''
    }
  },
  methods: {
    itDoesntMatter () {
      // Clear previous timeouts if any
      this.ans = 'good';
      this.showImg = false;
      setTimeout(() => { this.ans = 'Abracadabra!'; }, 1000);
      setTimeout(() => { this.showImg = true; }, 2000);
      setTimeout(() => { this.showImg = false; }, 3500);
      setTimeout(() => { this.showImg2 = true; }, 2900);
    },
    saveData () {
      this.zzzChars.push({
        name: this.name,
        type: this.type,
        rank: this.rank,
        fraction: this.fraction
      });

    }
  }
};
</script>



<style scoped>
h1 {
  color: rgb(87, 105, 21);
  font-weight: lighter;
}
p {
  font-family: verdana;
  font-weight: bold;
  color: blue
}

.stack {
  position: relative;
  width: 20rem;
  padding-bottom: 20rem; 
  margin-bottom: 2rem;
}

.bg      { 
  display: block; 
  position: absolute;
  top: 2rem;
  left: 1.5rem;
}           /* фон */
.overlay {
  position: absolute;
  width: 20rem;
  z-index: 2;
}

</style>
