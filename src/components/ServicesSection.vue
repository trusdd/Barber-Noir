<template>
  <section id="services" class="services">
    <div class="container">
      <div class="section-label">услуги</div>
      <h2>Что мы предлагаем</h2>
      <div class="services-grid">
        <div
          class="service-card"
          v-for="service in services"
          :key="service.title">
          <div class="service-icon"><i :class="service.icon"></i></div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.desc }}</p>
          <span class="price">{{ service.price }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
  export default {
    data() {
      return {
        services: [
          {
            icon: 'fas fa-cut',
            title: 'Классическая стрижка',
            desc: 'Машинкой и ножницами с учётом формы головы',
            price: '2500 ₽',
          },
          {
            icon: 'fas fa-beard',
            title: 'Бритьё + уход',
            desc: 'Горячее полотенце, масла, воск — полный релакс',
            price: '1800 ₽',
          },
          {
            icon: 'fas fa-leaf',
            title: 'Комплекс "VIP"',
            desc: 'Стрижка + бритьё + напиток + массаж головы',
            price: '4000 ₽',
          },
        ],
      };
    },
  };
</script>

<style scoped>
  .services {
    padding: 80px 0;
    background: white;
  }
  .section-label {
    font-size: 12px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #cc0000;
    font-weight: 700;
  }
  h2 {
    font-size: 38px;
    font-weight: 900;
    margin-bottom: 40px;
    color: #1a1a1a;
  }
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
  }
  .service-card {
    background: #f5f0eb;
    border-radius: 20px;
    padding: 32px 24px;
    text-align: center;
    transition: all 0.4s ease;
  }
  .service-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
  }
  .service-icon {
    font-size: 40px;
    color: #cc0000;
    margin-bottom: 16px;
  }
  .service-card h3 {
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 8px;
  }
  .service-card p {
    color: #4a4a4a;
    margin-bottom: 16px;
  }
  .price {
    display: inline-block;
    background: #1a1a1a;
    color: white;
    padding: 6px 24px;
    border-radius: 40px;
    font-weight: 700;
    font-size: 18px;
  }
</style>
