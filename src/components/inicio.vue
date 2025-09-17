<template>
  <header class="casino-header">
    <div class="logo-section">
      <img src="" alt="Casino Logo" class="logo" />
      <span class="casino-name">Casino Royale</span>
    </div>
    <nav class="nav-menu">
      <a href="#">Inicio</a>
      <a href="#">Juegos</a>
      <a href="#">Promociones</a>
      <a href="#">Contacto</a>
    </nav>
    <button class="login-btn">Iniciar Sesión</button>
  </header>
</template>

<script>
export default {
  name: "CasinoHeader",
};
</script>

<style scoped>
.casino-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #18181b;
  color: #fff;
  padding: 18px 40px;
  box-shadow: 0 2px 8px #0004;
}
.logo-section {
  display: flex;
  align-items: center;
}
.logo {
  width: 48px;
  height: 48px;
  margin-right: 12px;
}
.casino-name {
  font-size: 1.7rem;
  font-weight: bold;
  letter-spacing: 2px;
  color: #eab308;
}
.nav-menu a {
  color: #fff;
  text-decoration: none;
  margin: 0 18px;
  font-weight: 500;
  transition: color 0.2s;
}
.nav-menu a:hover {
  color: #eab308;
}
.login-btn {
  background: #eab308;
  color: #18181b;
  border: none;
  border-radius: 5px;
  padding: 10px 22px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}
.login-btn:hover {
  background: #fff200;
}
</style>