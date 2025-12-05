<style scoped>
@import "@/assets/css/home.css";
</style>

<template>
  <div class="home-wrapper">
    <div class="container py-3">
      <div class="row mb-5">
        <div class="col-12">
          <div class="card hero-split border-0 shadow-lg overflow-hidden">
            <div class="row g-0 h-100">
              <div class="col-lg-8 p-5 d-flex flex-column justify-content-center position-relative content-side">
                <div class="decoration-circle"></div>
                <div class="position-relative z-1">
                  <h1 class="display-5 fw-bolder mb-3 text-white">
                    Hệ thống Quản lý mượn sách
                  </h1>
                  <p class="lead text-white-opacity mb-0">
                    Chào mừng đến trang quản trị. <br />
                    Tại đây bạn có thể quản lý sách, độc giả, nhân viên và thao tác trạng thái mượn sách dễ dàng.
                  </p>
                </div>
              </div>
              <div
                class="col-lg-4 p-5 d-flex flex-column justify-content-center align-items-center bg-theme-white text-center action-side">
                <div class="icon-floating mb-4">
                  <i class="fas fa-user-shield fa-4x text-focus"></i>
                </div>
                <button @click.prevent="scrollToModules"
                  class="btn btn-action btn-lg rounded-pill fw-bold w-100 shadow-sm">
                  <span class="me-2">Vào việc ngay</span>
                  <i class="fas fa-arrow-right"></i>
                </button>

              </div>
            </div>
          </div>
        </div>
      </div>

      <div id="module-list" ref="moduleListRef" class="row g-4">
        <div v-for="(module, index) in adminModules" :key="index" class="col-md">
          <div class="card feature-card h-100 text-center p-4">
            <div class="card-body d-flex flex-column">
              <div class="icon-wrapper mb-4 mx-auto rounded-circle d-flex align-items-center justify-content-center">
                <i :class="[module.icon, 'fa-3x', 'icon-theme']"></i>
              </div>
              <h3 class="h4 fw-bold mb-3 title-theme">{{ module.title }}</h3>
              <p class="text-desc mb-4">
                {{ module.description }}
              </p>
              <router-link :to="module.endPoint" class="btn btn-theme rounded-pill px-4 stretched-link mt-auto">
                Quản lý <i class="fas fa-arrow-right ms-2"></i>
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

export default {
  name: "AdminHome",
  data() {
    return {
      adminModules: [
        {
          title: "Quản lý Sách",
          icon: "fas fa-book",
          colorName: "primary",
          endPoint: "/admin/books",
        },
        {
          title: "Quản lý Nhà xuất bản",
          icon: "fas fa-building",
          colorName: "success",
          endPoint: "/admin/publishers",
        },
        {
          title: "Quản lý Mượn/Trả",
          icon: "fas fa-clipboard-list",
          colorName: "warning",
          endPoint: "/admin/book-borrows",
        },
        {
          title: "Quản lý Độc giả",
          icon: "fas fa-users",
          colorName: "info",
          endPoint: "/admin/readers",
        },
        {
          title: "Quản lý Nhân viên",
          icon: "fas fa-user-tie",
          colorName: "danger",
          endPoint: "/admin/staffs",
        },
      ],
    };
  },
  methods: {
    scrollToModules() {
      if (this.$refs.moduleListRef) {
        this.$refs.moduleListRef.scrollIntoView({
          behavior: "smooth",
          block: "center",
        });
      }
    },
  },
};
</script>
