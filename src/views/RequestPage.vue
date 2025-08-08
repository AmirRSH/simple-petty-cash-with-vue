<script setup>
import { onMounted, ref } from 'vue'
import PreRequest from '../components/PreRequest.vue'


const userList = ref([])
const selectedUser = ref('')
const amountMoney = ref('')
const reason = ref([])

onMounted(async ()=>{
  const res =await fetch('http://localhost:3000/users')
  const userData =await  res.json()
  userList.value = await userData
})


const handleSubmit =async (e)=>{
  e.preventDefault()

  if(!selectedUser.value){
    alert('Please Select a User')
    return
  }
  if(!amountMoney.value){
    return alert('Fill the Amount field correct')
  }

  const newRequest = {
    name: selectedUser.value.name,
    userId: selectedUser.value.userId,
    amount: +amountMoney.value,
    reason: reason.value,
    status: "pending",
    date : new Date().toISOString()
  }
  const res = await fetch('http://localhost:3000/request',{
    method:'POST',
    headers:{'content-type':'application/json'},
    body: JSON.stringify(newRequest)
  })
  if(res.ok){
    alert('Request send successful')
    selectedUser.value =''
    amountMoney.value = ''
    reason.value = ''
    
    
  }else{
    alert('fail sending')
  }


}



</script>

<template>

  <div>
  <form @submit="handleSubmit" class="flex flex-col mx-auto w-3/5 bg-[#e6e6fa] shadow-md p-4 rounded-xl">

    <h1 class=" text-xl font-bold mb-4">Petty Cash Request</h1>  
    <!-- choose User -->   
    <div class="flex gap-10">
      <v-autocomplete 
      v-model="selectedUser"
      :items="userList"
      item-title="name"
      return-object
      label="User"
      placeholder="select User"
      autocomplete="off"
      />     
    <v-select
      label="ID"
      v-model="selectedUser"
      item-title="userId"
      :items="userList"
      readonly
      />

    </div>

    <!-- Amount of petty cash -->
    <div>
      <v-text-field 
      v-model="amountMoney"
      label="Amount"
      type="Number"
      placeholder="How Much"
      autocomplete="off"
      />     
    </div>

    
    <!-- Reason of Request -->
    <div >
      <v-textarea
      v-model="reason"
      label="Reson"
      placeholder="describe the Reason"
      rows="3"
      
      />          
    </div>    
  
    <!-- Submit btn -->
    <div>
      <button type="submit" class="bg-[#D9A299] w-1/3 h-10 rounded-xl transition-all duration-200 hover:bg-[#dd7a64]">Send Request</button>
    </div>


    </form>
  </div>
  
  <!-- request history -->
    <div >
    <PreRequest :selectedUser="selectedUser" />
    </div>

</template>
