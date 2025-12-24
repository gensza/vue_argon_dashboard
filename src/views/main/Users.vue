<script setup>
import { ref, onMounted } from 'vue'
import UsersTable from '../components/main/UsersTable.vue'
import UsersAdd from '../components/main/UsersAdd.vue'
import axios from 'axios'

const apiUrl = process.env.VUE_APP_API_BASE_URL
const users = ref([])
const loading = ref(false)
const error = ref('')
const currentPage = ref(1)
const limit = ref(10)
const search = ref('')

async function fetchUsers() {
    loading.value = false
    error.value = ''

    const offset = (currentPage.value - 1) * limit.value

    try {
        // ✅ Use POST method with payload
        const token = localStorage.getItem('token') // get token from localStorage

        const formData = new FormData()
        formData.append('offset', offset)
        formData.append('limit', limit.value)
        formData.append('param', search.value)

        const res = await axios.post(`${apiUrl}/users/list`,
            formData,
            {
                headers: {
                    Authorization: token, // 👈 add token here
                }
            }
        )

        users.value = res.data.data // adjust if your API returns differently
    } catch (err) {
        error.value = err.response?.data?.message || 'Failed to load users'
    } finally {
        loading.value = false
    }
}

function handlePageChange(newPage) {
    currentPage.value = newPage
    fetchUsers()
}

function handleShowEntriesPage(newLimit) {
    limit.value = newLimit
    currentPage.value = 1 // reset to first page
    fetchUsers()
}

function handleSearchData(newSearch) {
    search.value = newSearch
    currentPage.value = 1 // reset to first page
    fetchUsers()
}

function handleRefreshData() {
    fetchUsers()
}

onMounted(fetchUsers)
</script>

<template>
    <div class="card">
        <div class="card-header pb-0">
            <h6>Users table</h6>
        </div>

        <div v-if="error" class="px-4">
            <div class="alert alert-danger text-white">{{ error }}</div>
        </div>

        <!-- Loading spinner -->
        <div v-if="loading" class="text-center my-4">
            <div class="spinner-border text-primary" role="status"></div>
        </div>

        <div v-else class="card-body px-0 pt-0 pb-2">
            <div class="px-4">
                <UsersAdd @refreshData="handleRefreshData" />
            </div>

            <!-- Error message -->
            <div class="table-responsive p-0">

                <!-- Table -->
                <UsersTable :users="users" :current-page="currentPage" :limit="limit"
                    @showEntriesPage="handleShowEntriesPage" @searchData="handleSearchData"
                    @pageChange="handlePageChange" />
            </div>
        </div>
    </div>
</template>
