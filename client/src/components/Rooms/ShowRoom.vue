<template>
  <div>
    <h1>ดูข้อมูล Room</h1>
    <div v-if="room">
      <p>id: {{ room.id }}</p>
      <p>หมายเลขห้อง: {{ room.roomNumber }}</p>
      <p>ประเภท: {{ room.type }}</p>
      <p>ราคา: {{ room.price }}</p>
      <p>สถานะ: {{ room.status }}</p>
      <p>รายละเอียด: {{ room.description }}</p>
      <p>
        <button @click="$router.push('/room/edit/'+ room.id)">แก้ไขข้อมูล</button>
        <button @click="$router.push('/rooms')">กลับ</button>
      </p>
    </div>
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
  }
}
</script>