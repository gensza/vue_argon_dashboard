<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import Select2 from 'vue3-select2-component'
import 'select2/dist/css/select2.min.css'

const emit = defineEmits(['refreshData'])

// State modal dan form
const apiUrl = process.env.VUE_APP_API_BASE_URL
const showModal = ref(false)
const loading = ref(false)
const success = ref('')
const error = ref('')
const errors = ref({
    name: '',
    username: '',
    email: '',
    password: '',
    position: '',
    role: '',
})


const form = ref({
    name: '',
    username: '',
    email: '',
    password: '',
    role_id: '1',
    position: '',
    phone_number: '6285772167887',
    region_code: 'null',
    branch_code: 'null',
    provider_code: 'null',
})

function openAddModal() {
    // reset form setiap kali buka modal
    form.value = {
        name: '',
        username: '',
        email: '',
        password: '',
        role_id: '1',
        position: '',
        phone_number: '6285772167887',
        region_code: 'null',
        branch_code: 'null',
        provider_code: 'null',
    }
    error.value = ''
    errors.value = {}
    success.value = ''
    showModal.value = true
}

function closeModal() {
    showModal.value = false
}

function validateForm() {
    errors.value = {} // reset

    if (!form.value.name) {
        errors.value.name = "Full Name is required"
    }

    if (!form.value.username) {
        errors.value.username = "Username is required"
    }

    if (!form.value.email) {
        errors.value.email = "Email is required"
    }

    if (!form.value.password) {
        errors.value.password = "Password is required"
    }

    if (!form.value.position) {
        errors.value.position = "Position is required"
    }

    if (!form.value.role) {
        errors.value.role = "Role is required"
    }

    return Object.keys(errors.value).length === 0
}

async function submitUser() {
    loading.value = true
    success.value = ''
    error.value = ''

    if (!validateForm()) {
        loading.value = false
        return
    }

    try {
        const token = localStorage.getItem('token')

        const formData = new FormData()
        formData.append('name', form.value.name)
        formData.append('username', form.value.username)
        formData.append('email', form.value.email)
        formData.append('role_id', form.value.role)
        formData.append('position', form.value.position)
        formData.append('phone_number', form.value.phone_number)
        formData.append('region_code', form.value.region_code)
        formData.append('branch_code', form.value.branch_code)
        formData.append('provider_code', form.value.provider_code)
        formData.append('password', form.value.password)

        const res = await axios.post(`${process.env.VUE_APP_API_BASE_URL}/users/save`,
            formData,
            {
                headers: {
                    Authorization: token,
                }
            }
        )

        success.value = res.data.message
        console.log('Response:', res.data)

        // ✅ Emit ke parent untuk refresh data jika kamu mau
        emit('refreshData')

        form.value = {}

        // Tutup modal setelah 1 detik
        setTimeout(() => {
            closeModal()
        }, 5000)
    } catch (err) {
        error.value = err.response?.data?.message || 'Failed to add user'
    } finally {
        loading.value = false
    }
}

const roles = ref([])
async function fetchRoles() {
    loading.value = false
    error.value = ''

    try {
        // ✅ Use POST method with payload
        const token = localStorage.getItem('token') // get token from localStorage

        const limit = 50
        const res = await axios.get(`${apiUrl}/roles?limit=${limit}`,
            {
                headers: {
                    Authorization: token, // 👈 add token here
                }
            }
        )

        console.log(res.data);

        roles.value = res.data.map(role => ({
            id: role.id_role,
            text: String(role.nama_role)
        }))
    } catch (err) {
        error.value = err.response?.data?.message || 'Failed to load users'
    } finally {
        loading.value = false
    }
}

onMounted(() => {
    fetchRoles()
})

console.log(roles);
</script>

<template>
    <button class="btn btn-primary btn-sm mb-0" @click="openAddModal">
        Add Users
    </button>

    <!-- Modal -->
    <div v-if="showModal" class="modal fade show d-block" tabindex="-1" style="background-color: rgba(0,0,0,0.5)">
        <div class="modal-dialog modal-md modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h6 class="modal-title">Add New User</h6>
                    <button type="button" class="btn-close" @click="closeModal"></button>
                </div>

                <div class="modal-body">
                    <!-- Error -->
                    <div v-if="error" class="alert alert-danger text-white text-sm">{{ error }}</div>
                    <div v-if="success" class="alert alert-success text-white text-sm">{{ success }}</div>

                    <!-- Form -->
                    <form @submit.prevent="submitUser">
                        <div class="mb-3">
                            <label class="form-label">Full Name</label>
                            <input type="text" v-model="form.name" class="form-control form-control-sm"
                                placeholder="Full Name">
                            <small v-if="errors.name" class="text-danger text-xs">{{ errors.name }}</small>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Username</label>
                            <input type="text" v-model="form.username" class="form-control form-control-sm"
                                placeholder="Username">
                            <small v-if="errors.username" class="text-danger text-xs">{{ errors.username }}</small>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Email</label>
                            <input type="email" v-model="form.email" class="form-control form-control-sm"
                                placeholder="Email">
                            <small v-if="errors.email" class="text-danger text-xs">{{ errors.email }}</small>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Password</label>
                            <input type="password" v-model="form.password" class="form-control form-control-sm">
                            <small v-if="errors.password" class="text-danger text-xs">{{ errors.password }}</small>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Position</label>
                            <input type="text" v-model="form.position" class="form-control form-control-sm"
                                placeholder="Admin">
                            <small v-if="errors.position" class="text-danger text-xs">{{ errors.position }}</small>
                        </div>

                        <div class="mb-3">
                            <label class="form-label">Role</label>
                            <Select2 v-model="form.role" :options="roles" :settings="{
                                width: '100%',
                                placeholder: 'Select Role',
                                allowClear: true,
                            }" />
                            <small v-if="errors.role" class="text-danger text-xs">{{ errors.role }}</small>
                        </div>

                        <div class="d-flex justify-content-end">
                            <button type="button" class="btn btn-secondary btn-sm me-2" @click="closeModal">
                                Cancel
                            </button>
                            <button type="submit" class="btn btn-primary btn-sm" :disabled="loading">
                                {{ loading ? 'Saving...' : 'Save' }}
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.modal {
    overflow-y: auto;
}
</style>
