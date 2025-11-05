<template>
  <article class="task-item">
    <h3>{{ task.title }}</h3>
    <p>{{ task.text }}</p>
  </article>
</template>

<script>
export default {
  name: "TaskItem",
  props: {
    task: {
      type: Object,
      required: true,
    },
  },
};
</script>

<style scoped>
.task-item {
  border: 1px solid #ddd;
  background: #fff;
  padding: 12px;
  border-radius: 6px;
}

.task-item h3 {
  margin: 0 0 6px 0;
  font-size: 18px;
  color: #333;
}

.task-item p {
  margin: 0;
  font-size: 14px;
  color: #666;
}
</style>
