<template>
  <div class="page p-3 container-fluid p-0 fixed-page-height d-flex flex-column theme-bg">
    <div class="row mb-4 align-items-center header-section">
      <div class="col-md-6">
        <h2 class="theme-text-accent fw-bold mb-0">
          <i class="fas fa-book-open me-2"></i>Danh sách các quyển sách
        </h2>
      </div>
      <div class="col-md-6 mt-3 mt-md-0">
        <div class="search-wrapper">
          <SearchField :placeHolder="searchPlaceholder" @update:search-query="updateSearchQuery" @refresh="getAllBooks">
          </SearchField>
        </div>
      </div>
    </div>

    <div v-if="loading" class="text-center py-5 flex-grow-1 d-flex flex-column justify-content-center">
      <div class="spinner-border theme-text-accent mx-auto" role="status"></div>
      <p class="mt-3 theme-text-primary fw-medium">Đang tải dữ liệu...</p>
    </div>

    <div v-else class="main-layout shadow-sm">

      <div class="list-column d-flex flex-column border-end theme-border">
        <div class="list-group list-group-flush flex-grow-1 overflow-auto custom-scrollbar">
          <button v-for="book in filteredBooks" :key="book._id" @click="handleSelectBook(book)"
            class="list-group-item list-group-item-action py-3 px-4"
            :class="{ active: selectedBook && selectedBook._id === book._id }">
            <div class="d-flex justify-content-between align-items-center">
              <div class="me-3 overflow-hidden">
                <h6 class="mb-1 fw-bold text-truncate book-title">
                  {{ book.TenSach }}
                </h6>
                <div class="small theme-text-secondary d-flex flex-column">
                  <span><i class="fas fa-pen-nib me-1"></i> {{ book.TacGia }}</span>
                  <span><i class="fas fa-building me-1"></i> {{ book.nxb_info?.TenNXB }}</span>
                </div>
              </div>
              <span class="badge theme-badge rounded-pill text-nowrap">
                SL: {{ book.SoQuyen }}
              </span>
            </div>
          </button>

          <div v-if="filteredBooks.length === 0" class="text-center mx-auto my-auto py-5 theme-text-secondary">
            <i class="fas fa-box-open fa-3x mb-3 opacity-50"></i>
            <p>Không tìm thấy sách nào phù hợp.</p>
          </div>
        </div>
      </div>

      <div class="detail-column" :class="{ 'show-mobile': selectedBook }">
        <div v-if="selectedBook" class="h-100 detail-content">
          <BookDetails :book="selectedBook" @close="handleSelectBook({})" @save="handleUpdateBook"
            @delete="handleDeleteBook">
            <template #actions="{ book, enableEdit }">
              <slot name="actions" :book="book" :enableEdit="enableEdit"></slot>
            </template>
          </BookDetails>
        </div>

        <div v-else
          class="h-100 d-flex flex-column align-items-center justify-content-center theme-bg-subtle text-muted">
          <div class="empty-selection-icon mb-3">
            <i class="fas fa-book-reader fa-4x theme-text-light"></i>
          </div>
          <p class="theme-text-secondary fw-medium">Chọn sách để xem thông tin chi tiết</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import BookService from "@/services/book.service";
import BookDetails from "@/components/BookDetails.vue";
import SearchField from "@/components/SearchField.vue";
export default {
  name: "BookList",
  components: {
    BookDetails,
    SearchField,
  },
  emits: ["select-book"],
  data() {
    return {
      books: [],
      loading: false,
      searchQuery: "",
      searchPlaceholder: "Nhập tên sách, tác giả...",
      selectedBook: null,
    };
  },
  computed: {
    filteredBooks() {
      if (!this.searchQuery) return this.books;
      const lowerSearch = this.searchQuery.toLowerCase();
      return this.books.filter(
        (book) =>
          book.TenSach.toLowerCase().includes(lowerSearch) ||
          book.TacGia.toLowerCase().includes(lowerSearch)
      );
    },
  },
  watch: {
    "$route.params.id": {
      immediate: true,
      handler(newId) {
        this.syncSelectedBook(newId);
      },
    },
  },
  mounted() {
    this.getAllBooks();
  },
  methods: {
    async getAllBooks() {
      this.loading = true;
      try {
        this.books = await BookService.getAll();

        const currentIdFromUrl = this.$route.params.id;
        if (currentIdFromUrl) {
          this.syncSelectedBook(currentIdFromUrl);
        }
      } catch (error) {
        console.error("Lỗi:", error);
      } finally {
        this.loading = false;
      }
    },
    syncSelectedBook(bookId) {
      if (bookId && this.books.length > 0) {
        const foundBook = this.books.find((b) => b._id === bookId);
        this.selectedBook = foundBook || null;
      } else {
        this.selectedBook = null;
      }
    },
    updateSearchQuery(val) {
      this.searchQuery = val;
    },
    handleSelectBook(book) {
      if (
        !book._id ||
        (this.selectedBook && this.selectedBook._id === book._id)
      ) {
        this.selectedBook = null;
      } else {
        this.selectedBook = book;
      }
      this.$emit("select-book", this.selectedBook);
    },
    handleUpdateBook(updatedBookData) {
      this.$emit("request-update", updatedBookData);
    },
  },
};
</script>

<style scoped>
@import "@/assets/css/book-list.css";
</style>
