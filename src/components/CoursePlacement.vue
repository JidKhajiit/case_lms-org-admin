<template>
  <section>
    <h2>Course placement</h2>
    <p class="lead">Admin creates courses for organizations with limit checks.</p>
    <form class="form" @submit.prevent="submit">
      <label>Course title <input v-model="title" required placeholder="New course name" /></label>
      <label>Organization
        <select v-model="orgId" required>
          <option v-for="o in orgs" :key="o.id" :value="o.id">{{ o.name }} ({{ o.usedCourses }}/{{ o.maxCourses }})</option>
        </select>
      </label>
      <button type="submit" class="btn btn--primary">Create course</button>
    </form>
    <table class="table" style="margin-top:24px">
      <thead><tr><th>Course</th><th>Org</th><th>Students</th><th>Status</th></tr></thead>
      <tbody>
        <tr v-for="c in visibleCourses" :key="c.id">
          <td>{{ c.title }}</td>
          <td>{{ orgName(c.orgId) }}</td>
          <td>{{ c.students }}</td>
          <td><span :class="['badge', c.status]">{{ c.status }}</span></td>
        </tr>
      </tbody>
    </table>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({ orgs: Array, courses: Array });
const emit = defineEmits(['create']);

const title = ref('');
const orgId = ref(props.orgs[0]?.id);

const visibleCourses = computed(() => props.courses.filter((c) => c.status !== 'canceled'));

function orgName(id) {
  return props.orgs.find((o) => o.id === id)?.name || '—';
}

function submit() {
  emit('create', { title: title.value, orgId: orgId.value });
  title.value = '';
}
</script>
