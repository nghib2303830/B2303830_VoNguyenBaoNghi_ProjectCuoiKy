<style scoped>
@import "@/assets/css/form.css";
</style>

<template>
  <div class="login-wrapper d-flex align-items-center justify-content-center py-5">
    <div class="form-container">
      <div class="card login-card shadow-lg border-0">
        <div class="card-body p-5">

          <div class="text-center mb-4">
            <h1 class="fw-bold title-theme">ĐĂNG KÝ TÀI KHOẢN</h1>
            <p class="small title-theme">Tạo tài khoản để tham gia cùng chúng tôi</p>
          </div>

          <Form @submit="submitRegister" :validation-schema="RegisterFormSchema" class="login-form">
            <div class="row g-3 mb-3">
              <div class="col-md-6">
                <label for="holot" class="form-label fw-semibold title-theme">Họ</label>
                <Field id="holot" name="HoLot" type="text" class="form-control custom-input" placeholder="Nhập họ" />
                <ErrorMessage name="HoLot" class="text-danger small mt-1 d-block" />
              </div>
              <div class="col-md-6">
                <label for="ten" class="form-label fw-semibold title-theme">Tên</label>
                <Field id="ten" name="Ten" type="text" class="form-control custom-input" placeholder="Nhập tên" />
                <ErrorMessage name="Ten" class="text-danger small mt-1 d-block" />
              </div>
            </div>

            <div class="mb-3">
              <label for="username" class="form-label fw-semibold title-theme">Tên đăng nhập</label>
              <Field id="username" name="Username" type="text" class="form-control custom-input"
                placeholder="Nhập tên đăng nhập" />
              <ErrorMessage name="Username" class="text-danger small mt-1 d-block" />
            </div>

            <div class="row g-3 mb-3">
              <div class="col-md-6">
                <label for="password" class="form-label fw-semibold title-theme">Mật khẩu</label>
                <Field id="password" name="Password" type="password" class="form-control custom-input"
                  placeholder="Nhập mật khẩu" />
                <ErrorMessage name="Password" class="text-danger small mt-1 d-block" />
              </div>
              <div class="col-md-6">
                <label for="password-confirm" class="form-label fw-semibold title-theme">Nhập lại mật khẩu</label>
                <Field id="password-confirm" name="PasswordConfirm" type="password" class="form-control custom-input"
                  placeholder="Nhập lại mật khẩu" />
                <ErrorMessage name="PasswordConfirm" class="text-danger small mt-1 d-block" />
              </div>
            </div>

            <div class="row g-3 mb-3">
              <div class="col-md-6">
                <label for="ngaysinh" class="form-label fw-semibold title-theme">Ngày sinh</label>
                <Field id="ngaysinh" name="NgaySinh" type="date" class="form-control custom-input date-input" />
                <ErrorMessage name="NgaySinh" class="text-danger small mt-1 d-block" />
              </div>
              <div class="col-md-6">
                <label for="gioitinh" class="form-label fw-semibold title-theme">Giới tính</label>
                <Field as="select" id="gioitinh" name="GioiTinh" class="form-control form-select custom-input">
                  <option value="" disabled>Chọn giới tính</option>
                  <option value="Nam">Nam</option>
                  <option value="Nữ">Nữ</option>
                </Field>
                <ErrorMessage name="GioiTinh" class="text-danger small mt-1 d-block" />
              </div>
            </div>

            <div class="mb-3">
              <label for="sdt" class="form-label fw-semibold title-theme">Số điện thoại</label>
              <Field id="sdt" name="SoDienThoai" type="text" class="form-control custom-input"
                placeholder="Nhập số điện thoại" />
              <ErrorMessage name="SoDienThoai" class="text-danger small mt-1 d-block" />
            </div>

            <div class="mb-4">
              <label for="diachi" class="form-label fw-semibold title-theme">Địa chỉ</label>
              <Field id="diachi" name="DiaChi" type="text" class="form-control custom-input"
                placeholder="Nhập địa chỉ" />
              <ErrorMessage name="DiaChi" class="text-danger small mt-1 d-block" />
            </div>

            <button type="submit" class="btn btn-theme w-100 py-2 fw-bold fs-5 shadow-sm">
              Đăng ký
            </button>
          </Form>

          <div class="text-center mt-4">
            <div class="text-theme-dark">
              Bạn đã có tài khoản?
              <router-link to="/login" class="link-theme fw-bold text-decoration-none ms-1">
                Đăng nhập ngay!
              </router-link>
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
import { isReaderUsernameAvailable } from "@/utils/auth.utils";

export default {
  name: "LoginForm",
  components: {
    Form,
    Field,
    ErrorMessage,
  },
  emits: ["submit:resister"],
  data() {
    const RegisterFormSchema = yup.object({
      HoLot: yup
        .string()
        .required("Họ không được để trống")
        .max(30, "Tối đa 30 ký tự"),
      Ten: yup
        .string()
        .required("Tên không được để trống")
        .max(30, "Tối đa 30 ký tự"),
      Username: yup
        .string()
        .min(5, "Tên đăng nhập phải có ít nhất 5 ký tự")
        .max(100, "Tên đăng nhập không được vượt quá 100 ký tự")
        .test(
          "validate-username",
          "Tên đăng nhập đã tồn tại",
          async (value) => {
            return await isReaderUsernameAvailable(value);
          }
        )
        .required("Tên đăng nhập không được để trống"),
      Password: yup
        .string()
        .min(6, "Mật khẩu phải có ít nhất 6 ký tự")
        .max(255, "Mật khẩu không được vuien quá 255 ký tự")
        .required("Mật khẩu không được để trống"),
      PasswordConfirm: yup
        .string()
        .oneOf([yup.ref("Password")], "Mật khẩu nhập lại không khớp"),
      NgaySinh: yup
        .date()
        .max(new Date(), "Ngày sinh không được lớn hơn ngày hiện tại")
        .required("Ngày sinh không được để trống"),
      GioiTinh: yup.string().required("Giới tính không được để trống"),
      SoDienThoai: yup
        .string()
        .matches(/^(0|\+84)(\d{9})$/, "Số điện thoại không hợp lệ")
        .required("Số điện thoại không được để trống"),
      DiaChi: yup
        .string()
        .required("Địa chỉ không được để trống")
        .min(3, "Địa chỉ tối thiểu 2 ký tự")
        .max(100, "Địa chỉ tối đa 100 ký tự"),
    });
    return {
      RegisterFormSchema,
    };
  },
  methods: {
    isReaderUsernameAvailable,
    submitRegister(values) {
      this.$emit("submit:resister", values);
    },
  },
};
</script>
