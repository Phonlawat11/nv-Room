<template>
  <div>
    <h1>แก้ไข Room</h1>
    <form @submit.prevent="editRoom" v-if="room">
      <p>หมายเลขห้อง (Room Number): <input type="text" v-model="room.roomNumber"></p>
      <p>ประเภทห้อง (Type): <input type="text" v-model="room.type"></p>
      <p>ราคา (Price): <input type="number" v-model="room.price"></p>
      <p>สถานะ (Status): <input type="text" v-model="room.status"></p>
      <p>รายละเอียด (Description): <textarea v-model="room.description"></textarea></p>
      <p>
        <button type="submit">บันทึกการแก้ไข</button>
        <button type="button" @click="$router.push('/rooms')">กลับ</button>
      </p>
    </form>
  </div>
</template>

<script>
import RoomsService from '../../services/RoomsService'

export default {
  data () {
    return { room: null }
  },
  async created () {
    try {
      let roomId = this.$route.params.roomId
      this.room = (await RoomsService.show(roomId)).data
    } catch (error) { console.log(error) }
  },
  methods: {
    async editRoom () {
      try {
        await RoomsService.put(this.room)
        this.$router.push({ name: 'rooms' })
      } catch (err) { console.log(err) }
    }
  }
}
</script>