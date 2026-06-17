<template>
  <footer class="footer">
    <div class="container">
      <p>© 2026 BARBER NOIR · классический барбершоп</p>
      <div class="footer-social">
        <a href="#"><i class="fab fa-vk"></i></a>
        <a href="#"><i class="fab fa-telegram"></i></a>
        <a href="#"><i class="fab fa-whatsapp"></i></a>
      </div>
    </div>
  </footer>
</template>

<style scoped>
  .footer {
    padding: 24px 0;
    background: #1a1a1a;
    color: #aaa;
    text-align: center;
  }
  .footer-social {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-top: 10px;
  }
  .footer-social a {
    color: #aaa;
    font-size: 20px;
    transition: color 0.3s ease;
  }
  .footer-social a:hover {
    color: #cc0000;
  }
</style>
