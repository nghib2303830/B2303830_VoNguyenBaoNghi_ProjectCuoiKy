<style scoped>
@import "@/assets/css/app-header.css";
</style>

<template>
  <nav class="navbar sticky-top navbar-expand-lg navbar-light shadow-sm header-bg-color">
    <div class="container-fluid">
      <router-link v-if="!isStaff()" class="navbar-brand d-flex justify-content-center logo ms-2" exact to="/">
        <img class="img-fluid" src="../assets/image/appheader-logo.png" alt="logo" />
      </router-link>
      <router-link v-else class="navbar-brand d-flex justify-content-center logo ms-2" to="/admin">
        <img class="img-fluid" src="../assets/image/appheader-logo.png" alt="logo" />
      </router-link>
      <button id="nav-button" class="navbar-toggler" type="button" data-bs-toggle="collapse"
        data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false"
        aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse justify-content-start text-center text-lg-start" id="navbarSupportedContent">
        <!-- // header cho độc giả // -->
        <div v-if="!isStaff()">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0 gap-lg-1">
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" aria-current="page" to="/" active-class=" "
                exact-active-class="router-link-active">
                Trang chủ
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/books">
                <i class="fa-solid fa-magnifying-glass"></i>
                Tìm sách
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/publishers">
                <i class="fa-solid fa-magnifying-glass"></i>
                Tìm nhà xuất bản
              </router-link>
            </li>
            <li class="nav-item fw-bold">
              <router-link class="nav-link fw-bold text-white" to="/book-borrows">
                Danh sách mượn
              </router-link>
            </li>
          </ul>
        </div>
        <!-- // header cho nhân viên // -->
        <div v-else>
          <ul class="navbar-nav me-auto mb-2 mb-lg-0 gap-lg-1">
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" aria-current="page" to="/admin"
                exact-active-class="router-link-active">
                Trang chủ
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" :to="{ name: 'AdminBook' }">
                Quản lý sách
              </router-link>
            </li>

            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/admin/publishers">
                Quản lý nhà xuất bản
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/admin/readers">
                Quản lý độc giả
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/admin/staffs">
                Quản lý nhân viên
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link fw-bold text-white" to="/admin/book-borrows">
                Quản lý mượn sách
              </router-link>
            </li>

          </ul>
        </div>


        <div class="navbar-nav ms-auto mb-2 mb-lg-0 gap-2">
          <ul class="navbar-nav me-1 mb-2 mb-lg-0 gap-2 w-100" v-if="!currentUser">
            <li class="nav-item">
              <router-link class="w-100" to="/login">
                <button class="btn btn-outline-primary w-100 login-btn" type="button">
                  Đăng nhập
                </button>
              </router-link>
            </li>
            <li class="nav-item">
              <router-link class="w-100" to="/register">
                <button class="btn btn-primary w-100 signin-btn" type="button">
                  Đăng ký
                </button>
              </router-link>
            </li>
          </ul>
          <!-- // đã đăng nhập // -->
          <div v-else class="d-flex flex-column align-items-center justify-content-between">
            <UserMenu :current-user="currentUser" @request-logout="logout" />

            <button class="text-white btn ms-auto logout-btn" @click="logout">
              <i class="fa-solid fa-power-off"></i>
              Đăng xuất
            </button>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>

<script>
import { logout as appLogout } from "@/utils/auth.utils";
import UserMenu from "@/components/UserMenu.vue";
export default {
  name: "AppHeader",
  components: {
    UserMenu,
  },
  data() {
    return {
      currentUser: null,
    };
  },
  computed: {},
  watch: {
    // theo dõi route thay đổi
    $route() {
      this.checkLogin();
      this.closeMenu();
    },
  },
  created() {
    this.checkLogin();
  },
  methods: {
    checkLogin() {
      const userStr = localStorage.getItem("user");
      if (userStr) {
        try {
          this.currentUser = JSON.parse(userStr);
        } catch (e) {
          this.currentUser = null;
        }
      }
    },
    logout() {
      appLogout();
      this.currentUser = null;
      this.$router.push("/login");
    },

    closeMenu() {
      const navButton = document.getElementById("nav-button");
      const isExpanded = navButton.getAttribute("aria-expanded") === "true";
      if (isExpanded) navButton.click();
    },
    isStaff() {
      if (!this.currentUser) return false;
      return this.currentUser.role === "staff";
    },
  },
};
</script>
