<template>
  <div class="login-page">
    <h2>Login</h2>
    <input v-model="email" placeholder="Email" />
    <br /><br />
    <input type="password" v-model="password" placeholder="Password" />
    <br /><br />
    <button @click="submitLogin">Login</button>
  </div>
</template>

<script>
import axios from "axios";
axios.defaults.withCredentials = true;

export default {
  name: "LoginPage",

  data() {
    return {
      email: "",
      password: "",
    };
  },
  methods: {
    async submitLogin() {
      try {
        await axios.post("http://localhost:3000/login", {
          email: this.email,
          password  : this.password,
        });

        this.$router.push("/");
      } catch {
        alert("Login failed");
      }
    },
  },
};
</script>
