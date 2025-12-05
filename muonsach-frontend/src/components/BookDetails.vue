<template>
  <div class="book-details-container h-100 d-flex flex-column theme-bg-light">

    <div class="d-flex justify-content-between align-items-center p-4">
      <h5 class="mb-0 theme-text-primary fw-bold text-uppercase ls-1">
        <i class="fas fa-bookmark me-2 theme-text-accent"></i>Chi tiết sách
      </h5>
      <button class="btn btn-sm btn-icon-hover rounded-circle" @click="$emit('close')">
        <i class="fas fa-times theme-text-primary"></i>
      </button>
    </div>

    <div class="flex-grow-1 overflow-auto px-4 pb-4 hide-scrollbar">

      <div v-if="!isEditing" class="animate-fade-in">

        <div
          class="book-hero-card d-flex align-items-center p-3 mb-4 shadow-sm rounded-4 position-relative overflow-hidden">
          <div class="hero-spine"></div>
          <div class="me-4 position-relative z-1">
            <div class="icon-box rounded-3 d-flex align-items-center justify-content-center">
              <i class="fas fa-book fa-3x text-white"></i>
            </div>
          </div>
          <div class="flex-grow-1 z-1">
            <div class="badge theme-bg-secondary theme-text-primary mb-2 px-3 py-1 rounded-pill">
              #{{ book._id }}
            </div>
            <h4 class="fw-bolder theme-text-primary mb-1 text-break lh-sm">
              {{ book.TenSach }}
            </h4>
          </div>
          <div class="decorative-circle"></div>
        </div>

        <div class="d-flex flex-column gap-3">

          <div class="info-card p-3 rounded-3 border-start border-4 border-rose-medium bg-white shadow-sm">
            <label class="text-uppercase theme-text-secondary x-small fw-bold mb-1 d-block">Tác giả</label>
            <div class="fs-5 fw-bold theme-text-primary text-break">
              <i class="fas fa-feather-alt me-2 theme-text-accent opacity-50"></i>
              {{ book.TacGia }}
            </div>
          </div>

          <div class="row g-3">
            <div class="col-7">
              <div class="info-card h-100 p-3 rounded-3 bg-white shadow-sm">
                <label class="text-uppercase theme-text-secondary x-small fw-bold mb-2">Nhà xuất bản</label>
                <div class="fw-medium theme-text-primary text-break">
                  {{ book.nxb_info?.TenNXB || "Đang cập nhật" }}
                </div>
              </div>
            </div>
            <div class="col-5">
              <div class="info-card h-100 p-3 rounded-3 bg-white shadow-sm text-center">
                <label class="text-uppercase theme-text-secondary x-small fw-bold mb-2">Năm XB</label>
                <div class="fw-bolder fs-5 theme-text-primary">
                  {{ book.NamXuatBan || "---" }}
                </div>
              </div>
            </div>
          </div>

          <div class="row g-3">
            <div class="col-6">
              <div class="stat-box p-3 rounded-3 theme-bg-accent-light border border-rose-light text-center h-100">
                <label class="d-block text-uppercase theme-text-accent x-small fw-bold mb-1">Giá bán</label>
                <div class="theme-text-accent fw-bolder fs-4">
                  {{ formatCurrency(book.DonGia) }}
                </div>
              </div>
            </div>
            <div class="col-6">
              <div class="stat-box p-3 rounded-3 bg-white border border-rose-light text-center h-100 position-relative">
                <label class="d-block text-uppercase theme-text-secondary x-small fw-bold mb-1">Kho</label>
                <div class="fw-bold fs-4" :class="book.SoQuyen > 0 ? 'text-success' : 'text-danger'">
                  {{ book.SoQuyen }}
                </div>
                <div class="position-absolute top-0 end-0 mt-2 me-2">
                  <i class="fas fa-boxes fa-xs text-muted opacity-25"></i>
                </div>
              </div>
            </div>
          </div>

          <div class="action-bar mt-4 pt-3 border-top border-rose-light d-flex justify-content-end gap-2">
            <slot name="actions" :book="book" :enableEdit="() => (isEditing = true)">
            </slot>
          </div>

        </div>
      </div>

      <div v-else class="animate-fade-in">
        <div class="text-center mb-4">
          <h4 class="theme-text-primary fw-bold text-uppercase border-bottom border-rose-medium d-inline-block pb-2">
            Chỉnh sửa thông tin
          </h4>
        </div>
        <BookEditForm :book="book" @save-changes="saveChanges" @cancel-edit="cancelEdit"></BookEditForm>
      </div>

    </div>
  </div>
</template>

<script>
import { formatCurrency } from "@/utils/format-currency.utils";
import BookEditForm from "@/components/BookEditForm.vue";

export default {
  components: {
    BookEditForm,
  },
  props: {
    book: { Object, required: true },
  },
  emits: ["close", "save"],
  data() {
    return {
      isEditing: false,
      showBorrowModal: false,
    };
  },
  methods: {
    formatCurrency,
    saveChanges(book) {
      this.$emit("save", book);
      this.isEditing = false;
    },
    cancelEdit() {
      this.isEditing = false;
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/details.css";
</style>
