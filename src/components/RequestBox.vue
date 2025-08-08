<script setup>
const props = defineProps({
    requestData: Object
    })
const emit = defineEmits(['removed'])


const approvedReq = async()=>{
    await fetch(`http://localhost:3000/request/${props.requestData.id}`,{
        method:'PATCH',
        headers:{'content-type':'application/json'},
        body: JSON.stringify({status:'approved'})
    })
    
    const response = await fetch(`http://localhost:3000/users`)
    const users = await response.json()
    const userId = users.find(item => item.userId === props.requestData.userId) 

    const res = await fetch(`http://localhost:3000/users/${userId.id}`)
    const userData = await res.json()
    // const dataUser = userData[0]
    const newAmount = +userData.totalApprovedAmount + +props.requestData.amount

    await fetch(`http://localhost:3000/users/${userId.id}`,{
        method:'PATCH',
        headers:{'content-type':'application/json'},
        body: JSON.stringify({totalApprovedAmount:newAmount})
    })
    
    emit('removed',props.requestData.id)
}

const rejectReq = async()=>{
    await fetch(`http://localhost:3000/request/${props.requestData.id}`,{
        method:'PATCH',
        headers:{'content-type':'application/json'},
        body: JSON.stringify({status:'reject'})
    })
    emit('removed',props.requestData.id)
}

</script>



<template>
    
    <div class="flex flex-col w-4/5 h-44 bg-[#e6e6fa] shadow-md p-4 rounded-xl mx-auto my-5">
        <div class="flex justify-between mx-5 my-1">
            <div class="flex w-2/6 gap-2">
                <div>
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 20.118a7.5 7.5 0 0 1 14.998 0A17.933 17.933 0 0 1 12 21.75c-2.676 0-5.216-.584-7.499-1.632Z" />
                    </svg>                    
                </div>
            <h2>{{requestData.name}}</h2>
        </div>
        <div class="flex w-3/6 gap-2">
            <div >
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7.5 8.25h9m-9 3H12m-9.75 1.51c0 1.6 1.123 2.994 2.707 3.227 1.129.166 2.27.293 3.423.379.35.026.67.21.865.501L12 21l2.755-4.133a1.14 1.14 0 0 1 .865-.501 48.172 48.172 0 0 0 3.423-.379c1.584-.233 2.707-1.626 2.707-3.228V6.741c0-1.602-1.123-2.995-2.707-3.228A48.394 48.394 0 0 0 12 3c-2.392 0-4.744.175-7.043.513C3.373 3.746 2.25 5.14 2.25 6.741v6.018Z" />
                </svg>
            </div>
            <p>{{requestData.reason}}</p>
        </div>
        <div class="flex gap-2 w-1/6">
            <div >
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18.75a60.07 60.07 0 0 1 15.797 2.101c.727.198 1.453-.342 1.453-1.096V18.75M3.75 4.5v.75A.75.75 0 0 1 3 6h-.75m0 0v-.375c0-.621.504-1.125 1.125-1.125H20.25M2.25 6v9m18-10.5v.75c0 .414.336.75.75.75h.75m-1.5-1.5h.375c.621 0 1.125.504 1.125 1.125v9.75c0 .621-.504 1.125-1.125 1.125h-.375m1.5-1.5H21a.75.75 0 0 0-.75.75v.75m0 0H3.75m0 0h-.375a1.125 1.125 0 0 1-1.125-1.125V15m1.5 1.5v-.75A.75.75 0 0 0 3 15h-.75M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Zm3 0h.008v.008H18V10.5Zm-12 0h.008v.008H6V10.5Z" />
                </svg>
            </div>
            <div class="AmountPlace">{{requestData.amount}}</div>
        </div>
    </div>

    <div class="flex justify-between mx-5 mt-5">
        <div class="flex w-1/3 gap-2">
            <div>
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 9h3.75M15 12h3.75M15 15h3.75M4.5 19.5h15a2.25 2.25 0 0 0 2.25-2.25V6.75A2.25 2.25 0 0 0 19.5 4.5h-15a2.25 2.25 0 0 0-2.25 2.25v10.5A2.25 2.25 0 0 0 4.5 19.5Zm6-10.125a1.875 1.875 0 1 1-3.75 0 1.875 1.875 0 0 1 3.75 0Zm1.294 6.336a6.721 6.721 0 0 1-3.17.789 6.721 6.721 0 0 1-3.168-.789 3.376 3.376 0 0 1 6.338 0Z" />
                </svg>
            </div>
            <div>{{requestData.userId}}</div>
        </div>
        <div class="flex w-2/3 gap-2">
            <div>
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 0 1 2.25-2.25h13.5A2.25 2.25 0 0 1 21 7.5v11.25m-18 0A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75m-18 0v-7.5A2.25 2.25 0 0 1 5.25 9h13.5A2.25 2.25 0 0 1 21 11.25v7.5m-9-6h.008v.008H12v-.008ZM12 15h.008v.008H12V15Zm0 2.25h.008v.008H12v-.008ZM9.75 15h.008v.008H9.75V15Zm0 2.25h.008v.008H9.75v-.008ZM7.5 15h.008v.008H7.5V15Zm0 2.25h.008v.008H7.5v-.008Zm6.75-4.5h.008v.008h-.008v-.008Zm0 2.25h.008v.008h-.008V15Zm0 2.25h.008v.008h-.008v-.008Zm2.25-4.5h.008v.008H16.5v-.008Zm0 2.25h.008v.008H16.5V15Z" />
                </svg>
            </div>
            <div class="flex text-sm items-center">{{requestData.date}}</div>
        </div>
    </div>
    <div class="ARbutton flex justify-center m-5 gap-5">
        <div>
            <button @click="approvedReq" class="bg-[#89ddbb]  w-36 h-10 rounded-xl transition-all duration-200 hover:bg-[#72bd9f]">accept</button>
        </div>
        <div>
            <button @click="rejectReq" class="bg-[#D9A299] w-36 h-10 rounded-xl transition-all duration-200 hover:bg-[#dd7a64]">reject</button>
        </div>
    </div>
  </div>                
               
</template>
