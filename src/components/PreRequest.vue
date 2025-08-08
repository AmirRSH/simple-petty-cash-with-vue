
<script setup>
import { onMounted, ref, watch } from 'vue'

const props = defineProps({
    selectedUser: Object
})
const requests = ref([])

watch(() => props.selectedUser, async(newUser)=>{
    if(newUser && newUser.userId){
    const res = await fetch ('http://localhost:3000/request')
    const allRequest = await res.json()
    const selectedRequest = allRequest.filter(userReq => userReq.userId===newUser.userId)
    requests.value = selectedRequest
    }
    

})

</script>

<template>
    <div v-for="req in requests" :key="req.id">
        <div class="flex items-center justify-between w-3/4 h-16 bg-gray-200 mx-auto my-6 rounded shadow-md px-3">
            <div class="w-1/5 flex justify-start gap-2">
                <div >
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z" />
                    </svg>
                </div>
                <div>
                    {{req.reason}}
                </div>
                
            </div>
            <div class="w-1/5 flex justify-start gap-2">
                <div>
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18.75a60.07 60.07 0 0 1 15.797 2.101c.727.198 1.453-.342 1.453-1.096V18.75M3.75 4.5v.75A.75.75 0 0 1 3 6h-.75m0 0v-.375c0-.621.504-1.125 1.125-1.125H20.25M2.25 6v9m18-10.5v.75c0 .414.336.75.75.75h.75m-1.5-1.5h.375c.621 0 1.125.504 1.125 1.125v9.75c0 .621-.504 1.125-1.125 1.125h-.375m1.5-1.5H21a.75.75 0 0 0-.75.75v.75m0 0H3.75m0 0h-.375a1.125 1.125 0 0 1-1.125-1.125V15m1.5 1.5v-.75A.75.75 0 0 0 3 15h-.75M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Zm3 0h.008v.008H18V10.5Zm-12 0h.008v.008H6V10.5Z" />
                    </svg>
                </div>
                <div>
                    {{req.amount}}
                </div>
            </div>
            <div class="w-2/5 flex justify-start gap-2">
                <div>
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z" />
                    </svg>
                </div>
                <div>
                    {{req.date}}
                </div>
                
            </div>
            <div class="w-20 py-2 rounded-md w-1/5" :class="{
                'bg-green-300': req.status==='approved',
                'bg-red-300':req.status==='reject'
            }">{{req.status}}</div>
        </div>
    </div>
</template>
