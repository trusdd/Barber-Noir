<template>
  <section id="home" class="hero">
    <div class="container hero-grid">
      <div class="hero-content">
        <div class="badge">since 1952</div>
        <h1>Настоящая <br />мужская <span>стрижка</span></h1>
        <p>
          Классический барбершоп с традициями. Стрижка, бритьё, уход — как в
          старом добром Нью-Йорке.
        </p>
        <a href="#contacts" class="btn-primary"
          >записаться <i class="fas fa-arrow-right"></i
        ></a>
      </div>
      <div class="hero-visual">
        <div class="barber-pole">
          <div class="pole-stripe" v-for="n in 6" :key="n"></div>
        </div>
        <div class="scissors-3d">
          <i class="fas fa-cut"></i>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
  import gsap from 'gsap';
  import { onMounted } from 'vue';

  export default {
    setup() {
      onMounted(() => {
        gsap.from('.hero-content', {
          opacity: 0,
          x: -60,
          duration: 1,
          ease: 'power3.out',
        });
        gsap.from('.hero-visual', {
          opacity: 0,
          x: 60,
          duration: 1,
          delay: 0.3,
          ease: 'power3.out',
        });
        gsap.to('.barber-pole', {
          rotation: 360,
          duration: 8,
          repeat: -1,
          ease: 'linear',
        });
      });
    },
  };
</script>

<style scoped>
  .hero {
    padding: 80px 0;
    background: #f5f0eb;
  }
  .hero-grid {
    display: flex;
    align-items: center;
    gap: 60px;
  }
  .hero-content {
    flex: 1;
  }
  .badge {
    display: inline-block;
    background: #cc0000;
    color: white;
    padding: 4px 16px;
    border-radius: 40px;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    margin-bottom: 16px;
  }
  h1 {
    font-size: 56px;
    font-weight: 900;
    line-height: 1.1;
    color: #1a1a1a;
    margin-bottom: 20px;
  }
  h1 span {
    color: #cc0000;
  }
  .hero-content p {
    font-size: 18px;
    color: #4a4a4a;
    max-width: 440px;
    margin-bottom: 32px;
  }
  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    padding: 16px 36px;
    background: #1a1a1a;
    color: white;
    font-weight: 700;
    font-size: 15px;
    border: none;
    border-radius: 60px;
    text-decoration: none;
    transition: all 0.3s ease;
  }
  .btn-primary:hover {
    background: #cc0000;
    transform: scale(1.02);
  }
  .hero-visual {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 30px;
  }
  .barber-pole {
    width: 60px;
    height: 200px;
    border-radius: 30px;
    background: white;
    border: 3px solid #1a1a1a;
    overflow: hidden;
    position: relative;
  }
  .pole-stripe {
    height: 33.33%;
    background: linear-gradient(180deg, #cc0000 50%, #003399 50%);
    border-bottom: 2px solid white;
  }
  .scissors-3d {
    font-size: 80px;
    color: #1a1a1a;
    animation: float 3s ease-in-out infinite;
  }
  @keyframes float {
    0%,
    100% {
      transform: translateY(0) rotate(-5deg);
    }
    50% {
      transform: translateY(-15px) rotate(5deg);
    }
  }
  @media (max-width: 768px) {
    .hero-grid {
      flex-direction: column-reverse;
      text-align: center;
    }
    h1 {
      font-size: 38px;
    }
    .hero-content p {
      max-width: 100%;
    }
  }
</style>
