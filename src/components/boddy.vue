<template>
  <main class="casino-body">
    <section class="welcome-section">
      <h1>¡Bienvenido a Casino Royale!</h1>
      <p>
        Vive la emoción de los mejores juegos de azar en línea. Disfruta de una experiencia única, segura y llena de premios. 
        Únete a nuestra comunidad y descubre por qué somos el casino favorito de miles de jugadores.
      </p>
      <button class="cta-btn">Regístrate y Gana</button>
    </section>
    <section class="features-section">
      <h2>¿Por qué elegirnos?</h2>
      <ul>
        <li>🎰 Gran variedad de juegos: tragamonedas, ruleta, blackjack y más.</li>
        <li>💰 Bonos y promociones exclusivas cada semana.</li>
        <li>🔒 Seguridad y privacidad garantizadas.</li>
        <li>📱 Juega desde cualquier dispositivo, donde quieras.</li>
        <li>🕑 Soporte 24/7 para resolver todas tus dudas.</li>
      </ul>
    </section>
  </main>
</template>

<script>
export default {
  name: "CasinoBody",
};
</script>

<style scoped>
.casino-body {
  background: #23232b;
  color: #fff;
  padding: 40px 0 60px 0;
  min-height: 70vh;
}
.welcome-section {
  text-align: center;
  margin-bottom: 40px;
}
.welcome-section h1 {
  font-size: 2.5rem;
  color: #eab308;
  margin-bottom: 18px;
}
.welcome-section p {
  font-size: 1.2rem;
  margin-bottom: 22px;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}
.cta-btn {
  background: #eab308;
  color: #18181b;
  border: none;
  border-radius: 5px;
  padding: 12px 32px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}
.cta-btn:hover {
  background: #fff200;
}
.features-section {
  max-width: 700px;
  margin: 0 auto;
  background: #18181b;
  border-radius: 12px;
  padding: 28px 32px;
  box-shadow: 0 4px 18px #0003;
}
.features-section h2 {
  color: #eab308;
  margin-bottom: 18px;
  text-align: center;
}
.features-section ul {
  list-style: none;
  padding: 0;
}
.features-section li {
  font-size: 1.1rem;
  margin-bottom: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}
</style>