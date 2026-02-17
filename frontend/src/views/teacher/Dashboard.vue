<template>
    <div class="min-h-screen bg-gray-100 flex flex-col">
        <!-- Navbar -->
        <nav class="bg-indigo-600 text-white px-6 py-4 flex justify-between items-center shadow-md">
            <h1 class="text-xl font-bold">Teacher Dashboard</h1>
            <div class="flex items-center space-x-4">
                 <span v-if="subscription" :class="{'bg-green-500': subscription.status === 'active', 'bg-yellow-500': subscription.status !== 'active'}" class="px-3 py-1 rounded text-sm text-white capitalize">
                    {{ subscription.status }}
                 </span>
                <button @click="logout" class="bg-indigo-800 px-4 py-2 rounded hover:bg-indigo-900">Logout</button>
            </div>
        </nav>

        <div class="flex-1 p-6" v-if="subscription && subscription.status === 'active'">
             <!-- Active Dashboard -->
            <div class="bg-white rounded-lg shadow overflow-hidden">
                <div class="flex border-b">
                     <button v-for="tab in tabs" :key="tab" @click="currentTab = tab" 
                        :class="['px-6 py-3 font-medium', currentTab === tab ? 'text-indigo-600 border-b-2 border-indigo-600' : 'text-gray-500 hover:text-gray-700']">
                        {{ tab }}
                     </button>
                </div>
                
                <div class="p-6">
                    <!-- Overview Tab -->
                    <div v-if="currentTab === 'Overview'">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            <div class="bg-blue-50 p-6 rounded-lg">
                                <h3 class="text-gray-500 text-sm font-bold uppercase">Total Students</h3>
                                <p class="text-3xl font-bold text-blue-600">{{ stats.students_count }}</p>
                            </div>
                             <div class="bg-green-50 p-6 rounded-lg">
                                <h3 class="text-gray-500 text-sm font-bold uppercase">Live Classes</h3>
                                <p class="text-3xl font-bold text-green-600">{{ stats.classes_count }}</p>
                            </div>
                             <div class="bg-purple-50 p-6 rounded-lg">
                                <h3 class="text-gray-500 text-sm font-bold uppercase">Materials</h3>
                                <p class="text-3xl font-bold text-purple-600">{{ stats.materials_count }}</p>
                            </div>
                        </div>
                    </div>

                    <!-- Students Tab -->
                    <div v-if="currentTab === 'Students'">
                         <form @submit.prevent="addStudent" class="mb-6 bg-gray-50 p-4 rounded border">
                             <h3 class="font-bold mb-3">Add Student</h3>
                             <div class="grid grid-cols-2 gap-4">
                                 <input v-model="newStudent.name" placeholder="Name" class="border p-2 rounded" required>
                                 <input v-model="newStudent.email" type="email" placeholder="Email" class="border p-2 rounded" required>
                                 <input v-model="newStudent.password" type="password" placeholder="Password" class="border p-2 rounded" required>
                                 <select v-model="newStudent.grade_id" class="border p-2 rounded">
                                     <option value="">Select Grade</option>
                                     <option v-for="grade in grades" :key="grade.id" :value="grade.id">{{ grade.name }}</option>
                                 </select>
                             </div>
                             <button type="submit" class="mt-3 bg-indigo-600 text-white px-4 py-2 rounded">Register Student</button>
                         </form>
                         
                         <table class="w-full text-left border-collapse">
                             <thead>
                                 <tr class="border-b">
                                     <th class="py-2">Name</th>
                                     <th class="py-2">Email</th>
                                     <th class="py-2">Grade</th>
                                 </tr>
                             </thead>
                             <tbody>
                                 <tr v-for="student in students" :key="student.id" class="border-b">
                                     <td class="py-2">{{ student.user.name }}</td>
                                     <td class="py-2">{{ student.user.email }}</td>
                                     <td class="py-2">{{ student.grade?.name || 'N/A' }}</td>
                                 </tr>
                             </tbody>
                         </table>
                    </div>

                    <!-- Academics Tab -->
                    <div v-if="currentTab === 'Academics'">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                            <!-- Grades -->
                            <div>
                                <h3 class="font-bold text-lg mb-4">Grades</h3>
                                <div class="flex gap-2 mb-4">
                                    <input v-model="newGrade" placeholder="New Grade Name" class="border p-2 rounded w-full">
                                    <button @click="addGrade" class="bg-indigo-600 text-white px-4 py-2 rounded">Add</button>
                                </div>
                                <ul class="border rounded divide-y">
                                    <li v-for="grade in grades" :key="grade.id" class="p-3 flex justify-between items-center bg-gray-50">
                                        {{ grade.name }}
                                        <button @click="deleteGrade(grade.id)" class="text-red-500 text-sm">Delete</button>
                                    </li>
                                </ul>
                            </div>
                            
                            <!-- Subjects -->
                            <div>
                                <h3 class="font-bold text-lg mb-4">Subjects</h3>
                                <form @submit.prevent="addSubject" class="flex gap-2 mb-4">
                                     <select v-model="newSubject.grade_id" class="border p-2 rounded w-1/3" required>
                                         <option value="">Grade</option>
                                         <option v-for="grade in grades" :key="grade.id" :value="grade.id">{{ grade.name }}</option>
                                     </select>
                                    <input v-model="newSubject.name" placeholder="Subject Name" class="border p-2 rounded w-full" required>
                                    <button type="submit" class="bg-indigo-600 text-white px-4 py-2 rounded">Add</button>
                                </form>
                                <ul class="border rounded divide-y">
                                    <li v-for="subject in subjects" :key="subject.id" class="p-3 flex justify-between items-center bg-gray-50">
                                        <span>{{ subject.name }} <span class="text-xs text-gray-500">({{ subject.grade?.name }})</span></span>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <!-- Materials Tab -->
                    <div v-if="currentTab === 'Materials'">
                         <form @submit.prevent="uploadMaterial" class="mb-6 bg-gray-50 p-4 rounded border">
                             <div class="grid grid-cols-2 gap-4">
                                <input v-model="newMaterial.title" placeholder="Title" class="border p-2 rounded" required>
                                 <select v-model="newMaterial.subject_id" class="border p-2 rounded" required>
                                     <option value="">Select Subject</option>
                                     <option v-for="sub in subjects" :key="sub.id" :value="sub.id">{{ sub.name }} ({{ sub.grade?.name }})</option>
                                 </select>
                                 <select v-model="newMaterial.type" class="border p-2 rounded">
                                     <option value="pdf">PDF</option>
                                     <option value="video">Video</option>
                                     <option value="image">Image</option>
                                     <option value="other">Other</option>
                                 </select>
                                 <input type="file" ref="fileInput" class="border p-2 rounded bg-white" required>
                             </div>
                             <button type="submit" class="mt-3 bg-indigo-600 text-white px-4 py-2 rounded">Upload Material</button>
                         </form>
                         
                         <ul>
                             <li v-for="mat in materials" :key="mat.id" class="p-3 border-b flex justify-between">
                                 <div>
                                     <p class="font-bold">{{ mat.title }}</p>
                                     <p class="text-sm text-gray-500">{{ mat.type }} - {{ mat.subject?.name }}</p>
                                 </div>
                                 <button @click="deleteMaterial(mat.id)" class="text-red-500">Delete</button>
                             </li>
                         </ul>
                    </div>

                    <!-- Live Classes Tab -->
                    <div v-if="currentTab === 'Live Classes'">
                        <form @submit.prevent="createLiveClass" class="mb-6 bg-gray-50 p-4 rounded border">
                             <div class="grid grid-cols-3 gap-4">
                                <input v-model="newClass.title" placeholder="Class Title" class="border p-2 rounded" required>
                                <select v-model="newClass.grade_id" class="border p-2 rounded" @change="filterSubjects" required>
                                     <option value="">Select Grade</option>
                                     <option v-for="grade in grades" :key="grade.id" :value="grade.id">{{ grade.name }}</option>
                                </select>
                                <select v-model="newClass.subject_id" class="border p-2 rounded" required>
                                     <option value="">Select Subject</option>
                                     <option v-for="sub in filteredSubjects" :key="sub.id" :value="sub.id">{{ sub.name }}</option>
                                </select>
                                <input v-model="newClass.start_time" type="datetime-local" class="border p-2 rounded" required>
                             </div>
                             <button type="submit" class="mt-3 bg-indigo-600 text-white px-4 py-2 rounded">Schedule Class</button>
                        </form>
                        
                        <div v-for="cls in liveClasses" :key="cls.id" class="p-4 border rounded mb-4 flex justify-between items-center bg-white shadow-sm">
                            <div>
                                <h3 class="font-bold text-lg">{{ cls.title }}</h3>
                                <p class="text-gray-600">{{ new Date(cls.start_time).toLocaleString() }}</p>
                                <a :href="cls.meeting_link" target="_blank" class="text-blue-600 underline text-sm break-all">{{ cls.meeting_link }}</a>
                            </div>
                            <div class="px-3 py-1 bg-green-100 text-green-800 rounded-full text-xs font-bold uppercase tracking-wide">
                                {{ cls.status }}
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div v-else-if="subscription" class="flex-1 flex flex-col items-center justify-center p-6 text-center">
            <div class="bg-white p-8 rounded-lg shadow-lg max-w-md">
                <h2 class="text-2xl font-bold mb-4">Subscription Required</h2>
                <p class="mb-6 text-gray-600">Your account needs an active subscription to access the dashboard. Please upload your payment screenshot.</p>
                
                <div class="mb-4">
                    <p class="font-bold">Pending Approval...</p>
                    <p class="text-sm">We are reviewing your submission.</p>
                </div>
                
                <div v-if="!subscription.payment_screenshot"> 
                    <!-- Simple Plan Selection for Demo -->
                     <select v-model="selectedPlan" class="w-full border p-2 rounded mb-4">
                         <option value="1">Standard Plan</option>
                     </select>
                     <input type="file" ref="screenshotInput" class="w-full border p-2 rounded mb-4">
                     <button @click="uploadSubscription" class="w-full bg-indigo-600 text-white py-2 rounded hover:bg-indigo-700">Submit Payment</button>
                </div>
            </div>
        </div>
        
        <div v-else class="flex-1 flex items-center justify-center">
            Loading...
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import apiClient from '../../services/api';
import { useAuthStore } from '../../stores/auth';
import { useRouter } from 'vue-router';

const authStore = useAuthStore();
const router = useRouter();

const currentTab = ref('Overview');
const tabs = ['Overview', 'Students', 'Academics', 'Materials', 'Live Classes'];
const stats = ref({});
const subscription = ref(null);
const students = ref([]);
const grades = ref([]);
const subjects = ref([]);
const materials = ref([]);
const liveClasses = ref([]);

// Forms
const newStudent = ref({ name: '', email: '', password: '', grade_id: '' });
const newGrade = ref('');
const newSubject = ref({ grade_id: '', name: '' });
const newMaterial = ref({ title: '', subject_id: '', type: 'pdf' });
const fileInput = ref(null);
const newClass = ref({ title: '', grade_id: '', subject_id: '', start_time: '' });

// Subscription
const selectedPlan = ref(1);
const screenshotInput = ref(null);

const filteredSubjects = computed(() => {
    return subjects.value.filter(s => s.grade_id == newClass.value.grade_id);
});

const loadDashboard = async () => {
    try {
        const subRes = await apiClient.get('/teacher/subscription');
        subscription.value = subRes.data || { status: 'inactive' };

        if (subscription.value.status === 'active') {
             const dashRes = await apiClient.get('/teacher/dashboard');
             stats.value = dashRes.data;
             
             // Load all data
             const [stu, gra, sub, mat, liv] = await Promise.all([
                 apiClient.get('/teacher/students'),
                 apiClient.get('/teacher/grades'),
                 apiClient.get('/teacher/subjects'),
                 apiClient.get('/teacher/materials'),
                 apiClient.get('/teacher/live-classes')
             ]);
             
             students.value = stu.data;
             grades.value = gra.data;
             subjects.value = sub.data;
             materials.value = mat.data;
             liveClasses.value = liv.data;
        }
    } catch (e) {
        console.error(e);
    }
};

const addStudent = async () => {
    if (!newStudent.value.name || !newStudent.value.email || !newStudent.value.password) {
        alert('Please fill in all required fields');
        return;
    }
    try {
        await apiClient.post('/teacher/students', newStudent.value);
        newStudent.value = { name: '', email: '', password: '', grade_id: '' };
        loadDashboard();
    } catch (err) {
        alert(err.response?.data?.message || 'Failed to add student');
    }
};

const addGrade = async () => {
    if (!newGrade.value.trim()) {
        alert('Grade name is required');
        return;
    }
    try {
        await apiClient.post('/teacher/grades', { name: newGrade.value });
        newGrade.value = '';
        loadDashboard();
    } catch (err) {
        alert(err.response?.data?.message || 'Failed to add grade');
    }
};

const deleteGrade = async (id) => {
    await apiClient.delete(`/teacher/grades/${id}`);
    loadDashboard();
};

const addSubject = async () => {
    if (!newSubject.value.name || !newSubject.value.grade_id) {
        alert('Subject name and grade are required');
        return;
    }
    try {
        await apiClient.post('/teacher/subjects', newSubject.value);
        newSubject.value = { grade_id: '', name: '' };
        loadDashboard();
    } catch (err) {
        alert(err.response?.data?.message || 'Failed to add subject');
    }
};

const uploadMaterial = async () => {
    const formData = new FormData();
    formData.append('title', newMaterial.value.title);
    formData.append('subject_id', newMaterial.value.subject_id);
    formData.append('type', newMaterial.value.type);
    formData.append('file', fileInput.value.files[0]);

    await apiClient.post('/teacher/materials', formData, {
        headers: { 'Content-Type': 'multipart/form-data' }
    });
    newMaterial.value = { title: '', subject_id: '', type: 'pdf' };
    fileInput.value.value = null; // Reset file input
    loadDashboard();
};

const deleteMaterial = async (id) => {
    await apiClient.delete(`/teacher/materials/${id}`);
    loadDashboard();
};

const createLiveClass = async () => {
    await apiClient.post('/teacher/live-classes', newClass.value);
    newClass.value = { title: '', grade_id: '', subject_id: '', start_time: '' };
    loadDashboard();
};

const uploadSubscription = async () => {
    const formData = new FormData();
    formData.append('plan_id', selectedPlan.value);
    formData.append('screenshot', screenshotInput.value.files[0]);
    
    await apiClient.post('/teacher/subscription', formData, {
         headers: { 'Content-Type': 'multipart/form-data' }
    });
    loadDashboard();
};

const logout = async () => {
    await authStore.logout();
    router.push('/login');
};

onMounted(() => {
    loadDashboard();
});
</script>
