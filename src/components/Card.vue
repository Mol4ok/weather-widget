<template>
  <div class="card">
    <div class="top">
      <div>{{ name }}, {{ sys.country }}</div>
      <img :src="`https://openweathermap.org/img/wn/${weather[0].icon}@2x.png`" alt="">
      <div class="temp">{{parseInt(main.temp)}}&#8451;</div>
    </div>
    <div class="content">
      <div class="icons">
        <div>
          <img :src="sunriseIcon" />
          <span>{{time.sunrise}}</span>
        </div>
        <div>
          <img :src="sunsetIcon" />
          <span>{{time.sunset}}</span>
        </div>
        <div>
          <img :src="windyIcon" />
          <span>{{wind.speed}} m/s</span>
        </div>
        <div>
          <img :src="scaleIcon" />
          <span>{{main.pressure}} hPa</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import windyIcon from '@/assets/windy.svg'
import scaleIcon from '@/assets/scale.svg'
import sunsetIcon from '@/assets/sunset.svg'
import sunriseIcon from '@/assets/sunrise.svg'

const {name, main, weather, sys, timezone, wind} = defineProps(['name', 'weather', 'main', 'sys', 'timezone', 
  'wind'
])

function setTwoDigits(digits) {
  return `0${digits}`.slice(-2)
}

const time = computed(() => {
  const currentDate = new Date()
  const currentTZ = timezone + new Date().getTimezoneOffset() * 60
  const sunrise = new Date((sys.sunrise - currentTZ) * 1000)
  const sunset = new Date((sys.sunset - currentTZ) * 1000)

  const months = [
  'January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December'
  ];
  
  return {
    sunset: `${setTwoDigits(sunset.getHours())}:${setTwoDigits(sunset.getMinutes())}`,
    sunrise: `${setTwoDigits(sunrise.getHours())}:${setTwoDigits(sunrise.getMinutes())}`,
    day: `${currentDate.getDate()} ${months[currentDate.getMonth()]}`
  }
})
</script>

<style lang="scss" scoped>
.card {
  padding: 10px;
  border: 5px solid rgb(212, 212, 212);
  width: 250px;
  height: 300px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;

  .top {
    display: flex;
    align-items: center;
    column-gap: 20px;
    border: 1px solid #000;
    flex-wrap: wrap;

    div:first-child {
      width: 100%;
      padding: 5px 20px 5px;
      font-weight: bold;
      background-color: #7f7fc3;
      color: #fff;
    }
  }

  .temp {
    font-size: 40px;
    font-weight: 500;
  }
  
  .content {
    display: flex;
    flex-direction: column;
    font-weight: bold;
    background-color: #ccc;
    padding: 10px;

    .icons {
      flex: 1;
      text-decoration: underline;
      display: grid;
      width: 100%;
      gap: 5px;
      grid-template: 1fr / auto auto;
      justify-content: space-between;

      & > div {
        display: flex;
        align-items: center;
        gap: 10px;
      }

      img {
        display: inline-block;
        width: 25px;
      }
    }

    .line {
      flex: 1;
      text-decoration: underline;
      display: flex;
      width: 100%;
      justify-content: space-between;
    }
  }
}
</style>