<template>
  <div class="page p-3 container-fluid p-0 fixed-page-height d-flex flex-column theme-bg">

    <div class="row mb-4 align-items-center header-section">
      <div class="col-md-6">
        <h2 class="theme-text-accent fw-bold mb-0">
          <i class="fas fa-users me-2"></i>Danh sách độc giả
        </h2>
      </div>
      <div class="col-md-6 mt-3 mt-md-0">
        <div class="search-wrapper">
          <SearchField :placeHolder="searchPlaceholder" @update:search-query="updateSearchQuery"
            @refresh="getAllReaders"></SearchField>
        </div>
      </div>
    </div>

    <div v-if="loading" class="text-center py-5 flex-grow-1 d-flex flex-column justify-content-center">
      <div class="spinner-border theme-text-accent mx-auto" role="status"></div>
      <p class="mt-3 theme-text-primary fw-medium">Đang tải dữ liệu độc giả...</p>
    </div>

    <div v-else class="main-layout shadow-sm">

      <div class="list-column d-flex flex-column border-end theme-border">
        <div class="list-group list-group-flush flex-grow-1 overflow-auto custom-scrollbar">
          <button v-for="reader in filteredReaders" :key="reader._id" @click="handleSelectReader(reader)"
            class="list-group-item list-group-item-action py-3 px-4"
            :class="{ active: selectedReader && selectedReader._id === reader._id }">
            <div class="d-flex justify-content-between align-items-start">

              <div class="me-3 overflow-hidden flex-grow-1">
                <div class="d-flex justify-content-between align-items-center mb-1">
                  <h6 class="mb-0 fw-bold text-truncate reader-name">
                    {{ reader.HoLot }} {{ reader.Ten }}
                  </h6>
                  <small class="theme-text-secondary fst-italic ms-2 opacity-75">
                    @{{ reader.Username }}
                  </small>
                </div>

                <div class="small theme-text-secondary d-flex flex-column gap-1">
                  <span class="d-flex align-items-center">
                    <i class="fas fa-phone-alt me-2 opacity-50" style="width: 14px;"></i>
                    {{ reader.SoDienThoai }}
                  </span>
                  <span class="text-truncate d-flex align-items-center">
                    <i class="fas fa-map-marker-alt me-2 opacity-50" style="width: 14px;"></i>
                    {{ reader.DiaChi }}
                  </span>
                </div>
              </div>

              <div class="ms-2">
                <span class="badge rounded-pill fw-normal shadow-sm gender-badge"
                  :class="reader.Phai === 'Nam' ? 'badge-male' : 'badge-female'">
                  <i class="fas small me-1" :class="reader.Phai === 'Nam' ? 'fa-mars' : 'fa-venus'"></i>
                  {{ reader.Phai }}
                </span>
              </div>

            </div>
          </button>

          <div v-if="filteredReaders.length === 0" class="text-center mx-auto my-auto py-5 theme-text-secondary">
            <i class="fas fa-user-slash fa-3x mb-3 opacity-50"></i>
            <p>Không tìm thấy độc giả nào phù hợp.</p>
          </div>
        </div>
      </div>

      <div class="detail-column" :class="{ 'show-mobile': selectedReader }">
        <div v-if="selectedReader" class="h-100 detail-content">
          <ReaderDetails :reader="selectedReader" @close="handleSelectReader({})" @save="handleUpdateReader">
            <template #actions="{ reader, enableEdit }">
              <slot name="actions" :reader="reader" :enableEdit="enableEdit"></slot>
            </template>
          </ReaderDetails>
        </div>

        <div v-else
          class="h-100 d-flex flex-column align-items-center justify-content-center theme-bg-subtle text-muted">
          <div class="empty-selection-icon mb-3">
            <i class="fas fa-id-card fa-4x theme-text-light"></i>
          </div>
          <p class="theme-text-secondary fw-medium">Chọn độc giả để xem thông tin chi tiết</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import ReaderService from "@/services/reader.service";
import ReaderDetails from "@/components/ReaderDetails.vue";
import SearchField from "@/components/SearchField.vue";

export default {
  name: "ReaderList",
  components: { ReaderDetails, SearchField },
  emits: ["select-reader", "request-update"],
  data() {
    return {
      readers: [],
      loading: false,
      searchQuery: "",
      searchPlaceholder: "Tìm theo tên, username, SĐT hoặc địa chỉ",
      selectedReader: null,
    };
  },
  computed: {
    filteredReaders() {
      if (!this.searchQuery) return this.readers;
      const lowerSearch = this.searchQuery.toLowerCase();
      return this.readers.filter((r) => {
        const fullName = `${r.HoLot} ${r.Ten}`.toLowerCase();
        const username = r.Username ? r.Username.toLowerCase() : "";
        const phone = r.SoDienThoai ? r.SoDienThoai : "";
        const diaChi = r.DiaChi ? r.DiaChi.toLowerCase() : "";
        return (
          fullName.includes(lowerSearch) ||
          username.includes(lowerSearch) ||
          phone.includes(lowerSearch) ||
          diaChi.includes(lowerSearch)
        );
      });
    },
  },
  watch: {
    "$route.params.id": {
      immediate: true,
      handler(newId) {
        this.syncSelectedReader(newId);
      },
    },
  },
  mounted() {
    this.getAllReaders();
  },
  methods: {
    async getAllReaders() {
      this.loading = true;
      try {
        this.readers = await ReaderService.getAll();
        const currentId = this.$route.params.id;
        if (currentId) this.syncSelectedReader(currentId);
      } catch (error) {
        console.error("Lỗi tải danh sách:", error);
      } finally {
        this.loading = false;
      }
    },
    syncSelectedReader(readerId) {
      if (readerId && this.readers.length > 0) {
        this.selectedReader =
          this.readers.find((r) => r._id === readerId) || null;
      } else {
        this.selectedReader = null;
      }
    },
    updateSearchQuery(val) {
      this.searchQuery = val;
    },
    handleSelectReader(reader) {
      if (
        !reader._id ||
        (this.selectedReader && this.selectedReader._id === reader._id)
      ) {
        this.selectedReader = null;
      } else {
        this.selectedReader = reader;
      }
      this.$emit("select-reader", this.selectedReader);
    },
    handleUpdateReader(updatedData) {
      this.$emit("request-update", updatedData);
    },
  },
};
</script>
<style scoped>
@import "@/assets/css/book-list.css";
</style>
