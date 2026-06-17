<template>
  <div class="app">
    <NavBar />
    <HeroSection />
    <ServicesSection />
    <MastersSection />
    <ContactsSection />
    <FooterSection />
  </div>
</template>

<script>
  import NavBar from './components/NavBar.vue';
  import HeroSection from './components/HeroSection.vue';
  import ServicesSection from './components/ServicesSection.vue';
  import MastersSection from './components/MastersSection.vue';
  import ContactsSection from './components/ContactsSection.vue';
  import FooterSection from './components/FooterSection.vue';

  export default {
    components: {
      NavBar,
      HeroSection,
      ServicesSection,
      MastersSection,
      ContactsSection,
      FooterSection,
    },
  };
</script>
