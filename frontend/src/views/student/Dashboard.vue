<template>
    <div class="min-h-screen bg-gray-100 flex flex-col">
        <!-- Navbar -->
        <nav class="bg-indigo-600 text-white px-6 py-4 flex justify-between items-center shadow-md">
            <div>
                <h1 class="text-xl font-bold">Student Dashboard</h1>
                <p class="text-sm text-indigo-200" v-if="stats.teacher">{{ stats.teacher }}'s Academy</p>
            </div>
            <button @click="logout" class="bg-indigo-800 px-4 py-2 rounded hover:bg-indigo-900">Logout</button>
        </nav>

        <div class="flex-1 p-6">
             <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                 <div class="bg-white p-6 rounded-lg shadow">
                     <h3 class="text-gray-500 font-bold uppercase text-sm">My Grade</h3>
                     <p class="text-2xl font-bold text-gray-800">{{ stats.grade }}</p>
                 </div>
                 <div class="bg-white p-6 rounded-lg shadow">
                     <h3 class="text-gray-500 font-bold uppercase text-sm">Upcoming Classes</h3>
                     <p class="text-2xl font-bold text-green-600">{{ stats.live_classes_count }}</p>
                 </div>
             </div>

             <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                 <!-- Subjects & Materials -->
                 <div class="bg-white rounded-lg shadow overflow-hidden">
                     <h2 class="bg-gray-50 px-6 py-4 font-bold border-b">My Subjects</h2>
                     <div class="divide-y">
                         <div v-for="subject in subjects" :key="subject.id" class="p-4">
                             <div class="flex justify-between items-center cursor-pointer" @click="toggleSubject(subject.id)">
                                 <span class="font-medium">{{ subject.name }}</span>
                                 <span class="text-gray-500 text-sm">{{ expandedSubject === subject.id ? 'Hide' : 'View Materials' }}</span>
                             </div>
                             
                             <!-- Materials List -->
                             <div v-if="expandedSubject === subject.id" class="mt-4 bg-gray-50 rounded p-3">
                                 <div v-if="loadingMaterials" class="text-sm text-gray-500">Loading...</div>
                                 <ul v-else-if="subjectMaterials.length > 0" class="space-y-2">
                                     <li v-for="mat in subjectMaterials" :key="mat.id" class="flex items-center justify-between text-sm">
                                         <div class="flex items-center">
                                             <span class="mr-2 uppercase text-xs font-bold px-2 py-0.5 rounded bg-gray-200">{{ mat.type }}</span>
                                             {{ mat.title }}
                                         </div>
                                         <a :href="`${baseUrl}/storage/${mat.file_path}`" target="_blank" class="text-blue-600 hover:underline">Download</a>
                                     </li>
                                 </ul>
                                 <div v-else class="text-sm text-gray-500">No materials available.</div>
                             </div>
                         </div>
                     </div>
                 </div>

                 <!-- Live Classes -->
                 <div class="bg-white rounded-lg shadow overflow-hidden">
                     <h2 class="bg-gray-50 px-6 py-4 font-bold border-b">Live Classes</h2>
                      <ul class="divide-y">
                         <li v-for="cls in liveClasses" :key="cls.id" class="p-4 flex flex-col md:flex-row justify-between items-center">
                             <div class="mb-2 md:mb-0">
                                 <p class="font-bold">{{ cls.title }}</p>
                                 <p class="text-sm text-gray-600">{{ new Date(cls.start_time).toLocaleString() }}</p>
                                 <p class="text-xs text-indigo-600">{{ cls.status }}</p>
                             </div>
                             <a :href="cls.meeting_link" target="_blank" class="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700">Join Class</a>
                         </li>
                         <li v-if="liveClasses.length === 0" class="p-6 text-center text-gray-500">No upcoming classes.</li>
                     </ul>
                 </div>
             </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import apiClient from '../../services/api';
import { useAuthStore } from '../../stores/auth';
import { useRouter } from 'vue-router';

const authStore = useAuthStore();
const router = useRouter();

const stats = ref({});
const subjects = ref([]);
const liveClasses = ref([]);
const expandedSubject = ref(null);
const subjectMaterials = ref([]);
const loadingMaterials = ref(false);
const baseUrl = 'http://localhost:8000'; // Adjust for production

const loadDashboard = async () => {
    try {
        const statsRes = await apiClient.get('/student/dashboard');
        stats.value = statsRes.data;

        const subjectsRes = await apiClient.get('/student/subjects');
        subjects.value = subjectsRes.data;

        const classesRes = await apiClient.get('/student/live-classes');
        liveClasses.value = classesRes.data;
    } catch (e) {
        console.error(e);
    }
};

const toggleSubject = async (subjectId) => {
    if (expandedSubject.value === subjectId) {
        expandedSubject.value = null;
        return;
    }

    expandedSubject.value = subjectId;
    loadingMaterials.value = true;
    subjectMaterials.value = [];

    try {
        const res = await apiClient.get(`/student/subjects/${subjectId}/materials`);
        subjectMaterials.value = res.data;
    } finally {
        loadingMaterials.value = false;
    }
};

const logout = async () => {
    await authStore.logout();
    router.push('/login');
};

onMounted(() => {
    loadDashboard();
});
</script>
