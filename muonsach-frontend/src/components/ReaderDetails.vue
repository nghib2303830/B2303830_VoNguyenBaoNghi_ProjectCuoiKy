<template>
  <div class="book-details-container h-100 d-flex flex-column theme-bg-light">

    <div class="d-flex justify-content-between align-items-center p-4">
      <h5 class="mb-0 theme-text-primary fw-bold text-uppercase ls-1">
        <i class="fas fa-id-card me-2 theme-text-accent"></i>Hồ sơ độc giả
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
            <div
              class="icon-box rounded-circle d-flex align-items-center justify-content-center border-2 border-white border">
              <i class="fas fa-user fa-3x text-white"></i>
            </div>
          </div>

          <div class="flex-grow-1 z-1">
            <div class="d-flex align-items-center gap-2 mb-1">
              <div class="badge theme-bg-secondary theme-text-primary px-2 rounded-pill x-small">
                ID: {{ reader._id }}
              </div>
            </div>
            <h4 class="fw-bolder theme-text-primary mb-0 text-break lh-sm">
              {{ reader.HoLot }} {{ reader.Ten }}
            </h4>
            <div class="text-white opacity-75 small fst-italic">
              <i class="fas fa-at me-1 x-small"></i>{{ reader.Username }}
            </div>
          </div>

          <div class="decorative-circle" style="width: 120px; height: 120px; top: -20px; right: -20px;"></div>
        </div>

        <div class="d-flex flex-column gap-3">

          <div class="row g-3">
            <div class="col-7">
              <div class="info-card h-100 p-3 rounded-3 bg-white shadow-sm border-start border-4 border-rose-light">
                <label class="text-uppercase theme-text-secondary x-small fw-bold mb-2">Ngày sinh</label>
                <div class="fw-bold theme-text-primary fs-6">
                  <i class="fas fa-birthday-cake me-2 theme-text-accent opacity-50"></i>
                  {{ formatDate(reader.NgaySinh) }}
                </div>
              </div>
            </div>
            <div class="col-5">
              <div class="info-card h-100 p-3 rounded-3 bg-white shadow-sm text-center">
                <label class="text-uppercase theme-text-secondary x-small fw-bold mb-2">Giới tính</label>
                <div class="fw-bold theme-text-primary fs-6">
                  <i class="fas fa-venus-mars me-1 theme-text-accent opacity-50"></i>
                  {{ reader.Phai }}
                </div>
              </div>
            </div>
          </div>

          <div class="info-card bg-white p-0 rounded-3 shadow-sm overflow-hidden">
            <div class="p-3 theme-bg-secondary bg-opacity-25 border-bottom border-rose-light">
              <h6 class="mb-0 theme-text-primary fw-bold small text-uppercase">
                <i class="fas fa-address-book me-2 theme-text-accent"></i>Thông tin liên hệ
              </h6>
            </div>

            <div class="p-3">
              <div class="d-flex align-items-center mb-3">
                <div class="icon-sq bg-rose-light rounded text-center me-3"
                  style="width: 40px; height: 40px; line-height: 40px;">
                  <i class="fas fa-phone-alt theme-text-accent"></i>
                </div>
                <div>
                  <label class="d-block text-muted x-small text-uppercase">Số điện thoại</label>
                  <div class="fw-bold theme-text-primary fs-5">{{ reader.SoDienThoai }}</div>
                </div>
              </div>

              <div class="d-flex align-items-start">
                <div class="icon-sq bg-rose-light rounded text-center me-3"
                  style="width: 40px; height: 40px; line-height: 40px;">
                  <i class="fas fa-map-marker-alt theme-text-accent"></i>
                </div>
                <div>
                  <label class="d-block text-muted x-small text-uppercase">Địa chỉ</label>
                  <div class="fw-medium theme-text-primary text-break lh-base">
                    {{ reader.DiaChi }}
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="action-bar mt-3 pt-3 d-flex justify-content-end gap-2">
            <slot name="actions" :reader="reader" :enableEdit="() => (isEditing = true)">
            </slot>
          </div>
        </div>
      </div>

      <div v-else class="animate-fade-in">
        <div class="text-center mb-4">
          <h4 class="theme-text-primary fw-bold text-uppercase border-bottom border-rose-medium d-inline-block pb-2">
            Cập nhật hồ sơ
          </h4>
        </div>
        <ReaderEditForm :reader="reader" @save-changes="saveChanges" @cancel-edit="cancelEdit"></ReaderEditForm>
      </div>

    </div>
  </div>
</template>

<script>
import { formatDate } from "@/utils/format-date.utils";
import ReaderEditForm from "@/components/ReaderEditForm.vue";

export default {
  components: { ReaderEditForm },
  props: {
    reader: { type: Object, required: true },
  },
  emits: ["close", "save"],
  data() {
    return { isEditing: false };
  },
  methods: {
    formatDate,
    saveChanges(updatedReader) {
      this.$emit("save", updatedReader);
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
