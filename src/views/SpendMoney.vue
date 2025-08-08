
<script setup>
    import { computed, onMounted, ref } from 'vue'
    
    // import { useRules } from 'vuetify/labs/rules'
    // const rules = useRules()
    // async function submit (event) {
    // await event
    // }
    
    
    const userList = ref([])
    const selectedUser = ref(null)
    const amount = ref('')

    // const requiredRule = value => !!value || 'این فیلد اجباری است'


    onMounted(async ()=>{
    const res =await fetch('http://localhost:3000/users')
    const userData =await  res.json()
    userList.value = await userData
})
    const remainingMoney = computed(()=>{
    if(!selectedUser.value) return null
    return   +selectedUser.value.totalApprovedAmount - +selectedUser.value.totalSpend
})


const handleSubmit = async (e)=>{
    e.preventDefault()
    if (!selectedUser.value) {
    return
    }
    if(amount.value > remainingMoney.value){
        return
    }

    const newSpend = +selectedUser.value.totalSpend + +amount.value

    await fetch(`http://localhost:3000/users/${selectedUser.value.id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ totalSpend: newSpend })
    })

  selectedUser.value.totalSpend = newSpend
  amount.value = ''
}

</script>

<template>
    <div class="bg">
        <v-form @submit="handleSubmit" class="flex flex-col -center w-2/3 mx-auto bg-[#e6e6fa] shadow-md p-4 rounded-xl">
            <h1>Spend Yor Money</h1>
            <div class="flex gap-5">
                <v-autocomplete 
                v-model="selectedUser"
                :items="userList"
                item-title="name"
                label="User"
                return-object
                placeholder="select User"
                :rules="[v => !!v || 'Choose a User']" />  
                 
                <v-select
                v-model="selectedUser"
                :items="userList"
                item-title="userId"
                label="ID"
                readonly
                />
            </div>
            <div class="flex gap-5">
                <v-select
                label="Total Budget "
                v-model="selectedUser"
                :items="userList"

                item-title="totalApprovedAmount"
                readonly
                />
                <v-select
                label="Amount spent"
                v-model="selectedUser"
                :items="userList"
                item-title="totalSpend"
                readonly
                />
                 <v-text-field
                 label="Remaining Balance"
                 :model-value="remainingMoney"
                 readonly
                />
            </div>
            <div>
                <v-text-field 
                label="Amount"
                v-model="amount"
                type="Number"
                placeholder="How Much"
                :rules="[v => !!v || 'Enter a correct Amount',
                v => v <=remainingMoney || 'Enter a Amount lower' ]" />   
            </div>            
            <div>
                <button type="submit" class="bg-[#D9A299] w-1/3 h-10 rounded-xl transition-all duration-200 hover:bg-[#dd7a64]">Spend</button>
            </div>
        </v-form>
    </div>
</template>

