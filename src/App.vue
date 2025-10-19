<template>
    <div class="title"><h3>TODO-LIST</h3></div>
  <div class="quote">Your Future is Created by what you do today not TOMORROW</div>
  <div class="searchUnit">
   <form action="">
    <input type="text" placeholder="Search Task ..." v-model="search" @input="filteredSearch"></input>
    <p class="searchQuote">Capitalize if needeed</p>
   </form>
  </div>
  <!-- <div class="listHistory"> -->
    <ul class="ulList" >
      <li  v-for="task in filteredSearch" class="list" :class="task.priority" :key="task.id" >
        <span>  <button class="btn edit" @click="showModal(task.id)">+</button>  <input type="checkbox" class="tick"  @click="check"> {{task.taskname}} </span>
        <span><button class="btn delete" @click="remove(task.id)">x</button></span>
      </li>
    </ul>
  <!-- </div> -->
   <div>
    <form @submit.prevent="submit">
      <label for="">Enter Task.</label>
      <input type="text" placeholder="Enter Task ..." id="" v-model="text">
      <select name="" id=""  v-model="priority">
        <option value=""disabled>Select Priority</option>
          <option value="high">High</option>
          <option value="medium">Medium</option>
          <option value="low">Low</option>
      </select>
    </form>
   </div>
   <div class="total">
    <h4>Current Task : {{taskCount}}</h4>
    <h4>Task Done : {{clickCount}}</h4>
    <h4>Task Deleted : {{deleteCount}}</h4>
   </div>
   
   <div class="display" v-show="show">
    <div class="modalWindow">
    <div class="editModal">
     <form @submit.prevent="editSubmit">
       <label for="">Edit Task..</label>
      <span>
        <input type="text" placeholder="Edit Task..." v-model="edit">
      </span>
       <select name="" id="" v-model="editpriority">
          <option value="" disabled>Select Priority</option>
          <option value="high">High</option>
          <option value="medium">Medium</option>
          <option value="low">Low</option>
      </select>
      <p>Capitalize if needeed</p>
     </form>
    </div>
   </div>
   </div>
</template>
<script setup>
import { ref, computed , onMounted } from 'vue';
import { useToast } from 'vue-toastification';
const toast = useToast()
const tasks = ref([
  // {id:1 , taskname: 'Wash plates', priority: 'low',},
  // {id:2 , taskname: 'Buy a car', priority: 'high',},
  // {id:3 , taskname: 'Cash in cheque', priority: 'high'},
  // {id:4 , taskname: 'Walk the dog', priority: 'medium',}
])
let show = ref(false)
const text = ref('');
const priority = ref('');
const search = ref('');
const edit = ref('');
const editpriority = ref('');
let clickCount = ref(0);
let deleteCount = ref(0);

let taskCount = computed(()=> tasks.value.length)


const submit= (e)=>{ 
  
  if(!text.value || !priority.value){toast.error('Fill in both Slots')}
  else{
  tasks.value.push({
    id: Math.trunc(Math.random() * 1000),
    taskname: text.value[0].toUpperCase() + text.value.slice(1),
    priority: priority.value,
  })
  toast.success('Added task successful')
  text.value = '' 
  priority.value = ''
  // setdata()//set data after adding
}
}
const remove= (id)=>{
 const find = tasks.value.find((task)=> task.id === id)
 const index = tasks.value.indexOf(find)
 tasks.value.splice(index,1)
 deleteCount.value = deleteCount.value+ 1
toast('Delete successful')
// setdata() //set data after deleting

}
const check = (e)=>{
  e.target.checked ? clickCount.value++ : clickCount.value--
}

const filteredSearch = computed(() => {
if(search.value){
  console.log(search.value);
  return tasks.value.filter((task)=>task.taskname.toLowerCase().includes(search.value.toLowerCase()))
  // console.log(filteredSearch);
  }else{
  return tasks.value
  console.log(filteredSearch.value, tasks.value,[...tasks.value] );
}
})


let foundTask = ref('')

const showModal = (id)=>{
show.value= true
foundTask = tasks.value.find((task)=> task.id === id)
edit.value = foundTask.taskname
editpriority.value = foundTask.priority
console.log(edit.value, editpriority.value)
}

const editSubmit = (e)=>{
  e.preventDefault();
  foundTask.taskname = edit.value 
  foundTask.priority = editpriority.value 
  show.value = false
  toast.success("Edit successful")
}
// const setdata = ()=>localStorage.setItem('Task',JSON.stringify(tasks.value))
// onMounted(()=>{
// tasks.value = JSON.parse( localStorage.getItem('Task'))
// })
</script>