<template>
  <div>
    <h2 v-if="!user">Not Logged In</h2>

    <div v-else>
      <h2>Welcome, {{ user.email }}</h2>
      <button @click="logout">Logout</button>
    </div>
  </div>
</template>

<script>
import axios from "axios";
axios.defaults.withCredentials = true;

export default {
  name: "HomePage",

  data() {
    return {
      user: null,
    };
  },
  async created() {
    try {
      const res = await axios.get("http://localhost:3000/me");
      if (res.data.isAuthenticated) {
        this.user = res.data.user;
      }
    } catch (err) {
        console.error(err);
    }
  },
  methods: {
    async logout() {
      await axios.post("http://localhost:3000/logout");
      this.user = null;
      this.$router.push("/login");
    },
  },
};
</script>
