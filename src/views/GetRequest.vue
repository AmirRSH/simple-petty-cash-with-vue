<script setup>
import RequestBox from "../components/RequestBox.vue";
import { onMounted, ref } from 'vue'

const requestList =ref([])

onMounted(async ()=>{
  const res = await fetch('http://localhost:3000/request')
  const requestData = await res.json()
  requestList.value =  requestData.filter(items => items.status==='pending')
})  

const removedRequestById =(id)=>{
  requestList.value = requestList.value.filter(r => r.id !==id)
}

</script>


<template>
  <div v-for="request in requestList"
     :key="request.id">
     
    <RequestBox
     :requestData="request"
     @removed = "removedRequestById"
     />
  </div>


</template>

