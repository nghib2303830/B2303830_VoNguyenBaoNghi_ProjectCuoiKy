<template>
  <div class="book-details-container h-100 d-flex flex-column theme-bg-light">

    <div class="d-flex justify-content-between align-items-center p-4">
      <h5 class="mb-0 theme-text-primary fw-bold text-uppercase ls-1">
        <i class="fas fa-building me-2 theme-text-accent"></i>Chi tiết NXB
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
              <i class="fas fa-city fa-3x text-white"></i>
            </div>
          </div>

          <div class="flex-grow-1 z-1">
            <div class="badge theme-bg-secondary theme-text-primary mb-2 px-3 py-1 rounded-pill">
              ID: {{ publisher._id }}
            </div>
            <h4 class="fw-bolder theme-text-primary mb-1 text-break lh-sm">
              {{ publisher.TenNXB }}
            </h4>
          </div>

          <div class="decorative-circle"></div>
        </div>

        <div
          class="info-card bg-white p-4 rounded-3 shadow-sm position-relative overflow-hidden border-start border-4 border-rose-medium h-100">
          <div class="position-absolute bottom-0 end-0 opacity-10 me-n3 mb-n3">
            <i class="fas fa-map-marked-alt fa-6x theme-text-secondary"></i>
          </div>

          <div class="position-relative z-1">
            <h6 class="text-uppercase theme-text-secondary x-small fw-bold mb-3 d-flex align-items-center">
              <span
                class="bg-rose-light rounded-circle p-1 me-2 d-inline-flex align-items-center justify-content-center"
                style="width:24px; height:24px">
                <i class="fas fa-map-marker-alt fa-xs theme-text-accent"></i>
              </span>
              Địa chỉ liên hệ
            </h6>

            <p class="mb-0 fs-5 fw-medium theme-text-primary lh-base">
              {{ publisher.DiaChi || "Chưa cập nhật địa chỉ" }}
            </p>
          </div>
        </div>

        <div class="action-bar mt-5 pt-3 border-top border-rose-light d-flex justify-content-end gap-2">
          <slot name="actions" :publisher="publisher" :enableEdit="() => (isEditing = true)">
          </slot>
        </div>
      </div>

      <div v-else class="animate-fade-in">
        <div class="text-center mb-4">
          <h4 class="theme-text-primary fw-bold text-uppercase border-bottom border-rose-medium d-inline-block pb-2">
            Cập nhật NXB
          </h4>
        </div>
        <PublisherEditForm :publisher="publisher" @save-changes="saveChanges" @cancel-edit="cancelEdit">
        </PublisherEditForm>
      </div>

    </div>
  </div>
</template>

<script>
import PublisherEditForm from "@/components/PublisherEditForm.vue";

export default {
  components: {
    PublisherEditForm,
  },
  props: {
    publisher: { type: Object, required: true },
  },
  emits: ["close", "save"],
  data() {
    return {
      isEditing: false,
    };
  },
  methods: {
    saveChanges(updatedPub) {
      this.$emit("save", updatedPub);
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
