<template>
    <div class="min-h-screen bg-gray-100 p-6">
        <h1 class="text-3xl font-bold mb-6">Admin Dashboard</h1>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <!-- Teachers Management -->
            <div class="bg-white p-6 rounded-lg shadow">
                <h2 class="text-xl font-bold mb-4">Pending Teachers</h2>
                <div v-if="loading.teachers">Loading...</div>
                <ul v-else class="divide-y">
                    <li v-for="teacher in teachers" :key="teacher.id" class="py-3 flex justify-between items-center">
                        <div>
                            <p class="font-bold">{{ teacher.user.name }}</p>
                            <p class="text-sm text-gray-600">{{ teacher.academy_name }}</p>
                        </div>
                        <div class="space-x-2">
                             <button @click="approveTeacher(teacher.id)" class="px-3 py-1 bg-green-500 text-white rounded hover:bg-green-600 text-sm">Approve</button>
                             <button @click="rejectTeacher(teacher.id)" class="px-3 py-1 bg-red-500 text-white rounded hover:bg-red-600 text-sm">Reject</button>
                        </div>
                    </li>
                    <li v-if="teachers.length === 0" class="text-gray-500 text-center py-4">No pending teachers</li>
                </ul>
            </div>

            <!-- Plans Management -->
            <div class="bg-white p-6 rounded-lg shadow">
                <h2 class="text-xl font-bold mb-4">Subscription Plans</h2>
                 <form @submit.prevent="createPlan" class="mb-4 flex gap-2">
                    <input v-model="newPlan.name" placeholder="Name" class="border p-2 rounded w-full" required>
                    <input v-model="newPlan.price" placeholder="Price" type="number" class="border p-2 rounded w-24" required>
                    <input v-model="newPlan.duration_days" placeholder="Days" type="number" class="border p-2 rounded w-20" required>
                     <input v-model="newPlan.max_students" placeholder="Max Students" type="number" class="border p-2 rounded w-32" required>
                    <button type="submit" class="bg-indigo-600 text-white px-4 py-2 rounded">Add</button>
                </form>

                <ul class="divide-y">
                    <li v-for="plan in plans" :key="plan.id" class="py-3 flex justify-between items-center">
                        <div>
                            <p class="font-bold">{{ plan.name }} - ${{ plan.price }}</p>
                            <p class="text-xs text-gray-500">{{ plan.duration_days }} days | Max {{ plan.max_students }} students</p>
                        </div>
                        <button @click="deletePlan(plan.id)" class="text-red-500 hover:text-red-700">Delete</button>
                    </li>
                </ul>
            </div>
        </div>
        
        <div class="mt-8 text-center">
            <button @click="logout" class="text-red-600 hover:underline">Logout</button>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import apiClient from '../../services/api';
import { useAuthStore } from '../../stores/auth';
import { useRouter } from 'vue-router';

const teachers = ref([]);
const plans = ref([]);
const loading = ref({ teachers: true, plans: true });
const newPlan = ref({ name: '', price: '', duration_days: '', max_students: 50 });
const authStore = useAuthStore();
const router = useRouter();

const fetchTeachers = async () => {
    try {
        const response = await apiClient.get('/admin/teachers?status=pending');
        teachers.value = response.data;
    } finally {
        loading.value.teachers = false;
    }
};

const fetchPlans = async () => {
    try {
        const response = await apiClient.get('/admin/plans');
        plans.value = response.data;
    } finally {
        loading.value.plans = false;
    }
};

const approveTeacher = async (id) => {
    await apiClient.post(`/admin/teachers/${id}/approve`);
    fetchTeachers();
};

const rejectTeacher = async (id) => {
    await apiClient.post(`/admin/teachers/${id}/reject`);
    fetchTeachers();
};

const createPlan = async () => {
    await apiClient.post('/admin/plans', newPlan.value);
    newPlan.value = { name: '', price: '', duration_days: '', max_students: 50 };
    fetchPlans();
};

const deletePlan = async (id) => {
    if(confirm('Delete this plan?')) {
        await apiClient.delete(`/admin/plans/${id}`);
        fetchPlans();
    }
};

const logout = async () => {
    await authStore.logout();
    router.push('/login');
};

onMounted(() => {
    fetchTeachers();
    fetchPlans();
});
</script>
