<template>
  <nav>
    <router-link to="/" >Send Request</router-link> |
    <router-link to="/GetRequest">Get Request</router-link> |
    <router-link to="/spendMoney">Buy</router-link> |
    <router-link to="/chartPage">chart</router-link>

  </nav>
  <router-view/>

</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}
*{
  margin: 0;
  padding: 0;
}
body{
  background-color: wheat;
}
nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #d37b32ea;
}

nav a.router-link-exact-active {
  color: #884610ea;
}
</style>
