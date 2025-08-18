<script lang="ts">
  import { goto } from "$app/navigation";
  // Main Img import
  import logo from '$lib/assets/Img/logo.png';
  import PizzaIcon from '$lib/assets/Img/PizzaIcon.png';

  // MenuImg import
  import SosisChed from '$lib/assets/MenuImg/Sosis_cheddar.jpeg';
  import MozarellSosis from '$lib/assets/MenuImg/Sosis_moza.png';
  import CheeseLove from '$lib/assets/MenuImg/Cheese_Lovers.jpeg';
  import ChickenSupreme from '$lib/assets/MenuImg/Chicken_supreme.jpeg';
  import Bakso from '$lib/assets/MenuImg/Bakso.jpeg';
  import Sosis from '$lib/assets/MenuImg/Sosis.jpeg';


  // Pizzas Array
  const pizzas = [
    {
      id: 1,
      name: "Cheddar Sosis",
      description: "Pizza dengan topping Keju Cheddar dan Sosis",
      price: "15.000",
      image: SosisChed // Update with actual image path
    },
    {
      id: 2,
      name: "Mozarella Sosis",
      description: "Pizza dengan topping Keju Mozarella dan Sosis",
      price: "18.000",
      image: MozarellSosis
    },
    {
      id: 3,
      name: "Cheese Lovers",
      description: "Pizza dengan perpaduan keju Cheddar + Mozarella",
      price: "25.000",
      image: CheeseLove
    },
    {
      id: 4,
      name: "Chicken Supreme",
      description: "Pizza dengan topping keju, ayam suwir, dan Sosis",
      price: "30.000",
      image: ChickenSupreme
    }
  ];

  // Snacks Array
  const Snacks = [
    {
      id: 1,
      name: "Bakso",
      description: "Original/Digoreng/Dibakar",
      price: "10.000",
      image: Bakso // Update with actual image path
    },
    {
      id: 2,
      name: "Sosis",
      description: "Digoreng/Dibakar",
      price: "10.000",
      image: Sosis
    }
  ];

  // Drinks Array
  const drinks = [
    {
      id: 1,
      name: "Es-Teh",
      description: "Minuman Es teh biasa",
      price: "3.000",
      image: "/images/pepperoni.jpg" // Update with actual image path
    },
    {
      id: 2,
      name: "Minuman Dingin Jumbo",
      description: "Minuman Dingin dengan ukuran cup yang lebih besar",
      price: "10.000",
      image: "/images/vegetarian.jpg"
    },
    {
      id: 3,
      name: "Sticky Milk (Mid Size)",
      description: "Sticky Milk dengan Ukuran Medium",
      price: "10.000",
      image: "/images/cheese.jpg"
    },
    {
      id: 4,
      name: "Sticky Milk (Jumbo Size)",
      description: "Sticky Milk dengan Ukuran cup lebih besar",
      price: "15.000",
      image: "/images/meatlovers.jpg"
    },
    {
      id: 5,
      name: "Smoothies (Mid Size)",
      description: "Smoothies dengan Ukuran Medium",
      price: "10.000",
      image: "/images/veggiesupreme.jpg"
    },
    {
      id: 6,
      name: "Smoothies (Jumbo Size)",
      description: "Smoothies dengan Ukuran cup lebih besar",
      price: "15.000",
      image: "/images/hawaiian.jpg"
    }
  ];

</script>

<!-- Header Section -->
<header class="flex items-center justify-between bg-white px-6 py-4 shadow-md fixed top-0 w-full z-50">
  <!-- Left section with logo and title -->
  <div class="flex items-center gap-4">
    <!-- Circular logo -->
    <div class="flex h-15 w-15 rounded-full items-center justify-center bg-red-600">
      <span class="text-xl font-bold text-white"><img src={logo} alt="logo" /></span>
    </div>
    
    <!-- Primary header -->
    <h1 class="text-3xl font-bold text-gray-900">UmmahFoodz</h1>
  </div>

  <!-- Navigation buttons -->
  <nav class="flex gap-4 md:gap-6">
    <button id="#Pizzas" onclick={() => goto('/#Pizzas')}
      class="rounded-lg px-3 py-1.5 md:px-5 md:py-2.5 text-sm md:text-base font-medium text-gray-700 transition-colors hover:bg-red-50 hover:text-red-600"
    >
      Pizzas
    </button>
    <button id="#Snacks" onclick={() => goto('/#Snacks')}
      class="rounded-lg px-3 py-1.5 md:px-5 md:py-2.5 text-sm md:text-base font-medium text-gray-700 transition-colors hover:bg-red-50 hover:text-red-600"
    >
      Snacks
    </button>
    <button id="#Drinks" onclick={() => goto('/#Drinks')}
      class="rounded-lg px-3 py-1.5 md:px-5 md:py-2.5 text-sm md:text-base font-medium text-gray-700 transition-colors hover:bg-red-50 hover:text-red-600"
    >
      Drinks
    </button>
  </nav>
</header>

<!-- TopSection (Hero Section) -->
 <div class="flex flex-col lg:flex-row items-center justify-center gap-16 px-6 py-12 md:py-24 mt-8 md:mt-16">
  <!-- Left Column with Animated Text -->
  <div class="flex-1 max-w-3xl lg:max-w-2xl xl:max-w-3xl">
    <div class="mb-12 md:mb-16 lg:mb-20 items-center justify-center">

      <h1 class="text-4xl md:text-6xl lg:text-8xl font-bold mb-8 md:mb-12 lg:mb-16 leading-tight">
        <span class="block opacity-0 animate-fade-in" style="animation-delay: 0.2s">WELCOME</span>
        <span class="block opacity-0 animate-fade-in" style="animation-delay: 0.4s">to Our</span>
        <span class="block text-gradient opacity-0 animate-fade-in pt-2 pb-2" style="animation-delay: 0.6s">WEB Page</span>
      </h1>
      
      <p class="text-lg md:text-xl text-gray-600 max-w-2xl opacity-0 animate-slide-up" style="animation-delay: 1s">
        Experience the taste of authentic foods for student made with passion and the love. 
        At UmmahFoodz, we bring the oven-fired perfection right to your doorstep.
      </p>
    </div>

    <!-- <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-6">
      <div class="bg-white rounded-xl p-6 shadow-lg opacity-0 animate-slide-up" style="animation-delay: 1.2s">
        <div class="text-3xl text-red-500 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 20 20" fill="currentColor">
            <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z" />
          </svg>
        </div>
        <h3 class="text-xl font-bold mb-2">Authentic Recipes</h3>
        <p class="text-gray-600">Handcrafted using traditional Italian techniques and recipes passed down for generations.</p>
      </div>
      
      <div class="bg-white rounded-xl p-6 shadow-lg opacity-0 animate-slide-up" style="animation-delay: 1.4s">
        <div class="text-3xl text-red-500 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M6.267 3.455a3.066 3.066 0 001.745-.723 3.066 3.066 0 013.976 0 3.066 3.066 0 001.745.723 3.066 3.066 0 012.812 2.812c.051.643.304 1.254.723 1.745a3.066 3.066 0 010 3.976 3.066 3.066 0 00-.723 1.745 3.066 3.066 0 01-2.812 2.812 3.066 3.066 0 00-1.745.723 3.066 3.066 0 01-3.976 0 3.066 3.066 0 00-1.745-.723 3.066 3.066 0 01-2.812-2.812 3.066 3.066 0 00-.723-1.745 3.066 3.066 0 010-3.976 3.066 3.066 0 00.723-1.745 3.066 3.066 0 012.812-2.812zm7.44 5.252a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
          </svg>
        </div>
        <h3 class="text-xl font-bold mb-2">Fresh Ingredients</h3>
        <p class="text-gray-600">Daily sourced organic vegetables and premium meats for the perfect flavor.</p>
      </div>
      
      <div class="bg-white rounded-xl p-6 shadow-lg opacity-0 animate-slide-up" style="animation-delay: 1.6s">
        <div class="text-3xl text-red-500 mb-4">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10" viewBox="0 0 20 20" fill="currentColor">
            <path d="M8 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0zM15 16.5a1.5 1.5 0 11-3 0 1.5 1.5 0 013 0z" />
            <path d="M3 4a1 1 0 00-1 1v10a1 1 0 001 1h1.05a2.5 2.5 0 014.9 0H10a1 1 0 001-1v-1a1 1 0 011-1h2a1 1 0 011 1v1a1 1 0 001 1h1.05a2.5 2.5 0 014.9 0H19a1 1 0 001-1V5a1 1 0 00-1-1H3zM14 7a1 1 0 011-1h2a1 1 0 011 1v2a1 1 0 01-1 1h-2a1 1 0 01-1-1V7z" />
          </svg>
        </div>
        <h3 class="text-xl font-bold mb-2">Fast Delivery</h3>
        <p class="text-gray-600">Hot and fresh pizza delivered to your door in 30 minutes or less, guaranteed!</p>
      </div>
    </div> -->
  </div>
  
  <!-- Right Column with Social Box -->
  <div class="flex-1 max-w-lg w-full">

    <div class="bg-white rounded-2xl shadow-xl p-8 w-full animate-float">
      <div class="flex flex-col items-center">
        <!-- Logo -->
        <div class="w-32 h-32 rounded-full bg-gradient-to-br from-red-500 to-orange-500 flex items-center justify-center mb-6">
          <span class="text-5xl font-bold text-white"><img src={PizzaIcon} alt="Icon"/></span>
        </div>
    
        <h2 class="text-3xl font-bold text-gray-800 mb-2">UmmahFoodz</h2>
        <p class="text-gray-500 mb-8 text-center">Kunjungi Laman kami!</p>
    
        <!-- Social Buttons -->
        <div class="flex flex-col gap-6 w-full">
          <div class="bg-gradient-to-r from-green-500 to-green-600 rounded-xl p-4 flex items-center gap-4">
            <div class="bg-white p-3 rounded-full">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-green-600" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-6.29-3.062l-.38 1.253s-.191.487-.547.292c-.356-.193-.715-.618-.715-.618-.1-.124-.191-.215-.286-.215-.099 0-.149.025-.149.124 0 .149.52.867.793 1.164.273.297.52.223.52.223l1.65-.843c.173-.087.149-.26.149-.26s-.025-.173-.124-.248c-.099-.074-.297-.05-.396-.025zM20.852 11.79c-.694-1.124-1.488-1.035-1.488-1.035l-.421.027c-.124.008-.248.025-.322.05-.099.033-.211.083-.211.083s-.173.075-.396.198c-.545.36-.842.553-.842.553s-.024.017-.041.033c-.074.05-.173.124-.173.231 0 .124.074.223.223.372.446.446.892.892.892.892s.149.149.223.26c.075.112.075.198.05.26-.025.062-.05.111-.05.111s-.074.347-.198.644c-.124.297-.248.545-.248.545s-.025.05-.05.075c-.074.099-.223.149-.396.074-.173-.074-.843-.322-1.587-.843-.744-.521-1.24-1.017-1.24-1.017s-.099-.099-.074-.223c.025-.124.124-.223.124-.223s5.203-3.746 5.453-3.976c.248-.231.372-.174.372-.174l1.735.115c.124.008.198.008.272.033.074.025.124.05.149.05.074.025.124.099.099.198-.025.099-.446.644-.793 1.091" />
              </svg>
            </div>
            <div>
              <h3 class="font-bold text-white text-lg">WhatsApp</h3>
              <p class="text-green-100 text-sm">Chat with us for orders</p>
            </div>
          </div>
      
          <div class="bg-gradient-to-r from-blue-500 to-blue-600 rounded-xl p-4 flex items-center gap-4">
            <div class="bg-white p-3 rounded-full">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
              </svg>
            </div>
            <div>
              <h3 class="font-bold text-white text-lg">Find Us</h3>
              <p class="text-blue-100 text-sm">Locate our nearest outlet</p>
            </div>
          </div>
          
          <div class="bg-gradient-to-r from-pink-500 via-red-500 to-orange-500 rounded-xl p-4 flex items-center gap-4">
            <div class="bg-white p-3 rounded-full">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-pink-600" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z" />
              </svg>
            </div>
            <div>
              <h3 class="font-bold text-white text-lg">Instagram</h3>
              <p class="text-pink-100 text-sm">Follow for daily specials</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div> 
</div>

<!-- PizzaBox Section -->
<div id="Pizzas" class="max-w-7xl mx-auto px-4 py-12">
  <h2 class="text-4xl font-bold text-gray-900 mb-8 text-center">
    Our Signature Pizzas
    <div class="w-24 h-1 bg-primary mx-auto mt-4"></div>
  </h2>

  <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-1 lg:grid-cols-2 gap-4 md:gap-8">
    {#each pizzas as pizza (pizza.id)}
      <div class="bg-white rounded-xl md:rounded-2xl shadow-md md:shadow-lg overflow-hidden transform transition duration-300 hover:scale-[1.02]">
        <div class="md:h-88 bg-gradient-to-r from-red-100 to-orange-100 flex items-center justify-center">
          <img src={pizza.image} alt={pizza.name} class="w-full h-full object-cover" />
        </div>
        <div class="p-4 md:p-6">
          <h3 class="text-lg md:text-xl font-bold text-gray-900 mb-1 md:mb-2">{pizza.name}</h3>
          <p class="text-xs md:text-sm text-gray-600 mb-2 md:mb-4">{pizza.description}</p>
          <div class="flex items-center justify-between">
            <span class="text-xl md:text-2xl font-bold text-primary">Rp.{pizza.price}</span>
            <button class="bg-primary text-white px-3 py-1.5 md:px-4 md:py-2 text-sm md:text-base rounded md:rounded-lg hover:bg-red-700 transition-colors">
              Order Now
            </button>
          </div>
        </div>
      </div>
    {/each}
  </div>
</div>

<!-- SnacksBox Section -->
<div id="Snacks" class="max-w-7xl mx-auto px-4 py-12">

  <h2 class="text-4xl font-bold text-gray-900 mb-8 text-center">
    Our Signature Snacks
    <div class="w-24 h-1 bg-primary mx-auto mt-4"></div>
  </h2>

  <div class="grid grid-cols md:grid-cols-2 lg:grid-cols-2 gap-8">
    {#each Snacks as Snack (Snack.id)}
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden transform transition duration-300 hover:scale-105">
        <div class="md:h-88 bg-gradient-to-r from-red-100 to-orange-100 flex items-center justify-center">
          <img src={Snack.image} alt={Snack.name} class="w-full h-full object-cover" />
        </div>
        
        <div class="p-6">
          <h3 class="text-xl font-bold text-gray-900 mb-2">{Snack.name}</h3>
          <p class="text-gray-600 mb-4 text-sm">{Snack.description}</p>
          <div class="flex items-center justify-between">
            <span class="text-2xl font-bold text-primary">Rp.{Snack.price}</span>
            <button class="bg-primary text-white px-4 py-2 rounded-lg hover:bg-red-700 transition-colors">
              Order Now
            </button>
          </div>
        </div>
      </div>
    {/each}
  </div>
</div>

<!-- Drinks Section -->
 <div id="Drinks" class="max-w-7xl mx-auto px-4 py-12">
  <h2 class="text-4xl font-bold text-gray-900 mb-8 text-center">
    Our Signature Drinks
    <div class="w-24 h-1 bg-primary mx-auto mt-4"></div>
  </h2>

  <div class="grid grid-cols-1 md:grid-cols-1 lg:grid-cols-2 gap-8">
    {#each drinks as drink (drink.id)}
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden transform transition duration-300 hover:scale-105">
        <div class="h-48 md:h-88 bg-gradient-to-r from-red-100 to-orange-100 flex items-center justify-center">
          <img src={drink.image} alt={drink.name} class="w-32 h-32 object-contain" />
        </div>
        
        <div class="p-6">
          <h3 class="text-xl font-bold text-gray-900 mb-2">{drink.name}</h3>
          <p class="text-gray-600 mb-4 text-sm">{drink.description}</p>
          <div class="flex items-center justify-between">
            <span class="text-2xl font-bold text-primary">Rp.{drink.price}</span>
            <button class="bg-primary text-white px-4 py-2 rounded-lg hover:bg-red-700 transition-colors">
              Order Now
            </button>
          </div>
        </div>
      </div>
    {/each}
  </div>
</div>

<!-- Footer Section -->
<div class="bg-gray-900 text-white py-10 px-4 md:px-8">
  <div class="max-w-6xl mx-auto">
    <div class="flex flex-col md:flex-row justify-between items-center gap-8">
      <!-- Left section - Contact & Copyright -->
      <div class="flex flex-col items-center md:items-start">
        <div class="flex items-center gap-3 mb-3">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-red-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
          </svg>
          <span class="text-base md:text-lg font-medium">
            <a href="https://wa.me/6285143450535" target="_blank">Info : 085143450535</a>
          </span>
        </div>
        
        <div class="flex items-center gap-2">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <span class="text-gray-400">@2025 UmmahFoodz</span>
        </div>
      </div>
      
      <!-- Right section - Opening hours -->
      <div class="text-center md:text-right">
        <div class="mb-2">
          <span class="text-xl font-bold text-red-500">Buka</span>
        </div>
        <div class="mb-1 text-lg">
          <span>Senin - Sabtu</span>
        </div>
        <div class="flex items-center justify-center md:justify-end gap-2">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-amber-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <span class="font-mono">14.50 - 22.00 WIB</span>
        </div>
      </div>
    </div>
    
    <!-- Divider and pizza decoration -->
    <div class="mt-10 pt-8 border-t border-gray-800 relative">
      <div class="flex justify-center">
        <div class="flex space-x-6">
          {#each Array(3) as _, i}
            <div class="relative w-10 h-10">
              <div class="absolute inset-0 flex items-center justify-center">
                <svg viewBox="0 0 100 100" class="w-full h-full text-red-600">
                  <path d="M50,15 A35,35 0 1,1 50,85 A35,35 0 1,1 50,15 Z" fill="currentColor" />
                  <circle cx="50" cy="50" r="30" fill="#FEF3C7" />
                  <circle cx="35" cy="35" r="5" fill="#EF4444" />
                  <circle cx="65" cy="35" r="5" fill="#EF4444" />
                  <circle cx="50" cy="60" r="5" fill="#EF4444" />
                  <circle cx="40" cy="70" r="5" fill="#EF4444" />
                  <circle cx="60" cy="70" r="5" fill="#EF4444" />
                </svg>
              </div>
            </div>
          {/each}
        </div>
      </div>
    </div>
    
    <!-- Bottom note -->
    <div class="mt-8 text-center text-gray-500 text-sm">
      <p>Made with ❤️ for food lovers everywhere</p>
    </div>
  </div>
</div>


<style>
  .animate-fade-in {
    animation: fadeIn 0.8s forwards;
  }
  .animate-slide-up {
    animation: slideUp 0.8s forwards;
  }
  .animate-float {
    animation: float 4s ease-in-out infinite;
  }
  .text-gradient {
    background: linear-gradient(90deg, #ef4444, #f97316);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }
</style>