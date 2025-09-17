<template>
  <section class="casino-extra-info">
    <div class="testimonials">
      <h2>Lo que dicen nuestros jugadores</h2>
      <div class="testimonial-list">
        <div class="testimonial">
          <p>"¡Gané mi primer premio en Casino Royale! El soporte fue increíble y el retiro fue rápido."</p>
          <span>- Ana G.</span>
        </div>
        <div class="testimonial">
          <p>"La variedad de juegos es impresionante y las promociones me mantienen jugando cada semana."</p>
          <span>- Luis M.</span>
        </div>
      </div>
    </div>
    <div class="payments">
      <h2>Métodos de Pago Seguros</h2>
      <ul>
        <li>💳 Tarjetas de crédito y débito</li>
        <li>🏦 Transferencias bancarias</li>
        <li>🟡 PayPal y billeteras digitales</li>
        <li>🪙 Criptomonedas</li>
      </ul>
    </div>
    <div class="social-invite">
      <h2>¡Síguenos en redes sociales!</h2>
      <p>
        Mantente al día con nuestras últimas novedades, sorteos y promociones exclusivas.
      </p>
      <div class="social-icons">
        <a href="#" aria-label="Facebook">📘</a>
        <a href="#" aria-label="Twitter">🐦</a>
        <a href="#" aria-label="Instagram">📸</a>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "CasinoExtraInfo",
};
</script>

<style scoped>
.casino-extra-info {
  background: #18181b;
  color: #fff;
  padding: 40px 0 60px 0;
  min-height: 50vh;
  display: flex;
  flex-direction: column;
  gap: 40px;
  align-items: center;
}
.testimonials, .payments, .social-invite {
  max-width: 700px;
  width: 100%;
  background: #23232b;
  border-radius: 12px;
  padding: 28px 32px;
  box-shadow: 0 4px 18px #0003;
  margin-bottom: 20px;
}
.testimonials h2, .payments h2, .social-invite h2 {
  color: #eab308;
  margin-bottom: 18px;
  text-align: center;
}
.testimonial-list {
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.testimonial {
  background: #18181b;
  border-left: 4px solid #eab308;
  padding: 14px 18px;
  border-radius: 8px;
  font-style: italic;
}
.testimonial span {
  display: block;
  margin-top: 8px;
  color: #eab308;
  font-weight: bold;
  font-size: 1rem;
}
.payments ul {
  list-style: none;
  padding: 0;
  font-size: 1.1rem;
}
.payments li {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.social-invite p {
  text-align: center;
  margin-bottom: 14px;
}
.social-icons {
  display: flex;
  justify-content: center;
  gap: 18px;
  font-size: 2rem;
}
.social-icons a {
  color: #eab308;
  text-decoration: none;
  transition: color 0.2s;
}
.social-icons a:hover {
  color: #fff200;
}
</style>