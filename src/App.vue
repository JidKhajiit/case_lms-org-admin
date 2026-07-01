<template>
  <div class="layout">
    <aside class="sidebar">
      <h1>LMS Admin</h1>
      <nav>
        <button :class="{ active: tab === 'orgs' }" @click="tab = 'orgs'">Organizations</button>
        <button :class="{ active: tab === 'courses' }" @click="tab = 'courses'">Courses</button>
        <button :class="{ active: tab === 'export' }" @click="tab = 'export'">Export tests</button>
      </nav>
    </aside>

    <main class="content">
      <OrgSettings v-if="tab === 'orgs'" :orgs="orgs" @update="updateOrg" />
      <CoursePlacement v-else-if="tab === 'courses'" :orgs="orgs" :courses="courses" @create="createCourse" />
      <TestExport v-else :courses="courses" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import OrgSettings from './components/OrgSettings.vue';
import CoursePlacement from './components/CoursePlacement.vue';
import TestExport from './components/TestExport.vue';

const tab = ref('orgs');

const orgs = ref([
  { id: 1, name: 'Acme University', maxCourses: 5, maxInstructors: 10, maxFileMb: 500, canCreateCourses: true, usedCourses: 2 },
  { id: 2, name: 'Beta School', maxCourses: 3, maxInstructors: 5, maxFileMb: 200, canCreateCourses: false, usedCourses: 3 },
  { id: 3, name: 'Gamma Corp', maxCourses: 10, maxInstructors: 20, maxFileMb: 1024, canCreateCourses: true, usedCourses: 1 },
]);

const courses = ref([
  { id: 101, title: 'Intro to Python', orgId: 1, students: 24, status: 'active' },
  { id: 102, title: 'Data Structures', orgId: 1, students: 18, status: 'active' },
  { id: 201, title: 'Web Basics', orgId: 2, students: 12, status: 'canceled' },
]);

function updateOrg(updated) {
  const i = orgs.value.findIndex((o) => o.id === updated.id);
  if (i !== -1) orgs.value[i] = { ...updated };
}

function createCourse({ title, orgId }) {
  const org = orgs.value.find((o) => o.id === orgId);
  if (!org?.canCreateCourses) return alert('Org cannot create courses');
  if (org.usedCourses >= org.maxCourses) return alert('Course limit reached');
  courses.value.push({ id: Date.now(), title, orgId, students: 0, status: 'active' });
  org.usedCourses += 1;
}
</script>
