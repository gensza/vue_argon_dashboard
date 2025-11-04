<script setup>
import { computed, ref, watch } from 'vue'

const props = defineProps({
    users: Array,
    currentPage: Number,
    limit: Number
})
const emit = defineEmits(['showEntriesPage', 'searchData', 'pageChange'])

const search = ref('')
let debounceTimer = null

const usersData = computed(() => {
    let result = props.users || []

    return result
})

const showEntriesData = computed({
    get: () => props.limit,
    set: (value) => emit('showEntriesPage', parseInt(value))
})

watch(search, (newValue) => {
    clearTimeout(debounceTimer)
    debounceTimer = setTimeout(() => {
        emit('searchData', newValue)
    }, 500) // delay 500ms biar gak spam API
})

function changePage(page) {
    emit('pageChange', page)
}

</script>

<template>
    <div class="card">
        <div class="card-body">
            <div class="d-flex justify-content-between mb-3">
                <!-- show entries -->
                <div class="d-flex align-items-center">
                    <p class="mb-0 text-xs">Show</p>
                    <select class="form-control text-xs mx-2" v-model="showEntriesData">
                        <option value="10">10</option>
                        <option value="25">25</option>
                        <option value="50">50</option>
                        <option value="100">100</option>
                    </select>
                    <p class="mb-0 text-xs">entries</p>
                </div>

                <!-- search -->
                <input type="text" v-model="search" class="form-control h-100 w-25"
                    placeholder="Search by name or email..." />
            </div>

            <table class="table table-striped table-hover">
                <thead>
                    <tr>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7 text-center">
                            NO</th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Nama
                        </th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">
                            Username</th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Email
                        </th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Jabatan</th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Nomor HP</th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Role</th>
                        <th class="text-uppercase text-secondary text-xs font-weight-bolder opacity-7">Status</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="user in usersData" :key="user.id">
                        <td class="mb-0 text-sm text-center">{{ user.id }}</td>
                        <td class="mb-0 text-sm">{{ user.name }}</td>
                        <td class="mb-0 text-sm">{{ user.username }}</td>
                        <td class="mb-0 text-sm">{{ user.email }}</td>
                        <td class="mb-0 text-sm">{{ user.position }}</td>
                        <td class="mb-0 text-sm">{{ user.phone_number }}</td>
                        <td class="mb-0 text-sm">{{ user.role?.role_name }}</td>
                        <td class="mb-0 text-sm">
                            <span class="badge badge-sm"
                                :class="user.is_active ? 'bg-gradient-success' : 'bg-gradient-danger'">
                                {{ user.is_active ? 'Active' : 'Inactive' }}
                            </span>
                        </td>
                    </tr>

                    <tr v-if="usersData.length === 0">
                        <td colspan="8" class="text-center text-sm">No users found</td>
                    </tr>
                </tbody>
            </table>

            <!-- Pagination -->
            <div class="d-flex justify-content-end mt-3">
                <button class="btn btn-outline-primary btn-sm me-2" :disabled="currentPage <= 1"
                    @click="changePage(currentPage - 1)">
                    Previous
                </button>
                <span class="text-sm pt-2">Page {{ currentPage }}</span>
                <button class="btn btn-outline-primary btn-sm ms-2" @click="changePage(currentPage + 1)">
                    Next
                </button>
            </div>
        </div>
    </div>
</template>
