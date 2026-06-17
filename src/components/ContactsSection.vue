<template>
  <section id="contacts" class="contacts">
    <div class="container">
      <div class="section-label">связь</div>
      <h2>Запись на стрижку</h2>
      <div class="contacts-grid">
        <div class="contacts-info">
          <p><i class="fas fa-map-pin"></i> Москва, Тверская ул., 15</p>
          <p>
            <i class="fas fa-phone"></i>
            <a href="tel:+74951234567">+7 (495) 123-45-67</a>
          </p>
          <p>
            <i class="fab fa-vk"></i> <a href="#" target="_blank">ВКонтакте</a>
          </p>
          <p>
            <i class="fab fa-telegram"></i>
            <a href="#" target="_blank">Telegram</a>
          </p>
          <p>
            <i class="fab fa-whatsapp"></i>
            <a href="#" target="_blank">WhatsApp</a>
          </p>
          <div class="rating-block">
            <span class="rating"><i class="fas fa-star"></i> 4.9</span>
            <span class="rating-label">на Яндекс.Картах</span>
          </div>
        </div>
        <div class="map-container">
          <iframe
            src="https://yandex.ru/map-widget/v1/?um=constructor%3A8e5c8f48a8b4b4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4f4&amp;source=constructor"
            width="100%"
            height="450"
            frameborder="0"></iframe>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
  .contacts {
    padding: 80px 0;
    background: white;
  }
  .contacts-grid {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 40px;
  }
  .contacts-info p {
    font-size: 16px;
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 14px;
  }
  .contacts-info i {
    width: 22px;
    color: #cc0000;
  }
  .contacts-info a {
    color: #1a1a1a;
    text-decoration: none;
  }
  .contacts-info a:hover {
    color: #cc0000;
  }
  .rating-block {
    margin-top: 20px;
    padding-top: 16px;
    border-top: 2px solid #cc0000;
  }
  .rating {
    background: #cc0000;
    color: white;
    padding: 4px 16px;
    border-radius: 40px;
    font-weight: 700;
  }
  .rating-label {
    margin-left: 12px;
    color: #4a4a4a;
  }
  .map-container {
    border-radius: 20px;
    overflow: hidden;
    height: 450px;
  }
  .map-container iframe {
    width: 100%;
    height: 100%;
    border: none;
  }
  @media (max-width: 768px) {
    .contacts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
