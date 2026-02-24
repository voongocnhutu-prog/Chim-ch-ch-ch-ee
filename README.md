!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Dalat 12.9 – Youth Trip</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            skysoft: "#eaf6ff",
            nightblue: "#1e2a38",
            peachlight: "#ffb38a",
            lavender: "#cdb4db"
          }
        }
      }
    }
  </script>
</head>

<body class="bg-skysoft text-gray-800">

<!-- NAVBAR -->
<header class="fixed w-full top-0 bg-white shadow-md z-50">
  <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
    <h1 class="font-bold text-xl text-nightblue">Dalat 12.9</h1>
    <div class="space-x-6 hidden md:block">
      <a href="#story" class="hover:text-peachlight transition">Hành Trình</a>
      <a href="#moments" class="hover:text-peachlight transition">Khoảnh Khắc</a>
      <a href="#team" class="hover:text-peachlight transition">Team</a>
    </div>
  </div>
</header>

<!-- HERO -->
<section class="pt-24 h-screen relative flex items-center justify-center text-white">
  <img src="https://i.ibb.co/Zk1cwcW/image.png"
       class="absolute inset-0 w-full h-full object-cover">
  <div class="absolute inset-0 bg-gradient-to-r from-nightblue/80 to-black/40"></div>

  <div class="relative text-center px-6">
    <h2 class="text-5xl md:text-7xl font-extrabold mb-6">
      Chim chích chòe
    </h2>
    <p class="text-lg md:text-xl mb-8 opacity-90">
     Lớp 12.9 - THPT Huỳnh Văn Nghệ
     <p class="text-lg md:text-xl mb-8 opacity-90">
      Chim chích chòe, đã bay thì phải chất !
      
    </p>
    <a href="#story"
       class="px-8 py-3 bg-peachlight text-white rounded-full shadow-lg hover:scale-105 transition">
      Lướt xem
    </a>
  </div>
</section>

<!-- STORY SECTION -->
<section id="story" class="max-w-6xl mx-auto px-6 py-24">
  <h2 class="text-4xl font-bold text-center mb-16 text-nightblue">
    Hành Trình Tại Đà Lạt
  </h2>

  <div class="space-y-16">

    <!-- DAY 1 -->
    <div class="flex flex-col md:flex-row gap-10 items-center">
      <img src="https://i.ibb.co/Y7RFwjTM/image.png"
           class="md:w-1/2 rounded-3xl shadow-xl hover:scale-105 transition">
      <div class="md:w-1/2">
        <h3 class="text-2xl font-bold mb-4 text-peachlight">Ngày 1 – Bở ngỡ, hồi hợp </h3>
        <p class="mb-3 text-gray-600">
              Đà Lạt đón tụi mình bằng cái lạnh bất ngờ. Nhiều đứa chưa kịp chuẩn bị áo ấm,
  vừa xuống xe là run nhẹ luôn. Ban đầu còn bỡ ngỡ, hơi mệt sau chuyến đi dài,
  nhưng càng về tối càng thấy háo hức. Cái cảm giác lần đầu đi xa cùng nhau,
  vừa lạ vừa vui, chắc sẽ không quên được.
        </p>
        <ul class="space-y-2 text-sm text-gray-500">
          <li> + Nhận phòng </li>
          <li> + Tham quan Quảng trường </li>
          <li> + Chợ đêm tấp nập </li>
        </ul>
      </div>
    </div>

    <!-- DAY 2 -->
    <div class="flex flex-col md:flex-row-reverse gap-10 items-center">
      <img src="https://i.ibb.co/G44Fm3kN/image.png"
           class="md:w-1/2 rounded-3xl shadow-xl hover:scale-105 transition">
      <div class="md:w-1/2">
        <h3 class="text-2xl font-bold mb-4 text-lavender">Ngày 2 – Đáng nhớ, bất ngờ </h3>
        <p class="mb-3 text-gray-600">
          Đi chơi vui vẻ cả ngày, chụp nhiều hình với bạn bè
        </p>
        <ul class="space-y-2 text-sm text-gray-500">
          <li> + Mongo land</li>
          <li> + Đêm gala </li>
          <li> + Chợ đêm Đà Lạt</li>
        </ul>
      </div>
    </div>

    <!-- DAY 3 -->
    <div class="flex flex-col md:flex-row gap-10 items-center">
      <img src="https://i.ibb.co/1Jnpkt8X/image.png"
           class="md:w-1/2 rounded-3xl shadow-xl hover:scale-105 transition">
      <div class="md:w-1/2">
        <h3 class="text-2xl font-bold mb-4 text-peachlight">Ngày 3 – Tiếc nuối, không nỡ về </h3>
        <p class="mb-3 text-gray-600">
          Sẽ mãi nhớ kỷ niệm này
        </p>
        <ul class="space-y-2 text-sm text-gray-500">
          <li> + Đi chùa </li>
          <li> + Ăn trưa </li>
          <li> + Trở về nhà </li>
        </ul>
      </div>
    </div>

  </div>
</section>

<!-- GALLERY -->
<section id="moments" class="bg-white py-24 px-6">
  <h2 class="text-4xl font-bold text-center mb-16 text-nightblue">
        Thanh Xuân
  </h2>

  <div class="max-w-6xl mx-auto">

    <!-- Ảnh lớn nổi bật -->
    <div class="mb-8">
      <img src="https://i.ibb.co/99mWsFF4/image.png"
           class="w-full h-[400px] object-cover rounded-3xl shadow-xl hover:scale-105 transition duration-500">
    </div>

    <!-- 3 ảnh nhỏ bên dưới -->
    <div class="grid md:grid-cols-3 gap-6">

      <div class="relative group overflow-hidden rounded-2xl shadow-lg">
        <img src="https://i.ibb.co/jk4NPgbW/image.png"
             class="w-full h-64 object-cover group-hover:scale-110 transition duration-300">
        <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center text-white font-semibold">
          Đêm gala
        </div>
      </div>

      <div class="relative group overflow-hidden rounded-2xl shadow-lg">
        <img src="https://i.ibb.co/nN1MSFnp/image.png"
             class="w-full h-64 object-cover group-hover:scale-110 transition duration-300">
        <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center text-white font-semibold">
          Nhà thờ Mai Anh
        </div>
      </div>

      <div class="relative group overflow-hidden rounded-2xl shadow-lg">
        <img src="https://i.ibb.co/WN9n7WqS/image.png"
             class="w-full h-64 object-cover group-hover:scale-110 transition duration-300">
        <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition flex items-center justify-center text-white font-semibold">
          Cồng chiên
        </div>
      </div>

    </div>

  </div>
</section>
<!-- TEAM --> 
     <section id="team" class="py-24 px-6 bg-gradient-to-r from-lavender to-peachlight text-white text-center"> 
     <h2 class="text-4xl font-bold mb-8">Chim chích chòe 12.9</h2> 
     <p class="text-sm opacity-90"> 
       Vũ Lê Ngọc Châu 05_12.9
       <p class="text-sm opacity-90"> 
       Võ Ngọc Như Tú 39_12.9
     </p> 
      </section> <!-- FOOTER -->
      <footer class="bg-nightblue text-white text-center py-8 text-sm"> <p>Liên hệ: dalatmaidinh@gmail.com</p> 
    <p class="mt-2 opacity-70">© 2026 Đà Lạt 12.9 </p> 
   </footer> 
    </body>
</html>
