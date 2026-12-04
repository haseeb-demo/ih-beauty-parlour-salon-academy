<template>
  <div class="min-h-screen bg-stone-50 text-stone-900 font-sans selection:rose-200">
    <UApp>
      <!-- Header / Navigation -->
      <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-rose-100 flex items-center justify-center text-rose-700 font-bold text-lg">
              IH
            </div>
            <div>
              <span class="font-serif text-lg font-bold tracking-tight text-stone-900 block leading-tight">
                IH Beauty Parlour
              </span>
              <span class="text-xs text-rose-700 font-medium tracking-wider uppercase">Salon & Academy</span>
            </div>
          </div>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">Services</a>
            <a href="#gallery" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">Gallery</a>
            <a href="#reviews" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">Reviews</a>
            <a href="#hours" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">Hours</a>
            <a href="#contact" class="text-sm font-medium text-stone-600 hover:text-rose-700 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton
              to="tel:+923005610691"
              color="neutral"
              variant="outline"
              icon="i-lucide-phone"
              class="border-stone-300 text-stone-800 hover:bg-stone-100"
            >
              Call Now
            </UButton>
            <UButton
              to="#contact"
              class="bg-rose-700 hover:bg-rose-800 text-white font-medium shadow-sm"
            >
              Book Appointment
            </UButton>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 transition-colors"
            aria-label="Toggle menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
          <a 
            href="#about" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            About
          </a>
          <a 
            href="#services" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            Services & Academy
          </a>
          <a 
            href="#gallery" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            Gallery
          </a>
          <a 
            href="#reviews" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            Reviews
          </a>
          <a 
            href="#hours" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            Hours
          </a>
          <a 
            href="#contact" 
            @click="mobileMenuOpen = false"
            class="block py-2 text-base font-medium text-stone-700 hover:text-rose-700"
          >
            Contact
          </a>
          <div class="pt-2 flex flex-col gap-2">
            <UButton
              to="tel:+923005610691"
              color="neutral"
              variant="outline"
              icon="i-lucide-phone"
              block
            >
              Call +92 300 5610691
            </UButton>
            <UButton
              to="#contact"
              @click="mobileMenuOpen = false"
              block
              class="bg-rose-700 hover:bg-rose-800 text-white"
            >
              Book Appointment
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-28 bg-gradient-to-b from-stone-100 to-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4 text-rose-600" />
                Top Rated Beauty Salon in D-12 Islamabad
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 leading-[1.15]">
                Elevate Your Natural Beauty & Elegance
              </h1>
              
              <p class="text-lg text-stone-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Welcome to IH Beauty Parlour Salon & Academy. Experience top-notch professional makeup, rejuvenating skincare treatments, premium hair care, and expert beauty education led by Isma and her skilled team.
              </p>

              <!-- Highlights pill strip -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-2 bg-white px-4 py-2 rounded-xl border border-stone-200 shadow-sm">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-sm font-bold text-stone-900">4.9 / 5.0</span>
                  <span class="text-xs text-stone-500">(169+ Reviews)</span>
                </div>
                <div class="flex items-center gap-2 bg-white px-4 py-2 rounded-xl border border-stone-200 shadow-sm">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-700" />
                  <span class="text-sm font-medium text-stone-800">D-12 Markaz, Islamabad</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton
                  to="#contact"
                  size="xl"
                  class="bg-rose-700 hover:bg-rose-800 text-white font-medium px-8 py-3.5 shadow-md w-full sm:w-auto justify-center"
                >
                  Book Your Visit
                </UButton>
                <UButton
                  to="tel:+923005610691"
                  size="xl"
                  color="neutral"
                  variant="outline"
                  icon="i-lucide-phone"
                  class="border-stone-300 text-stone-800 hover:bg-stone-100 px-6 py-3.5 w-full sm:w-auto justify-center"
                >
                  +92 300 5610691
                </UButton>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-r from-rose-200 to-amber-100 rounded-3xl blur-xl opacity-70"></div>
                <div class="relative bg-white p-3 rounded-2xl border border-stone-200 shadow-xl">
                  <img 
                    src="https://lh3.googleusercontent.com/grass-cs/AABkmLfHYrn9IpOcss31AtdWbGeNl2BXB90EcbIWc8f6zIn99zBJ9q503irsg-42R6l8y0IDJSyqDx3e1VofOaIFh6A-qjBI-etkHN21Dz6fU8B9L5Xdfv6MpVCZwi4hKfV8Me70wa9X_WUOqX4=w408-h306-k-no" 
                    alt="IH Beauty parlour salon & Academy interior" 
                    class="w-full h-[380px] object-cover rounded-xl"
                    loading="eager"
                  />
                  <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-xl border border-stone-100 shadow-lg flex items-center justify-between">
                    <div>
                      <p class="text-xs font-semibold uppercase tracking-wider text-rose-700">Expert Care</p>
                      <p class="text-sm font-bold text-stone-900">Hydra Facials, Hair & Makeup</p>
                    </div>
                    <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-700">
                      <UIcon name="i-lucide-award" class="w-5 h-5" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust & Highlights Strip -->
      <section class="py-10 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4">
              <div class="text-3xl font-serif font-bold text-stone-900">4.9★</div>
              <div class="text-sm font-medium text-stone-600 mt-1">Google Rating</div>
              <div class="text-xs text-stone-400 mt-0.5">Based on 169+ reviews</div>
            </div>
            <div class="p-4 border-l border-stone-100">
              <div class="text-3xl font-serif font-bold text-stone-900">100%</div>
              <div class="text-sm font-medium text-stone-600 mt-1">Satisfaction Focus</div>
              <div class="text-xs text-stone-400 mt-0.5">Warm & welcoming care</div>
            </div>
            <div class="p-4 border-l border-stone-100">
              <div class="text-3xl font-serif font-bold text-stone-900">Professional</div>
              <div class="text-sm font-medium text-stone-600 mt-1">Academy & Salon</div>
              <div class="text-xs text-stone-400 mt-0.5">Expert training available</div>
            </div>
            <div class="p-4 border-l border-stone-100">
              <div class="text-3xl font-serif font-bold text-stone-900">D-12</div>
              <div class="text-sm font-medium text-stone-600 mt-1">Islamabad Location</div>
              <div class="text-xs text-stone-400 mt-0.5">Aim Arcade, near Meezan Bank</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
                About IH Beauty
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Crafted with passion, delivered with gentle expertise.
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Located in the heart of D-12 Markaz, Islamabad, IH Beauty Parlour Salon & Academy is your premier destination for high-end beauty care and professional training. Founded and personally led by Isma, our salon is celebrated for its welcoming atmosphere, impeccable cleanliness, and meticulous attention to detail.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Whether you're visiting for a relaxing hydra facial, a precise haircut, flawless threading, or a stunning party makeover, our gentle hands and dedicated staff ensure you leave feeling completely confident, refreshed, and radiant.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-stone-200">
                  <div class="w-8 h-8 rounded-lg bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Owner-Led Care</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Personalized treatments by expert Isma</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-stone-200">
                  <div class="w-8 h-8 rounded-lg bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Hygienic & Relaxing</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Immaculate cleanliness & soothing ambiance</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-stone-200">
                  <div class="w-8 h-8 rounded-lg bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Professional Academy</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Learn advanced salon & makeup techniques</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-stone-200">
                  <div class="w-8 h-8 rounded-lg bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Reasonable Pricing</h3>
                    <p class="text-xs text-stone-500 mt-0.5">Premium quality at competitive rates</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-4 rounded-2xl border border-stone-200 shadow-lg relative">
                <img 
                  src="https://lh3.googleusercontent.com/grass-cs/AABkmLfHYrn9IpOcss31AtdWbGeNl2BXB90EcbIWc8f6zIn99zBJ9q503irsg-42R6l8y0IDJSyqDx3e1VofOaIFh6A-qjBI-etkHN21Dz6fU8B9L5Xdfv6MpVCZwi4hKfV8Me70wa9X_WUOqX4=w408-h306-k-no" 
                  alt="IH Beauty Salon Interior" 
                  class="w-full h-[440px] object-cover rounded-xl"
                  loading="lazy"
                />
                <div class="absolute -bottom-6 -left-6 bg-white p-5 rounded-2xl border border-stone-200 shadow-xl hidden sm:block max-w-xs">
                  <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-full bg-rose-100 flex items-center justify-center text-rose-700 font-bold">
                      169+
                    </div>
                    <div>
                      <p class="text-xs font-semibold text-stone-500 uppercase">Happy Clients</p>
                      <p class="text-sm font-bold text-stone-900">Rated 4.9 out of 5 stars on Google</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings Section -->
      <section id="services" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Our Services & Academy
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Treatments Tailored for Your Glow
            </h2>
            <p class="text-stone-600">
              Explore our wide range of professional beauty services, expert skin care treatments, and comprehensive academy courses.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Hydra Facial & Skincare</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Deep cleansing, extraction, and hydration to restore your skin's natural radiance and youthful glow with premium products.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Popular Service</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service 2 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-scissors" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Hair Styling & Haircuts</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Professional haircuts, trims, blowouts, and styling tailored to frame your face and suit your lifestyle.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Expert Styling</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service 3 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-palette" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Party & Bridal Makeup</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Stunning party makeovers, engagement looks, and bridal styling by Isma and her experienced artists.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Flawless Finish</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service 4 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Facial Waxing & Threading</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Gentle, precise threading and facial waxing with a light touch to ensure minimal discomfort and smooth results.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Pain-Free Touch</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service 5 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-eye" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Eye Treatments & Brows</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Perfect eyebrow shaping, tinting, and eye enhancement treatments to define your features beautifully.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Precise Shaping</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>

            <!-- Service 6 -->
            <div class="bg-stone-50 rounded-2xl p-8 border border-stone-200 hover:border-rose-300 transition-all duration-300 hover:shadow-lg group">
              <div class="w-12 h-12 rounded-xl bg-white shadow-sm flex items-center justify-center text-rose-700 mb-6 group-hover:bg-rose-700 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-graduation-cap" class="w-6 h-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">IH Beauty Academy</h3>
              <p class="text-stone-600 text-sm leading-relaxed mb-6">
                Professional beauty, makeup, and salon training courses. Master professional techniques from certified experts.
              </p>
              <div class="flex items-center text-rose-700 font-medium text-sm gap-1">
                <span>Learn from Experts</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-stone-100/70 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
                Why Clients Choose Us
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                An exceptional salon experience every single time.
              </h2>
              <p class="text-stone-600 leading-relaxed">
                We pride ourselves on creating a comfortable, relaxing space where every client is valued. From our owner Isma's expert touch to our humble, attentive staff, we go above and beyond to make sure your results are spot-on.
              </p>
              <div class="pt-2">
                <UButton
                  to="#contact"
                  class="bg-stone-900 hover:bg-stone-800 text-white font-medium px-6 py-3"
                >
                  Book Your Appointment
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-sm space-y-3">
                <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700">
                  <UIcon name="i-lucide-heart" class="w-5 h-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-stone-900">Welcoming Atmosphere</h3>
                <p class="text-stone-600 text-sm">
                  Feel completely comfortable and relaxed from the moment you step through our doors.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-sm space-y-3">
                <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700">
                  <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-stone-900">Top-Notch Cleanliness</h3>
                <p class="text-stone-600 text-sm">
                  Immaculate hygiene standards across all tools, equipment, and salon spaces.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-sm space-y-3">
                <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700">
                  <UIcon name="i-lucide-sparkle" class="w-5 h-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-stone-900">Light Hands & Gentle Care</h3>
                <p class="text-stone-600 text-sm">
                  Experienced practitioners ensuring comfortable, virtually painless threading and waxing.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-sm space-y-3">
                <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700">
                  <UIcon name="i-lucide-tag" class="w-5 h-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-stone-900">Reasonable Pricing</h3>
                <p class="text-stone-600 text-sm">
                  Exceptional luxury and professional care at fair, transparent, and accessible prices.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
                Testimonials
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Loved by Our Wonderful Clients
              </h2>
              <p class="text-stone-600">
                Read genuine reviews from clients who experienced our services firsthand.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-stone-50 px-5 py-3 rounded-2xl border border-stone-200 shrink-0">
              <div class="text-3xl font-serif font-bold text-stone-900">4.9</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <p class="text-xs text-stone-500 mt-0.5">169 Google Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviewsList" 
              :key="review.review_id"
              class="bg-stone-50 rounded-2xl p-8 border border-stone-200 flex flex-col justify-between shadow-sm hover:shadow-md transition-shadow"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-stone-400">{{ review.When }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <img 
                    :src="review.ProfilePicture" 
                    :alt="review.Name" 
                    class="w-10 h-10 rounded-full object-cover border border-stone-300"
                    loading="lazy"
                  />
                  <div>
                    <h4 class="font-bold text-stone-900 text-sm">{{ review.Name }}</h4>
                    <p class="text-xs text-stone-500">Verified Google Review</p>
                  </div>
                </div>
                <div v-if="review.reply_text_original" class="text-xs text-rose-700 font-medium bg-rose-50 px-2.5 py-1 rounded-lg">
                  Owner Replied
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
              Schedule
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              We are open every day of the week to serve you. Plan your visit accordingly.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-sm overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="(hours, day) in openHoursList" 
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-rose-50/50 font-semibold text-rose-900': isToday(day) }"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 text-stone-900" :class="{ 'text-rose-700': isToday(day) }">{{ day }}</span>
                  <span v-if="isToday(day)" class="text-xs bg-rose-700 text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <span class="text-stone-600 font-medium" :class="{ 'text-rose-700': isToday(day) }">{{ hours.join(', ') }}</span>
              </div>
            </div>
            <div class="bg-stone-50 px-6 py-4 border-t border-stone-200 text-center text-xs text-stone-500 flex items-center justify-center gap-2">
              <UIcon name="i-lucide-clock" class="w-4 h-4 text-rose-700" />
              <span>Timezone: Asia/Karachi. Appointments are recommended.</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location / Visit Us -->
      <section class="py-20 md:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-50 border border-rose-100 px-3.5 py-1.5 rounded-full text-rose-800 text-xs font-semibold tracking-wide uppercase">
                Location & Contact
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Visit Our Salon in D-12 Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located in the basement of Aim Arcade, near Meezan Bank in D-12 Markaz. Drop by or call us to schedule your appointment today.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Address</h3>
                    <p class="text-stone-600 text-sm mt-0.5">Shop no 23, Basement of Aim Arcade, near Meezan Bank, D-12 Markaz, Islamabad, 44000, Pakistan</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-xl bg-rose-50 flex items-center justify-center text-rose-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Phone Number</h3>
                    <a href="tel:+923005610691" class="text-rose-700 hover:underline text-sm font-medium block mt-0.5">+92 300 5610691</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  to="https://www.google.com/maps/place/IH+Beauty+parlour+salon+%26+Academy/data=!4m7!3m6!1s0x38dfbd000821e5ad:0x1f77b3227649723e!8m2!3d33.7015208!4d72.9497139!16s%2Fg%2F11ylzpgrmq!19sChIJreUhCAC93zgRPnJJdiKzdx8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                  target="_blank"
                  rel="noopener noreferrer"
                  icon="i-lucide-navigation"
                  class="bg-rose-700 hover:bg-rose-800 text-white font-medium px-6 py-3"
                >
                  Get Directions on Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-stone-100 rounded-2xl p-4 border border-stone-200 shadow-sm h-[400px] flex flex-col items-center justify-center text-center relative overflow-hidden">
                <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#e11d48_1px,transparent_1px)] [background-size:16px_16px]"></div>
                <div class="w-16 h-16 rounded-full bg-rose-100 flex items-center justify-center text-rose-700 mb-4 shadow-sm z-10">
                  <UIcon name="i-lucide-map-pin" class="w-8 h-8 animate-bounce" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900 z-10">IH Beauty parlour salon & Academy</h3>
                <p class="text-stone-600 text-sm max-w-sm mt-2 z-10">
                  D-12 Markaz, Islamabad (Basement of Aim Arcade, near Meezan Bank)
                </p>
                <div class="mt-6 z-10">
                  <UButton
                    to="https://www.google.com/maps/place/IH+Beauty+parlour+salon+%26+Academy/data=!4m7!3m6!1s0x38dfbd000821e5ad:0x1f77b3227649723e!8m2!3d33.7015208!4d72.9497139!16s%2Fg%2F11ylzpgrmq!19sChIJreUhCAC93zgRPnJJdiKzdx8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                    target="_blank"
                    rel="noopener noreferrer"
                    color="neutral"
                    variant="outline"
                    class="bg-white border-stone-300 text-stone-800 shadow-sm hover:bg-stone-50"
                  >
                    Open Google Maps View
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact / Call to Action Section -->
      <section id="contact" class="py-20 md:py-28 bg-stone-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:24px_24px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-rose-900/50 border border-rose-700/50 px-3.5 py-1.5 rounded-full text-rose-200 text-xs font-semibold tracking-wide uppercase">
                Get In Touch
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white tracking-tight">
                Ready to Experience Ultimate Beauty Care?
              </h2>
              <p class="text-stone-300 leading-relaxed">
                Book your appointment today or reach out to us directly for inquiries about our salon treatments, bridal packages, or academy courses.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-rose-900/50 border border-rose-700/50 flex items-center justify-center text-rose-300 shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-400">Call Us Directly</p>
                    <a href="tel:+923005610691" class="text-lg font-bold text-white hover:text-rose-300 transition-colors">+92 300 5610691</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-rose-900/50 border border-rose-700/50 flex items-center justify-center text-rose-300 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-400">Location</p>
                    <p class="text-sm font-medium text-stone-200">D-12 Markaz, Islamabad, Pakistan</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-800 p-8 rounded-3xl border border-stone-700 shadow-2xl space-y-6">
                <h3 class="font-serif text-2xl font-bold text-white">Book Your Appointment</h3>
                <p class="text-stone-400 text-sm">
                  We are ready to welcome you. Contact us via phone or visit our salon in D-12 Markaz to reserve your spot with Isma and her team.
                </p>

                <div class="space-y-4 pt-2">
                  <UButton
                    to="tel:+923005610691"
                    size="xl"
                    block
                    class="bg-rose-700 hover:bg-rose-800 text-white font-medium py-4 shadow-md justify-center"
                    icon="i-lucide-phone"
                  >
                    Call Now: +92 300 5610691
                  </UButton>

                  <UButton
                    to="https://www.google.com/maps/place/IH+Beauty+parlour+salon+%26+Academy/data=!4m7!3m6!1s0x38dfbd000821e5ad:0x1f77b3227649723e!8m2!3d33.7015208!4d72.9497139!16s%2Fg%2F11ylzpgrmq!19sChIJreUhCAC93zgRPnJJdiKzdx8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
                    target="_blank"
                    rel="noopener noreferrer"
                    size="xl"
                    color="neutral"
                    variant="outline"
                    block
                    class="border-stone-600 text-stone-200 hover:bg-stone-700 justify-center"
                    icon="i-lucide-navigation"
                  >
                    Get Directions
                  </UButton>
                </div>

                <div class="text-center pt-2 text-xs text-stone-400">
                  Open daily from 11:30 AM to 8:30 PM
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-stone-950 text-stone-400 py-16 border-t border-stone-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-8 h-8 rounded-full bg-rose-900/50 flex items-center justify-center text-rose-300 font-bold text-sm">
                  IH
                </div>
                <span class="font-serif text-base font-bold text-white tracking-tight">
                  IH Beauty Parlour Salon & Academy
                </span>
              </div>
              <p class="text-xs text-stone-400 leading-relaxed">
                Professional beauty salon, skincare treatments, makeup, and academy training located in D-12 Markaz, Islamabad.
              </p>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm mb-4">Quick Links</h4>
              <ul class="space-y-2 text-xs">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services & Academy</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact & Location</a></li>
              </ul>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm mb-4">Services</h4>
              <ul class="space-y-2 text-xs">
                <li><span class="text-stone-400">Hydra Facials & Skincare</span></li>
                <li><span class="text-stone-400">Haircuts & Styling</span></li>
                <li><span class="text-stone-400">Party & Bridal Makeover</span></li>
                <li><span class="text-stone-400">Facial Waxing & Threading</span></li>
                <li><span class="text-stone-400">IH Beauty Academy Courses</span></li>
              </ul>
            </div>

            <div>
              <h4 class="font-bold text-white text-sm mb-4">Contact Info</h4>
              <ul class="space-y-2 text-xs">
                <li>Shop no 23, Basement of Aim Arcade, near Meezan Bank, D-12 Markaz, Islamabad</li>
                <li><a href="tel:+923005610691" class="text-rose-400 hover:underline">+92 300 5610691</a></li>
                <li>Open Daily: 11:30 AM – 8:30 PM</li>
              </ul>
            </div>
          </div>

          <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} IH Beauty parlour salon & Academy. All rights reserved.</p>
            <div class="flex items-center gap-4">
              <span>Owner: Isma</span>
              <span>•</span>
              <span>Islamabad, Pakistan</span>
            </div>
          </div>
        </div>
      </footer>
    </UApp>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const mobileMenuOpen = ref(false)

const business = {
  title: 'IH Beauty parlour salon & Academy',
  category: 'Beauty salon',
  description: 'IH Beauty parlour salon & Academy is a top-rated beauty salon in D-12 Markaz, Islamabad offering expert hydra facials, haircuts, party makeup, waxing, threading, and professional academy training led by Isma.',
  address: 'Shop no 23, Basement of Aim Arcade, near Meezan Bank, D-12 Markaz, Islamabad, 44000, Pakistan',
  phone: '+92 300 5610691',
}

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: business.description,
  ogTitle: business.title,
  ogDescription: business.description,
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const openHoursList = {
  Monday: ['11:30 AM–8:30 PM'],
  Tuesday: ['11:30 AM–8:30 PM'],
  Wednesday: ['11:30 AM–8:30 PM'],
  Thursday: ['11:30 AM–8:30 PM'],
  Friday: ['11:30 AM–8:30 PM'],
  Saturday: ['11:30 AM–8:30 PM'],
  Sunday: ['11:30 AM–8:30 PM']
}

const reviewsList = [
  {
    Name: 'Dania Khan',
    ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJCHccLFIr1pZNkNv7IxMop5IpPw9uZIVwKIy80wbjI2YFMuA=s120-c-rp-mo-br100',
    Rating: 5,
    Description: 'I had an amazing experience at IH beauty parlour and salon! Every single aspect—from the welcoming atmosphere and cleanliness to the quality of care—was top-notch. Owner Isma truly rocks! She is talented, attentive, and makes you feel completely comfortable.',
    When: '2 weeks ago',
    review_id: '1',
    reply_text_original: 'Thank you so so much.'
  },
  {
    Name: 'Kainat Unar',
    ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVD8_Nml5tdO5HRXQlMaR1aMdSc05oitFMS2cjh9Y-s8C8iCHvGFQ=s120-c-rp-mo-br100',
    Rating: 5,
    Description: 'The owner herself did my facial waxing and threading and her hand were so light on me i didn’t felt any pain .. reasonable price and humble staff ..',
    When: 'a week ago',
    review_id: '2',
    reply_text_original: 'Thank you dear.'
  },
  {
    Name: 'Syed Sehrish Batool',
    ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIGIZPAjVhsWkE7EcTiwptmIJDEpp-v9QmtJEvbXbVbzUfMzQ=s120-c-rp-mo-br100',
    Rating: 5,
    Description: 'Very good service its my 2rd time to came in this salon really satisfy and happy .keep it up done my Hydra facial and eyes',
    When: '2 weeks ago',
    review_id: '3',
    reply_text_original: 'Thanks dear'
  },
  {
    Name: 'Sufana Khan',
    ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUU3WWRn7v8z6ToshoBLO-W9IImHDURW1RbtfWnaSwbz9zEFF_L=s120-c-rp-mo-br100',
    Rating: 5,
    Description: 'I had a wonderful experience at this beauty parlour! They did an amazing job with my haircut, and I absolutely loved the result. The service was great, and I’ll definitely be coming back again!',
    When: '2 months ago',
    review_id: '4',
    reply_text_original: 'Thanks dear.'
  },
  {
    Name: 'Farah Mussarat',
    ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVkAHTYBHd_F7UzLLGqGQfhgFd2A7_1iPAgURKY3URzYyJhvvLgtw=s120-c-rp-mo-br100',
    Rating: 5,
    Description: 'V good service its my 3rd time to came in this salon really satisfy n happy .keep it up done my party makover n eyes brows.',
    When: 'a month ago',
    review_id: '5',
    reply_text_original: 'Thanks dear.'
  }
]

const isToday = (dayName: string) => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  return days[todayIndex] === dayName
}
</script>
