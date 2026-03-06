<template>
  <div>
    <h1>สร้าง Room ใหม่</h1>
    <form @submit.prevent="createRoom">
      <p>หมายเลขห้อง (Room Number): <input type="text" v-model="room.roomNumber"></p>
      <p>ประเภทห้อง (Type): <input type="text" v-model="room.type"></p>
      <p>ราคา (Price): <input type="number" v-model="room.price"></p>
      <p>สถานะ (Status): <input type="text" v-model="room.status"></p>
      <p>รายละเอียด (Description): <textarea v-model="room.description"></textarea></p>
      <p><button type="submit">บันทึกข้อมูล</button></p>
    </form>
  </div>
</template>

<script>
import RoomsService from '../../services/RoomsService'

export default {
  data () {
    return {
      // เปลี่ยนชื่อตัวแปรให้ตรงกับ Model
      room: { roomNumber: '', type: '', price: '', status: '', description: '' }
    }
  },
  methods: {
    async createRoom () {
      try {
        await RoomsService.post(this.room)
        this.$router.push({ name: 'rooms' })
      } catch (err) { console.log(err) }
    }
  }
}
</script>