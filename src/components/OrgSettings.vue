<template>
  <section>
    <h2>Organization settings</h2>
    <p class="lead">Limits, file quotas, course creation access — from Sira Academy course placement module.</p>
    <table class="table">
      <thead>
        <tr>
          <th>Organization</th>
          <th>Courses</th>
          <th>Instructors</th>
          <th>File limit</th>
          <th>Can create</th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="org in orgs" :key="org.id">
          <td>{{ org.name }}</td>
          <td>
            <span :class="{ warn: org.usedCourses >= org.maxCourses }">{{ org.usedCourses }} / {{ org.maxCourses }}</span>
          </td>
          <td>{{ org.maxInstructors }}</td>
          <td>{{ org.maxFileMb }} MB</td>
          <td>
            <label class="switch">
              <input type="checkbox" :checked="org.canCreateCourses" @change="toggle(org)" />
              <span></span>
            </label>
          </td>
          <td><button class="btn btn--sm" @click="edit(org)">Edit limits</button></td>
        </tr>
      </tbody>
    </table>
    <dialog ref="dialog">
      <form v-if="editing" @submit.prevent="save">
        <h3>{{ editing.name }}</h3>
        <label>Max courses <input type="number" v-model.number="editing.maxCourses" min="0" /></label>
        <label>Max instructors <input type="number" v-model.number="editing.maxInstructors" min="0" /></label>
        <label>File limit (MB) <input type="number" v-model.number="editing.maxFileMb" min="0" /></label>
        <div class="dialog-actions">
          <button type="button" class="btn" @click="dialog.close()">Cancel</button>
          <button type="submit" class="btn btn--primary">Save</button>
        </div>
      </form>
    </dialog>
  </section>
</template>

<script setup>
import { ref } from 'vue';

defineProps({ orgs: Array });
const emit = defineEmits(['update']);

const dialog = ref(null);
const editing = ref(null);

function toggle(org) {
  emit('update', { ...org, canCreateCourses: !org.canCreateCourses });
}

function edit(org) {
  editing.value = { ...org };
  dialog.value.showModal();
}

function save() {
  emit('update', { ...editing.value });
  dialog.value.close();
}
</script>
