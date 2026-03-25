<script setup lang="ts">
// Componente de Footer con datos del SRI
</script>

<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-info">
        <h3 class="footer-title">La Cocina del Tío Bolo</h3>
        <p class="footer-description">
          Disfruta de la mejor comida típica, almuerzos y desayunos en Guayaquil.
        </p>
      </div>

      <div class="footer-sri-data">
        <h4 class="footer-subtitle">Información Legal (SRI)</h4>
        <ul class="footer-list">
          <li><strong>Razón Social:</strong> CHAPPI SANCHEZ INA ELIZABETH</li>
          <li><strong>Nombre Comercial:</strong> La Cocina del Tío Bolo (cocinadeltiobolo)</li>
          <li><strong>RUC:</strong> 2000030557001</li>
        </ul>
      </div>

      <div class="footer-contact">
        <h4 class="footer-subtitle">Contacto y Ubicación</h4>
        <ul class="footer-list">
          <li>
            <strong>Dirección:</strong> Avda. San Jorge #0514, entre 11va y Plaza Dañin. (Barrio: Kennedy Este).
          </li>
          <li>
            <strong>Referencia:</strong> Frente al Centro Comercial Policentro, Guayaquil, Ecuador.
          </li>
          <li><strong>Teléfono:</strong> <a href="tel:0985547586">0985547586</a></li>
          <li><strong>Email:</strong> <a href="mailto:inachappi@gmail.com">inachappi@gmail.com</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p>&copy; {{ new Date().getFullYear() }} La Cocina del Tío Bolo. Todos los derechos reservados.</p>
    </div>
  </footer>
</template>

<style lang="scss" scoped>
.footer {
  background-color: $primary-dark;
  color: $white;
  padding: 3rem 1rem 1rem;
  font-family: $font-secondary;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-title {
  font-family: $font-principal;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: $alert-warning;
}

.footer-subtitle {
  font-family: $font-principal;
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: $primary;
}

.footer-description {
  color: $text-secondary;
  line-height: 1.6;
}

.footer-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;

  li {
    font-size: 0.95rem;
    line-height: 1.5;
    color: $text-light;
    opacity: 0.9;
  }

  strong {
    color: $white;
    font-weight: 600;
  }

  a {
    color: $alert-info;
    text-decoration: none;
    transition: color 0.2s ease;

    &:hover {
      color: $primary;
      text-decoration: underline;
    }
  }
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding-top: 1.5rem;
  text-align: center;
  
  p {
    font-size: 0.875rem;
    color: $text-secondary;
    margin: 0;
  }
}
</style>
