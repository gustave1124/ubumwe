
<template>
  <header>
    <h1>Ubumwe Hotel</h1>
    <nav>
      <router-link to="/">Home</router-link>
      <router-link to="/about">About</router-link>
      <router-link to="/contact">Contact</router-link>
      <router-link to="/register">Register</router-link>
    </nav>
  </header>
</template>

<style scoped>
header {
  text-align: center;
}
nav {
  margin-top: 10px;
}
nav a {
  margin: 0 10px;
  color: white;
}
</style>
