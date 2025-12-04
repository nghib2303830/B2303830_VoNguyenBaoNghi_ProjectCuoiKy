<style scoped>
@import "@/assets/css/user-menu.css";
</style>

<template>
  <div class="nav-item dropdown">
    <a class="nav-link dropdown-toggle d-flex align-items-center gap-2 justify-content-center text-white" href="#"
      id="navbarDropdown" role="button" data-bs-toggle="dropdown" aria-expanded="false">
      Chào mừng
      <span class="fw-bold text-white">{{ currentUser.Username }}</span>
      <div class="rounded-circle bg-light d-flex justify-content-center align-items-center"
        style="width: 35px; height: 35px">
        <i class="fas fa-user text-primary"></i>
      </div>
    </a>

    <ul class="dropdown-menu animate-menu border-0 shadow" aria-labelledby="navbarDropdown">
      <li>
        <h6 class="dropdown-header">Vai trò: {{ roleName }}</h6>
      </li>
    </ul>

  </div>

</template>

<script>
export default {
  name: "UserMenu",
  props: {
    currentUser: {
      type: Object,
      required: true,
    },
  },
  emits: ["request-logout"],
  computed: {
    roleName() {
      return this.currentUser.role === "staff" ? "Nhân viên" : "Độc giả";
    },
  },
  methods: {
    logout() {
      this.$emit("request-logout");
    },
  },
};
</script>
