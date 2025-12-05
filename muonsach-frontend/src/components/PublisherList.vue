<template>
  <div class="page p-3 container-fluid p-0 fixed-page-height d-flex flex-column theme-bg">

    <div class="row mb-4 align-items-center header-section">
      <div class="col-md-6">
        <h2 class="theme-text-accent fw-bold mb-0">
          <i class="fas fa-building me-2"></i>Danh sách Nhà xuất bản
        </h2>
      </div>
      <div class="col-md-6 mt-3 mt-md-0">
        <div class="search-wrapper">
          <SearchField :placeHolder="searchPlaceholder" @update:search-query="updateSearchQuery"
            @refresh="getAllPublishers"></SearchField>
        </div>
      </div>
    </div>

    <div v-if="loading" class="text-center py-5 flex-grow-1 d-flex flex-column justify-content-center">
      <div class="spinner-border theme-text-accent mx-auto" role="status"></div>
      <p class="mt-3 theme-text-primary fw-medium">Đang tải dữ liệu NXB...</p>
    </div>

    <div v-else class="main-layout shadow-sm">

      <div class="list-column d-flex flex-column border-end theme-border">
        <div class="list-group list-group-flush flex-grow-1 overflow-auto custom-scrollbar">
          <button v-for="pub in filteredPublishers" :key="pub._id" @click="handleSelectPublisher(pub)"
            class="list-group-item list-group-item-action py-3 px-4"
            :class="{ active: selectedPublisher && selectedPublisher._id === pub._id }">
            <div class="d-flex justify-content-between align-items-center">
              <div class="me-3 overflow-hidden">
                <h6 class="mb-1 fw-bold text-truncate pub-name">
                  {{ pub.TenNXB }}
                </h6>
                <div class="small theme-text-secondary text-truncate">
                  <i class="fas fa-map-marker-alt me-1 opacity-75"></i>
                  {{ pub.DiaChi }}
                </div>
              </div>
              <i class="fas fa-chevron-right small theme-icon-subtle"></i>
            </div>
          </button>

          <div v-if="filteredPublishers.length === 0" class="text-center mx-auto my-auto py-5 theme-text-secondary">
            <i class="fas fa-building fa-3x mb-3 opacity-50"></i>
            <p>Không tìm thấy NXB nào.</p>
          </div>
        </div>
      </div>

      <div class="detail-column" :class="{ 'show-mobile': selectedPublisher }">
        <div v-if="selectedPublisher" class="h-100 detail-content">
          <PublisherDetails :publisher="selectedPublisher" @close="handleSelectPublisher({})"
            @save="handleUpdatePublisher">
            <template #actions="{ publisher, enableEdit }">
              <slot name="actions" :publisher="publisher" :enableEdit="enableEdit"></slot>
            </template>
          </PublisherDetails>
        </div>

        <div v-else
          class="h-100 d-flex flex-column align-items-center justify-content-center theme-bg-subtle text-muted">
          <div class="empty-selection-icon mb-3">
            <i class="fas fa-city fa-4x theme-text-light"></i>
          </div>
          <p class="theme-text-secondary fw-medium">Chọn Nhà Xuất Bản để xem chi tiết</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import PublisherService from "@/services/publisher.service";
import PublisherDetails from "@/components/PublisherDetails.vue";
import SearchField from "@/components/SearchField.vue";

export default {
  name: "PublisherList",
  components: {
    PublisherDetails,
    SearchField,
  },
  emits: ["select-publisher", "request-update"],
  data() {
    return {
      publishers: [],
      loading: false,
      searchQuery: "",
      searchPlaceholder: "Nhập tên NXB, địa chỉ...",
      selectedPublisher: null,
    };
  },
  computed: {
    filteredPublishers() {
      if (!this.searchQuery) return this.publishers;
      const lowerSearch = this.searchQuery.toLowerCase();
      return this.publishers.filter(
        (pub) =>
          pub.TenNXB.toLowerCase().includes(lowerSearch) ||
          pub.DiaChi.toLowerCase().includes(lowerSearch)
      );
    },
  },
  mounted() {
    this.getAllPublishers();
  },
  methods: {
    async getAllPublishers() {
      this.loading = true;
      try {
        this.publishers = await PublisherService.getAll();

        const currentIdFromUrl = this.$route.params.id;
        if (currentIdFromUrl) {
          this.syncSelectedPublisher(currentIdFromUrl);
        }
      } catch (error) {
        console.error("Lỗi:", error);
      } finally {
        this.loading = false;
      }
    },
    syncSelectedPublisher(publisherId) {
      if (publisherId && this.publishers.length > 0) {
        // Tìm sách trong list đã load
        const foundPublisher = this.publishers.find(
          (p) => p._id === publisherId
        );
        this.selectedPublisher = foundPublisher || null;
      } else {
        this.selectedPublisher = null;
      }
    },
    updateSearchQuery(val) {
      this.searchQuery = val;
    },
    handleSelectPublisher(pub) {
      if (
        !pub._id ||
        (this.selectedPublisher && this.selectedPublisher._id === pub._id)
      ) {
        this.selectedPublisher = null;
      } else {
        this.selectedPublisher = pub;
      }
      this.$emit("select-publisher", this.selectedPublisher);
    },
    handleUpdatePublisher(updatedPubData) {
      this.$emit("request-update", updatedPubData);
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/book-list.css";
</style>
