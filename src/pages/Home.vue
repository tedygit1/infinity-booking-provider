
<template>
  <main class="home-page">
    <div class="background-glow glow-one"></div>
    <div class="background-glow glow-two"></div>

    <section class="hero-section">
      <div class="hero-content">

        <div class="brand-label">
          <span class="brand-dot"></span>
          INFINITY-BOOKING
        </div>

        <h1 class="hero-title">
          Everything You Need.
          <span>One Simple Booking.</span>
        </h1>

        <p class="hero-description">
          Find the right service. Choose your time. Make it happen.
        </p>

        <p class="hero-supporting-text">
          A smarter way to connect with trusted service providers
          and manage your bookings effortlessly.
        </p>

        <div class="hero-actions">
          <router-link to="/register" class="btn btn-primary">
            Get Started
            <span class="arrow">→</span>
          </router-link>

          <router-link to="/login" class="btn btn-secondary">
            Sign In
          </router-link>
        </div>

        <div class="hero-footer">
          <span>Discover.</span>
          <span class="footer-divider"></span>
          <span>Book.</span>
          <span class="footer-divider"></span>
          <span>Enjoy.</span>
        </div>

      </div>
    </section>
  </main>
</template>

<script setup>
</script>

<style scoped>
.home-page {
  position: relative;
  min-height: calc(100vh - 70px);
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  isolation: isolate;
  padding: 70px 24px;
  background:
    radial-gradient(
      circle at 15% 15%,
      rgba(99, 102, 241, 0.14),
      transparent 35%
    ),
    radial-gradient(
      circle at 85% 85%,
      rgba(139, 92, 246, 0.13),
      transparent 35%
    ),
    linear-gradient(135deg, #0b1120 0%, #111c35 55%, #10172c 100%);
  color: #ffffff;
}

/* Background effects */

.background-glow {
  position: absolute;
  z-index: -1;
  width: 350px;
  height: 350px;
  border-radius: 50%;
  filter: blur(110px);
  opacity: 0.18;
  pointer-events: none;
}

.glow-one {
  top: 5%;
  left: -150px;
  background: #6366f1;
}

.glow-two {
  right: -150px;
  bottom: 0;
  background: #8b5cf6;
}

/* Main content */

.hero-section {
  position: relative;
  width: 100%;
  max-width: 1050px;
  margin: auto;
  z-index: 1;
  text-align: center;
}

.hero-content {
  width: 100%;
  max-width: 900px;
  margin: auto;
  animation: heroEntrance 0.8s ease-out both;
}

/* Brand */

.brand-label {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 35px;
  padding: 10px 18px;
  border: 1px solid rgba(255, 255, 255, 0.13);
  border-radius: 50px;
  background: rgba(255, 255, 255, 0.055);
  color: #c7d2fe;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2.5px;
}

.brand-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #818cf8;
  box-shadow: 0 0 12px rgba(129, 140, 248, 0.8);
}

/* Headline */

.hero-title {
  max-width: 950px;
  margin: 0 auto;
  color: #ffffff;
  font-size: clamp(42px, 6.5vw, 78px);
  line-height: 1.12;
  letter-spacing: -3.5px;
  font-weight: 800;
}

.hero-title span {
  display: block;
  margin-top: 8px;
  background: linear-gradient(
    90deg,
    #a5b4fc 0%,
    #c4b5fd 45%,
    #818cf8 100%
  );
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* Description */

.hero-description {
  margin: 30px auto 0;
  color: #e2e8f0;
  font-size: clamp(17px, 2.2vw, 22px);
  line-height: 1.6;
  font-weight: 500;
}

.hero-supporting-text {
  max-width: 590px;
  margin: 15px auto 0;
  color: #94a3b8;
  font-size: 16px;
  line-height: 1.8;
  font-weight: 400;
}

/* Buttons */

.hero-actions {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 42px;
}

.btn {
  min-width: 165px;
  min-height: 56px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 15px 27px;
  border-radius: 12px;
  text-decoration: none;
  font-size: 15px;
  font-weight: 700;
  transition:
    transform 0.25s ease,
    background 0.25s ease,
    box-shadow 0.25s ease,
    border-color 0.25s ease;
}

.btn:hover {
  transform: translateY(-3px);
}

.btn-primary {
  color: #ffffff;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  box-shadow: 0 10px 30px rgba(99, 102, 241, 0.25);
}

.btn-primary:hover {
  color: #ffffff;
  box-shadow: 0 14px 35px rgba(99, 102, 241, 0.4);
}

.arrow {
  font-size: 21px;
  line-height: 1;
  transition: transform 0.25s ease;
}

.btn-primary:hover .arrow {
  transform: translateX(4px);
}

.btn-secondary {
  color: #e2e8f0;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: rgba(255, 255, 255, 0.055);
}

.btn-secondary:hover {
  color: #ffffff;
  border-color: #818cf8;
  background: rgba(129, 140, 248, 0.12);
}

/* Footer tagline */

.hero-footer {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-top: 65px;
  color: #94a3b8;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.footer-divider {
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: #818cf8;
}

/* Entrance animation */

@keyframes heroEntrance {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Tablet */

@media (max-width: 768px) {
  .home-page {
    min-height: calc(100vh - 65px);
    padding: 65px 24px;
  }

  .brand-label {
    margin-bottom: 30px;
  }

  .hero-title {
    letter-spacing: -2px;
  }

  .hero-description {
    margin-top: 24px;
  }

  .hero-actions {
    margin-top: 34px;
  }

  .hero-footer {
    margin-top: 50px;
  }
}

/* Mobile */

@media (max-width: 480px) {
  .home-page {
    min-height: calc(100svh - 60px);
    padding: 55px 20px;
  }

  .brand-label {
    margin-bottom: 27px;
    padding: 9px 15px;
    font-size: 10px;
    letter-spacing: 2px;
  }

  .hero-title {
    font-size: clamp(37px, 10vw, 48px);
    line-height: 1.15;
    letter-spacing: -1.8px;
  }

  .hero-title span {
    margin-top: 10px;
  }

  .hero-description {
    margin-top: 23px;
    font-size: 17px;
    line-height: 1.55;
  }

  .hero-supporting-text {
    margin-top: 13px;
    font-size: 14px;
    line-height: 1.75;
  }

  .hero-actions {
    flex-direction: column;
    gap: 13px;
    width: 100%;
    margin-top: 30px;
  }

  .btn {
    width: 100%;
    max-width: 320px;
    min-height: 54px;
  }

  .hero-footer {
    gap: 12px;
    margin-top: 42px;
    font-size: 10px;
    letter-spacing: 2px;
  }
}

/* Small mobile screens */

@media (max-width: 350px) {
  .home-page {
    padding-right: 15px;
    padding-left: 15px;
  }

  .hero-title {
    font-size: 35px;
  }

  .hero-description {
    font-size: 15px;
  }

  .hero-footer {
    gap: 9px;
    font-size: 9px;
  }
}

/* Accessibility */

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
