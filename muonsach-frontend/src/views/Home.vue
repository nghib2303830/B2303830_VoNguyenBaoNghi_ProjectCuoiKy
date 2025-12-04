<style scoped>
@import "@/assets/css/home.css";
</style>

<template>
  <div class="home-wrapper">
    <div class="container py-5">
      <div class="row justify-content-center mb-4">
        <div class="col-8">
          <div id="bookCarousel" class="carousel slide shadow rounded-4 overflow-hidden" data-bs-ride="carousel">
            <div class="carousel-indicators">
              <button type="button" data-bs-target="#bookCarousel" data-bs-slide-to="0" class="active"
                aria-current="true" aria-label="Slide 1"></button>
              <button type="button" data-bs-target="#bookCarousel" data-bs-slide-to="1" aria-label="Slide 2"></button>
              <button type="button" data-bs-target="#bookCarousel" data-bs-slide-to="2" aria-label="Slide 3"></button>
            </div>
            <div class="carousel-inner">
              <div class="carousel-item active" data-bs-interval="4000">
                <img
                  src="https://cdn2.fptshop.com.vn/unsafe/1920x0/filters:format(webp):quality(75)/2024_2_26_638445537895256111_anh-dai-dien.jpg"
                  class="d-block w-100 carousel-img" alt="Thư viện sách">
                <div class="carousel-caption d-none d-md-block bg-blur">
                  <h5>Kho tàng tri thức vô tận</h5>
                  <p>Khám phá hàng ngàn đầu sách hấp dẫn đang chờ đón bạn.</p>
                </div>
              </div>
              <div class="carousel-item" data-bs-interval="4000">
                <img src="https://tonhat.com/wp-content/uploads/2021/09/tonhat-banner-sach.jpg"
                  class="d-block w-100 carousel-img" alt="Đọc sách">
                <div class="carousel-caption d-none d-md-block bg-blur">
                  <h5>Chữa lành từ bên trong</h5>
                  <p>Tìm kiếm sự bình yên trong từng trang sách.</p>
                </div>
              </div>
              <div class="carousel-item" data-bs-interval="4000">
                <img src="https://thietkelogo.edu.vn/uploads/images/thiet-ke-do-hoa-khac/banner-sach/1.png"
                  class="d-block w-100 carousel-img" alt="Mượn sách online">
                <div class="carousel-caption d-none d-md-block bg-blur">
                  <h5>Mượn trả dễ dàng</h5>
                  <p>Quy trình mượn sách nhanh chóng chỉ với vài cú click chuột.</p>
                </div>
              </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#bookCarousel" data-bs-slide="prev">
              <span class="carousel-control-prev-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Previous</span>
            </button>
            <button class="carousel-control-next" type="button" data-bs-target="#bookCarousel" data-bs-slide="next">
              <span class="carousel-control-next-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Next</span>
            </button>
          </div>
        </div>
      </div>
      <div class="row mb-5">
        <div class="col-12 text-center">
          <h2 class="fw-bold mb-3 text-white">Sẵn sàng khám phá?</h2>
          <p class="mb-4 text-white">Tìm kiếm và mượn những cuốn sách bạn yêu thích ngay bây giờ.</p>

          <a @click.prevent="scrollToFeat"
            class="btn btn-lg rounded-pill px-5 py-3 shadow-sm fw-bold text-uppercase cta-button start-btn text-white">
            <i class="fa-solid fa-angles-down"></i> Bắt đầu ngay
          </a>
        </div>
      </div>
      <div id="feat-list" ref="featListRef" class="row g-4">
        <div v-for="(feature, index) in features" :key="index" class="col-md-4">
          <div class="card feature-card h-100 border-0 shadow-sm text-center p-4">
            <div class="card-body d-flex flex-column align-items-center">
              <div class="icon-wrapper mb-4 rounded-circle d-flex align-items-center justify-content-center">
                <i :class="[feature.icon, 'fa-3x', 'icon-theme']"></i>
              </div>
              <h3 class="h4 fw-bold mb-3 title-theme">{{ feature.title }}</h3>
              <p class="text-desc mb-4 flex-grow-1">
                {{ feature.description }}
              </p>
              <router-link :to="`${feature.endPoint}`" class="btn btn-theme rounded-pill px-4 stretched-link">
                Truy cập <i class="fas fa-arrow-right ms-2"></i>
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
const featListRef = ref(null);

const scrollToFeat = () => {
  if (featListRef.value) {
    featListRef.value.scrollIntoView({
      behavior: "smooth",
      block: "center",
    });
  }
};

const features = ref([
  {
    title: "Tìm sách",
    description:
      "Tìm kiếm sách bạn cần một cách nhanh chóng, tiện lợi.",
    icon: "fas fa-magnifying-glass",
    colorName: "primary",
    endPoint: "/books",
  },
  {
    title: "Tìm nhà xuất bản",
    description:
      "Tìm nhà xuất bản theo nhu cầu của bạn.",
    icon: "fas fa-building",
    colorName: "success",
    endPoint: "/publishers",
  },
  {
    title: "Lịch sử mượn",
    description:
      "Theo dõi lịch sử mượn sách của bạn. Kiểm tra trạng thái quyển sách bạn đang yêu cầu mượn",
    icon: "fas fa-book-bookmark",
    colorName: "warning",
    endPoint: "/book-borrows",
  },
]);
</script>
