<template>
  <div class="page p-3 container-fluid p-0 fixed-page-height d-flex flex-column theme-bg">

    <div class="row mb-4 align-items-center header-section">
      <div class="col-md-6">
        <h2 class="theme-text-accent fw-bold mb-0">
          <i class="fas fa-users-cog me-2"></i>Danh sách nhân viên
        </h2>
      </div>
      <div class="col-md-6 mt-3 mt-md-0">
        <div class="search-wrapper">
          <SearchField :placeHolder="searchPlaceholder" @update:search-query="updateSearchQuery"
            @refresh="getAllStaffs"></SearchField>
        </div>
      </div>
    </div>

    <div v-if="loading" class="text-center py-5 flex-grow-1 d-flex flex-column justify-content-center">
      <div class="spinner-border theme-text-accent mx-auto" role="status"></div>
      <p class="mt-3 theme-text-primary fw-medium">Đang tải dữ liệu nhân viên...</p>
    </div>

    <div v-else class="main-layout shadow-sm">

      <div class="list-column d-flex flex-column border-end theme-border">
        <div class="list-group list-group-flush flex-grow-1 overflow-auto custom-scrollbar">
          <button v-for="staff in filteredStaffs" :key="staff._id" @click="handleSelectStaff(staff)"
            class="list-group-item list-group-item-action py-3 px-4"
            :class="{ active: selectedStaff && selectedStaff._id === staff._id }">
            <div class="d-flex justify-content-between align-items-start">

              <div class="me-3 overflow-hidden flex-grow-1">
                <div class="d-flex justify-content-between align-items-center mb-1">
                  <h6 class="mb-0 fw-bold text-truncate staff-name">
                    {{ staff.HoTenNV }}
                  </h6>
                  <small class="theme-text-secondary fst-italic ms-2 opacity-75">
                    @{{ staff.Username }}
                  </small>
                </div>

                <div class="d-flex align-items-center flex-wrap gap-2 mt-2">
                  <span class="badge rounded-pill fw-normal badge-role">
                    <i class="fas fa-user-tag me-1"></i>{{ staff.ChucVu }}
                  </span>

                  <span class="small theme-text-secondary ms-1">
                    <i class="fas fa-phone me-1 opacity-50"></i>{{ staff.SoDienThoai }}
                  </span>
                </div>
              </div>

            </div>
          </button>

          <div v-if="filteredStaffs.length === 0" class="text-center mx-auto my-auto py-5 theme-text-secondary">
            <i class="fas fa-user-slash fa-3x mb-3 opacity-50"></i>
            <p>Không tìm thấy nhân viên nào.</p>
          </div>
        </div>
      </div>

      <div class="detail-column" :class="{ 'show-mobile': selectedStaff }">
        <div v-if="selectedStaff" class="h-100 detail-content">
          <StaffDetails :staff="selectedStaff" @close="handleSelectStaff({})" @save="handleUpdateStaff">
            <template #actions="{ staff, enableEdit }">
              <slot name="actions" :staff="staff" :enableEdit="enableEdit"></slot>
            </template>
          </StaffDetails>
        </div>

        <div v-else
          class="h-100 d-flex flex-column align-items-center justify-content-center theme-bg-subtle text-muted">
          <div class="empty-selection-icon mb-3">
            <i class="fas fa-users-cog fa-4x theme-text-light"></i>
          </div>
          <p class="theme-text-secondary fw-medium">Chọn nhân viên để xem chi tiết</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import StaffService from "@/services/staff.service";
import StaffDetails from "@/components/StaffDetails.vue";
import SearchField from "@/components/SearchField.vue";

export default {
  name: "StaffList",
  components: {
    StaffDetails,
    SearchField,
  },
  emits: ["select-staff", "request-update"],
  data() {
    return {
      staffs: [],
      loading: false,
      searchQuery: "",
      searchPlaceholder: "Nhập tên, số điện thoại...",
      selectedStaff: null,
    };
  },
  computed: {
    filteredStaffs() {
      if (!this.searchQuery) return this.staffs;
      const lowerSearch = this.searchQuery.toLowerCase();
      return this.staffs.filter(
        (st) =>
          st.HoTenNV.toLowerCase().includes(lowerSearch) ||
          st.SoDienThoai.includes(lowerSearch) ||
          st.Username.toLowerCase().includes(lowerSearch)
      );
    },
  },
  mounted() {
    this.getAllStaffs();
  },
  methods: {
    async getAllStaffs() {
      this.loading = true;
      try {
        this.staffs = await StaffService.getAll();
        const currentIdFromUrl = this.$route.params.id;
        if (currentIdFromUrl) {
          this.syncSelectedStaff(currentIdFromUrl);
        }
      } catch (error) {
        console.error("Lỗi:", error);
      } finally {
        this.loading = false;
      }
    },
    syncSelectedStaff(staffId) {
      if (staffId && this.staffs.length > 0) {
        this.selectedStaff = this.staffs.find((s) => s._id === staffId) || null;
      } else {
        this.selectedStaff = null;
      }
    },
    updateSearchQuery(val) {
      this.searchQuery = val;
    },
    handleSelectStaff(staff) {
      if (
        !staff._id ||
        (this.selectedStaff && this.selectedStaff._id === staff._id)
      ) {
        this.selectedStaff = null;
      } else {
        this.selectedStaff = staff;
      }
      this.$emit("select-staff", this.selectedStaff);
    },
    handleUpdateStaff(updatedData) {
      this.$emit("request-update", updatedData);
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/book-list.css";
</style>
