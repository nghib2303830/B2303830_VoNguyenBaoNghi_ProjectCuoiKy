<template>
  <div class="modal-backdrop" @click.self="closeModal">
    <div class="modal-content custom-modal border-0 rounded-4 shadow-lg animate__animated animate__zoomIn">

      <div class="modal-header border-bottom-0 pb-0 pt-4 px-4 justify-content-between align-items-center">
        <h5 class="modal-title fw-bold fs-4 theme-text-heading">
          Xác Nhận Mượn Sách
        </h5>
        <button type="button" class="btn-close shadow-none" @click="closeModal"></button>
      </div>

      <div class="modal-body p-4">
        <Form @submit="submitBorrow" :validation-schema="schema">

          <div class="book-card mb-4 p-3 rounded-3 theme-bg-soft theme-border d-flex align-items-start">
            <i class="fas fa-book theme-text-accent fs-4 mt-1 me-3"></i>
            <div>
              <label class="d-block small fw-bold text-uppercase theme-text-sub opacity-75 mb-1">Tác phẩm:</label>
              <div class="fw-bold theme-text-dark fs-5 text-break">
                {{ book.TenSach }}
              </div>
            </div>
          </div>

          <div class="row g-3 mb-4">
            <div class="col-md-6">
              <label class="form-label small fw-bold theme-text-dark">Ngày mượn</label>
              <div class="input-group theme-input-group rounded-3 overflow-hidden">
                <span class="input-group-text border-0 bg-white theme-text-accent ps-3">
                  <i class="far fa-calendar-alt"></i>
                </span>
                <Field name="NgayMuon" type="date"
                  class="form-control border-0 shadow-none fw-bold theme-text-sub bg-white"
                  v-model="borrowData.NgayMuon" readonly />
              </div>
            </div>

            <div class="col-md-6">
              <label class="form-label small fw-bold theme-text-dark">Số ngày mượn</label>
              <div class="input-group theme-input-group rounded-3 overflow-hidden">
                <span class="input-group-text border-0 bg-white theme-text-accent ps-3">
                  <i class="fas fa-clock"></i>
                </span>
                <Field name="borrowDuration" type="number" min="1"
                  class="form-control border-0 shadow-none fw-bold theme-text-main" v-model="borrowDuration"
                  placeholder="VD: 7" />
                <span class="input-group-text border-0 bg-white theme-text-sub small pe-3">ngày</span>
              </div>

              <div class="d-flex justify-content-between align-items-start mt-1">
                <ErrorMessage name="borrowDuration" class="text-danger small" />
                <div class="ms-auto small fw-bold theme-text-main" v-if="borrowDuration">
                  <i class="fas fa-calendar-check me-1"></i> Trả: {{ calculatedReturnDate }}
                </div>
              </div>
            </div>
          </div>

          <div class="d-flex align-items-center mb-4 ps-2">
            <div
              class="avatar-circle theme-bg-accent text-white rounded-circle d-flex align-items-center justify-content-center me-3"
              style="width: 35px; height: 35px">
              <i class="fas fa-user small"></i>
            </div>
            <div class="lh-1">
              <span class="small theme-text-sub">Người mượn: </span>
              <span class="fw-bold theme-text-dark">@{{ currentUser.Username }}</span>
            </div>
          </div>

          <div class="d-grid gap-2 d-md-flex justify-content-md-end">
            <button type="button" class="btn btn-light theme-text-sub fw-bold px-4 rounded-pill border-0"
              @click="closeModal">
              Hủy bỏ
            </button>
            <button type="submit" class="btn theme-btn-primary fw-bold px-5 rounded-pill shadow-sm">
              Xác nhận
            </button>
          </div>
        </Form>
      </div>
    </div>
  </div>
</template>

<script>
import { Form, Field, ErrorMessage } from "vee-validate";
import * as yup from "yup";
import { getUserData } from "@/utils/auth.utils";

export default {
  components: { Form, Field, ErrorMessage },
  props: {
    book: { type: Object, required: true },
  },
  emits: ["close", "confirm"],
  data() {
    const schema = yup.object().shape({
      borrowDuration: yup
        .number()
        .typeError("Vui lòng nhập số")
        .required("Vui lòng nhập số ngày mượn")
        .min(1, "Mượn ít nhất 1 ngày")
        .max(30, "Mượn nhiều nhất 30 ngày")
        .integer("Số ngày phải là số nguyên"),
    });

    return {
      schema,
      currentUser: getUserData(),
      borrowDuration: 7,
      borrowData: {
        NgayMuon: new Date().toISOString().substr(0, 10),
      },
    };
  },
  computed: {
    calculatedReturnDate() {
      if (!this.borrowDuration) return "...";
      const date = new Date(this.borrowData.NgayMuon);
      date.setDate(date.getDate() + parseInt(this.borrowDuration));
      return date.toLocaleDateString("vi-VN");
    },
  },
  methods: {
    getUserData,
    closeModal() {
      this.$emit("close");
    },
    submitBorrow() {
      const muonDate = new Date();

      const payload = {
        MaSach: this.book._id,
        MaDocGia: this.currentUser._id,
        NgayMuon: muonDate,
        SoNgayMuon: this.borrowDuration,
      };
      this.$emit("confirm", payload);
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/book-borrow-modal.css";
</style>
