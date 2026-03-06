<template>
  <div>
    <h2>รายการ Room ทั้งหมด</h2>
    <h4>จำนวนห้องพัก {{ rooms.length }}</h4>
    
    <p><button @click="navigateTo('/room/create')">สร้าง Room</button></p>
    
    <div v-for="room in rooms" :key="room.id" style="border-bottom: 1px solid #ccc; padding-bottom: 10px; margin-bottom: 10px;">
      <p>id: {{ room.id }}</p>
      <p>หมายเลขห้อง: {{ room.roomNumber }}</p>
      <p>ประเภท: {{ room.type }}</p>
      <p>ราคา: {{ room.price }}</p>
      <p>สถานะ: {{ room.status }}</p>
      <p>
        <button @click="navigateTo('/room/'+ room.id)">ดูข้อมูล Room</button>
        <button @click="navigateTo('/room/edit/'+ room.id)">แก้ไข Room</button>
        <button @click="deleteRoom(room)">ลบข้อมูล Room</button>
      </p>
    </div>
  </div>
</template>

<script>
import RoomsService from '../../services/RoomsService'

export default {
  data () {
    return { rooms: [] }
  },
  async created () {
    this.refreshData()
  },
  methods: {
    navigateTo (route) {
      this.$router.push(route)
    },
    async deleteRoom (room) {
      let result = confirm("Want to delete?")
      if (result) {
        try {
          await RoomsService.delete(room)
          this.refreshData()
        } catch (err) {
          console.log(err)
        }
      }
    },
    async refreshData() {
      this.rooms = (await RoomsService.index()).data
    }
  }
}
</script>