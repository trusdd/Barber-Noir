<template>
  <section id="masters" class="masters">
    <div class="container">
      <div class="section-label">команда</div>
      <h2>Наши мастера</h2>
      <div class="masters-grid">
        <div
          class="master-card"
          v-for="master in masters"
          :key="master.name"
          @click="openMaster(master)">
          <div class="master-avatar"><i class="fas fa-user"></i></div>
          <h3>{{ master.name }}</h3>
          <p>{{ master.spec }}</p>
        </div>
      </div>
      <div class="master-detail" v-if="selectedMaster">
        <button class="btn-back" @click="selectedMaster = null">
          <i class="fas fa-arrow-left"></i> Назад
        </button>
        <div class="master-profile">
          <div class="master-avatar large"><i class="fas fa-user"></i></div>
          <div class="master-info">
            <h3>{{ selectedMaster.name }}</h3>
            <p>{{ selectedMaster.spec }}</p>
            <p class="bio">{{ selectedMaster.bio }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
  import gsap from 'gsap';

  export default {
    data() {
      return {
        selectedMaster: null,
        masters: [
          {
            name: 'Алексей',
            spec: 'Стрижка · бритьё · уход',
            bio: 'Барбер с 10-летним стажем. Специализируется на классических мужских стрижках и бритье опасной бритвой.',
          },
          {
            name: 'Дмитрий',
            spec: 'Моделирование · укладка',
            bio: 'Экс-стилист из Нью-Йорка. Работал с известными блогерами и делает сложные укладки.',
          },
          {
            name: 'Сергей',
            spec: 'Бритьё · уход за бородой',
            bio: 'Мастер по бородам с 8-летним опытом. Владеет техникой горячего бритья и контуринга.',
          },
        ],
      };
    },
    methods: {
      openMaster(master) {
        this.selectedMaster = master;
        gsap.from('.master-detail', {
          opacity: 0,
          y: 20,
          duration: 0.5,
          ease: 'power2.out',
        });
      },
    },
  };
</script>

<style scoped>
  .masters {
    padding: 80px 0;
    background: #f5f0eb;
  }
  .masters-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 30px;
    margin-bottom: 30px;
  }
  .master-card {
    background: white;
    border-radius: 20px;
    padding: 28px 16px;
    text-align: center;
    cursor: pointer;
    transition: all 0.4s ease;
  }
  .master-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
  }
  .master-avatar {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background: #e0d8d0;
    margin: 0 auto 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 40px;
    color: #1a1a1a;
  }
  .master-card h3 {
    font-size: 20px;
    font-weight: 700;
  }
  .master-card p {
    color: #4a4a4a;
  }
  .master-detail {
    background: white;
    border-radius: 24px;
    padding: 30px 24px;
    border: 2px solid #cc0000;
  }
  .btn-back {
    background: none;
    border: none;
    color: #cc0000;
    font-weight: 700;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 20px;
  }
  .master-profile {
    display: flex;
    gap: 30px;
    align-items: center;
    flex-wrap: wrap;
  }
  .master-avatar.large {
    width: 120px;
    height: 120px;
    font-size: 48px;
  }
  .master-info h3 {
    font-size: 28px;
  }
  .bio {
    color: #4a4a4a;
    max-width: 400px;
  }
</style>
