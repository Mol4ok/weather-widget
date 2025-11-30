<template>
  <SettingsBtn :is-active="isSettings" @click="toggleSettings">
  </SettingsBtn>
  <template v-if="!isSettings">
    <div v-if="loading">loading</div>
    <template v-else>
      <div class="cities" v-if="citiesDict">
        <Card v-for="city in Object.keys(citiesDict)" :key="city" v-bind="citiesDict[city][0]" />
      </div>
    </template>
  </template>
  <template v-else>
    <input class="input" placeholder="City" v-model.trim="name" @keypress.enter="addCity" />
    
    <div class="list">
      <div :class="['item', {'item__active': hoverIndex === index}]" draggable="true" @drop.prevent="dropHandler" @dragstart="startIndex = index" @dragleave.prevent="hoverIndex = null" @dragover.prevent="dragOver(index)" v-for="( city, index ) in cities" :key="city">
        <span>
          <img :src="dragIcon" alt="">
        </span>
        <div class="name">
          {{ city }}
        </div>
        <span @click="deleteCity(index)">
          <img :src="deleteIcon" alt="">
        </span> 
      </div>
    </div>
  </template>
</template>

<script setup>
import { onMounted, ref } from 'vue';
import Card from '@/components/Card.vue'
import SettingsBtn from './SettingsBtn.vue'
import deleteIcon from '@/assets/delete.svg'
import dragIcon from '@/assets/drag.svg'

onMounted(() => {
  if (localStorage.getItem('cities-list') && JSON.parse(localStorage.getItem('cities-list')).length) {
    cities.value = JSON.parse(localStorage.getItem('cities-list'))
    getCitiesInfo()
  } else {
    getByGeo()
  }
})

const cities = ref([])

const isSettings = ref(false)

const loading = ref(false)

const name = ref('')

const citiesDict = ref(null)

const hoverIndex = ref(null)

const startIndex = ref(null)

async function addCity() {
  if (cities.value.includes(name.value)) {
    alert(`${name.value} already in the list`)
    return
  }

  const res = await getCity(name.value)
  if (res.cod === '404') {
    alert(`There is no such city as ${name.value}`)
    return
  }

  cities.value.unshift(`${name.value[0].toUpperCase()}${name.value.slice(1)}`)
  name.value = ''
  localStorage.setItem('cities-list', JSON.stringify(cities.value))

}

function deleteCity(index) {
  cities.value.splice(index, 1)
  localStorage.setItem('cities-list', JSON.stringify(cities.value))
}

function toggleSettings() {
  if (isSettings.value && cities.value.length) {
    getCitiesInfo()
  }
  
  isSettings.value = !isSettings.value
}

function getCity(city) {
 return fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=0737f5e5ded9f0920d8a1fd8b7d8512f&units=metric`).then(response => response.json()) 
}

async function getCitiesInfo() {
  loading.value = true
  try {
    const promises = cities.value.map(async (city) => await getCity(city))
    const res = await Promise.all(promises)
    citiesDict.value = Object.groupBy(res, ({name}) => name)
  } finally {
    loading.value =false
  }
}

function getByGeo() {
  loading.value = true
  try {
    navigator.geolocation.getCurrentPosition(async (position) => {
    let lat = position.coords.latitude.toFixed(2);
    let long = position.coords.longitude.toFixed(2);
    const res = await fetch(`https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${long}&appid=0737f5e5ded9f0920d8a1fd8b7d8512f&units=metric`).then(response => response.json())
    cities.value = [res.name]
    citiesDict.value = Object.groupBy([res], ({name}) => name)
  });
  } finally {
    loading.value =false
  }
}

function dragOver(index) {
  hoverIndex.value = index;
}

function dropHandler() {
  const hoverVal = cities.value[hoverIndex.value]
  const startVal = cities.value[startIndex.value]
  cities.value[hoverIndex.value] = startVal
  cities.value[startIndex.value] = hoverVal
  startIndex.value = null;
  hoverIndex.value = null;
  localStorage.setItem('cities-list', JSON.stringify(cities.value))
}

</script>

<style lang="scss" scoped>
.cities {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.input {
  display: block;
  width: 228px;
  height: 40px;
  padding: 5px 10px;
  font-size: 20px;
}

.list {
  display: flex;
  flex-direction: column;
  padding: 20px 0;

  .item {
    padding: 10px 10px 10px 40px;
    border: 1px solid #000;
    width: 200px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: relative;
    font-size: 18px;

    .name {
      width: 80%;
      overflow: hidden;
      white-space: nowrap;
      text-overflow: ellipsis;
    }

    &__active {
      background-color: #ccc;
    }

    span {
      line-height: 0;
    }

    span:first-child {
      position: absolute;
      left: 5px;
      top: 50%;
      min-width: 30px;
      min-height: 30px;
      cursor: pointer;
      transform: translateY(-50%);
    }

    span:last-child {
      display: inline-block;
      min-width: 30px;
      min-height: 30px;
      cursor: pointer;
    }
  }
}
</style>