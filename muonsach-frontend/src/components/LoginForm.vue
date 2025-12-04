<style scoped>
@import "@/assets/css/form.css";
</style>

<template>
  <div class="login-wrapper d-flex align-items-center justify-content-center py-5">
    <div class="form-container">
      <div class="card login-card shadow-lg border-0">
        <div class="card-body p-5">

          <div class="text-center mb-4">
            <h1 class="fw-bold title-theme">ĐĂNG NHẬP</h1>
            <span class="badge rounded-pill bg-light-theme text-theme px-3 py-2 mt-2">
              {{ role === 'Người dùng' ? 'Độc giả' : 'Nhân viên' }}
            </span>
          </div>

          <Form @submit="submitLogin" :validation-schema="LoginFormSchema" class="login-form">
            <div class="mb-4">
              <label for="username" class="form-label fw-semibold title-theme">Tên đăng nhập</label>
              <Field id="username" name="Username" type="text" class="form-control custom-input"
                placeholder="Nhập tên đăng nhập" />
              <ErrorMessage name="Username" class="text-danger small mt-1 d-block" />
            </div>

            <div class="mb-4">
              <label for="password" class="form-label fw-semibold title-theme">Mật khẩu</label>
              <Field id="password" name="Password" type="password" class="form-control custom-input"
                placeholder="Nhập mật khẩu" />
              <ErrorMessage name="Password" class="text-danger small mt-1 d-block" />
            </div>

            <button type="submit" class="btn btn-theme w-100 py-2 fw-bold fs-5 shadow-sm">
              Đăng nhập
            </button>
          </Form>

          <hr class="my-4 text-muted opacity-25">

          <div class="text-center" v-if="role === 'Người dùng'">
            <div class="mb-2 text-theme-dark">
              Bạn chưa có tài khoản?
              <router-link to="/register" class="link-theme fw-bold text-decoration-none">
                Đăng ký ngay!
              </router-link>
            </div>
            <div class="text-muted small">
              <button class="btn btn-link link-theme-secondary p-0 text-decoration-none small" @click="switchToStaff">
                <i class="fas fa-user-shield me-1"></i>Đăng nhập với tư cách Nhân viên
              </button>
            </div>
          </div>

          <div class="text-center" v-else>
            <div class="text-theme-dark">
              Bạn là Độc giả?
              <button class="btn btn-link link-theme-secondary p-0 ms-1 text-decoration-none" @click="switchToUser">
                <i class="fas fa-book-reader me-1"></i>Đăng nhập với tư cách Độc giả
              </button>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script>
import * as yup from "yup";
import { Form, Field, ErrorMessage } from "vee-validate";

export default {
  name: "LoginForm",
  components: {
    Form,
    Field,
    ErrorMessage,
  },
  props: {
    role: {
      String,
      default: "Người dùng",
    },
  },
  emits: ["submit:login", "login:switchToStaff", "login:switchToUser"],
  data() {
    const LoginFormSchema = yup.object({
      Username: yup
        .string()
        .min(5, "Tên đăng nhập phải có ít nhất 5 ký tự")
        .required("Tên dăng nhập không được để trống"),
      Password: yup
        .string()
        .min(6, "Mật khẩu phải có ít nhất 6 ký tự")
        .required("Mật khẩu không được để trống"),
    });
    return {
      LoginFormSchema,
    };
  },
  methods: {
    submitLogin(values) {
      this.$emit("submit:login", values);
    },
    switchToStaff() {
      this.$emit("login:switchToStaff");
    },
    switchToUser() {
      this.$emit("login:switchToUser");
    },
  },
};
</script>
