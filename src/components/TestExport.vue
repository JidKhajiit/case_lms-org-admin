<template>
  <section>
    <h2>Export test results</h2>
    <p class="lead">CSV export for one student or entire course.</p>
    <div class="form">
      <label>Course
        <select v-model="courseId">
          <option v-for="c in activeCourses" :key="c.id" :value="c.id">{{ c.title }}</option>
        </select>
      </label>
      <label>Student (optional)
        <select v-model="studentId">
          <option value="">All students</option>
          <option v-for="s in students" :key="s.id" :value="s.id">{{ s.name }}</option>
        </select>
      </label>
      <button class="btn btn--primary" @click="exportCsv">Export CSV</button>
    </div>
    <p v-if="lastExport" class="status">Exported: {{ lastExport }}</p>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({ courses: Array });
const courseId = ref(props.courses[0]?.id);
const studentId = ref('');
const lastExport = ref('');

const students = [
  { id: 1, name: 'Alice Kim', courseId: 101 },
  { id: 2, name: 'Bob Lee', courseId: 101 },
  { id: 3, name: 'Carol Wu', courseId: 102 },
];

const activeCourses = computed(() => props.courses.filter((c) => c.status === 'active'));

const mockResults = [
  { student: 'Alice Kim', test: 'Quiz 1', score: 92, max: 100 },
  { student: 'Alice Kim', test: 'Quiz 2', score: 88, max: 100 },
  { student: 'Bob Lee', test: 'Quiz 1', score: 76, max: 100 },
  { student: 'Carol Wu', test: 'Midterm', score: 95, max: 100 },
];

function exportCsv() {
  const course = props.courses.find((c) => c.id === courseId.value);
  let rows = mockResults;
  if (studentId.value) {
    const name = students.find((s) => s.id === Number(studentId.value))?.name;
    rows = rows.filter((r) => r.student === name);
  }
  const header = 'Student,Test,Score,Max\n';
  const body = rows.map((r) => `${r.student},${r.test},${r.score},${r.max}`).join('\n');
  const blob = new Blob([header + body], { type: 'text/csv' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = studentId.value
    ? `test-results-${course?.title}-student.csv`
    : `test-results-${course?.title}-all.csv`;
  a.click();
  URL.revokeObjectURL(url);
  lastExport.value = a.download;
}
</script>
