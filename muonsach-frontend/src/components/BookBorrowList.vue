<template>
  <div class="card border-0 shadow-sm rounded-4 overflow-hidden main-card">
    <div class="card-header bg-white border-0 pt-4 px-4 pb-0">
      <div class="row align-items-center mb-3">
        <div class="col-md-6 col-12 mb-2 mb-md-0">
          <div class="d-flex align-items-center gap-2">
            <div class="header-indicator theme-bg rounded-pill"></div>
            <h5 class="fw-bold theme-text mb-0">Danh sách yêu cầu</h5>
          </div>
        </div>

        <div class="col-md-6 col-12">
          <div class="d-flex justify-content-md-end gap-2 w-100">
            <SearchField placeHolder="Tìm tên sách, độc giả..." @update:searchQuery="updateSearchQuery"
              @refresh="this.$emit('refresh')" />
          </div>
        </div>
      </div>

      <div class="border-bottom pb-3">
        <div class="nav nav-pills custom-pills overflow-auto flex-nowrap pb-1">
          <button v-for="tab in tabs" :key="tab.id" class="nav-link btn-sm fw-bold me-2 text-nowrap transition-all"
            :class="{ active: currentTab === tab.id }" @click.prevent="currentTab = tab.id">
            {{ tab.label }}
            <span class="badge ms-1 rounded-pill" :class="currentTab === tab.id
              ? 'bg-white theme-text'
              : 'theme-bg-2 text-secondary'
              ">
              {{ countByStatus(tab.id) }}
            </span>
          </button>
        </div>
      </div>
    </div>

    <div class="card-body px-0 pb-0">
      <div class="table-responsive">
        <table class="table align-middle mb-0 custom-table">
          <thead class="bg-light text-uppercase text-secondary small fw-bold sticky-top">
            <tr>
              <th class="ps-4 theme-text" style="min-width: 250px;">Sách / Mã sách</th>
              <th v-if="isAdmin" style="min-width: 180px;" class="theme-text">Độc giả</th>
              <th style="min-width: 180px;" class="theme-text">NV Xử lý</th>
              <th style="min-width: 150px;" class="theme-text">Thời gian</th>
              <th style="min-width: 140px;" class="theme-text">Trạng thái</th>
              <th class="text-end pe-4 theme-text" style="min-width: 100px;">Thao tác</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in filteredBorrows" :key="item._id" class="table-row-hover border-bottom-dashed">
              <td class="ps-4">
                <div class="d-flex align-items-center py-2">
                  <div class="icon-box book-icon-gradient rounded-3 me-3 shadow-sm">
                    <i class="fas fa-book text-white"></i>
                  </div>
                  <div>
                    <h6 class="mb-1 text-dark fw-bold text-wrap line-clamp-2" style="max-width: 250px">
                      {{ item.sach_info?.TenSach || "Sách không xác định" }}
                    </h6>
                    <span class="badge bg-light text-secondary border border-secondary-subtle font-monospace">
                      #{{ item.MaSach }}
                    </span>
                  </div>
                </div>
              </td>

              <td v-if="isAdmin">
                <div class="d-flex align-items-center">
                  <div class="avatar avatar-blue me-2 shadow-sm">
                    {{ getInitials(item.docgia_info?.Username) }}
                  </div>
                  <div class="d-flex flex-column">
                    <span class="fw-bold text-dark font-size-14">
                      {{ item.docgia_info?.Username || "N/A" }}
                    </span>
                    <small class="text-muted font-size-12">
                      {{ item.MaDocGia }}
                    </small>
                  </div>
                </div>
              </td>

              <td>
                <div v-if="item.nhanvien_info" class="d-flex align-items-center">
                  <div class="avatar avatar-green me-2 shadow-sm">
                    {{ getInitials(item.nhanvien_info?.HoTenNV) }}
                  </div>
                  <div class="d-flex flex-column">
                    <span class="text-dark fw-medium font-size-14">
                      {{ item.nhanvien_info?.HoTenNV }}
                    </span>
                    <small class="text-muted font-size-12">
                      {{ item.MaNhanVien }}
                    </small>
                  </div>
                </div>
                <div v-else class="text-muted small fst-italic px-2 py-1 bg-light rounded d-inline-block">
                  <i class="fas fa-clock me-1"></i>Chờ duyệt
                </div>
              </td>

              <td>
                <div class="d-flex flex-column gap-1">
                  <div class="d-flex align-items-center small text-muted">
                    <i class="far fa-calendar-check me-2 width-15"></i>
                    <span class="text-dark fw-medium">{{ formatDate(item.NgayMuon) }}</span>
                  </div>
                  <div class="d-flex align-items-center small"
                    :class="checkOverdue(item) ? 'text-danger fw-bold' : 'text-muted'">
                    <i class="far fa-calendar-times me-2 width-15"></i>
                    <span>Hạn: {{ getDueDate(item) }}</span>
                  </div>
                </div>
              </td>

              <td>
                <span class="badge-soft shadow-sm" :class="getStatusBadgeClass(item.TrangThai)">
                  <i class="fas fa-circle small me-1 status-dot"></i>
                  {{ item.TrangThai }}
                </span>
                <div v-if="checkOverdue(item)" class="mt-1 animated-fade-in">
                  <span
                    class="badge bg-danger bg-opacity-10 text-danger border border-danger border-opacity-25 rounded-pill"
                    style="font-size: 0.65rem">
                    <i class="fas fa-exclamation-triangle me-1"></i>Quá hạn
                  </span>
                </div>
              </td>

              <td class="text-end pe-4">
                <slot name="actions" :item="item"></slot>
              </td>
            </tr>

            <tr v-if="filteredBorrows.length === 0">
              <td :colspan="isAdmin ? 6 : 5" class="text-center py-5">
                <div class="empty-state py-4">
                  <div class="bg-light rounded-circle d-inline-flex p-4 mb-3 shadow-inner">
                    <i class="fas fa-search fa-3x text-secondary opacity-25"></i>
                  </div>
                  <h6 class="text-secondary fw-bold">Không tìm thấy dữ liệu</h6>
                  <p class="text-muted small mb-0">
                    Thử thay đổi bộ lọc hoặc từ khóa tìm kiếm của bạn.
                  </p>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import SearchField from "@/components/SearchField.vue";
import { formatDate } from "@/utils/format-date.utils";

export default {
  name: "BookBorrowList",
  components: {
    SearchField,
  },
  props: {
    borrows: { type: Array, default: [] },
    isAdmin: { type: Boolean, default: false },
  },
  emits: ["refresh"],
  data() {
    return {
      currentTab: "all",
      searchQuery: "",
      tabs: [
        { id: "all", label: "Tất cả" },
        { id: "Chờ duyệt", label: "Chờ duyệt" },
        { id: "Đang mượn", label: "Đang mượn" },
        { id: "Đã trả", label: "Đã trả" },
        { id: "Đã từ chối", label: "Đã từ chối" },
        { id: "overdue", label: "Quá hạn" },
      ],
    };
  },
  computed: {
    filteredBorrows() {
      let result = this.borrows;
      if (this.currentTab !== "all") {
        if (this.currentTab === "overdue") {
          result = result.filter(
            (b) => b.TrangThai === "Đang mượn" && this.checkOverdue(b)
          );
        } else {
          result = result.filter((b) => b.TrangThai === this.currentTab);
        }
      }
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase();
        result = result.filter((item) => {
          const tenSach = item.sach_info?.TenSach?.toLowerCase() || "";
          const usernameDocGia =
            item.docgia_info?.Username?.toLowerCase() || "";
          return tenSach.includes(query) || usernameDocGia.includes(query);
        });
      }
      return result;
    },
  },
  methods: {
    formatDate,
    updateSearchQuery(val) {
      this.searchQuery = val;
    },
    getDueDate(item) {
      if (!item.NgayMuon || typeof item.SoNgayMuon !== "number") return "---";
      const date = new Date(item.NgayMuon);
      date.setDate(date.getDate() + item.SoNgayMuon);
      return date.toLocaleDateString("vi-VN");
    },
    checkOverdue(item) {
      if (item.TrangThai !== "Đang mượn") return false;
      const date = new Date(item.NgayMuon);
      date.setDate(date.getDate() + item.SoNgayMuon);
      return new Date() > date;
    },
    countByStatus(statusId) {
      if (statusId === "all") return this.borrows.length;
      if (statusId === "overdue")
        return this.borrows.filter(
          (b) => b.TrangThai === "Đang mượn" && this.checkOverdue(b)
        ).length;
      return this.borrows.filter((b) => b.TrangThai === statusId).length;
    },
    getStatusBadgeClass(status) {
      switch (status) {
        case "Chờ duyệt":
          return "badge-soft-warning";
        case "Đang mượn":
          return "badge-soft-primary";
        case "Đã trả":
          return "badge-soft-success";
        case "Đã từ chối":
          return "badge-soft-danger";
        default:
          return "badge-soft-secondary";
      }
    },
    getInitials(name) {
      if (!name) return "?";
      const words = name.trim().split(" ");
      if (words.length === 1) return words[0].substring(0, 2).toUpperCase();
      return (words[0][0] + words[words.length - 1][0]).toUpperCase();
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/book-borrow-list.css";
</style>
