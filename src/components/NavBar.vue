<template>
  <header class="header">
    <div class="container header-inner">
      <div class="logo">BARBER <span>NOIR</span></div>
      <nav class="nav">
        <a href="#home" class="active">главная</a>
        <a href="#services">услуги</a>
        <a href="#masters">мастера</a>
        <a href="#contacts">контакты</a>
      </nav>
      <button class="burger" @click="toggleMenu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </header>
</template>

<script>
  export default {
    methods: {
      toggleMenu() {
        document.querySelector('.nav').classList.toggle('open');
      },
    },
  };
</script>

<style scoped>
  .header {
    padding: 16px 0;
    background: #ffffff;
    border-bottom: 3px solid #cc0000;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .header-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .logo {
    font-size: 24px;
    font-weight: 900;
    letter-spacing: 2px;
    color: #1a1a1a;
  }
  .logo span {
    color: #cc0000;
  }
  .nav {
    display: flex;
    gap: 32px;
  }
  .nav a {
    text-decoration: none;
    color: #1a1a1a;
    font-weight: 600;
    font-size: 15px;
    transition: color 0.3s ease;
  }
  .nav a:hover,
  .nav a.active {
    color: #cc0000;
  }
  .burger {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;
  }
  .burger span {
    width: 28px;
    height: 2px;
    background: #1a1a1a;
    transition: 0.3s;
  }
  @media (max-width: 768px) {
    .nav {
      display: none;
      flex-direction: column;
      position: absolute;
      top: 100%;
      left: 0;
      right: 0;
      background: white;
      padding: 20px;
      border-bottom: 3px solid #cc0000;
    }
    .nav.open {
      display: flex;
    }
    .burger {
      display: flex;
    }
  }
</style>
